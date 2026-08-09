# 04 — Build plan

Fourteen phases (0–13), strictly ordered. Each phase states its goal, what you
build, what "done" means, what to read first, and the traps that phase is known
for.

**Effort estimates assume ~10 focused hours per week.** They are for a
competent C++ programmer new to DDS, and they include reading. They are
deliberately not optimistic.

## Phase map

| # | Phase | Effort | Milestone |
| --- | --- | --- | --- |
| 0 | Scaffolding, harness, and ground truth | 1 wk | CI green under sanitizers; a real DDS capture in `testdata/` |
| 1 | Core types and CDR/XCDR serialization | 2 wk | Byte-exact round-trip against captured payloads |
| 2 | RTPS message parse and serialize | 2 wk | Reparse an entire real capture byte-identically |
| 3 | UDP transport, locators, and the simulated network | 1 wk | Wireshark decodes your hand-built packet as valid RTPS |
| 4 | RTPS entity model and HistoryCache | 1 wk | Cache invariants under test |
| 5 | Best-effort stateless writer/reader | 1.5 wk | **🏁 First interop: Cyclone reads your topic** |
| 6 | Reliability: stateful writer/reader | 3 wk | **🏁 Zero loss at 10% induced packet loss** |
| 7 | Discovery: SPDP and SEDP | 2.5 wk | **🏁 Automatic endpoint matching with a real DDS peer** |
| 8 | Keys, instances, and fragmentation | 2 wk | 5 MB sample delivered; per-instance semantics correct |
| 9 | QoS engine | 3 wk | RxO matching interoperates; incompatible QoS reported |
| 10 | DCPS API layer | 2.5 wk | **🏁 Examples read like idiomatic DDS** |
| 11 | IDL → C++ code generation | 2.5 wk | `.idl` in, working type support out |
| 12 | Hardening, performance, interop matrix | 3 wk | **🏁 `ros2 topic echo` reads your publisher** |
| 13 | Optional extensions | open | — |

Total to Phase 12: **≈ 27 weeks ≈ 6–7 months** at 10 h/week. Phases 0–6 (first
reliable interop) is **≈ 11.5 weeks**. If that number is discouraging, note that
Milestone A — a real, unmodified DDS implementation receiving data your code put
on the wire — lands around **week 9**, and it is a genuinely large moment.

> **Note on ordering.** RTPS reliability (Phase 6) comes *before* discovery
> (Phase 7), which inverts the order most tutorials use. This is deliberate:
> **SEDP is itself a reliable protocol.** Implementing discovery first means
> either implementing reliability twice or building discovery on a foundation
> you then replace. Do reliability first, against a statically configured peer.

---

## Phase 0 — Scaffolding, harness, and ground truth

**Goal:** a build you trust and an oracle you can check yourself against.

**Build:**

- CMake ≥ 3.20 project with `CMakePresets.json`. Presets for `dev` (debug +
  warnings-as-errors), `asan` (ASan + UBSan), `tsan`, `release`.
- Library target, test target, examples target. `compile_commands.json` export.
- Test framework wired to CTest; a trivial passing test.
- `clang-format` and `clang-tidy` configs; CI running build + tests +
  sanitizers on every push.
- A logging facility: levels, a compile-time-disableable `TRACE` for the
  datapath, and structured context (participant GUID, entity ID).
- The `Clock` interface and `ManualClock` from Decision 5.

**Also — and this is the actual point of the phase:**

- Install **Eclipse Cyclone DDS** (small, fast to build) and **eProsima
  Fast DDS**.
- Run their hello-world publisher/subscriber pairs. Confirm they interoperate
  *with each other*.
- Capture the traffic with Wireshark (display filter `rtps`) and **save the
  `.pcapng` into `testdata/`.** Capture several scenarios: best-effort,
  reliable, keyed, and a large fragmented sample.
- Walk through the capture submessage by submessage in the dissector. You will
  not understand most of it yet. Do it anyway — you now have a picture of what
  correct looks like, and you will return to this file for the next four months.

