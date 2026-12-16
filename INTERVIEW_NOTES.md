# SafeShare — Interview Notes

## 1. The pitch (30 seconds)

SafeShare is a peer-to-peer LAN file-sharing tool in C++17 where **nothing is served
without an explicit human "Accept"**. Every instance is a *hybrid node* — server and
client at once. Peers find each other by UDP broadcast, transfer over TCP with a custom
length-prefixed JSON protocol, and are gated by IP-bound TTL session tokens. The UI is a
web dashboard served by a ~250-line raw-socket HTTP server embedded in the binary.

Contrast with SMB/FTP: those authenticate *once* against a credential store and then
serve everything in scope. SafeShare requires a live human decision at pairing time
**and again per download**.

---

## 2. End-to-end flow — the story to tell

Node A wants `report.pdf` from Node B.

**Phase 0 — Discovery (UDP, port 55000)**
`src/discovery/udp_announcer.cpp` — B runs a detached thread that every 3 s sends a JSON
`ANNOUNCE` datagram to `255.255.255.255:55000`.
`src/discovery/udp_listener.cpp` — `scan_once()` binds `0.0.0.0:55000`, sets a
`SO_RCVTIMEO` receive timeout, drains datagrams until timeout, and reads the sender's IP
off `recvfrom`'s `sockaddr_in` — **the IP comes from the packet header, not from the
payload**, so a peer can't lie about its address here.

**Phase 1 — Pairing (TCP, port 55001)**
A's dashboard hits `/api/pair`; the C++ backend calls `send_perm_request()`
(`src/client/client.hpp:21`) which opens a TCP connection to B and sends a
`PERM_REQUEST` frame.
B's `Server::handle_client` (`src/server/server.cpp:56`) receives it and calls
`GlobalState::waitForApproval()` — **this blocks B's connection thread on a condition
variable**. Meanwhile B's browser polls `/api/requests` every second, renders an
Accept/Deny box, and a click hits `/api/respond` → `submitDecision()` → `notify_all()`
→ the blocked thread wakes.
On accept, `TokenManager::issueToken` mints a 40-hex-char token bound to `(peer_ip,
expiry = now + 900 s)` and returns it in `PERM_RESPONSE`. Connection closes.

**Phase 2 — Listing**
New TCP connection, `LIST` frame carrying the token. `validateToken(token, peer_ip)`
checks existence → expiry → **IP match**. Then `FileManager::list` canonicalises the
path and prefix-checks it against the shared root before returning filenames.

**Phase 3 — Download**
New connection, `DOWNLOAD_REQ`. Token validated, file existence checked, and then
**a second `waitForApproval`** — B's user approves this specific file. Server sends
`DOWNLOAD_RESP`, then a stream of `FILE_CHUNK` frames (64 KiB payloads), then
`TRANSFER_END`. A writes to `downloads/<name>`; on any `ERROR` frame it closes and
`std::remove`s the partial file.

The two blocking approval points are the whole thesis of the project.

---

## 3. CS concepts, layer by layer

### Transport: why two protocols
| | UDP (discovery) | TCP (transfer) |
|---|---|---|
| Model | Connectionless datagrams | Connection-oriented byte stream |
| Guarantees | None — may drop, dup, reorder | Reliable, ordered, error-checked |
| Boundaries | Preserved (1 send = 1 recv) | **Destroyed** — it's a stream |
| Cost | 8-byte header, no handshake | 20-byte header, 3-way handshake, state |

Discovery is **idempotent and repeated every 3 s** — a lost announce costs you 3 seconds,
so reliability buys nothing and connection setup to N unknown peers would be absurd.
File transfer cannot tolerate one flipped byte, so TCP's sequence numbers,
acknowledgements, retransmission, sliding-window flow control and congestion control do
work you'd otherwise reimplement badly.

### Broadcast
`255.255.255.255` is the **limited broadcast** address — routers never forward it, so it
is LAN-scoped *by construction*. The kernel refuses broadcast sends unless you opt in
with `setsockopt(SO_BROADCAST)`; that's a guard against accidental network-wide spam.
Alternatives: subnet-directed broadcast (`192.168.1.255`, needs to know the netmask),
or multicast (`239.x.x.x` + IGMP, what mDNS/Bonjour uses — better citizenship because
switches only forward to subscribed hosts).

