# SafeShare — Complete CS Concept Inventory

Every concept the project actually exercises, with where it lives in the code.

**Legend**
🟢 **Used** — genuinely implemented, you can point at the line.
🟡 **Implicit** — the code depends on it working, even if you didn't write it.
🔴 **Absent / gap** — not handled; know it because the interviewer will ask.

---

## A. Computer Networks

### A.1 Layering and addressing
| Concept | Status | Where / note |
|---|---|---|
| OSI & TCP/IP models | 🟢 | You touch L3 (IP), L4 (TCP+UDP), L7 (custom protocol + HTTP). Be able to place each file on a layer. |
| Encapsulation | 🟡 | Your JSON header wraps the payload; TCP wraps that; IP wraps that; Ethernet wraps that. |
| IP addressing, subnet, netmask | 🟢 | Peer identity is an IPv4 string; token binding is IP-based. |
| MAC vs IP, ARP | 🟡 | Broadcast resolves to the Ethernet broadcast MAC `ff:ff:ff:ff:ff:ff`. ARP spoofing is the attack that defeats your IP binding. |
| Ports; well-known vs ephemeral | 🟢 | 55000 (UDP discovery), 55001 (TCP data), 8080 (HTTP UI) — all in the registered/dynamic range. |
| The connection 4-tuple | 🟡 | `(src IP, src port, dst IP, dst port)` uniquely identifies a TCP connection — this is why `accept()` returns a *new* fd while the listener stays bound. |
| IPv4 only | 🔴 | `AF_INET` everywhere; no `AF_INET6`, no dual-stack. |
| NAT | 🔴 | Why this is inherently LAN-only. Crossing NAT needs STUN/TURN/hole-punching. |
| DHCP | 🔴 | IPs are reassigned on lease renewal — which quietly breaks IP-bound tokens. |

### A.2 Transport layer
| Concept | Status | Where / note |
|---|---|---|
| TCP vs UDP trade-off | 🟢 | The central design decision. See the table in `INTERVIEW_NOTES.md`. |
| TCP 3-way handshake (SYN/SYN-ACK/ACK) | 🟡 | Every `connect()`. Also *why blind IP spoofing fails* — the attacker never sees the SYN-ACK. |
| TCP 4-way teardown, FIN/ACK | 🟡 | Every `close()`. |
| Sequence numbers, ACKs, retransmission | 🟡 | What you're buying by choosing TCP for file data. |
| Sliding window / flow control | 🟡 | Why `write()` blocks when the receiver is slow — backpressure, for free. |
| Congestion control (slow start, AIMD) | 🟡 | Ditto. Reimplementing this over UDP is the thing you *avoided*. |
| **Byte stream, no message boundaries** | 🟢 | The reason `framing.hpp` exists. **The most important networking idea in the project.** |
| UDP datagram boundaries preserved | 🟢 | One `sendto` = one `recvfrom`; that's why discovery needs no framing at all. |
| Short reads / short writes | 🟢 | `read_n` / `write_n`, `framing.hpp:14,28`. |
| `TIME_WAIT`, 2×MSL, `SO_REUSEADDR` | 🟢 | `server.cpp:26`, `udp_listener.cpp:22`, `mini_web.cpp:242`. Without it, restart fails with EADDRINUSE. |
| `listen(backlog)`, SYN queue vs accept queue | 🟢 | `server.cpp:32` uses 10; `mini_web.cpp:246` uses 3. |
| Nagle's algorithm / delayed ACK | 🔴 | Not disabled. `TCP_NODELAY` would cut latency on the small control frames; irrelevant for bulk chunks. |
| Socket receive/send buffers | 🟡 | The reason a 64 KiB chunk is a sensible unit. |
| `SO_RCVTIMEO` | 🟢 | `udp_listener.cpp:36` — the only timeout in the whole codebase. |
| MTU / fragmentation | 🟡 | The announce JSON is ~100 bytes, safely under the 1500-byte Ethernet MTU, so it never fragments. Fragmented UDP is all-or-nothing — a real constraint on discovery payload size. |