**Definition of done:** `cmake --preset asan && ctest` passes in CI; a saved
capture of two different vendors interoperating exists in `testdata/`; you can
name every submessage type visible in it.

**Read first:** all of Tier 0.

---

## Phase 1 — Core types and CDR/XCDR serialization

**Goal:** turn typed data into the exact bytes another vendor expects.

This phase is unusually well-bounded and unusually testable. Do it thoroughly;
every later phase sits on it.

**Build:**

- **RTPS primitive types** (§9.3): `octet`, `short`/`unsigned short`,
  `long`/`unsigned long`, `long long`, `GUID_t` (12-byte `GuidPrefix_t` +
  4-byte `EntityId_t`), `SequenceNumber_t` (64-bit, transmitted as high `long`
  + low `unsigned long`), `Time_t`, `Duration_t`, `Locator_t` (kind + port +
  16-byte address), `ProtocolVersion_t`, `VendorId_t`, `Count_t`.
- **A CDR reader and writer** over a `span`, both endiannesses, with alignment
  tracked **relative to the start of the encapsulated payload**.
- **Encapsulation headers**: the 2-byte identifier plus 2-byte options prefix.
  Cross-check the identifier values in XTypes §7.4 — you need at minimum
  `CDR_BE`/`CDR_LE` and `PL_CDR_BE`/`PL_CDR_LE`, and should handle the XCDR2
  variants (`CDR2`, `D_CDR2`, `PL_CDR2`).
- **Type coverage:** primitives, `string` (length-prefixed, NUL-terminated,
  length *includes* the NUL), bounded/unbounded sequences, arrays, nested
  structs, enums, unions (discriminator then branch).
- **XCDR2 constructs:** `DHEADER` for appendable/delimited types, `EMHEADER`
  with member ID and length code for mutable types, optional members.
- **`ParameterList` (PL_CDR)** encoding: 4-byte-aligned `{ parameterId,
  length }` headers, `PID_SENTINEL` terminating. You need this in Phase 7, but
  build it here — it is a serialization concern.

**Definition of done:**

1. Property-based round-trip tests: encode → decode → compare, over randomly
   generated values of every supported type, both endiannesses.
2. **Golden-vector tests.** Extract serialized payload bytes from the Phase 0
   capture, assert your decoder produces the expected field values, and assert
   your encoder reproduces those exact bytes. This is the test that proves
   interoperability before you have any networking.
3. Decoder is bounds-safe on truncated and malformed input — no crash, no
   out-of-bounds read under ASan, returns an error.

**Read first:** XTypes §7.4 in full; RTPS §9.3.

**Traps:**

- **Alignment is relative to the encapsulation start, not the datagram start.**
  This is the single most common cause of "works against my own code, fails
  against every other vendor."
- String length includes the terminating NUL; a zero-length string is length 1
  plus one NUL byte.
- Sequences of primitives still pad to the element's alignment after the
  4-byte count.
- Alignment padding bytes should be written as zero for byte-exact
  reproducibility, even though readers must ignore them.
- The payload's encapsulation endianness is **independent** of the endianness
  flag on the submessage carrying it.

---

## Phase 2 — RTPS message parse and serialize

**Goal:** read and write every submessage in the protocol.

**Build:**

- **Message `Header`**: `RTPS` magic, `ProtocolVersion`, `VendorId`,
  `GuidPrefix`. Pick and register your own vendor ID; use an unassigned value
  and document it.
- **`SubmessageHeader`**: `submessageId`, `flags` (bit 0 is the endianness
  flag `E` for every submessage), `octetsToNextHeader`.
- **Submessage elements** (§8.3.5): `GuidPrefix`, `EntityId`, `SequenceNumber`,
  **`SequenceNumberSet`** (bitmap — read this one twice), `FragmentNumber` and
  `FragmentNumberSet`, `LocatorList`, `Timestamp`, `ParameterList`, `Count`,
  `SerializedData`.
