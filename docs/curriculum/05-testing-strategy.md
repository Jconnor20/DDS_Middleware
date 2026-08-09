# 05 — Testing strategy and tooling

A protocol implementation is a claim about how you behave on a wire shared with
other people's code. Only two things substantiate that claim: **byte-level
agreement with real traffic**, and **interoperation with real implementations**.
Unit tests you wrote against your own understanding prove that you are
self-consistent, which is not the same thing.

This document is deliberately front-loaded: set the harness up in Phase 0, not
when you need it.

---

## The five test layers

### 1. Unit tests — your understanding of a component

Standard fare. Cover the CDR codec, the history cache, the sequence-number-set
encoding, the port formula, the QoS compatibility relation.

**Sanitizers are not optional.** Run the full suite under ASan+UBSan on every
push and under TSan if you ever add a thread. Binary parsing plus manual
alignment arithmetic is precisely the workload that produces silent undefined
behavior.

### 2. Golden-vector tests — your agreement with reality

**The highest-value test type in this project.**

Take real bytes from a real capture between two real DDS implementations, commit
them as test data, and assert two directions:

- **Decode:** your parser applied to those bytes produces the expected field
  values.
- **Encode:** your serializer, given those field values, reproduces those exact
  bytes.

Build the corpus in Phase 0 and grow it every phase. Organize as
`testdata/vectors/<phase>/<name>.{bin,json}` — raw bytes beside a
human-readable description of what they should decode to, so a failure tells you
*what* disagreed rather than just *that* something did.

When the spec is ambiguous — and it is, in several places — **the capture is the
tiebreaker.** Two independent vendors agreeing on the wire is stronger evidence
of intent than one paragraph of spec prose.

### 3. Simulated-network tests — your protocol logic

`SimulatedTransport` + `ManualClock` (Decisions 5 and 6). No sockets, no
threads, no sleeps, fully deterministic, runs in milliseconds.

This is what makes Phase 6 possible. The tests you want:

- **Reliability under adversity.** A seed matrix × loss rates {0, 10%, 20%, 40%}
  × {in-order, reordered, duplicated}. Assert exactly-once, in-order delivery of
  every sample.
- **Bounded chatter.** Assert an *upper bound* on heartbeats and ACKNACKs for a
  given workload. Correctness tests pass happily while your implementation
  sends a thousand heartbeats a second; only a bound catches it.
- **Timer behavior.** Advance the manual clock and assert that lease expiry,
  deadline missed, liveliness lost, and lifespan expiry fire at exactly the
  right moment — not "within 100 ms."
- **Late joiners.** A reader matching after N samples, with transient-local,
  gets exactly the retained history.

**Print the seed on failure and make it settable.** A randomized test that
cannot be replayed is a rumor.

### 4. Interop tests — the only test that actually matters

Scripted, containerized, in CI, against **unmodified** Eclipse Cyclone DDS and
eProsima Fast DDS (and OpenDDS once the others pass).

The matrix that matters:

| Scenario | Yours → theirs | Theirs → yours |
| --- | --- | --- |
| Best-effort, unkeyed | Phase 5 | Phase 5 |
| Reliable, unkeyed | Phase 6 | Phase 6 |
| Reliable under 10% loss (`tc netem`) | Phase 6 | Phase 6 |
| Discovery with no static config | Phase 7 | Phase 7 |
| Keyed, with dispose/unregister | Phase 8 | Phase 8 |
| Fragmented (5 MB sample) | Phase 8 | Phase 8 |
| Transient-local late joiner | Phase 9 | Phase 9 |
| Incompatible QoS — both sides agree on the reason | Phase 9 | Phase 9 |
| Large fan-out (1 writer, 20 readers) | Phase 12 | Phase 12 |
| ROS 2 `topic pub` / `topic echo` | Phase 12 | Phase 12 |