### Framing — the single most important concept here
TCP is a **byte stream with no message boundaries**. `write()` of 100 bytes may arrive
as one `read()` of 100, or 40 + 60, or coalesced with the next message (Nagle). So the
application layer *must* delimit messages. Three options:

1. **Delimiter** (`\n`, like HTTP/SMTP) — breaks on binary payloads unless you escape,
   and escaping costs a full scan of the data.
2. **Fixed-size records** — wastes space, can't carry variable metadata.
3. **Length prefix** — chosen. `[4-byte big-endian header length][JSON header][optional
   binary payload]`, with `payload_len` declared *inside* the JSON header.

Length prefix is binary-safe, needs no escaping, and lets the receiver allocate exactly
once. `read_frame`/`send_frame` in `src/common/framing.hpp`.

Note the **two-stage design**: a fixed 4-byte prefix tells you how much JSON to read;
the JSON then tells you how much binary follows. That keeps control metadata
self-describing and extensible without touching the wire format.

### Short reads and short writes
`read()` and `write()` on a socket may transfer *fewer* bytes than requested — the
kernel returns what's in the receive buffer, or accepts what fits in the send buffer.
`read_n`/`write_n` (`framing.hpp:14,28`) loop until `n` bytes are moved. Forgetting this
is the classic socket bug, and it only shows up under load or with large payloads.

### Byte order
`htonl`/`ntohl` convert the length prefix to **network byte order (big-endian)**. x86 is
little-endian, ARM is bi-endian; without this, two different architectures disagree on
what `0x0000012C` means. JSON is text so it's endian-neutral — only the binary prefix
needs conversion.

### Concurrency model
**Thread-per-connection with blocking I/O**: `accept()` in a loop, then
`std::thread(...).detach()` (`server.cpp:43`). Simple, and it's what makes the blocking
approval possible — one stalled thread doesn't stall the accept loop.

Alternatives and why not: `select`/`poll` are O(n) per call; `epoll` is O(1) and is what
you'd need past ~10 k connections (**the C10K problem**); async/event-loop inverts your
control flow into callbacks. On a LAN with a handful of peers, threads win on clarity.

### Condition variable — the approval mechanism
`GlobalState::waitForApproval` (`src/common/state.hpp:27`):
```cpp
std::unique_lock<std::mutex> lock(mtx);
requests[req_id] = {...};
cv.wait(lock, [this, req_id]{ return requests[req_id].decision != 0; });
```
Things to be able to explain:
- `cv.wait` **atomically releases the mutex and sleeps**, and re-acquires before
  returning. Without that atomicity you get the **lost wakeup** race: check condition →
  unlock → (notifier fires here) → sleep forever.
- The **predicate overload** is mandatory because of **spurious wakeups** — POSIX allows
  `pthread_cond_wait` to return with no notification. The lambda form is sugar for
  `while (!pred()) cv.wait(lock);`.
- `notify_all` not `notify_one`: several threads may be waiting on different request
  IDs; only the right one's predicate passes, the rest go back to sleep.
- This is a **rendezvous / producer-consumer** pattern between the network thread and the
  HTTP thread, with a `std::map` as the shared queue.

### Meyers singleton
`static GlobalState instance;` inside a function. C++11 guarantees **thread-safe
one-time initialisation** of function-local statics (the compiler emits a guard
variable). Pre-C++11 this was the double-checked-locking bug.

### Sockets refresher
`socket()` → `bind()` → `listen(backlog)` → `accept()` on the server;
`socket()` → `connect()` on the client. `accept()` returns a *new* fd for the
connection; the listening fd stays open. `SO_REUSEADDR` lets you rebind a port still in
**TIME_WAIT** (the 2×MSL state the active closer sits in so stray duplicate segments
die before the 4-tuple is reused) — without it, restarting the server fails with
"Address already in use".