- **Submessages** (§8.3.7 / §9.4.5): `PAD`, `ACKNACK`, `HEARTBEAT`, `GAP`,
  `INFO_TS`, `INFO_SRC`, `INFO_REPLY`, `INFO_REPLY_IP4`, `INFO_DST`,
  `NACK_FRAG`, `HEARTBEAT_FRAG`, `DATA`, `DATA_FRAG`.
- **The `Receiver` state machine** (§8.3.4). A per-message context holding
  `dest_guid_prefix`, `source_guid_prefix`, `source_version`,
  `source_vendorId`, `unicastReplyLocatorList`, `multicastReplyLocatorList`,
  `haveTimestamp`, `timestamp` — reset at the start of each message and mutated
  by the `INFO_*` submessages as they are encountered in order. Implement this
  as an explicit object; do not scatter it.
- **Hostile-input hardening.** Bounds-check everything. Never trust
  `octetsToNextHeader`. Skip unknown submessage IDs rather than failing the
  message. Treat submessage IDs ≥ `0x80` and parameter IDs with the
  vendor-specific bit set as skippable extensions — RTI and eProsima both emit
  them and your parser will see them on any real network.

**Definition of done:**

1. Your parser reads **every packet** in the Phase 0 capture without error.
2. Re-serializing each parsed message reproduces the original bytes exactly —
   or any difference is documented and justified in the deviations register.
3. A fuzzer (libFuzzer or AFL++, seeded with the capture) runs for an hour with
   no crash, hang, or sanitizer report.

**Read first:** RTPS §8.3 in full, then §9.4 in full.

**Traps:**

- `octetsToNextHeader == 0` on the **last** submessage of a message means "to
  the end of the message." For `DATA`/`DATA_FRAG` it is a genuine length.
  Handle both readings.
- The endianness flag is **per submessage**, not per message. A single datagram
  can legitimately mix them.
- `SEQUENCENUMBER_UNKNOWN` is `{ high = -1, low = 0 }`. Valid sequence numbers
  start at **1**; zero is not a valid sequence number.
- `SequenceNumberSet` has a `bitmapBase` plus a bounded bitmap (max 256 bits);
  the number of `long`s transmitted is derived from `numBits`, and the encoding
  is easy to get subtly wrong.
- `DATA` submessage flags determine whether `inlineQos` and the payload are
  present, and whether the payload is data or a serialized **key** — a
  disposal message carries the key, not the sample.

---

## Phase 3 — UDP transport, locators, and the simulated network

**Goal:** get bytes on and off the wire, and get a deterministic fake wire for
testing.

**Build:**

- The `Transport` interface from Decision 6.
- `UdpTransport`: UDPv4 unicast and multicast. Group join, `IP_MULTICAST_IF`,
  `IP_MULTICAST_TTL`, `IP_MULTICAST_LOOP`, `SO_REUSEADDR`/`SO_REUSEPORT`, and
  **an explicitly enlarged `SO_RCVBUF`**.
- **Port arithmetic** (§9.6.1.1). The formula uses `PB` (port base), `DG`
  (domain gain), `PG` (participant gain), and offsets `d0`–`d3` to derive four
  ports: metatraffic multicast, metatraffic unicast, user-traffic multicast,
  user-traffic unicast. Take the default values from the spec table, put them in
  one place with a citation, and **verify them against the capture** — you can
  read Cyclone's actual ports straight out of it.
- Default multicast address and locator kinds (`LOCATOR_KIND_UDPv4`).
- Interface enumeration and selection; a documented policy for multi-NIC hosts.
- A **static peers / unicast-only mode** from day one. You will need it every
  time multicast is unavailable — containers, VPNs, WSL, corporate networks.
- `SimulatedTransport`: in-process, seeded, with injectable loss, duplication,
  reordering, delay, and an MTU limit.

