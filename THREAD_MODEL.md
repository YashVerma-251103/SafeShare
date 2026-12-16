# SafeShare — Process & Thread Model

Everything below is derived from the actual source, with `file:line` references.
Diagrams are Mermaid (renders on GitHub / VS Code preview); ASCII equivalents follow
each one for terminal reading.

---

## 0. Processes

SafeShare builds **two executables**, but only one is the running system.

| Binary | Entry point | Nature | Threads |
|---|---|---|---|
| `safeshare-node` | `src/main.cpp:11` | The real system. Long-lived daemon. | Multi-threaded (see below) |
| `safeshare-client` | `src/client/main.cpp:5` | One-shot CLI for testing (`discover`/`request`/`list`/`download`) | **Single-threaded**, exits after one command |
| ~~`src/server/main.cpp`~~ | — | **Dead code.** Not listed in any CMake target. | — |

`src/server/CMakeLists.txt` compiles `../main.cpp`, `../ui/mini_web.cpp`, `server.cpp`,
`token_manager.cpp`, `file_manager.cpp`, `chat_manager.cpp` into `safeshare-node`.
`src/server/main.cpp` is never compiled.

A "peer-to-peer session" is **two `safeshare-node` processes on different hosts**, each
with the full thread set below. Neither is privileged over the other.

---

## 1. Thread creation DAG (one node)

Five spawn sites exist in the entire codebase: `main.cpp:38`, `udp_announcer.cpp:17`,
`mini_web.cpp:250`, `server.cpp:43`. All are **detached** — nothing is ever `join()`ed.

```mermaid
flowchart TD
    START(["exec safeshare-node"]) --> T1

    T1["<b>T1 — MAIN THREAD</b><br/>main() src/main.cpp:11<br/>resolves ./shared or ../shared<br/>then becomes the HTTP acceptor<br/><i>start_web_server() never returns</i>"]

    T1 -->|"spawn + detach<br/>udp_announcer.cpp:17"| T2
    T1 -->|"spawn + detach<br/>main.cpp:38-42"| T3
    T1 -->|"accept() on :8080<br/>spawn + detach per conn<br/>mini_web.cpp:250"| H

    T2["<b>T2 — UDP ANNOUNCER</b><br/>infinite loop, forever<br/>build ANNOUNCE JSON<br/>sendto 255.255.255.255:55000<br/>sleep 3000 ms<br/><i>close(fd) at line 37 is unreachable</i>"]

    T3["<b>T3 — TCP ACCEPTOR</b><br/>Server::run() server.cpp:21<br/>socket → SO_REUSEADDR → bind :55001<br/>listen(backlog=10)<br/>infinite accept() loop"]

    T3 -->|"spawn + detach per<br/>accepted conn<br/>server.cpp:43"| C

    C["<b>C1..Cn — CONNECTION HANDLERS</b><br/>Server::handle_client server.cpp:47<br/>loop: read_frame → dispatch on type<br/>lives as long as the TCP connection<br/><b>UNBOUNDED COUNT</b>"]

    H["<b>H1..Hm — HTTP HANDLERS</b><br/>handle_http mini_web.cpp:150<br/>one request, then close<br/><b>UNBOUNDED COUNT</b><br/>~1/sec per open browser tab (polling)"]

    C -->|"PERM_REQUEST / DOWNLOAD_REQ"| BLOCK1["🛑 BLOCKS on condition variable<br/>GlobalState::waitForApproval<br/>state.hpp:32 — <b>no timeout</b>"]
    C -->|"LIST / DOWNLOAD_REQ"| TOK["TokenManager::validateToken<br/>takes mtx_ (2nd mutex)"]

    H -->|"/api/scan"| SCAN["transient UDP socket<br/>bind :55000, SO_RCVTIMEO 500ms<br/>scan_once() udp_listener.cpp:15<br/>closed on return"]
    H -->|"/api/pair · /api/list · /api/download"| OUT["🛑 transient OUTBOUND TCP socket<br/>connect to peer :55001<br/>blocks on read_frame until<br/>the REMOTE human decides"]
    H -->|"/api/requests (1 Hz poll)"| READ["GlobalState::getPending()"]
    H -->|"/api/respond"| WAKE["GlobalState::submitDecision()<br/>→ cv.notify_all()"]

    WAKE -.->|"wakes"| BLOCK1

    style T1 fill:#1f6feb,color:#fff
    style T2 fill:#238636,color:#fff
    style T3 fill:#238636,color:#fff
    style C fill:#9e6a03,color:#fff
    style H fill:#9e6a03,color:#fff
    style BLOCK1 fill:#da3633,color:#fff
    style OUT fill:#da3633,color:#fff
```

