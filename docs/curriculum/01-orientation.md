# 01 — Orientation

## What DDS is, in the terms that matter for building it

DDS is a **data-centric** publish/subscribe middleware. The distinction from
message-centric systems (MQTT, Kafka, ZeroMQ, ROS 1) is not marketing — it
changes the implementation fundamentally:

- **The middleware understands your data.** Topics are typed. Types have **key**
  fields. The middleware maintains, per topic, a table of **instances** keyed by
  those fields, and tracks each instance's lifecycle (alive / disposed / no
  writers). A subscriber can ask "give me the latest value for each key," which
  a message broker cannot answer.
- **There is no broker.** Every participant discovers every other participant
  peer-to-peer over multicast, then exchanges endpoint metadata, then talks
  directly. Discovery is itself implemented as DDS topics carried over the same
  protocol — a bootstrap that is elegant on paper and the source of most of the
  hard parts in practice.
- **QoS is the product.** Roughly 22 QoS policies control reliability,
  durability, deadlines, liveliness, ownership, resource limits, and ordering.
  Writers *offer* QoS, readers *request* it, and the middleware matches them
  using a compatibility relation (RxO). Endpoints with incompatible QoS silently
  do not communicate — and telling the user why is part of the job.

## The two-layer structure you are building

This is the single most important structural insight, and it is worth
internalizing before you write anything:

```
┌──────────────────────────────────────────────────────────────┐
│  DCPS  (spec: DDS v1.4)                                      │
│  DomainParticipant, Topic, Publisher/DataWriter,             │
│  Subscriber/DataReader, QoS enforcement, SampleInfo,         │
│  instance state machine, Listeners, WaitSets/Conditions      │
├──────────────────────────────────────────────────────────────┤
│  ↕  translation layer  ←── most of your design work is here  │
├──────────────────────────────────────────────────────────────┤
│  RTPS  (spec: DDSI-RTPS v2.5)                                │
│  Participant, Writer/Reader entities, GUIDs, HistoryCache,   │
│  CacheChange, submessages, reliability state machines,       │
│  SPDP/SEDP discovery, Locators                               │
├──────────────────────────────────────────────────────────────┤
│  Transport: UDP unicast + multicast                          │
└──────────────────────────────────────────────────────────────┘
```

**They do not share a model.** RTPS has no Publisher or Subscriber. It has no
QoS enforcement — only QoS *transport*, as opaque parameters in discovery
messages. It has no notion of "read vs take," no `SampleInfo`, no view state. It
has writers, readers, caches, and sequence numbers. DCPS layers all the semantics
on top.

Practical consequence: **build the RTPS layer so it is usable standalone.** Give
it its own tests, its own examples, its own headers. eProsima Fast DDS ships
exactly this split and publicly documents both layers; it is a proven structure.
If you let DCPS concepts leak into the RTPS layer you will not be able to test
either one in isolation.

## Prerequisites — honest self-assessment

Rate yourself before starting. Anything at "no" is a gap to close with the
Tier 3 reading in [03-reading-list.md](03-reading-list.md), not a reason to stop.

**Required (close these before Phase 1):**

- [ ] Modern C++: RAII, move semantics, templates, `std::variant`/`optional`,
      smart pointers. You do not need to be an expert; you do need to not be
      fighting the language.
- [ ] CMake: targets, `target_link_libraries` with visibility keywords, tests
      via CTest.
- [ ] Binary data handling: bit operations, endianness, alignment, memory layout
      of structs, `reinterpret_cast` hazards and strict aliasing.
- [ ] BSD sockets: `socket`/`bind`/`sendto`/`recvfrom`, `setsockopt`.
- [ ] A debugger and a memory sanitizer. You will need both constantly.

**Required by Phase 3, closeable during Phases 0–2:**

- [ ] IP multicast: groups, IGMP, TTL, interface selection, loopback.
- [ ] UDP behavior: datagram boundaries, MTU, IP fragmentation, buffer limits.

**Required by Phase 7:**

- [ ] Reasoning about distributed state machines: retransmission, duplicate
      suppression, out-of-order delivery, idempotence.
- [ ] Concurrency, *if* you choose a multithreaded design (see
      [02-decisions.md](02-decisions.md), Decision 4).

**Explicitly not required:** prior DDS experience, OMG spec-reading experience,
CORBA/IDL background.

## Anti-goals: what this project will not build

The DDS specification family is enormous. The failure mode of a from-scratch
implementation is not difficulty, it is **breadth** — you will be tempted at
every phase to add one more spec. Write these down and hold the line:

**Out of scope for v1, permanently:**

- **DLRL** (Data Local Reconstruction Layer, DDS 1.4 §3). Effectively no vendor
  implements it. Skip the entire chapter.
- **DDS-XRCE** (extremely resource-constrained environments) — a different
  protocol with a broker.
- **DDS-RPC**, **Web-Enabled DDS**, **DDS-JSON**, **DDS-TSN**.
- **Persistence / durability service** (`TRANSIENT` and `PERSISTENT` durability
  requiring an external service).
- **`PRESENTATION` with GROUP or TOPIC coherent access.** Instance-scope only.

**Out of scope for v1, revisit after Phase 12:**

- DDS-Security (authentication, access control, cryptographic plugins).
- TCP and shared-memory transports; IPv6.
- Full XTypes: `DynamicType`/`DynamicData`, remote type discovery, type
  assignability checking. You will implement the XCDR *encoding* rules in
  Phase 1 because you cannot interoperate without them — that is different from
  implementing the dynamic type system.
- Content-filtered topics and query conditions.
- Zero-copy / loaned-sample datapaths.

Every item above is a legitimate thing to build *later*. None of them is on the
path to "two processes exchange typed data reliably with QoS," which is the
actual goal.

## What "done" looks like

The project has succeeded when, on a real network:

1. Your publisher sends a keyed, reliable, transient-local topic and an
   **unmodified Eclipse Cyclone DDS subscriber** receives every sample, in
   order, with correct instance semantics — under 10% induced packet loss.
2. The reverse direction also works.
3. `ros2 topic echo` can read a topic your middleware publishes.
4. Your own API can express the DDS 1.4 DCPS programming model well enough that
   the examples read like idiomatic DDS code.

Everything in [04-build-plan.md](04-build-plan.md) is in service of those four
sentences.