**Definition of done:** you construct an RTPS message by hand, send it, and
**Wireshark decodes it as valid RTPS** with the right vendor ID; and your
receiver picks up Cyclone's discovery announcements arriving on the metatraffic
multicast port.

**Read first:** RTPS §9.6.1; Stevens Ch. 21.

**Traps:**

- Default `SO_RCVBUF` (often ~200 KB) silently drops bursts. The symptom looks
  exactly like a protocol bug. Raise it, and log the value you actually got —
  the kernel may clamp your request.
- `IP_MULTICAST_LOOP` defaults differ across platforms, which changes whether
  two participants on the same host see each other.
- Bind to the wildcard address for receive, but be explicit about the outgoing
  multicast interface. Hosts with several interfaces will otherwise send on the
  wrong one.
- Keep datagrams under path MTU — a conservative ~1400-byte payload budget is
  the common choice. Relying on IP fragmentation multiplies your loss
  probability by the number of fragments.

---

## Phase 4 — RTPS entity model and HistoryCache

**Goal:** the data structures the behavior modules operate on.

**Build:**

- `Entity` (has a `GUID_t`), `Participant`, `Endpoint` (topic kind
  `WITH_KEY`/`NO_KEY`, reliability kind, unicast/multicast locator lists),
  `RTPSWriter`, `RTPSReader`.
- **`CacheChange`**: kind (`ALIVE`, `NOT_ALIVE_DISPOSED`,
  `NOT_ALIVE_UNREGISTERED`), writer GUID, instance handle, sequence number,
  serialized payload, inline QoS, source timestamp.
- **`HistoryCache`**: add/remove changes, `get_seq_num_min`/`max`, iteration.
  Index by instance from the start — you will need it in Phase 8 and
  retrofitting the index is painful.
- **GUID generation.** `GuidPrefix_t` must be unique across every participant on
  the network: combine your vendor ID, a host identifier, a process identifier,
  and a counter. `EntityId_t` allocation for user entities, plus the **reserved
  builtin entity IDs** from §9.3.1.2 — enter those as named constants now.

**Definition of done:** unit tests for cache invariants (monotonic sequence
numbers, correct min/max after arbitrary add/remove sequences, per-instance
grouping); GUID prefixes proven unique across concurrent processes on one host.

**Read first:** RTPS §8.2.

---

## Phase 5 — Best-effort stateless writer/reader

**Goal:** the first end-to-end path, and the first interop.

**Build:**

- `StatelessWriter` with `ReaderLocator`s: on `new_change`, push `DATA` to each
  configured locator. No per-reader state, no retransmission.
- `StatelessReader` in best-effort mode: accept `DATA`, drop anything with a
  sequence number not newer than the last received from that writer, hand the
  change to the cache.
- A hardcoded/static peer configuration — no discovery yet. Point your writer at
  Cyclone's user-traffic locator, which you can read out of a capture.
- A minimal hand-written type support for a `HelloWorld` type (an `unsigned
  long` and a `string`) matching the shape Cyclone and Fast DDS ship in their
  examples, so the type names and IDL match on both sides.

**🏁 Milestone A — Definition of done:**

1. Your publisher writes `HelloWorld` samples and an **unmodified Cyclone DDS
   or Fast DDS subscriber prints them.**
2. The reverse: their publisher, your subscriber, correct values.

This is the phase where the project stops being an exercise. Take the
screenshot.

**Read first:** RTPS §8.4.1–§8.4.2 (note carefully which behaviors are
*required* versus *reference implementations you may replace*), §8.4.7–§8.4.8,
§8.4.11–§8.4.12.

**Traps:**

- Type names must match exactly across vendors, and the IDL-derived name format
  matters (`HelloWorldData::Msg` vs `HelloWorld`, module separators). Read the
  type name straight out of the capture's discovery data.
- Without discovery, the remote side must still be told about you — running the
  peer with static/hardcoded configuration, or letting it discover you in
  Phase 7, are the two options. Expect to do some of this by hand.

---