### HTTP and the browser bridge
`src/ui/mini_web.cpp` implements HTTP/1.1 by hand: parse the request line, dispatch on
path, emit `HTTP/1.1 200 OK\r\nContent-Type: …\r\nContent-Length: …\r\n\r\n<body>`.
`Content-Length` is what tells the client where the body ends — **the same framing
problem as the TCP protocol, solved the same way**. Good thing to point out: HTTP
headers are delimiter-framed (`\r\n\r\n`) but the body is length-framed, exactly the
hybrid used in `framing.hpp`.

**Why an embedded HTTP server at all?** Browsers cannot open raw TCP sockets — the JS
sandbox only permits HTTP/WebSocket. So the C++ node has to act as a **local proxy**:
the browser talks HTTP to `localhost:8080`, and the backend translates that into the
custom TCP protocol against the peer. That's the architectural justification, and it's
the answer to "why not just write the UI in JS".

### Polling vs push
The dashboard polls `/api/requests` every 1000 ms. Alternatives: **long polling** (hold
the request open until an event), **SSE** (one-way server push over a persistent HTTP
response), **WebSockets** (full duplex after an HTTP Upgrade handshake). Polling costs
up to 1 s of latency and a request per second per open tab; it was chosen because it
needs zero protocol work on a hand-rolled HTTP server. That's a defensible trade — say
it as a trade, not as an oversight.

### Session tokens
Stateless-protocol problem: each TCP connection is independent, so identity must be
re-proven. The token is a **bearer capability** — 40 hex chars of entropy, held
server-side in a hash map with a TTL, and additionally **bound to the client IP**.
TTL of 900 s limits the replay window; IP binding means a leaked token is useless from
another machine. Because TCP requires a completed three-way handshake, an attacker
can't blind-spoof the source IP — they'd need to be on-path or ARP-spoof.

### Path traversal defence
`FileManager` (`file_manager.cpp:20`) does `fs::canonical(root / path)` then checks the
result still starts with `canonical(root)`. **Canonicalise first, then compare** is the
correct order — resolving `..` and symlinks *before* the check is what makes it sound.
Checking for the literal string `".."` before resolution is the classic broken version.

### Build system
CMake, C++17. `common` is an **INTERFACE library** (header-only — no objects to compile,
it just propagates an include directory); `discovery` is a **STATIC library** (compiled
`.o`s archived into a `.a`, linked into each consumer). `find_package` locates OpenSSL,
SQLite3, nlohmann_json, Threads. The web dashboard's HTML/CSS/JS is a C++11 **raw string
literal** `R"HTML(...)HTML"` compiled into the binary, so the executable ships
self-contained with no asset directory to lose.

---

## 4. Design decisions and the "why"

| Decision | Why | What was rejected |
|---|---|---|
| UDP broadcast discovery | Zero-config, no central server or manual IP entry | Static config file; a central tracker (single point of failure, contradicts P2P) |
| TCP for transfers | Integrity is non-negotiable for files | UDP + custom ARQ = reimplementing TCP badly |
| Length-prefix framing | Binary-safe, no escaping, single allocation | Delimiter framing (breaks on binary), fixed records (inflexible) |
| JSON control headers | Human-readable on the wire, extensible without version bumps, debuggable with `tcpdump` | Binary structs — faster and smaller, but brittle across compilers/alignment and painful to debug |
| Binary payload *outside* the JSON | Base64 inside JSON costs +33 % bandwidth and a full encode/decode pass | Base64-in-JSON |
| Thread-per-connection | Lets a handler block on human approval without stalling the whole server | `epoll` event loop — the blocking approval would need explicit state-machine suspension |
| Hybrid node (client+server in one process) | True P2P symmetry; every peer both offers and consumes | Separate client/server binaries (still exist as `safeshare-client` for CLI testing) |
| Token bound to IP | Stolen token is useless off the original machine | Token alone (bearer-only) |
| Short TTL (900 s) | Bounds the damage window; no revocation infrastructure needed | Long-lived tokens |
| Two-stage consent (pair, then per-download) | The core product claim — "consent-first" | One-time pairing = an SMB share with extra steps |
| Web UI over a TUI | Real-time alerts, accessible from a phone, no terminal needed | ncurses TUI |
| 64 KiB chunks | Matches typical socket buffer sizes; amortises syscall overhead without holding the file in RAM | Whole-file `read()` (memory blow-up on large files); 4 KiB (syscall-bound) |
| HTML embedded in the binary | Single-file deployment, no asset path resolution at runtime | Serving from `webui/static/` (those files exist but are empty) |