### A.3 Transmission modes
| Concept | Status | Where / note |
|---|---|---|
| Unicast | 🟢 | All TCP traffic. |
| **Limited broadcast** `255.255.255.255` | 🟢 | `udp_announcer.cpp:25`. Routers never forward it → LAN-scoped *by construction*. |
| `SO_BROADCAST` opt-in | 🟢 | `udp_announcer.cpp:21`. The kernel refuses broadcast sends without it. |
| Subnet-directed broadcast | 🔴 | `192.168.1.255` — needs the netmask; the alternative you didn't take. |
| Multicast + IGMP | 🔴 | `239.x.x.x`. Better citizenship (switches only forward to subscribers). What mDNS/Bonjour actually uses. |
| TTL / hop limit | 🟡 | Why broadcast can't escape the LAN. |

### A.4 Application layer
| Concept | Status | Where / note |
|---|---|---|
| **Application protocol design** | 🟢 | `protocol.hpp` — a message-type enum as strings, request/response pairing via an `id` field. |
| **Framing: length-prefix vs delimiter vs fixed** | 🟢 | `framing.hpp`. Know all three and why you picked length-prefix (binary-safe, no escaping, single allocation). |
| Two-stage framing | 🟢 | Fixed 4-byte prefix → JSON header → `payload_len` from the JSON → binary blob. |
| **Network byte order / endianness** | 🟢 | `htonl`/`ntohl`, `framing.hpp:47,79`. Big-endian on the wire; x86 is little-endian. |
| Serialization / deserialization | 🟢 | nlohmann/json. Text = endian- and alignment-neutral, which is half of why JSON over raw structs. |
| Text vs binary protocols | 🟢 | Hybrid: JSON control plane, raw binary data plane. Base64-in-JSON would cost +33%. |
| Sentinel / terminator messages | 🟢 | `TRANSFER_END` marks EOF because no total size is ever sent. |
| Stateful vs stateless protocols | 🟢 | Yours is stateless per connection; state is re-established by the token each time. |
| Protocol versioning / negotiation | 🔴 | No version field. Adding one is the standard extensibility hedge. |
| Resynchronisation after corruption | 🔴 | No magic number — a bad length prefix desynchronises the stream permanently; the connection just dies. |
| HTTP/1.1 request & response format | 🟢 | `mini_web.cpp:234` — status line, `Content-Type`, `Content-Length`, `\r\n\r\n`, body. |
| `Content-Length` as body framing | 🟢 | Note the symmetry: HTTP frames *headers* with a delimiter and the *body* with a length — exactly your hybrid. |
| MIME types | 🟢 | `text/html` vs `application/json`. |
| Query-string parsing, URL encoding | 🟡/🔴 | Parsed by substring search; `encodeURIComponent` on the JS side is **never decoded** on the C++ side. |
| HTTP keep-alive | 🔴 | Every request opens and closes a connection. |
| Polling vs long-polling vs SSE vs WebSocket | 🟢 | 1 Hz polling chosen (`mini_web.cpp:60`). Know all four and the latency/complexity trade. |
| The browser sandbox (no raw sockets) | 🟢 | **The architectural justification for the embedded HTTP server** — the C++ node is a local protocol proxy. |
| Same-origin policy / CORS | 🟡 | Same-origin is what makes `fetch('/api/...')` work without CORS headers. |

### A.5 Architecture
| Concept | Status | Where / note |
|---|---|---|
| Client-server vs P2P | 🟢 | Hybrid node: one process is both. |
| Zero-configuration networking | 🟢 | Broadcast discovery. Real-world equivalents: mDNS/Bonjour, SSDP/UPnP, WS-Discovery. |
| Service discovery | 🟢 | `discovery/`. |
| Central tracker vs decentralised | 🟢 | Rejected a tracker (single point of failure, contradicts P2P). BitTorrent's DHT is the scale answer. |
| Control plane vs data plane | 🟢 | JSON headers vs binary chunks — the README names this explicitly. |

