# 06 — Pitfalls, and the things that are easy to miss

Grouped by kind. The protocol-level items are the ones that cost days; the
process-level items are the ones that decide whether the project finishes.

---

## Strategy

**1. Get an oracle on day one.** You need a correct implementation running
beside yours, and a saved packet capture of it working. Without one, every
ambiguity in the spec becomes a multi-day argument with yourself. With one, most
become a two-minute look at the bytes. This is the highest-leverage hour in the
whole project — spend it in Phase 0.

**2. Design for testability before performance.** Injected clock, injected
transport, steppable event loop. The reliability logic in Phase 6 is a
distributed timing state machine; if your tests use real time and real sockets,
they will be slow and flaky, you will start skipping them, and you will lose the
ability to refactor. This decision is worth more than every optimization you
will make in the first year.

**3. Scope is the enemy, not difficulty.** The DDS family is enormous and every
phase offers a plausible detour. Write the anti-goals down
([01-orientation.md](01-orientation.md)), make them an ADR, and treat additions
as decisions rather than drift.

**4. Demo every phase in 60 seconds.** If a phase has no demo, it was specified
wrong — usually because it is infrastructure with no observable behavior, which
means it should have been folded into the phase that uses it.

**5. Budget honestly.** ~27 weeks at 10 h/week to Phase 12. Knowing that up
front is the difference between a long project and a failed one.

---

## Architecture

**6. DCPS and RTPS are different models — keep the layers separate.** RTPS has
no Publisher, no Subscriber, no QoS enforcement, no read/take, no instance state
machine. If DCPS concepts leak downward you lose the ability to test either
layer alone, and you will find the RTPS behavior specs impossible to follow
because they are written about a model your code no longer has.

**7. Discovery is just DDS data — do not special-case it.** The builtin
endpoints should be ordinary writers and readers with reserved GUIDs, running
the same Phase 5/6 machinery. Vendors who built a separate discovery path regret
it, and the spec is explicitly designed around the bootstrap.

**8. Reliability must exist before SEDP.** SEDP is a reliable protocol. This is
why the build plan puts Phase 6 before Phase 7, contrary to most tutorials.

**9. Document the callback threading contract before writing the first
listener.** "Runs on the middleware thread; do not block; do not call back into
the API" — if you do not state it, your own examples will encode a deadlock and
you will ship the pattern to your users.

**10. Two clocks, not one.** Monotonic for protocol timers; wall clock for
sample source timestamps that cross the wire. Using the monotonic clock for
timestamps produces values that are meaningless on another machine; using wall
clock for timers produces bugs when NTP steps the clock.

---

## Serialization — Phase 1

**11. CDR alignment is relative to the start of the encapsulated payload,** not
to the start of the datagram or the submessage. This is the single most common
cause of "interoperates with my own code, fails against every other vendor."

**12. String length includes the terminating NUL.** A zero-length string is
encoded as length 1 followed by one NUL byte.

**13. The payload's encapsulation endianness is independent** of the endianness
flag on the submessage carrying it. Two separate decisions, both on the wire.

**14. Write padding bytes as zero.** Readers must ignore them, but byte-exact
round-trip tests against captures are much easier when you are deterministic.

**15. Sequences of primitives still pad** to the element alignment after the
4-byte element count.

---

## Wire protocol — Phase 2

**16. `octetsToNextHeader == 0` is overloaded.** On the last submessage of a
message it means "to the end of the message." On `DATA`/`DATA_FRAG` it is a real
length. Handle both.

**17. The endianness flag is per submessage.** One datagram may legitimately mix
big- and little-endian submessages.

**18. Sequence number 0 is invalid.** Valid sequence numbers start at 1.
`SEQUENCENUMBER_UNKNOWN` is `{ high = -1, low = 0 }`, which is a distinct thing
from zero.

**19. Vendor extensions are everywhere on real networks.** RTI and eProsima both
emit vendor-specific submessages and parameter IDs. Skip anything unrecognized;
never fail a message because of an extension you do not implement. Your parser
will meet these the first time it runs on a real network.

**20. The `Receiver` state is per-message and order-dependent.** `INFO_TS`,
`INFO_DST`, `INFO_SRC`, and `INFO_REPLY` mutate state that applies to
*subsequent* submessages in the same datagram, and everything resets at the
start of the next datagram. Implement it as one explicit object, not as
scattered variables.

**21. A `DATA` submessage may carry a serialized key instead of a sample.**
Disposal and unregister notifications work this way. Flags tell you which;
assuming "data present" will crash you on the first dispose.

---

## Networking — Phase 3

**22. Raise `SO_RCVBUF`, and log what you actually got.** The default (often
~200 KB) silently drops bursts, and the kernel may clamp your request to
`net.core.rmem_max`. The symptom is indistinguishable from a protocol bug, and
people lose days to it.

**23. Multicast is where the platform bites you.** IGMP-snooping switches,
`IP_MULTICAST_LOOP` defaulting differently across operating systems, hosts with
several NICs, VPN interfaces, containers with multicast disabled, WSL. **Ship a
unicast-only static-peers mode from Phase 3** so you always have a working
fallback and can tell protocol bugs apart from environment bugs.

**24. Be explicit about the outgoing multicast interface.** Bind wildcard to
receive, but never let the routing table pick your send interface on a
multi-homed host.