---

## 5. Weaknesses — know these before the interviewer finds them

Being able to name your own bugs is worth more than the project. In rough order of how
likely they are to come up:

1. **No encryption whatsoever.** Everything — tokens included — is plaintext on the
   wire. Anyone on the LAN with Wireshark sees the token, and IP binding won't stop
   them if they can ARP-spoof. Fix: TLS via OpenSSL, which is already a declared
   dependency.
2. **OpenSSL is in `CMakeLists.txt` but never used.** `find_package(OpenSSL REQUIRED)`
   with no `#include <openssl/...>` anywhere. A gratuitous build dependency. Own it:
   "it was scaffolded for TLS and file hashing; neither landed."
3. **Tokens are not cryptographically random.** `random_hex` uses `std::mt19937_64`
   (`utils.hpp:13`). Mersenne Twister is a statistical PRNG, not a CSPRNG — observe
   enough output and you recover the internal state and predict all future tokens. Fix:
   `/dev/urandom` or `RAND_bytes()`.
4. **SQLite is linked but unused.** `TokenManager`'s constructor takes a `dbpath` and
   does `(void)dbpath;` — the store is a pure in-memory `unordered_map`. Tokens don't
   survive restart. (Arguably a security *feature*, but it isn't what the header
   comment claims.)
5. **The dashboard binds `INADDR_ANY:8080`, not localhost.** Anyone on the LAN can open
   your control panel and approve their own access requests. One-line fix:
   `inet_addr("127.0.0.1")`.
6. **CSRF on `/api/respond`.** It's a `GET` that mutates state — any webpage you visit
   can fire `<img src="http://localhost:8080/api/respond?id=…&ans=yes">`. Request IDs
   are only 32 bits (`random_hex(8)`). Fix: POST + a CSRF token, or same-origin checks.
7. **Stored XSS in the dashboard.** Peer `name` and `reason` come off the network and
   are concatenated into JSON by hand (`mini_web.cpp:168,188`) then rendered with
   `innerHTML`. A peer announcing itself as `<img src=x onerror=…>` executes JS in your
   dashboard. Two bugs in one: no JSON escaping, no HTML escaping.
8. **Uncaught exceptions kill the process.** `fs::canonical` *throws* if the path
   doesn't exist, and `FileManager::exists` has no try/catch. An exception escaping a
   `std::thread` calls `std::terminate` — so requesting a nonexistent file crashes the
   whole node. Same class: `read_frame` caps the header at 10 MiB but **not**
   `payload_len`, so a malicious header claiming a huge payload throws `bad_alloc` on
   `resize`. Both are trivial remote DoS.
9. **File descriptor leaks.** All three client helpers do
   `if (connect(...) < 0) return "";` without `close(fd)` (`client.hpp:29,58,87`).
   Repeated failed connections exhaust the fd table. This is what RAII exists for — an
   `unique_ptr` with a custom deleter or a small `ScopedFd` wrapper fixes all three.
10. **Client-side path traversal.** `download_file` writes to `"downloads/" + file`
    where the filename came from the *remote* listing. A malicious server can return
    `../../.ssh/authorized_keys`. The server sandboxes its side; the client doesn't
    sandbox its own.
11. **The prefix check is stringly-typed.** `p.string().rfind(root, 0) == 0` means
    `/home/user/shared_evil` passes the check against `/home/user/shared`. Compare path
    *components* (`lexically_relative`) instead.
12. **Unbounded thread creation.** Every connection detaches a thread with no cap — a
    connection flood exhausts memory. Needs a thread pool or a connection limit.
13. **`waitForApproval` never times out.** If nobody clicks, the server thread blocks
    forever and the client's `fetch` hangs with no timeout either. Needs
    `cv.wait_for` with a deadline → auto-deny.