---

## B. Operating Systems

| Concept | Status | Where / note |
|---|---|---|
| Process vs thread; shared address space | 🟢 | One process, 3 permanent + N transient threads. See `THREAD_MODEL.md`. |
| Thread lifecycle; detached vs joinable | 🟢 | **Every** thread is `detach()`ed; nothing is joined. 5 spawn sites. |
| Concurrency vs parallelism | 🟢 | Concurrency is the goal here (overlapping blocked I/O), not throughput parallelism. |
| Thread-per-connection model | 🟢 | `server.cpp:43`, `mini_web.cpp:250`. |
| Blocking vs non-blocking I/O | 🟢 | All blocking, deliberately — it's what lets a handler park on human approval. |
| I/O multiplexing: `select`/`poll`/`epoll` | 🔴 | The alternative. `select` O(n) per call, `epoll` O(1). **C10K problem.** |
| Synchronous vs asynchronous / event loops | 🔴 | Would invert control flow into callbacks; the blocking approval would need explicit state-machine suspension. |
| System calls; user↔kernel transition | 🟡 | Every `read`/`write`/`socket`. Syscall overhead is why chunks are 64 KiB and not 4 KiB. |
| File descriptors; fd table; `ulimit -n` | 🟢 | And **three fd leaks** in `client.hpp:29,58,87`. |
| Kernel socket buffers; backpressure | 🟡 | Why a slow receiver blocks your `write()` instead of buffering unboundedly. |
| **Mutex / mutual exclusion / critical section** | 🟢 | `GlobalState::mtx`, `TokenManager::mtx_`. |
| Race conditions | 🟢 | What every lock in `state.hpp` prevents — concurrent map access from N handler threads + M HTTP threads. |
| **Condition variables; monitor pattern** | 🟢 | `state.hpp:32`. The centrepiece. |
| **Spurious wakeups** | 🟢 | Why the predicate overload of `cv.wait` is mandatory (it's sugar for `while(!pred()) wait();`). |
| **Lost wakeup** | 🟢 | Why `cv.wait` must *atomically* release-and-sleep. |
| `notify_one` vs `notify_all`; thundering herd | 🟢 | `notify_all` because waiters are keyed by different request IDs. |
| Producer-consumer / rendezvous | 🟢 | Network thread ↔ HTTP thread, with a `std::map` as the queue. |
| **Deadlock; Coffman conditions; lock ordering** | 🟢 | Provably absent here — the two mutexes are never nested (`server.cpp:65` then `:75`). Say *why*, not just "no". |
| Livelock / unbounded wait / starvation | 🔴 | `waitForApproval` has no timeout — a real liveness bug, distinct from deadlock. |
| Lock granularity | 🟡 | One coarse mutex guards two unrelated maps. Should be split. |
| Atomicity, memory visibility, C++ memory model | 🟡 | What `std::mutex` gives you beyond exclusion: a happens-before edge, so writes are *visible*, not just serialised. |
| Thread-safe static init ("magic statics") | 🟢 | `state.hpp:22` Meyers singleton — C++11 guarantees it; pre-C++11 this was the double-checked-locking bug. |
| Thread stack reservation | 🟡 | ~8 MB virtual per thread — why unbounded thread creation is a DoS. |
| **Signals; `SIGPIPE`** | 🔴 | **Not handled anywhere.** Writing to a peer-closed socket terminates the process by default. One aborted download kills the node. |
| Exception escaping a thread → `std::terminate` | 🔴 | `file_manager.cpp:32` (`fs::canonical` throws), `framing.hpp:66` (`bad_alloc`). Remote crash bugs. |
| Timers; monotonic vs wall clock | 🟡/🔴 | TTL uses `system_clock` (`utils.hpp:28`) — an NTP step or manual clock change shifts expiry. `steady_clock` is correct for durations. |
| Filesystem: paths, canonicalisation, symlinks | 🟢 | `std::filesystem::canonical`, `directory_iterator`, `file_manager.cpp`. |
| **TOCTOU** | 🔴 | `files_.exists()` then a separate `ifstream` open (`server.cpp:127` → `:153`) — the path can change in between. |
| Buffered file I/O | 🟢 | `ifstream`/`ofstream` with a 64 KiB user buffer. |
| Process exit / graceful shutdown | 🔴 | No signal handler, no drain, no cleanup. Ctrl-C kills mid-transfer. |

---

## C. Data Structures & Algorithms

| Concept | Status | Where / note |
|---|---|---|
| Hash table, O(1) average | 🟢 | `unordered_map<string, TokenInfo>` — token lookup is the hot path. |
| Balanced BST (red-black), O(log n) | 🟢 | `std::map` for `requests` and `peer_map`. Ordered iteration; you don't need the ordering, so `unordered_map` would be marginally better. |
| Hash table vs BST trade-off | 🟢 | Be ready: O(1) avg vs O(log n) worst, ordering, iterator stability, cache behaviour. |
| Dynamic array, amortised O(1) growth | 🟢 | `std::vector<uint8_t>` payload buffers. |
| String search | 🟢 | `std::string::find` for HTTP parsing — naive O(n·m); a real parser is a state machine (KMP/Boyer-Moore are the algorithmic upgrade, though correctness matters more here than speed). |
| Streaming / chunked processing | 🟢 | `server.cpp:165-173` — bounded 64 KiB memory regardless of file size. **O(1) space, O(n) time.** |
| Parsing & tokenising | 🟢 | JSON parse; the hand-rolled HTTP request parse. |
| Tree traversal | 🟢 | `directory_iterator` (one level; recursion is unimplemented). |
| Map/dictionary as an index | 🟢 | `peer_map` keyed by IP for dedup-on-insert. |
| **PRNG vs CSPRNG** | 🟢/🔴 | `std::mt19937_64` (`utils.hpp:13`). **Mersenne Twister, period 2^19937−1, but NOT cryptographic** — observe 624 outputs and you recover the full state and predict every future token. |
| Entropy and key space | 🟢 | Tokens 40 hex = 160 bits (strong *if* the source were CSPRNG); request IDs 8 hex = **32 bits** (brute-forceable). |
| Cryptographic hashing | 🔴 | No SHA-256 integrity check on transferred files, despite OpenSSL being a declared dependency. |
| Time complexity of the design | 🟡 | Discovery O(peers) per scan; token validation O(1); transfer O(filesize). |

---

## D. Security

| Concept | Status | Where / note |
|---|---|---|
| **CIA triad** | 🟢/🔴 | Integrity ✅ (via TCP), Availability ⚠️ (crashable), **Confidentiality ❌ (zero encryption)**. Frame your answer this way. |
| Authentication vs authorization | 🟢 | Human consent = authentication; token = authorization. Clean separation. |
| **Capability vs ACL model** | 🟢 | The token is a *capability* (possession = permission), not an identity checked against a list. |
| Bearer tokens | 🟢 | Which is exactly why plaintext transport is fatal — sniff it, use it. |
| Session management; TTL / lease | 🟢 | 900 s expiry bounds the replay window without needing revocation infrastructure. |
| Token binding (to IP) | 🟢 | `token_manager.cpp:44`. Defeated by ARP spoofing; broken by DHCP and by NAT (many users, one IP). |
| Replay attacks | 🟡 | Mitigated by TTL + IP binding, not eliminated. No nonce, no sequence number. |
| **Defence in depth** | 🟢 | Three independent layers: valid token AND matching IP AND live human approval. |
| Principle of least privilege | 🟢 | Only `./shared` is ever exposed. |
| Sandboxing / confinement | 🟢 | `canonical()` + prefix check. |
| **Path traversal (CWE-22)** | 🟢/🔴 | Defended server-side — *canonicalise first, then compare* is the correct order. **Undefended client-side**: `download_file` writes to `"downloads/" + name` where the name came from the remote peer. |
| String-prefix vs component-wise path check | 🔴 | `rfind(root, 0) == 0` means `/shared_evil` passes against `/shared`. Use `lexically_relative`. |
| **TOCTOU (CWE-367)** | 🔴 | Check-then-open gap in the download path. |
| **XSS (stored)** | 🔴 | Peer `name`/`reason` come off the network, are hand-concatenated into JSON (`mini_web.cpp:168,188`), then rendered with `innerHTML`. Two missing escapes: JSON and HTML. |
| Injection (the general class) | 🟢 | JSON injection here is the same bug family as SQLi — data crossing into a control context without escaping. |
| Output encoding / contextual escaping | 🔴 | The fix for both of the above. |
| **CSRF; safe vs unsafe HTTP methods** | 🔴 | `/api/respond` is a `GET` that grants access. GET must be *safe and idempotent* (RFC 9110). Any page you visit can fire it at `localhost:8080`. |
| Trust boundaries; attack surface | 🟢 | Three listeners: UDP 55000, TCP 55001, HTTP 8080. The last binds `INADDR_ANY` — **the control panel is LAN-reachable**, so anyone can approve their own requests. |
| Threat modelling | 🟢 | State it: the model assumes a *trusted LAN*, and every gap follows from that assumption being wrong. |
| MITM; packet sniffing; ARP spoofing | 🔴 | Fully exposed. Switched LANs help but don't prevent it. |
| IP spoofing, and why TCP resists blind spoofing | 🟢 | The handshake requires seeing the SYN-ACK. Good, precise answer. |
| **DoS by resource exhaustion** | 🔴 | Unbounded threads, unbounded fds, unbounded `payload.resize`, SIGPIPE kill. Four independent ways to take the node down. |
| Input validation at trust boundaries | 🟢/🔴 | Header size capped at 10 MiB (`framing.hpp:48`) ✅; **`payload_len` uncapped** (`:66`) ❌. |
| Fail-closed vs fail-open | 🟢 | Parse failure → return false → close connection. Correctly fail-closed. |
| TLS / PKI / certificate trust | 🔴 | The single biggest gap. Note that on a LAN with no CA, you'd want TOFU or an out-of-band fingerprint check. |
| Encryption in transit vs at rest | 🔴 | Neither. |
| Secure defaults | 🔴 | Dashboard should bind `127.0.0.1`, not `0.0.0.0`. |

---

## E. Programming Languages & Software Engineering

| Concept | Status | Where / note |
|---|---|---|
| **RAII** | 🟢/🔴 | Used for locks (`lock_guard`/`unique_lock`) and streams ✅; **not** for sockets — raw fds leak on early return ❌. The cleanest illustration of RAII's value in the whole project. |
| Scope-bound resource management | 🟢 | `lock_guard` vs `unique_lock`: the latter is required by `cv.wait` because it must unlock/relock. Know the difference. |
| Exception safety | 🔴 | No try/catch at thread entry points. |
| C++17 `std::filesystem` | 🟢 | `canonical`, `exists`, `directory_iterator`, `create_directories`. |
| C++17 **`inline` variables** | 🟢 | `protocol.hpp:13` `inline const std::string` — the C++17 feature that lets header-defined globals avoid ODR violations. A nice detail to name. |
| C++17 structured bindings | 🟢 | `for (auto& [k, v] : requests)` — `state.hpp:52,74`. |
| `constexpr` | 🟢 | `protocol.hpp:9-10` — compile-time port constants. |
| Lambdas; capture by value vs reference | 🟢/🔴 | `main.cpp:38` captures `[&]` into a **detached** thread — safe only because `main` never returns. Latent use-after-free. |
| Raw string literals `R"HTML(...)HTML"` | 🟢 | `mini_web.cpp:15` — embeds the whole dashboard in the binary. |
| Move semantics / copy elision | 🟡 | Vectors returned by value throughout. |
| Header-only vs compiled libraries; ODR | 🟢 | `common` is an INTERFACE (header-only) target, `discovery` is STATIC. |
| `#pragma once` / include guards | 🟢 | Every header. |
| Translation units; compile vs link | 🟢 | Why `src/server/main.cpp` existing but not being in a target means it's simply never compiled. |
| Static vs dynamic linking | 🟡 | `.a` archived into the executable vs `.so` resolved at load. |
| **Build systems / CMake targets** | 🟢 | `find_package`, `add_library(INTERFACE/STATIC)`, `target_link_libraries`, `PUBLIC` vs `PRIVATE` (transitive vs non-transitive propagation). |
| Dependency management | 🟢/🔴 | OpenSSL is `REQUIRED` but **never included anywhere** — a gratuitous build dependency. SQLite3 is linked but `TokenManager` does `(void)dbpath;`. |
| **Singleton pattern (Meyers)** | 🟢 | `state.hpp:21`. Also know its criticisms: global state, hidden coupling, untestable. |
| Facade pattern | 🟢 | `TokenManager` / `FileManager` / `ChatManager` wrap subsystems behind narrow interfaces. |
| Separation of concerns / layering | 🟢 | `common` / `discovery` / `server` / `client` / `ui`. |
| Interface vs implementation (`.hpp`/`.cpp`) | 🟢 | Consistently applied. |
| Dead code | 🔴 | `src/server/main.cpp`, `ChatManager::handleIncoming`, `Server::console_mtx_`, the `CHAT_SEND` branch, empty `webui/static/*`. |
| Portability: POSIX vs Winsock | 🔴 | `sys/socket.h`, `arpa/inet.h` — Linux/macOS only. |
| Version control / branching | 🟢 | Branches `main`, `C++`, `Python`, `AlternateImplementations` — a Python port of the same design exists, which is a good "why C++?" hook: manual memory/socket control and no GIL for genuine thread concurrency. |

---

## F. Distributed Systems

| Concept | Status | Where / note |
|---|---|---|
| No global clock; independent failure | 🟡 | Each node's TTL is computed against its *own* `system_clock`. |
| Service discovery | 🟢 | Broadcast-based. |
| **Heartbeat / soft state** | 🟢/🔴 | The 3 s announce *is* a heartbeat — but nothing ever expires a peer, so `peer_map` grows monotonically. Soft state without the timeout is just state. |
| **Leases** | 🟢 | The 900 s token is textbook lease semantics: authority that expires unless renewed. |
| Idempotency | 🟢 | Announce is idempotent, which is precisely what makes UDP acceptable for it. |
| Push vs pull | 🟢 | Discovery is push (broadcast); the dashboard is pull (polling); approval is push (notify). All three in one project. |
| Eventual / best-effort consistency | 🟢 | The peer view is never guaranteed complete — you only see peers who broadcast during your 500 ms scan window. |
| Statelessness vs session affinity | 🟢 | Connection-per-operation + a token to re-establish identity. |
| Partition tolerance / split brain | 🔴 | Undefined behaviour on a network split. |
| Scaling path | 🟡 | Broadcast → DHT (Kademlia); thread-per-conn → epoll+pool; human approval → policy rules. Say plainly that scaling changes the premise. |

---

## G. The eight things to have on instant recall

If you remember nothing else:

1. **TCP is a byte stream with no message boundaries** → that's why framing exists → three framing strategies and why you chose length-prefix.
2. **UDP for discovery, TCP for transfer**, and the reasoning in both directions.
3. **`cv.wait` atomically releases the mutex and sleeps** → lost wakeup; **predicate form is mandatory** → spurious wakeups; **`notify_all`** → waiters keyed by different IDs.
4. **`read()`/`write()` can be short** → `read_n`/`write_n`.
5. **Network byte order is big-endian** → `htonl`/`ntohl` on the length prefix only, because JSON is text.
6. **Browsers can't open raw TCP sockets** → that's the entire reason the embedded HTTP server exists.
7. **Canonicalise, then prefix-check** — order is what makes path-traversal defence sound.
8. **No deadlock is possible** because the two mutexes are never nested — but there *is* an unbounded liveness wait, which is a different failure class.