### ASCII form

```
exec safeshare-node
        │
        ▼
   ┌──────────────────────────────────────────────────┐
   │ T1  MAIN THREAD              (main.cpp:11)       │
   │   • detect shared dir                            │
   │   • spawn T2, spawn T3                           │
   │   • start_web_server()  ── NEVER RETURNS         │
   │     accept() loop on :8080                       │
   └───┬───────────────┬───────────────┬──────────────┘
       │ spawn+detach  │ spawn+detach  │ spawn+detach per HTTP conn
       ▼               ▼               ▼
  ┌─────────┐   ┌──────────────┐   ┌────────────────────────────┐
  │ T2      │   │ T3           │   │ H1..Hm  HTTP HANDLERS      │
  │ANNOUNCER│   │ TCP ACCEPTOR │   │ handle_http (mini_web:150) │
  │ forever:│   │ bind :55001  │   │ 1 request → close → exit   │
  │ sendto  │   │ listen(10)   │   │ ~1/sec/tab from polling    │
  │ bcast   │   │ accept loop  │   └──┬──────────┬──────────┬───┘
  │ sleep 3s│   └──────┬───────┘      │          │          │
  └─────────┘          │              │          │          │
                       │ spawn+detach │/api/scan │/api/pair │/api/respond
                       │ per TCP conn │          │/api/list │
                       ▼              ▼          ▼          ▼
              ┌──────────────────┐  ┌──────┐ ┌────────┐ ┌──────────┐
              │ C1..Cn HANDLERS  │  │ UDP  │ │OUTBOUND│ │ submit   │
              │ handle_client    │  │:55000│ │TCP to  │ │ Decision │
              │ read_frame loop  │  │500ms │ │peer    │ │ notify_  │
              │ UNBOUNDED        │  │scan  │ │🛑BLOCKS│ │ all()    │
              └────────┬─────────┘  └──────┘ └────────┘ └────┬─────┘
                       │                                     │
                       ▼                                     │
            ┌────────────────────────────┐                   │
            │ 🛑 waitForApproval()       │◄──────────────────┘
            │    cv.wait — NO TIMEOUT    │   wakes it
            └────────────────────────────┘
```

---

## 2. Cross-node interaction DAG — a full pairing + download

This is the diagram to draw on a whiteboard. Two processes, six threads involved.

```mermaid
sequenceDiagram
    autonumber
    participant BA as A: Browser
    participant HA as A: HTTP thread (H)
    participant T2A as A: Announcer (T2)
    participant T2B as B: Announcer (T2)
    participant T3B as B: Acceptor (T3)
    participant CB as B: Handler (C)
    participant HB as B: HTTP thread (H)
    participant BB as B: Browser

    Note over T2A,T2B: continuous, independent of everything else
    T2B-->>HA: UDP broadcast ANNOUNCE :55000 (every 3s)
    T2A-->>HB: UDP broadcast ANNOUNCE :55000 (every 3s)

    BA->>HA: GET /api/scan
    HA->>HA: scan_once(500ms) — binds :55000, drains
    HA->>HA: mergePeers() [takes GlobalState::mtx]
    HA-->>BA: JSON peer list

    BA->>HA: GET /api/pair?ip&port&reason
    activate HA
    HA->>T3B: TCP connect :55001
    T3B->>CB: accept() → spawn+detach handler
    activate CB
    HA->>CB: frame PERM_REQUEST
    CB->>CB: waitForApproval() → cv.wait 🛑
    Note over CB: thread parked, mutex released,<br/>NO TIMEOUT

    BB->>HB: GET /api/requests (polling, 1 Hz)
    HB-->>BB: [{id, name, reason}]
    Note over BB: human sees the alert box
    BB->>HB: GET /api/respond?id&ans=yes
    HB->>CB: submitDecision() → cv.notify_all()
    deactivate HB

    CB->>CB: wakes, predicate true, erases request
    CB->>CB: issueToken() [takes TokenManager::mtx_]
    CB-->>HA: frame PERM_RESPONSE {ACCEPT, token, ttl=900}
    deactivate CB
    Note over CB: handler exits, connection closed
    HA-->>BA: {status:ok, token}
    deactivate HA
    Note over BA: token held in JS memory only<br/>(knownTokens, no localStorage)

    BA->>HA: GET /api/list  (NEW TCP connection, new handler on B)
    HA->>CB: frame LIST + token
    CB->>CB: validateToken(token, peer_ip): exists? expired? IP match?
    CB->>CB: FileManager::list — canonical() + prefix check
    CB-->>HA: LIST_RESP {entries}
    HA-->>BA: filenames

    BA->>HA: GET /api/download  (NEW TCP connection again)
    HA->>CB: frame DOWNLOAD_REQ + token
    CB->>CB: validateToken → files_.exists()
    CB->>CB: waitForApproval() 🛑 SECOND CONSENT
    BB->>HB: Accept (same polling path as above)
    HB->>CB: notify_all()
    CB-->>HA: DOWNLOAD_RESP {filename}
    loop until EOF
        CB-->>HA: FILE_CHUNK (hdr + 64 KiB binary payload)
        HA->>HA: ofstream.write to downloads/<name>
    end
    CB-->>HA: TRANSFER_END
    HA-->>BA: "Download Complete: downloads/..."
```