Two practical notes. First, run these in containers on a bridge network so
multicast works and `tc netem` can shape it — this is far more reliable than
fighting your host's networking. Second, **when an interop test fails, capture
the traffic and diff it against a known-good capture of the same scenario
between two other vendors.** That diff is almost always the answer, and it is
much faster than re-reading the spec.

### 5. Fuzzing — your resilience to hostility

The RTPS parser consumes unauthenticated input from the network. Treat it
accordingly.

- libFuzzer or AFL++ against the message parser, seeded from the capture corpus.
- Run for an hour in CI nightly; run for days when you touch the parser.
- Every crash becomes a permanent regression test in `testdata/vectors/fuzz/`.
- Separately fuzz **fragment reassembly** and **parameter list parsing** — the
  two places where declared lengths drive allocation, and therefore the two
  places a remote attacker can exhaust your memory.

---

## Tooling setup

### Wireshark — your wire debugger

The dissector is built in; display filter is `rtps`. This is not optional
tooling, it is how you will debug Phases 2 through 8.

Learn these before Phase 2:

- Filtering by submessage type, GUID, and topic.
- The **Topic Information** feature, which correlates discovery data with
  subsequent DATA submessages so packets show their topic and type.
- Following a single writer/reader conversation to watch the
  HEARTBEAT/ACKNACK/retransmit dance.
- Exporting selected packet bytes — this is how you produce golden vectors.

RTI publishes a guide to using Wireshark specifically with DDS traffic at
<https://community.rti.com/static/documentation/wireshark/2020-07/doc/>. It is
vendor-flavored but the technique transfers.

### Reference implementations as instruments

- **Cyclone DDS** ships `ddsperf` (load generation and latency/throughput
  measurement) and CLI tooling for listing discovered entities. Use `ddsperf` as
  both a traffic generator and your Phase 12 benchmark baseline.
- **Fast DDS** ships `fastdds discovery` and example applications with
  configurable QoS via XML — extremely useful for producing a specific scenario
  on demand.
- Run either with verbose/trace logging enabled when you need to know what a
  correct implementation *decided*, not just what it sent.

### Network shaping

`tc netem` for loss, delay, reordering, and duplication on a container's
interface. Your simulated transport tests the logic; `netem` tests the whole
stack including your socket handling, buffer sizing, and timer behavior under
real scheduling. Both are needed — they fail differently.

### Static analysis and hygiene

`clang-tidy` (at minimum the `bugprone-*`, `cert-*`, and `performance-*` checks),
`clang-format` enforced in CI, warnings-as-errors, and `-Wconversion` — the last
one is genuinely valuable in code full of `uint16_t`/`uint32_t`/`int32_t`
arithmetic on wire fields.

---

## CI pipeline

Target shape by the end of Phase 1:

1. Build: debug + release, GCC and Clang.
2. Unit + golden tests under ASan/UBSan.
3. `clang-format --dry-run --Werror`, `clang-tidy` on changed files.
4. Simulated-network suite (fast; every push).
5. Interop suite in containers (slower; every push once Phase 5 lands).
6. Nightly: fuzzing, extended seed matrices, benchmarks with regression
   thresholds.

Keep steps 1–4 under five minutes. A test suite you avoid running is a test
suite you do not have.

---

## What to measure (Phase 12, but instrument earlier)

- **Latency**: end-to-end, p50/p99/p99.9, at several sample sizes. Percentiles
  only — a mean latency figure for a real-time middleware is close to
  meaningless.
- **Throughput**: samples/s *and* Mb/s. They bottleneck on different things.
- **Discovery time**: participant announcement to endpoint match, as a function
  of participant count. This is where naive implementations fall over.
- **Memory**: bytes per participant, per endpoint, per retained sample.
- **Loss behavior**: throughput as a function of induced loss. A well-tuned
  reliable protocol degrades smoothly; a badly tuned one collapses.

Compare against `ddsperf` on the same hardware. You will be slower. Knowing *by
how much, and where* is the useful outcome — not winning.