## Phase 6 — Reliability: stateful writer/reader

**Goal:** guaranteed, ordered delivery over a lossy network. The hardest phase.

**Build:**

- **`StatefulWriter` + `ReaderProxy`**: a `ChangeForReader` per (reader, change)
  with states `UNSENT` → `UNDERWAY` → `UNACKNOWLEDGED` → `ACKNOWLEDGED`, plus
  `REQUESTED` on NACK. Track `acked_changes_set`, `requested_changes_set`,
  `highest_seq_num_sent`.
- **`HEARTBEAT`**: periodic, and piggybacked on data bursts. Handle the `Final`,
  `Liveliness`, and (2.5) group-info flags. Honor `heartbeatPeriod`,
  `nackResponseDelay`, and `nackSuppressionDuration`.
- **`ACKNACK` handling**: apply the `readerSNState` bitmap, and **enforce
  `Count_t` monotonicity** to discard stale and duplicated control messages.
- **`GAP`**: announce sequence numbers the reader will never receive (filtered,
  expired, or removed changes).
- **`StatefulReader` + `WriterProxy`**: a `ChangeFromWriter` per sequence number
  with states `UNKNOWN` / `MISSING` / `RECEIVED` / `LOST`. Track
  `available_changes_max`, missing set, irrelevant set. Honor
  `heartbeatResponseDelay` and `heartbeatSuppressionDuration`.
- Out-of-order arrival, duplicate detection, and sample rejection when resource
  limits are hit.

**Definition of done:**

1. Over `SimulatedTransport` with `ManualClock`: for a matrix of seeds and
   {10%, 20%, 40%} loss, plus reordering and duplication, **every sample is
   delivered exactly once, in order.** Deterministic, no sleeps, seconds to run.
2. **Bounded chatter.** Assert an upper bound on heartbeats and ACKNACKs sent
   for a given workload. This is how you catch heartbeat storms and NACK
   implosion, which are correctness-preserving and performance-destroying.
3. **🏁 Milestone B:** reliable interop with Cyclone under `tc netem`-induced
   10% loss, in both directions, with zero sample loss.

**Read first:** RTPS §8.4.9 and §8.4.13 — expect to read them three times —
then §8.4.15 (implementation notes) and the default timing values in §9.6.2.

**Traps:**

- `Count_t` on `HEARTBEAT` and `ACKNACK` must increase monotonically. Receivers
  use it to discard stale control messages. Getting it wrong produces stalls
  that look like nothing at all.
- A reader must not NACK immediately on every heartbeat — `heartbeatResponseDelay`
  exists specifically to prevent all readers answering simultaneously.
- The final ACKNACK in an exchange typically carries an empty bitmap and serves
  as pure acknowledgement; do not treat "no bits set" as "nothing to do."
- Writers must respond to an ACKNACK with `Final` unset even when there is
  nothing to retransmit.
- Do not let the history cache grow unbounded while a reader is unresponsive.
  This is where `RESOURCE_LIMITS` and `max_blocking_time` become real.

---

## Phase 7 — Discovery: SPDP and SEDP

**Goal:** participants find each other and match endpoints with no configuration.

**Build:**

- **SPDP** (Simple Participant Discovery Protocol): a best-effort builtin
  writer/reader pair on the metatraffic multicast locator. Periodically announce
  `ParticipantBuiltinTopicData` as a `ParameterList`: protocol version, vendor
  ID, participant GUID, metatraffic and default locator lists, lease duration,
  builtin endpoint set, domain ID. Track remote participants and **expire them
  on lease timeout**. Re-announce promptly when a new participant appears rather
  than making it wait a full period.
- **SEDP** (Simple Endpoint Discovery Protocol): **reliable** builtin
  writer/reader pairs for publications and subscriptions — this is why Phase 6
  came first. Publish `PublicationBuiltinTopicData` and
  `SubscriptionBuiltinTopicData`: topic name, type name, endpoint GUID,
  locators, key hash, and the full QoS set as `PID_*` parameters.