**25. Stay under path MTU and fragment at the RTPS layer.** A ~1400-byte payload
budget is the usual conservative choice. Letting IP fragment for you multiplies
the effective loss probability by the fragment count, because losing any one IP
fragment loses the whole datagram — and IP fragments cannot be selectively
retransmitted, whereas `DATA_FRAG` can.

---

## Reliability — Phase 6

**26. `Count_t` must increase monotonically** on `HEARTBEAT` and `ACKNACK`.
Receivers use it to discard stale and duplicated control messages. Get it wrong
and you get stalls with no error anywhere.

**27. Do not NACK immediately on every heartbeat.** `heartbeatResponseDelay`
exists precisely so that N readers do not all answer the same heartbeat in the
same millisecond. Omitting it works fine with two nodes and collapses at twenty.

**28. An empty ACKNACK bitmap is meaningful** — it is a pure acknowledgement,
not a no-op.

**29. A writer must respond to a non-final ACKNACK even with nothing to send.**

**30. Bound the writer's history.** A reliable writer with an unresponsive
reader will grow its cache forever unless `RESOURCE_LIMITS`, `HISTORY`, and
`max_blocking_time` are actually enforced. Decide the policy before you need it.

**31. Test for chatter, not just correctness.** Heartbeat storms and NACK
implosion both preserve correctness while destroying performance, so no
correctness test will ever catch them. Assert message-count upper bounds.

---

## Discovery — Phase 7

**32. Build the `PID_*` table from the spec, then validate it against a
capture.** There are many parameter IDs, they are unforgiving, and your Phase 0
capture contains most of them with real values beside the dissector's
interpretation.

**33. Lease duration and announcement period are different things.** The lease
duration is what you advertise as your liveliness window; the announcement
period is a local policy that must be comfortably shorter. Confusing them
produces participants that repeatedly vanish and reappear.

**34. Re-announce when you see a new participant.** Otherwise a joining node
waits a full announcement period to be discovered, and discovery feels broken
even though it is merely slow.

**35. Type names must match exactly**, including module separators and the
IDL-derived naming convention. Read the type name your peer actually advertises
out of the capture rather than guessing.

---

## Data model — Phase 8

**36. `KEEP_LAST` depth is per instance.** Depth 1 on a keyed topic retains the
latest sample *for each key*, not one sample overall. This is one of the most
commonly misunderstood things in DDS, by users and implementers alike.

**37. Key hash has a size-dependent rule.** ≤ 16 bytes of serialized key: the
padded key bytes. Larger: its MD5. Check the edge cases against RTPS §9.6.3.8
and XTypes §7.6.8 together — they interact with type extensibility.

**38. Bound fragment reassembly.** An attacker (or a bug) declaring a 4 GB
sample and sending fragment 10000 must not cause an allocation. This is a
denial-of-service surface, and it is remotely reachable with no authentication.

---

## QoS — Phase 9

**39. QoS that is not serialized into SEDP does not exist.** Perfect local
enforcement plus missing wire encoding equals matching with yourself and nothing
else.

**40. Report *which* policy blocked a match.** `OFFERED_INCOMPATIBLE_QOS` and
`REQUESTED_INCOMPATIBLE_QOS` carry the offending policy ID. Every DDS user has
lost a day to a silently unmatched endpoint; surfacing the reason is the most
valuable diagnostic your middleware can produce.

**41. Enforce immutability after enable.** Many policies are immutable once the
entity is enabled; returning `IMMUTABLE_POLICY` is part of correct behavior, not
a nicety.

---

## API — Phase 10

**42. `read` and `take` are genuinely different.** `read` leaves the sample and
marks it `READ`; `take` removes it. Everything downstream — view state,
generation counts, `sample_rank` — depends on the distinction.

**43. `valid_data == false` samples exist and carry only a key.** Your examples
must model the correct handling pattern, because users will copy them.

**44. Implement the generation and rank fields.** `disposed_generation_count`,
`no_writers_generation_count`, `sample_rank`, `generation_rank`,
`absolute_generation_rank` are fiddly and rarely used, and they are exactly what
separates an implementation from a demo. DDS 1.4 §2.2.2.5.1 has worked examples
— use them as tests.

---

## Process

**45. Keep a spec-deviations register.** One table: what you diverged on, which
section, why, and whether it is temporary. Six months in, this is the difference
between a project and a pile of code. There is a table ready in
[../../PROGRESS.md](../../PROGRESS.md).

**46. Write ADRs, especially for reversals.** Two paragraphs each. The value is
not the document — it is that when you reconsider the threading model in month
eight, the reasoning you are about to lose is written down.

**47. Cite the spec section in the code, next to every constant.** Port offsets,
parameter IDs, default durations, entity IDs. This is how you catch a
half-remembered number, and how future-you verifies against a spec revision.

**48. Keep a learning journal per phase.** `docs/notes/phase-N.md`: what
confused you, what the capture showed, what the spec actually meant. You are
building this to learn; the notes are a real part of the output, and they are
what you will reread when a later phase contradicts an earlier assumption.

**49. Respect the licensing boundary.** Read Cyclone, Fast DDS, OpenDDS, and the
Wireshark dissector for understanding; implement from the OMG specs, which are
free and are the correct source. Keep a `NOTICE.md` of what you consulted where.

**50. Use ROS 2 as free conformance testing.** Once discovery, reliability, and
keys work, `ros2 topic pub` and `ros2 topic echo` give you an enormous, realistic
interop workload built by people who were not thinking about your
implementation — which is exactly what makes it valuable. It is also the
clearest answer to "what is this for."