**The three things to say out loud about this diagram:**

1. **Connection-per-operation.** `handle_client` has a `while (read_frame(...))` loop, so
   the protocol *supports* multiple requests on one connection — but the client
   (`client.hpp`) opens a fresh socket for pair, list, and download and closes it each
   time. The loop is effectively unused. Keeping it open would save three TCP handshakes.
2. **Two independent consent points**, each parking a server thread on the same
   condition variable — that's the product thesis expressed in the thread model.
3. **Node A's HTTP thread is blocked the entire time B's human is thinking.** The
   browser `fetch` has no timeout either, so the tab spins.

---

## 3. Shared state and lock graph

Two live mutexes, one condition variable, one dead mutex.

```mermaid
flowchart LR
    subgraph GS["GlobalState — Meyers singleton, state.hpp:19"]
        MTX["🔒 std::mutex mtx<br/>(ONE coarse lock for<br/>two unrelated concerns)"]
        CV["📣 std::condition_variable cv"]
        M1["std::map&lt;string, PendingReq&gt; requests<br/>keyed by random_hex(8) = 32 bits"]
        M2["std::map&lt;string, DiscoveredPeer&gt; peer_map<br/>keyed by IP · never evicted"]
        MTX --- M1
        MTX --- M2
        CV --- M1
    end

    subgraph TM["TokenManager — per-Server instance"]
        MTX2["🔒 std::mutex mtx_"]
        M3["unordered_map&lt;string, TokenInfo&gt; tokens_<br/>in-memory only · SQLite unused"]
        MTX2 --- M3
    end

    DEAD["💀 Server::console_mtx_<br/>server.hpp:23 — declared, NEVER used"]

    C["C1..Cn<br/>Connection handlers"] -->|"waitForApproval (wait)"| MTX
    C -->|"issueToken / validateToken"| MTX2
    H1["H: /api/requests"] -->|"getPending (read)"| MTX
    H2["H: /api/respond"] -->|"submitDecision + notify_all"| MTX
    H3["H: /api/scan"] -->|"mergePeers / getAllPeers"| MTX

    style MTX fill:#9e6a03,color:#fff
    style MTX2 fill:#9e6a03,color:#fff
    style CV fill:#1f6feb,color:#fff
    style DEAD fill:#484f58,color:#fff
```

### Is there a deadlock?

**No lock-ordering deadlock is possible**, and you should be able to say why:

- `GlobalState::mtx` and `TokenManager::mtx_` are **never held simultaneously**. In
  `handle_client`, `waitForApproval()` returns and releases `mtx` *before*
  `issueToken()` acquires `mtx_` (`server.cpp:65` then `:75`). Sequential, never nested
  — so no cycle in the wait-for graph, so the Coffman "circular wait" condition can't
  hold.
- `cv.wait` **releases `mtx` while parked**, so a blocked handler does not keep the
  dashboard's 1 Hz polling from reading `getPending()`.
- `scan_once(500)` blocks for 500 ms **outside** the lock — the argument is fully
  evaluated before `mergePeers` acquires `mtx` (`mini_web.cpp:184`).

**But there are unbounded liveness waits**, which is a different failure and the honest
thing to volunteer:

- `waitForApproval` uses `cv.wait` with **no deadline**. If nobody clicks, the handler
  thread parks forever → leaked thread, leaked fd, leaked map entry.
- The requesting node's HTTP thread parks forever too, on `read_frame`. No
  `SO_RCVTIMEO`, no `connect` timeout.
- Fix: `cv.wait_for(lock, 60s, pred)` → auto-deny on timeout, plus socket timeouts on
  the client side.

**Contention nit:** one mutex guards both the approval map and the peer map — two
concerns with nothing in common. A `/api/scan` briefly blocks approval submissions.
Splitting into two mutexes is free and obvious.

---

## 4. Thread lifetime and blocking reference