- **Endpoint matching**: same topic name, compatible type name, and QoS
  compatible under the RxO relation (stub the QoS check now; complete it in
  Phase 9). On match, create the reader/writer proxies from Phase 6.
- Builtin endpoint GUIDs from §9.6.2 — these are fixed by the spec and must be
  exact.

**🏁 Milestone C — Definition of done:** start your participant on a network
with Cyclone and Fast DDS running; all three discover each other; your endpoints
appear in their discovery tooling; and matching happens with **no static
configuration on any side.**

**Read first:** RTPS §8.5 in full, §9.6.2 (builtin endpoints, default timing),
and §9.6.3 (the `PID_*` table). Read the Fast DDS discovery documentation
alongside it — it is far more readable and covers the same ground.

**Traps:**

- The `PID_*` values are numerous and unforgiving. Build the table from §9.6.3,
  then **validate it against the capture** — the discovery packets in your
  Phase 0 capture contain most of them with real values.
- Some parameters are `PID_*` values in the vendor-specific range. Skip
  unrecognized parameters silently; never fail a discovery message because of
  one.
- Lease duration and announcement period are different things: the lease
  duration is what you *advertise* (spec default is 100 s — verify in §8.5.3),
  the announcement period is a local policy that must be comfortably shorter.
- Discovery data is just DDS data. Resist the urge to build a special path for
  it — the builtin endpoints should be ordinary Phase 4/5/6 entities with
  reserved GUIDs. Vendors that special-cased it regret it.

---

## Phase 8 — Keys, instances, and fragmentation

**Goal:** the data-centric part of data-centric middleware, plus large samples.

**Build:**

- **Keys.** Mark key members in type support; serialize the key in big-endian;
  compute the **key hash**: if the serialized key is ≤ 16 bytes, the key bytes
  zero-padded; otherwise its MD5. Cross-reference RTPS §9.6.3.8 and XTypes
  §7.6.8 — the rule has edge cases around type extensibility.
- **Instance lifecycle**: `register_instance` / `unregister_instance` /
  `dispose`. Reader-side instance state machine: `ALIVE`,
  `NOT_ALIVE_DISPOSED`, `NOT_ALIVE_NO_WRITERS`, with the disposed-generation and
  no-writers-generation counters that `SampleInfo` will need in Phase 10.
- **Per-instance history.** `KEEP_LAST` with depth *N* keeps *N* samples **per
  instance**, not *N* total. Get this right here.
- **Fragmentation**: `DATA_FRAG` with `fragmentStartingNum`,
  `fragmentsInSubmessage`, `fragmentSize`, `sampleSize`. `HEARTBEAT_FRAG` and
  `NACK_FRAG` for reliable fragmented delivery. Reassembly buffers with
  **explicit limits** — an unbounded reassembly buffer is a denial-of-service
  surface, and an attacker who sends fragment 10000 of a claimed 4 GB sample
  should not be able to allocate anything.

**Definition of done:** publish a keyed topic and have a Cyclone subscriber show
the same per-instance behavior as a Cyclone publisher would produce; publish a
5 MB sample reliably and have it received intact; malformed and hostile
fragment sequences do not allocate unboundedly (test this explicitly).

**Read first:** RTPS §8.4.14, §9.6.3.8; XTypes §7.6.8.

---

## Phase 9 — QoS engine

**Goal:** the policies that make DDS worth building.

Implement in this order — it is ranked by value delivered per unit of effort:

**Group 1 — mostly done, formalize it:**
`RELIABILITY`, `HISTORY` (`KEEP_LAST`/`KEEP_ALL`), `RESOURCE_LIMITS`.

**Group 2 — the ones users actually notice:**

- **`DURABILITY`**: `VOLATILE` and `TRANSIENT_LOCAL`. Transient-local means a
  late-joining reader receives the writer's retained history — implement it as
  the writer replaying its cache to a newly matched reader proxy. `TRANSIENT`
  and `PERSISTENT` are out of scope; record why.