14. **Peers are never evicted.** `mergePeers` only ever inserts; a peer that goes
    offline stays in the list permanently. Needs a last-seen timestamp and a sweep —
    the announce interval already gives you a natural heartbeat.
15. **`device_id` is `name + "-id"`.** Not unique — two nodes with the same display
    name collide. Should be a UUID or MAC-derived.
16. **The node discovers itself.** It broadcasts and listens on the same port, so its
    own announce comes back and it appears in its own peer list.
17. **The HTTP parser is a substring search.** `req.find("id=")` scans the entire raw
    request including headers, takes the first hit anywhere, and does no URL-decoding.
    Also it does a single `read()` of 4096 bytes with no loop — the *exact* short-read
    bug that `read_n` exists to prevent, reintroduced on the HTTP side.
18. **Dead code:** `src/server/main.cpp` isn't in any CMake target;
    `ChatManager::handleIncoming` is never called and the `CHAT_SEND` branch validates
    the token then does nothing; `webui/static/*` are empty files.
19. **POSIX-only.** `sys/socket.h`, `arpa/inet.h` — no Windows without a Winsock
    abstraction layer.
20. **No integrity verification and no resume.** No SHA-256 of the transferred file, no
    total-size field (so no progress bar), no byte-range requests. TCP's 16-bit checksum
    covers transmission, not disk or memory corruption.

---

## 6. Rapid-fire Q&A

**Why not just use `scp`/SMB/Syncthing?**
Those authenticate once and then serve everything in scope. The premise here is a live
human decision per access, with no pre-shared credentials — closer to AirDrop's consent
prompt than to a mounted share.

**Why is discovery UDP but transfer TCP?**
Discovery is a repeated, loss-tolerant, one-to-many broadcast — connections to unknown
hosts make no sense and a lost packet costs 3 seconds. Transfer is one-to-one and cannot
tolerate a single lost byte.

**Walk me through what happens if the length prefix is corrupted.**
You'd read a garbage length. The 10 MiB sanity cap rejects the absurd cases; below that
you'd read the wrong number of bytes, `json::parse` would throw, the `catch` returns
false, and `handle_client`'s loop exits and closes the connection. Fail-closed —
though a legitimate frame following it is lost too, because the stream is now
desynchronised. A magic-number field would let you resynchronise.

**Why JSON and not a binary struct?**
Debuggability and extensibility. Adding a field doesn't break old peers, and I can read
the wire with `tcpdump`. The cost is parse overhead and bytes — acceptable for control
messages, which is exactly why the *file payload* stays raw binary outside the JSON.

**How do you prevent a client from downloading `/etc/passwd`?**
Canonicalise the joined path first, then verify it's still under the shared root. Order
matters: resolving symlinks and `..` before the check is what makes it sound. (And then
admit the prefix check should be component-wise, not string-wise — see weakness 11.)

**What breaks if two people click Accept at the same time?**
Nothing — `submitDecision` takes the mutex and writes into a per-request-ID slot, so
they're serialised. What *would* break is if the map used `operator[]` without the lock,
which is why every accessor in `GlobalState` locks.

**Why `notify_all` instead of `notify_one`?**
Multiple threads wait on the same condition variable for *different* request IDs.
`notify_one` might wake the wrong one, which would re-check its predicate and go back to
sleep — and the right thread never wakes. `notify_all` costs a thundering herd, which is
free at this scale.

**How would you scale this to 10,000 peers?**
Different problem entirely. Broadcast discovery collapses — you'd need a DHT
(Kademlia-style) or a tracker. Thread-per-connection collapses — `epoll` with a thread
pool. And per-download human approval doesn't scale conceptually, so you'd need policy
rules instead of prompts. Worth saying: the design is correct *for a LAN*, and the
honest answer is that scaling it means changing the premise.

**What would you do first if you picked this up again?**
TLS, then a CSPRNG for tokens, then bind the dashboard to localhost. Those three close
the entire "attacker on the same LAN" threat model, and OpenSSL is already a dependency.