| Thread | Count | Spawned at | Lifetime | Blocks on | Exits when |
|---|---|---|---|---|---|
| T1 Main / HTTP acceptor | 1 | process start | process lifetime | `accept()` :8080 | never |
| T2 Announcer | 1 | `main.cpp` via `udp_announcer.cpp:17` | process lifetime | `sleep_for(3s)` | never |
| T3 TCP acceptor | 1 | `main.cpp:38` | process lifetime | `accept()` :55001 | never |
| C1..Cn Connection handlers | **unbounded** | `server.cpp:43` | per TCP connection | `read_frame`, **`cv.wait` (no timeout)** | peer closes / read fails |
| H1..Hm HTTP handlers | **unbounded** | `mini_web.cpp:250` | one HTTP request | `read()`, and for pair/list/download the **remote human** | after `write()` + `close()` |

Everything is `detach()`ed; nothing is `join()`ed; there is **no shutdown path** — no
signal handler, no graceful drain. `Ctrl-C` kills the process mid-transfer.

---

## 5. Failure modes visible only in the thread model

These come straight out of the diagram, and they're the highest-value things to raise
before the interviewer spots them.

1. **`SIGPIPE` kills the entire process.** `write_n` uses raw `write()` with no
   `MSG_NOSIGNAL`, and there is **no `signal(SIGPIPE, SIG_IGN)` anywhere in the
   codebase** (verified by grep). If a client aborts a download, the next chunk write
   raises SIGPIPE, whose default disposition is terminate — **one peer disconnecting
   mid-transfer takes down the whole node**, including every other in-flight transfer.
   One-line fix.
2. **Any escaping exception terminates the process.** An exception that leaves a
   `std::thread`'s entry function calls `std::terminate` — it cannot be caught by
   another thread. `fs::canonical` throws on a nonexistent path with no try/catch
   (`file_manager.cpp:32`), and `payload.resize(payload_len)` has no cap so a malicious
   header throws `bad_alloc` (`framing.hpp:66`). Both are remote crash-the-daemon bugs,
   and both are *thread-model* bugs, not just error-handling bugs.
3. **Unbounded thread creation = DoS.** No pool, no cap, on either port. A connection
   flood exhausts memory (~8 MB of virtual stack reserve per thread) and fds.
4. **Thread churn from polling.** The dashboard's 1 Hz poll spawns and destroys a thread
   *per request, per open tab*. Cheap at this rate, but it's a smell — a thread pool or
   HTTP keep-alive removes it.
5. **Dangling-reference hazard, currently benign.** `main.cpp:38` captures by reference
   (`[&]`) and the lambda uses `port` and `shared_dir` from `main`'s stack frame after
   `detach()`. It's safe *only* because `start_web_server()` never returns, so the frame
   never dies. Capture by value — the accidental safety is one refactor away from a
   use-after-free.
6. **The node discovers itself.** T2 broadcasts to `255.255.255.255:55000` and
   `scan_once` binds the same port, so a node receives its own announce and lists itself
   as a peer. Filter on `device_id` — except `device_id` is `name + "-id"`
   (`udp_announcer.cpp:30`), which isn't unique either.
7. **Concurrent `/api/scan` requests collide.** Each binds `:55000` with `SO_REUSEADDR`;
   with two bound simultaneously, delivery of a given datagram is not defined to go to
   both. A single persistent listener thread feeding `peer_map` would be strictly better
   than scan-on-demand — and would also fix the "you only see peers who broadcast during
   your 500 ms window" problem.
8. **Peers are never evicted.** `mergePeers` only inserts/overwrites. The 3 s announce is
   already a perfectly good heartbeat; add a `last_seen` timestamp and sweep entries
   older than ~10 s. This is the classic **soft-state / lease** pattern.

---

## 6. What a correct version of this thread model looks like

Worth having as the "how would you fix it" answer:

- Bounded **thread pool** (or `epoll` + small pool) behind both acceptors.
- `signal(SIGPIPE, SIG_IGN)` at startup, or `send(..., MSG_NOSIGNAL)`.
- `cv.wait_for` with a deadline → auto-deny; `SO_RCVTIMEO`/`SO_SNDTIMEO` on every socket.
- One **persistent** discovery listener thread instead of per-request `scan_once`, with
  last-seen eviction.
- A `ScopedFd` RAII wrapper so no early return can leak a descriptor.
- try/catch at the top of every thread entry function so one bad request can't terminate
  the daemon.
- Split `GlobalState::mtx` into `approval_mtx` and `peer_mtx`; delete `console_mtx_`.
- A shutdown path: signal handler → atomic `running` flag → close listening sockets →
  join outstanding work.