- **`DEADLINE`**, **`LIFESPAN`**, **`LIVELINESS`** (`AUTOMATIC` first; then
  `MANUAL_BY_PARTICIPANT` and `MANUAL_BY_TOPIC`), with their status structures.
- **`OWNERSHIP`** + **`OWNERSHIP_STRENGTH`**: exclusive ownership arbitration,
  **per instance**, with failover when the owner loses liveliness. This is a
  headline DDS feature for redundancy.

**Group 3 — completeness:**
`PARTITION` (string matching with wildcards), `PRESENTATION` (instance scope
only), `DESTINATION_ORDER`, `TIME_BASED_FILTER`, `LATENCY_BUDGET`,
`TRANSPORT_PRIORITY`, `USER_DATA` / `TOPIC_DATA` / `GROUP_DATA`,
`WRITER_DATA_LIFECYCLE`, `READER_DATA_LIFECYCLE`, `ENTITY_FACTORY`.

**Cross-cutting, and do not skip:**

- **The RxO compatibility matrix.** For each policy, whether it is
  Requested/Offered-checked and what "compatible" means. Feed it into Phase 7's
  matching, and raise `OFFERED_INCOMPATIBLE_QOS` /
  `REQUESTED_INCOMPATIBLE_QOS` with the offending policy ID. **Telling the user
  which policy blocked the match is the single most valuable diagnostic your
  middleware can produce** — every DDS user has lost a day to a silent
  mismatch.
- **Immutability.** Many policies cannot change after entity enable; enforce it
  and return `IMMUTABLE_POLICY`.
- **Wire encoding.** Every QoS that participates in matching must be serialized
  into SEDP as its `PID_*`. Local enforcement without wire encoding means you
  match with yourself and nobody else.

**Definition of done:** a QoS compatibility test suite covering the full RxO
matrix; interop tests where a deliberately incompatible reader fails to match a
Cyclone writer **and both sides agree on which policy caused it**;
transient-local late-joining verified against a real peer.

**Read first:** DDS 1.4 §2.2.3 in full — all sixty pages, once, properly. Then
the RTI Connext Core Libraries QoS chapters for the practical reading, and RTPS
§9.6.3 for the wire representation.

---

## Phase 10 — DCPS API layer

**Goal:** the API a DDS user would recognize.

**Build:**

- `DomainParticipantFactory`, `DomainParticipant`, `Topic`,
  `Publisher`/`DataWriter<T>`, `Subscriber`/`DataReader<T>`.
- **`read` / `take`** and the variants that matter: `_next_sample`,
  `_instance`, `_next_instance`, with sample/view/instance state masks.
- **`SampleInfo`** in full: `sample_state` (`READ`/`NOT_READ`), `view_state`
  (`NEW`/`NOT_NEW`), `instance_state`, `valid_data`, source and reception
  timestamps, `disposed_generation_count`, `no_writers_generation_count`,
  `sample_rank`, `generation_rank`, `absolute_generation_rank`,
  `instance_handle`, `publication_handle`. The generation and rank fields are
  fiddly, rarely used, and exactly the kind of thing that separates a real
  implementation from a demo — implement them and test them against the spec's
  own worked examples in §2.2.2.5.1.
- **Loaned sequences** and `return_loan`.
- **Statuses and conditions**: the full status set, `StatusCondition`,
  `GuardCondition`, `ReadCondition`, `WaitSet`. (`QueryCondition` is optional.)
- **Listeners**, and the listener/condition precedence rules — including the
  rule that a status is consumed when read.
- Entity enable/disable semantics and `ENTITY_FACTORY`.
- The **translation layer** to RTPS: `DataWriter` → `RTPSWriter`, QoS →
  behavior, sample → `CacheChange`, and back.

**🏁 Milestone D — Definition of done:** rewrite your Phase 5 example against
this API and have it read like idiomatic DDS code; a `WaitSet`-driven subscriber
and a listener-driven subscriber both work; the DDS 1.4 §2.2.2.5.1 worked
examples for sample/view/instance state produce the documented results.

