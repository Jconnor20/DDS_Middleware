# 02 — Decisions to make before Phase 0

Nine decisions. Each one constrains everything downstream, and each one is
cheap now and expensive in six months. Make them, record each as an ADR in
[../adr/](../adr/), and move on.

Recommendations are given, and they are opinionated. Disagreeing is fine —
recording *why* you disagreed is the part that matters.

---

## Decision 1 — Language and standard

**Options:** C++17 · C++20 · C11/C17 · Rust

**Recommendation: C++20.** The `.gitignore` already commits you to a
C/C++/CMake world. C++20 buys you specifically useful things here: `std::span`
for zero-copy buffer views over received datagrams, `std::bit_cast` and
`std::endian` in `<bit>` for endian handling without UB, designated
initializers for the many small POD spec structs, and concepts for constraining
type-support templates.

Fall back to **C++17** if you need GCC 9 / older Clang / an embedded toolchain.
Nothing in the plan requires C++20; you would hand-roll `span` and byte-swapping.

Avoid C for a first implementation: the RTPS state machines benefit enormously
from destructors and generic containers. (Cyclone DDS is in C, and is excellent,
and its authors have decades of practice.)

## Decision 2 — Dependency policy

**Recommendation: zero third-party runtime dependencies in the core library.**

You are here to write the sockets, the serializer, and the state machines. Every
library you pull in removes a thing you would have learned. Standard library and
POSIX only.

Permitted, scoped tightly:

- **Test-only:** GoogleTest or Catch2 (pick one; Catch2 is lighter, GoogleTest
  has better matchers and death tests). Also a fuzzing harness later.
- **Build/tooling:** CMake, clang-format, clang-tidy, sanitizers.
- **Code generation (Phase 11):** Python 3 for the IDL compiler, with generated
  output committed so the library build never requires Python.

Explicitly **not** permitted in the core: asio, Boost, protobuf/flatbuffers,
spdlog, fmt. (Once the project works, revisiting `fmt` for logging is
reasonable.)

## Decision 3 — Scope contract

**Recommendation: adopt the anti-goals list in
[01-orientation.md](01-orientation.md) verbatim.** Copy it into an ADR so it is
a decision and not a suggestion. Add to it whenever you say no to something.

## Decision 4 — Threading model

This is the highest-leverage decision in the document.

**Options:**

- **(a) Single-threaded event loop.** One thread owns sockets, timers, and
  delivery. Application callbacks run on it.
- **(b) Receive thread(s) + application threads,** with a mutex-protected
  history cache. What most real implementations do.
- **(c) Thread-per-participant** with lock-free handoff queues.

**Recommendation: (a), structured so (b) is reachable.**

Concretely: build a single `EventLoop` with an explicit
`step(deadline)` / `run_until(predicate)` interface that processes exactly one
round of {socket readiness, expired timers, queued work} and returns. Then:

- Production code runs it on a dedicated thread.
- **Tests drive `step()` directly, with no threads and no sleeps.** This is what
  makes the Phase 7 reliability state machines testable at all.

Push all shared-state access through the loop from day one — even single
threaded — so that adding a lock or a queue later is a local change rather than
an audit of the whole codebase. Document the callback contract publicly
("listener callbacks run on the middleware thread; do not block, do not call
back into the API") before you write the first listener, because your own
examples will otherwise encode the deadlock.

## Decision 5 — Time

**Recommendation: inject a `Clock` interface everywhere. No protocol code calls
`std::chrono::steady_clock::now()` directly.**

Provide two implementations: `SystemClock` and `ManualClock` (tests advance it
explicitly). Every reliability, heartbeat, deadline, liveliness, and lease
behavior is a timing behavior; if your tests measure real time they will be slow
and flaky and you will start deleting them.

Separately, be deliberate about the *two* clocks DDS needs:

- **Monotonic** for protocol timers (heartbeat periods, lease expiry).
- **Wall clock** for `source_timestamp` on samples, which crosses the wire and
  is compared between machines.

Do not use one for the other. RTPS `Time_t` is NTP-style — seconds plus a
fraction in units of 1/2³² second — not nanoseconds; write and test the
conversion helpers early (RTPS §9.3.2).

## Decision 6 — Transport abstraction

**Recommendation: define a `Transport` interface before writing any UDP code.**

Something with the shape of: send a buffer to a `Locator`, and deliver received
datagrams with their source locator to a sink. Then write **two**
implementations:

1. `UdpTransport` — real sockets.
2. `SimulatedTransport` — in-process, deterministic, with injectable **loss,
   duplication, reordering, delay, and MTU limits**.

The simulated transport plus the manual clock is the entire reason Phase 7 is
tractable. It lets you write a test that says "with seed 1234, 20% loss, and
reordering, all 10,000 samples arrive in order, and no more than N heartbeats
are sent" — deterministically, in milliseconds, in CI.

## Decision 7 — Error handling

**Recommendation: hybrid.**

- **Public DCPS API:** return `ReturnCode_t` as the spec defines (`OK`, `ERROR`,
  `BAD_PARAMETER`, `PRECONDITION_NOT_MET`, `OUT_OF_RESOURCES`,
  `NOT_ENABLED`, `IMMUTABLE_POLICY`, `INCONSISTENT_POLICY`, `ALREADY_DELETED`,
  `TIMEOUT`, `NO_DATA`, `ILLEGAL_OPERATION`, `UNSUPPORTED`). Matching the spec
  here costs nothing and makes your API recognizable to DDS users.
- **Internals:** a `Result`/`expected`-style type for fallible operations.
- **Exceptions:** only for programmer errors and constructor failures. **Never
  in the receive datapath** — you are parsing hostile input at high rates.
- **Parsing:** never throw, never assert on malformed input. A bad datagram is
  a normal event on a network. Return an error and count it.

## Decision 8 — Memory strategy

**Recommendation: correctness now, with the seams for pooling later.**

Use `std::vector` and `std::unique_ptr` in v1. But:

- Make `HistoryCache` own its `CacheChange`s through a single allocation point
  you can later replace with a pool.
- Make the receive path parse **in place** over a `span` of the datagram buffer,
  copying only when a sample is admitted to a cache. Getting this shape right
  early is nearly free; retrofitting it is not.
- Write down the eventual goal — *no allocation in the steady-state receive
  path* — as a stated non-functional requirement, and do not chase it yet.

## Decision 9 — License and IP hygiene

**Recommendation: Apache-2.0 or MIT.** Pick one now and add a `LICENSE` file.

The important part is the hygiene rule:

> **Read other implementations to understand the protocol. Do not copy their
> code.**

The implementations you will study carry different terms — Eclipse Cyclone DDS
is EPL-2.0/EDL-1.0, eProsima Fast DDS is Apache-2.0, OpenDDS has its own terms,
RTI Connext is commercial. The OMG specifications themselves are freely
downloadable and are the correct source to implement from. Keep a `NOTICE.md`
listing which implementations you consulted for which subsystems. If you ever
want this repository to be useful to anyone else, this five-minute discipline is
what makes that possible.

---

## Recording the decisions

For each of the nine, write `docs/adr/000N-<slug>.md` from the template. Two
paragraphs is enough. The value is not the document, it is that in month eight
when you are considering a second thread you will find the paragraph explaining
what you were protecting.
