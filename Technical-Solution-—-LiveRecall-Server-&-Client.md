# Technical Solution — LiveRecall Server & Client

> ✍️ **AI Usage Disclosure (course policy):** This document was drafted with Claude Code (2026-10-23), scope: structuring candidate designs and trade-off tables from the assignment spec and starter kit. It must be reviewed by every team member before decisions are recorded. Log the usage in `AI_USAGE.md`.

# Background

- **Repo:** https://github.com/AY2526S1-CS3103-Group25/CS3103_A4_LiveRecall
- **GitHub issues:** #1–#17 across 3 weekly milestones (see [Issue Mapping](#issue-mapping) below)
- **Protocol reference:** [`PROTOCOL_EXAMPLES.md`](https://github.com/AY2526S1-CS3103-Group25/CS3103_A4_LiveRecall/blob/main/PROTOCOL_EXAMPLES.md), [`PUBLIC_TESTS.md`](https://github.com/AY2526S1-CS3103-Group25/CS3103_A4_LiveRecall/blob/main/PUBLIC_TESTS.md), [`NETWORKING_PRIMER.md`](https://github.com/AY2526S1-CS3103-Group25/CS3103_A4_LiveRecall/blob/main/NETWORKING_PRIMER.md)
- **Requirements:** Assignment 4 PDF §3 (functional), §4 (protocol); hidden evaluation 30/100 incl. Advanced Challenge 1 (slow-reader backpressure, 6 marks) and Advanced Challenge 2 (constrained-bandwidth delivery, 6 marks)
- **Participants:** server owner(s) — TBD · browser client owner(s) — TBD · test/metrics owner — TBD · report owner — TBD

> 🔴 **Status: OPTIONS DOCUMENT — no decisions have been made.** Every design dimension below ends with *"Decision: deferred to team — record as D\<n\> once decided."* Fill the [Decision Log](#decision-log) at the team meeting; do not start implementing a dimension before its decision ID is recorded.

## Overview

LiveRecall is a classroom live-caption system: `caption_source.py` emits `CAPTION_UPDATE` messages (a segment is revised ~3 times, then finalized, ~0.75 s/segment by default — but the spec says **do not assume 3 revisions per segment**) over a WebSocket to our server, which fans the stream out to many browser and simulated clients. Clients must see captions revised **in place**, distinguish provisional from final text, recover missed finalized captions after reconnect or late join, and be able to ask "what did I miss?" (15/30/60 s) from **local** state.

The starter `solution_server.py` is deliberately naive: `broadcast_naively()` awaits `asyncio.gather(*[client.send(...)])` **inline on the source-read path**, so one slow client delays caption ingest for everyone (head-of-line coupling); it keeps no caption state and answers every `CLIENT_HELLO` with an empty `HISTORY`. Everything graded remains to be built. This document enumerates the candidate designs per dimension so the team can choose deliberately.

## Graded Invariants

These are non-negotiable regardless of which options we pick. Boundedness is graded as **correctness**, not performance.

| ID | Invariant |
| --- | --- |
| **I1** | Newer revision of a segment replaces the older one; a client never displays an older revision after accepting a newer one. |
| **I2** | Server history is bounded (≥ 60 s of finalized captions, somewhat larger OK). **No unbounded transcript, no unbounded per-client backlog.** |
| **I3** | No duplicate finals after reconnect/late join; `HISTORY` contains **only finalized** captions (the harness flags non-final history items as `invalid_history_nonfinal`), oldest→newest, excluding finals the client already reported. |
| **I4** | Per-client send queues are bounded; a slow receiver must not add delay or memory growth for normal clients (Advanced Challenge 1). |
| **I5** | Under lag, obsolete **provisional** revisions may be coalesced/dropped, but **every segment's final caption** and the **newest revision of the active segment** must be preserved. The policy must trigger on *actual* lag and revert when the client catches up — "drop all provisionals always" fails Normal Update Coverage. |
| **I6** | Graceful behaviour under `tc/netem` impairment (120 ms ± 30 delay, 3 % loss, 2 mbit) — Advanced Challenge 2. |
| **I7** | Final Caption Completeness < 99 % caps hidden-performance marks at 15/30; < 95 % caps at 5/30. A server that doesn't start via `python solution_server.py --port <port>` scores 0 there. |

## System Architecture (candidate-neutral)

All options below share this shape; the dimensions decide what lives inside each box.

```mermaid
flowchart LR
    SRC["caption_source.py<br/>(SOURCE_HELLO, CAPTION_UPDATE)"] -->|WebSocket| ING["Source handler<br/>(ingest + validate)"]
    subgraph SERVER["solution_server.py (asyncio, websockets)"]
        ING --> STATE["Session state<br/>latest revisions + bounded finals history<br/>(dimensions A, B)"]
        STATE --> FAN["Fan-out layer<br/>(dimension C)<br/>+ coalescing/overload policy (D, E, F)"]
        FAN --> W1["per-client writer 1"]
        FAN --> W2["per-client writer 2"]
        FAN --> WN["per-client writer N"]
    end
    W1 -->|WebSocket| B1["Browser client<br/>(dimension H)"]
    W2 -->|WebSocket| B2["load_clients.py"]
    WN -->|WebSocket| BN["..."]
    HELLO["CLIENT_HELLO(last_segment, last_revision, history_seconds)"] -.-> STATE
    STATE -.->|"HISTORY (finals only, dimension G)"| B1
```

> 🔴 The baseline's defect is exactly the missing fan-out layer: the source handler awaits every client send before reading the next `CAPTION_UPDATE`. Whatever we choose in dimension C must remove the source-read path from the per-client send path.

---

# Design Dimensions

Comparison matrices use the same criteria throughout: **correctness risk to graded invariants · memory bound · latency impact · implementation effort · testability**.

## A. Server caption state & revision dedup

How the server remembers "the latest truth" per segment so stale/out-of-order revisions are dropped at ingest (I1).

- **A1 — Flat dict, max revision.** `latest: dict[int, Caption]` keyed by segment; on `CAPTION_UPDATE`, replace iff `msg["revision"] > latest[seg].revision`. A `Caption` dataclass holds `revision, final, text, source_ts, recv_ts`. One comparison enforces I1 at the single entry point.
- **A2 — Per-segment object + finals index.** `Segment{latest_provisional, final}`; when `final=true` arrives, the provisional slot is cleared and the caption is promoted into a separate finals index. Makes "finals only" queries (needed by `HISTORY`, dimension B) O(1) with no filtering.
- **A3 — Append-only log + computed views.** Keep every update in a list, derive latest/finals by scan. Documented mainly as an **anti-option**:

> 🔴 A3 without aggressive pruning is an unbounded transcript — a direct I2 violation, which is graded as a correctness failure, not a performance niggle.

|   | A1 flat dict (max rev) | A2 segment obj + finals index | A3 append log |
| --- | --- | --- | --- |
| **Correctness risk** | Low — one comparison enforces I1 | Low — also structurally enforces "HISTORY = finals only" (I3) | **High — unbounded = I2 failure** unless pruned |
| **Memory bound** | Needs explicit eviction of old segments (couples to B) | Same; the finals index is the thing B evicts | Unbounded by default |
| **Latency** | O(1) ingest | O(1) ingest, O(1) finals lookup | O(1) ingest, O(n) queries |
| **Effort** | Lowest | Low–medium | Low now, pain later |
| **Testability** | Easy — feed out-of-order revisions, assert latest wins | Easy; finals path testable in isolation | Hard to assert boundedness |

**Decision: deferred to team — record as D1 once decided.**

## B. Bounded history structure for `HISTORY` replies

Where finalized captions wait for late joiners and reconnecting clients (I2, I3).

- **B1 — `collections.deque` of finals, time-based eviction.** Append on finalization; on each append (or a periodic asyncio task ~1 s) `popleft()` while `now - head.recv_ts > HISTORY_SECONDS + margin`. Serving a `CLIENT_HELLO` = linear scan collecting `segment > last_segment`; the deque is already oldest→newest.
- **B2 — Count-bounded ring buffer.** `deque(maxlen=N)`; eviction is free. But the covered **time** window depends on segment rate: N ≈ ⌈75 s / 0.75 s⌉ only holds at the default rate.

> 🔴 B2's window is measured in *entries*, not seconds. The spec explicitly says don't assume the revision/segment cadence — if the hidden workload runs segments faster, N entries may cover < 60 s and silently violate the history requirement.

- **B3 — Segment-indexed `OrderedDict[int, Caption]` of finals.** Segments are monotonic, so insertion order = segment order. A `CLIENT_HELLO` is served by iterating keys `> last_segment` (optionally `bisect` over `list(keys)`); eviction pops from the front by `recv_ts`. The structure is literally keyed by the thing the client reports, so "exclude finals the client already has" is trivial.

Sub-decisions to record alongside D2: eviction trigger (on-append vs background task) and window margin (exactly 60 s vs 60 s + safety margin — graders measure "≥ 60 s", so a margin like 75–90 s is cheap insurance).

|   | B1 deque + time eviction | B2 ring buffer (count) | B3 OrderedDict by segment |
| --- | --- | --- | --- |
| **Correctness risk** | Low — window directly in seconds | **Medium — breaks if segment rate changes** | Low — duplicate-final filtering (I3) is trivial |
| **Memory bound** | Bounded by window × segment rate | Hard-bounded (best) | Bounded by window × segment rate |
| **HELLO serve cost** | O(window) scan | O(window) scan | O(window) worst, O(missed) typical |
| **Effort** | Lowest | Lowest | Medium |
| **Testability** | Needs a fake clock | Trivial | Easy — assert keys > `last_segment` |

**Decision: deferred to team — record as D2 once decided.**

## C. Per-client fan-out architecture

The backbone fix for the baseline's head-of-line coupling, and the foundation of Advanced Challenge 1 (I4).

- **C1 — Per-client `asyncio.Queue(maxsize=K)` + dedicated writer task.** The source handler does non-blocking `queue.put_nowait(msg)` per client (overflow → dimension D) and returns immediately. Each client gets `asyncio.create_task(writer(client))` looping `msg = await queue.get(); await ws.send(json.dumps(msg))`. A slow client blocks only its own writer. The canonical asyncio fan-out pattern; queue depth doubles as the lag signal for D/F.
- **C2 — Direct send with per-client timeout.** The broadcast loop wraps each send in `asyncio.wait_for(ws.send(...), timeout=T)`.

> 🔴 C2 either stalls the broadcast loop up to T per slow client per message, or (if the sends are task-wrapped to avoid that) accumulates **unbounded in-flight send tasks** — a hidden unbounded queue that violates I4 exactly where graders look for it.

- **C3 — Single broadcaster + per-client cursors over shared state.** No per-client message copies: each client task holds a cursor (last segment/revision sent) plus an `asyncio.Event`/`Condition` that ingest sets. On wake, the writer reads the *current* state (dimension A) for everything past its cursor and sends it. Coalescing falls out for free — a slow client that wakes late simply never sees superseded provisionals — and memory is O(shared state), not O(clients × backlog). The cursor/notify logic is the subtlest to get right: the cursor walk itself must enforce "every final + newest revision of the active segment" (I5).

> ℹ️ Whatever we choose, the `websockets` library has its own internal write buffer below the application layer. The application-level bound (queue depth or cursor lag) is what we can observe and defend — expose it as a counter so `monitor_server.py` runs and the issue #13 before/after comparison have real data.

|   | C1 queue + writer task | C2 timed direct send | C3 broadcaster + cursors |
| --- | --- | --- | --- |
| **Slow-client isolation (I4)** | Strong — per-client decoupling | Weak — stalls or spawns unbounded tasks | Strong — a slow client only moves its own cursor |
| **Memory bound** | K msgs × clients, explicit and tunable | Nothing queued, but in-flight tasks can grow | Best — shared state only |
| **Latency (fast clients)** | +1 queue hop (negligible) | Coupled to slowest client / timeout | Low — wake-on-event |
| **Effort** | Medium (task lifecycle, cleanup on disconnect) | Lowest | Highest (cursor + condition correctness) |
| **Coalescing fit (D)** | Needs an explicit queue policy | Hard — nothing to coalesce in | Native — coalesce-on-read |
| **Testability** | Good — queue depth is an observable metric | Poor | Medium — needs careful unit tests |

**Decision: deferred to team — record as D3 once decided** (jointly with D4 — see [Cross-cutting notes](#cross-cutting-notes)).

## D. Bounded-queue overflow / semantic coalescing policy

What happens when a client's pipeline is full (I5). Must act only under actual lag, never drop a final, and revert when caught up.

- **D1 — Drop-oldest-provisional on overflow.** On `asyncio.QueueFull`, discard the oldest non-final item in the queue, then enqueue. Conceptually simple, but `asyncio.Queue` has no scan/remove API — it requires wrapping a `deque` + `asyncio.Condition`, or an ugly `get_nowait()`-drain-and-requeue.
- **D2 — Queue-as-dict keyed by segment (replace-in-queue).** Replace `asyncio.Queue` with `{segment: msg}` + FIFO key order + an `asyncio.Event`. A new provisional for segment S overwrites the queued provisional for S — natural coalescing, I1 for free; finals are stored under a key/flag that overwrite never touches, so the "finals never dropped" guarantee is **structural**. Bound = number of distinct queued segments.
- **D3 — Coalesce-on-dequeue (lazy).** The queue carries only segment ids; the writer, at send time, reads the **latest** state for that segment from dimension A — whatever is sent is by construction the newest revision. Finals are tracked in a per-client "finals owed" set so none are skipped. Pairs naturally with C3; with C1 it needs careful final-tracking.
- **D4 — Watermark degradation layer (combinable with D1–D3).** An orthogonal control band: queue depth < LOW → forward everything; LOW–HIGH → apply the chosen coalescing; > HIGH → suppress provisionals entirely for that client until depth falls below LOW again. The hysteresis gap prevents oscillation, and the explicit "do nothing when healthy" band is the cleanest defence against the Normal Update Coverage trap in I5.

```mermaid
flowchart TB
    A["CAPTION_UPDATE for client pipeline"] --> B{"depth < LOW watermark?"}
    B -->|yes| C["Enqueue as-is (healthy path)"]
    B -->|no| D{"final = true?"}
    D -->|yes| E["Always enqueue — finals are never dropped"]
    D -->|no| F{"older provisional for same segment queued?"}
    F -->|yes| G["Replace it in place (coalesce)"]
    F -->|no| H{"depth > HIGH watermark?"}
    H -->|yes| I["Suppress provisional until depth < LOW"]
    H -->|no| J["Enqueue / drop-oldest-provisional per chosen option"]
```

|   | D1 drop-oldest-prov | D2 dict-keyed queue | D3 coalesce-on-dequeue | D4 watermarks (layered) |
| --- | --- | --- | --- | --- |
| **Finals preserved (I5)** | Only if the scan skips finals — easy to get wrong | **Structural** | Needs an explicit "finals owed" set | Inherits from the underlying policy |
| **Newest-revision guarantee** | Approximate — may still send a stale provisional | Structural | **Strongest** — reads state at send time | Inherits |
| **Normal Update Coverage risk** | Low (acts only on overflow) | Low | Low | **Lowest** — explicit healthy band |
| **Memory bound** | K items | O(queued segments) | O(segment ids) + shared state | Adds counters only |
| **Effort** | Medium (fighting the `asyncio.Queue` API) | Medium | Medium–high | Low *on top of* another option |
| **Testability** | Medium | Good — inspect the dict | Good — deterministic, latest state wins | Good — assert band transitions |

**Decision: deferred to team — record as D4 once decided.** Note: D4-the-option combines with D1/D2/D3 — the recorded decision should name the full combination (e.g. "D2 + D4 watermarks").

## E. Slow-client isolation & disconnect policy

What to do about a client that stays slow or whose TCP peer has silently stalled (I4).

- **E1 — Bounded queue + coalescing only; never disconnect.** Worst case the slow client degrades to a finals-only stream; memory stays bounded via D. The client never loses its recovery state — but a fully stalled TCP peer still pins its writer task inside `await ws.send()` and fills the `websockets` internal buffer.
- **E2 — Disconnect beyond a lag threshold.** If the queue stays saturated or client lag exceeds e.g. 30 s, `await ws.close(code=1013)` ("try again later"). The client's auto-reconnect + `CLIENT_HELLO` resume (dimension G) turns the disconnect into a *recovery* path rather than data loss — the harness explicitly tests reconnect recovery, so this is safe **iff** G is solid.
- **E3 — Per-send timeout detection.** `asyncio.wait_for(ws.send(...), timeout=T)`; a timeout marks the client slow / escalates / closes. Detects a stalled peer directly (E1/E2's queue depth can look fine while `ws.send()` is stuck on a zero-window TCP connection), but per-send timers on a shared event loop at 100+ clients add jitter, and netem's 120 ms ± 30 delay invites false positives.

> 🔴 E2/E3 interact with B's window: a client disconnected longer than the history window cannot recover evicted finals, which lands directly on Final Caption Completeness (I7). Any disconnect threshold must be **well below** `HISTORY_SECONDS`.

|   | E1 coalesce only | E2 + disconnect threshold | E3 send-timeout |
| --- | --- | --- | --- |
| **Fast-client protection** | Good (via C/D) | Good | Good |
| **Stalled-peer handling** | **Weak — writer pinned on a dead send** | Strong | Strong — direct detection |
| **Completeness risk (I7)** | None | Low if G is solid; absence > history window loses finals | Medium — false positives under netem cause close/reopen churn |
| **Effort** | Lowest | Low on top of E1 | Medium |
| **Testability** | Easy | Easy — the threshold is one number | Honest testing needs netem |

**Decision: deferred to team — record as D5 once decided.**

## F. Overload / constrained-bandwidth policy

The global escalation ladder above D, aimed at T5 (`tc/netem`: 120 ms ± 30 delay, 3 % loss, 2 mbit `tbf`) and Advanced Challenge 2 (I5, I6).

- **F1 — Lag-triggered provisional suppression with hysteresis.** Per-client lag signal = queue depth (C1) or `now − oldest_queued.source_ts`; above HIGH, stop enqueuing provisionals for that client; resume below LOW. Two thresholds prevent flapping. This is the literal shape of the spec's "trigger on actual lag, revert when caught up".
- **F2 — Adaptive revision skipping.** Graduated: under mild lag forward only every k-th provisional (k grows with lag) instead of none. Smoother Fresh Caption Ratio degradation, at the cost of more tuning knobs and more states to defend at the viva.
- **F3 — Finals-only mode under severe lag, with automatic revert.** The binary top gear: beyond a severe threshold the client receives only finals. The bandwidth math supports it: finals at ~1.3 msg/s × 100 clients fits comfortably in 2 mbit, while the full 3-revision stream may not. Usually the top rung of F1's ladder rather than a true alternative.

> 🔴 F3 is only safe because it is **lag-gated with automatic revert**. Left always-on it is exactly the "drop all provisionals always" policy that fails Normal Update Coverage (I5).

Present the policy as a single ladder; the deferred decision is **how many rungs and which thresholds**:

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> DEGRADED: lag > HIGH watermark
    DEGRADED --> NORMAL: lag < LOW watermark
    DEGRADED --> FINALS_ONLY: lag > SEVERE threshold
    FINALS_ONLY --> DEGRADED: lag < SEVERE threshold
    NORMAL: forward everything
    DEGRADED: coalesce / skip provisionals (per D)
    FINALS_ONLY: forward finals + newest revision of active segment only
```

|   | F1 suppress + hysteresis | F2 adaptive skip | F3 finals-only top gear |
| --- | --- | --- | --- |
| **Normal Update Coverage risk** | Low — inactive when healthy | Low | Low if lag-gated; **fatal if always-on** |
| **Final Completeness (I7)** | Protected — finals never suppressed | Protected | Protected; actively helps under 2 mbit |
| **Freshness under netem** | Good | **Best** — graceful degradation | Provisional freshness sacrificed; finals stay fresh |
| **Effort / tuning** | Low — two thresholds | High — a k-schedule to tune | Low on top of F1 |
| **Testability** | Good — drive the state machine with a fake lag signal | Hard to characterise | Good |

**Decision: deferred to team — record as D6 once decided.**

## G. Reconnect / late-join recovery semantics

How `CLIENT_HELLO(last_segment, last_revision, history_seconds)` turns into a correct `HISTORY` (I3). A fast empty `HISTORY` is *not* correct recovery.

```mermaid
sequenceDiagram
    actor Browser
    participant Server
    participant State as Session state (A/B)

    Note over Browser: connection drops
    Browser->>Browser: exponential backoff (0.5s → 8s cap, jitter)
    Browser->>Server: CLIENT_HELLO(last_segment=38, last_revision=3, history_seconds=30)
    Server->>State: finals with segment > 38, within min(history_seconds, 60)
    alt requested history still in window
        Server->>Browser: HISTORY(items oldest→newest, finals only)
    else oldest missed final already evicted
        Server->>Browser: HISTORY(whatever window remains)
        Browser->>Browser: detect gap (first item segment > last_segment + 1), mark "[…gap…]" in recall view
    end
    Server->>Browser: live CAPTION_UPDATEs resume
    Browser->>Browser: merge by (segment, revision), drop anything ≤ already-held final
```

- **G1 — Server-side filtering (authoritative).** On `CLIENT_HELLO`, send finals with `segment > last_segment` (and anything newer for `segment == last_segment` per `last_revision`), capped to `min(history_seconds, 60)`, built as one `HISTORY` message.

> 🔴 Ordering race to decide explicitly in G1: **register-then-snapshot** (client may receive a live final that is also in the snapshot → duplicate) vs **snapshot-then-register** (a final arriving between snapshot and registration is missed). The chosen order, and whichever side papers over the gap, must be written down with D7.

- **G2 — Client-side dedup as backstop.** The client merges by `(segment, revision)` against its local store regardless of what the server sends, discarding anything ≤ an already-held final. Cheap insurance — but as the *only* mechanism the server resends the whole window on every reconnect, and the harness classifies wire-level duplicates (`duplicate`/`stale`).
- **G3 — Both (belt and braces).** Server filters; client dedups anyway (one `Map` lookup in the browser). Covers the G1 race and any server bug, and is the natural place to handle "requested history already evicted": server sends what remains; client detects `first_history_segment > last_segment + 1` and may surface a gap marker in the recall view.

|   | G1 server filters | G2 client dedup only | G3 both |
| --- | --- | --- | --- |
| **No duplicate finals (I3)** | Strong, but the race window exists | Wire-level duplicates remain — harness risk | **Strongest** |
| **Bandwidth on reconnect** | Minimal | Full window resent every time | Minimal |
| **Evicted-history handling** | Must define behaviour (send what remains) | Implicit | Explicit, with optional gap marker |
| **Effort** | Medium | Low | Medium + ε |
| **Testability** | Good — unit: HELLO → expected items | Good | Good |

**Decision: deferred to team — record as D7 once decided.**

## H. Browser client state & UI

The starter `client/app.js` appends every revision as a new line, logs `HISTORY` to console, hardcodes `last_segment/last_revision` to 0, and has no reconnect.

- **H1 — Per-segment DOM map.** `Map<segmentId, {el, revision, final}>`; a higher-revision `CAPTION_UPDATE` does `el.textContent = text` in place (I1: replace, never re-append); `final` toggles a CSS class (provisional = italic/grey, final = solid) for the required visual distinction. Old DOM nodes must be trimmed as segments age out. Replacement is directly inspectable in devtools — good viva material.
- **H2 — Virtual state + re-render.** One state object; re-render the caption region (or last N segments) on every update. Simplest mental model, no per-element bookkeeping — but full re-render at ~4 msg/s over a long session is wasteful without windowing, and "replaced in place" is harder to *demonstrate* in the DOM.
- **H3 — Two-store split: live view vs history store.** The live area shows only the active segment (+ a few previous); a separate finalized store (array with time-trimming) feeds both the scrollback and the recall overlay. Cleanest mapping to the graded features — live freshness and 60 s recall are genuinely different concerns — at the cost of slightly more plumbing.

> ✅ **Shared requirements regardless of option** (these are not alternatives):
> - ≥ 60 s **local** rolling history of finalized captions; the 15/30/60 s "what did I miss?" view filters **local state only** — no server round-trip under normal operation (graded requirement).
> - Auto-reconnect: `onclose` → exponential backoff with jitter (e.g. 0.5 s → 8 s cap) → new `WebSocket` → `CLIENT_HELLO` with the stored latest-**finalized** `last_segment/last_revision` (in-memory suffices; `sessionStorage` optional).
> - `HISTORY` merged without duplicates (the G2/G3 dedup map).
> - Connection state visible to the user: `connected / reconnecting in Ns / disconnected`.

|   | H1 DOM map | H2 re-render | H3 two-store split |
| --- | --- | --- | --- |
| **Revision-replacement demo (I1)** | Explicit, inspectable in devtools | Implicit | Explicit |
| **60 s local history + recall** | Added alongside | Natural — the state *is* the store | **First-class** |
| **Perf over long sessions** | Good (must trim old nodes) | Degrades without windowing | Good |
| **Effort (vanilla JS)** | Low–medium | Low | Medium |
| **Testability** | Easy — assert node reuse | Harder | Easy — the store is pure data |

**Decision: deferred to team — record as D8 once decided.**

---

## Cross-cutting notes

- **C and D are one decision in practice.** D2 and D3 presuppose a non-`asyncio.Queue` structure; choosing C3 nearly implies D3. Decide D3 (fan-out) and D4 (coalescing) in the same discussion.
- **B ↔ G:** the `HISTORY` filter's shape depends on B's structure (B3 makes G1 trivial). Any disconnect threshold from E must stay well inside B's time window.
- **F layers on D:** same lag signal, different scope (global ladder vs per-client overflow). Implement the lag measurement **once** and feed both.
- **Metrics hooks are not optional:** whichever options win, expose per-client queue depth / cursor lag and coalescing-drop counters, so `monitor_server.py` runs and the before/after comparison required by issue #13 have real numbers.

## Metrics & validation plan

| Invariant / dimension | Public test | What to look at (`analyse_results.py`) |
| --- | --- | --- |
| I1 revision ordering (A, H) | T1 (`--clients 20`) | duplicate/stale counts, revision coverage |
| I2 bounded history (B) | T3 + `monitor_server.py` | RSS flat over 60 s run |
| I3 recovery, no dup finals (G) | T4 (`--disconnect-percent 20`) | recovery P50/P95, completeness, duplicate finals |
| I4 slow-client isolation (C, E) | T3 (`--slow-percent 10 --slow-ms 500`) | **normal** clients' P95/P99 caption age unaffected |
| I5 coalescing policy (D) | T2/T3 | Normal Update Coverage + Final Completeness together |
| I6 netem behaviour (F) | T5 (`delay_loss.sh`, optional `bandwidth_2mbit`) | Fresh Caption Ratio, Fresh Final Caption Ratio, tail ages |
| Scale | T2 (100 clients) and beyond | all of the above; hidden run is "substantially more" |

All reported numbers: **3 independent runs, median** (`run_demo.py --runs 3`). For issue #13, re-run one stress test with the major optimization disabled and quantify the difference.

## Issue mapping

| Dimension | Decision ID | Issues |
| --- | --- | --- |
| A. Caption state & revision dedup | D1 | #1, #2 |
| B. Bounded history | D2 | #6, #8 |
| C. Fan-out architecture | D3 | #2, #9 |
| D. Overflow / coalescing | D4 | #9, #10 |
| E. Slow-client isolation | D5 | #9 |
| F. Overload / netem policy | D6 | #10, #12, #13 |
| G. Reconnect recovery | D7 | #4, #6, #8 |
| H. Browser client | D8 | #3, #4, #7, #8 |
| Validation (all) | — | #5, #11, #12, #13 |
| Reporting / submission | — | #14, #15, #16, #17 |

## Decision log

To be filled at the team decision meeting. Leave no row pending past Week 1 for D1/D3/D4/D8 (they block issues #1–#5).

| ID | Dimension | Decision | Date | Rationale |
| --- | --- | --- | --- | --- |
| D1 | A. Caption state & revision dedup | _pending_ | | |
| D2 | B. Bounded history | _pending_ | | |
| D3 | C. Fan-out architecture | _pending_ | | |
| D4 | D. Overflow / coalescing | _pending_ | | |
| D5 | E. Slow-client isolation | _pending_ | | |
| D6 | F. Overload / netem policy | _pending_ | | |
| D7 | G. Reconnect recovery | _pending_ | | |
| D8 | H. Browser client | _pending_ | | |