**Read first:** DDS 1.4 §2.2.1 through §2.2.5.

**Traps:**

- `read` leaves samples in the cache and marks them `READ`; `take` removes them.
  Conflating them breaks every downstream expectation.
- Listener callbacks run on the middleware thread. Enforce and **document** the
  no-blocking, no-reentrant-call contract, and make your own examples obey it.
- `valid_data == false` samples carry only a key — disposal and unregister
  notifications. Applications that assume every `SampleInfo` has data will
  crash, so your examples must model the correct pattern.

---

## Phase 11 — IDL → C++ code generation

**Goal:** `.idl` in, type support out.

Deliberately late. Through Phase 10 you hand-write type support for two or three
types; by now you know exactly what the generator must emit, because you have
debugged the hand-written version.

**Build:**

- Lexer and parser for an IDL 4.2 subset: `module`, `struct`, `enum`,
  `typedef`, `const`, `union`, sequences, arrays, bounded/unbounded strings, and
  the annotations `@key`, `@optional`, `@extensibility`, `@id`, `@default`.
- AST → C++: a plain struct plus a `TypeSupport<T>` providing serialize,
  deserialize, key serialize, key hash, registered type name, and maximum
  serialized size.
- **Implementation language: Python 3.** Fastest to write and iterate; the
  generated output is committed so the C++ build never depends on it. A
  self-hosted C++ generator is a fine later project and a bad first one.
- Round-trip the `.idl` files that Cyclone and Fast DDS ship in their examples —
  they are your compatibility test set.

**Definition of done:** every hand-written type support from Phases 5–10 is
replaced by generated code, and all existing tests still pass unchanged.

**Read first:** IDL 4.2 building-block chapters; XTypes §7.3.

---

## Phase 12 — Hardening, performance, and the interop matrix

**Goal:** turn a working implementation into a defensible one.

**Build:**

- **Fuzzing** of the wire parser, seeded with the capture corpus, running
  continuously in CI. This is network-facing parsing code; it is where the CVEs
  in every implementation of every protocol live.
- **A written threat model** of the parser and reassembly surfaces: unbounded
  parameter lists, huge declared sequence lengths, fragment bombs, participant
  flooding, spoofed GUIDs (unauthenticated DDS has no defense — say so
  explicitly).
- **Benchmarks**: end-to-end latency with percentiles (p50/p99/p99.9),
  throughput in both samples/s and Mb/s, discovery time, memory per endpoint.
  Compare against `ddsperf`, which ships with Cyclone DDS.
- **The interop matrix**: {yours, Cyclone, Fast DDS, OpenDDS} × {best-effort,
  reliable, keyed, transient-local, fragmented, large fan-out}, run in CI with
  containers.
- **🏁 Milestone E**: `ros2 topic pub` / `ros2 topic echo` against your
  middleware. ROS 2 runs on DDS, which makes it an enormous free conformance
  workout — and it is the answer to "what is this for."

---

## Phase 13 — Optional extensions, ranked

Pick by interest; none is on the critical path.

1. **Content-filtered topics** with writer-side filtering — high user value,
   moderate effort, and it exercises the `GAP` submessage properly.
2. **XTypes type discovery**: `TypeObject`/`TypeIdentifier` propagation and
   assignability checking. Unlocks schema evolution.
3. **Statistics and monitoring topics** — publish your own internals as DDS
   topics. Very satisfying, and genuinely useful for debugging.
4. **Tooling**: a `spy` (print all discovered entities and traffic), plus
   `record` and `replay`.
5. **Additional transports**: TCP, shared memory, IPv6.
6. **DDS-Security v1.2** — a large project in its own right. Read §7–§9 first
   and estimate honestly before committing.
7. **Zero-copy datapath**: loaned samples, pooled buffers, no allocation in the
   steady state.
