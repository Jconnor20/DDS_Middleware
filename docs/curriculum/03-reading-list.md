# 03 — Reading list

Tiered by role, not by difficulty. **Tier 1 is the actual textbook** — the OMG
specifications are not reference material you consult, they are the thing you
read cover to cover for the chapters you need. Everything else exists to make
Tier 1 comprehensible.

A standing rule: **every constant you take from a spec goes into the code with a
citation comment naming the section.** Cross-checking is part of the learning,
and it is how you catch the places where a number you half-remembered was wrong.

---

## Tier 0 — Orientation (≈ 6 hours, before you write anything)

Read all of these before Phase 0. They cost one evening and save weeks of
misconceptions.

1. **Pardo-Castellote, "OMG Data-Distribution Service: Architectural Overview"**
   (ICDCS Workshops 2003, 7 pages). The canonical introduction, by the person
   who chaired the spec. Free PDF:
   <https://d2vkrkwbbxbylk.cloudfront.net/sites/default/files/DDS_Architectural_Overview.pdf>
   — also on [IEEE Xplore](https://ieeexplore.ieee.org/document/1290110/).
   *Read for:* the data-centric model and why QoS is central.

2. **OpenDDS Developer's Guide — "Introduction to DDS" chapter.**
   <https://opendds.readthedocs.io/en/latest-release/devguide/introduction.html>
   *Read for:* the clearest free prose explanation of entities, topics,
   instances, and samples. Vendor-specific in places but honest about it.

3. **eProsima Fast DDS documentation — "DDS Layer" and "RTPS Layer" overviews.**
   <https://fast-dds.docs.eprosima.com/en/latest/>
   *Read for:* the two-layer split made concrete. This is the single best free
   explanation of the RTPS entity model in prose rather than spec language.

4. **Eclipse Cyclone DDS — "Deep dives."**
   <https://cyclonedds.io/content/deep-dives.html> and the docs at
   <https://cyclonedds.io/docs/>
   *Read for:* Erik Boasson's writing on where the DCPS and DDSI models actually
   disagree, and on `on_data_available` semantics. This is hard-won knowledge
   that appears nowhere in the specs.

---

## Tier 1 — The normative specifications

Download all of these as PDFs and keep them open. They are free.

### DDS v1.4 — the API and semantics

<https://www.omg.org/spec/DDS/1.4/PDF> (OMG formal/15-04-10, April 2015)

| Section | Content | Read before |
| --- | --- | --- |
| §2.1 | Platform-independent model overview | Phase 0 |
| §2.2.1 | Infrastructure module: `Entity`, `Listener`, `Condition`, `WaitSet`, `Status` | Phase 10 |
| §2.2.2 | Domain, Topic, Publication, Subscription modules — the full entity API | Phase 10 |
| **§2.2.3** | **QoS policies.** ~60 pages. This is the actual product. | Phase 9 |
| §2.2.2.5.1 | `read`/`take` semantics, `SampleInfo`, sample/view/instance states | Phase 10 |
| §2.2.4 | Listeners, conditions, wait-sets, and their precedence rules | Phase 10 |
| §2.2.5 | Built-in topics (`DCPSParticipant`, `DCPSPublication`, …) | Phase 6 |
| §3 | **DLRL — skip entirely.** | never |

### DDSI-RTPS v2.5 — the wire protocol

<https://www.omg.org/spec/DDSI-RTPS/2.5/PDF>

This is where you will spend most of your reading time. Budget for re-reading
§8.4 three or four times; it does not go in on the first pass.

| Section | Content | Read before |
| --- | --- | --- |
| §8.2 | Structure module: `HistoryCache`, `CacheChange`, RTPS entities, GUIDs | Phase 4 |
| §8.3.2–§8.3.3 | Message structure, `Header`, `SubmessageHeader` | Phase 2 |
| **§8.3.4** | **Receiver state machine.** Subtle, and widely gotten wrong. | Phase 2 |
| **§8.3.5** | **Submessage elements** — your parser specification | Phase 2 |
| **§8.3.7** | **Submessages** — DATA, HEARTBEAT, ACKNACK, GAP, INFO_*, *_FRAG | Phase 2 |
| §8.4.1–§8.4.2 | Behavior module; **required vs. optional behaviors** | Phase 5 |
| §8.4.7–§8.4.8 | StatelessWriter reference behavior | Phase 5 |
| §8.4.11–§8.4.12 | Best-effort reader behavior | Phase 5 |
| **§8.4.9** | **StatefulWriter behavior** — the reliability state machine | Phase 6 |
| **§8.4.13** | **StatefulReader behavior** | Phase 6 |
| §8.4.15 | Implementation notes | Phase 6 |
| §8.4.14 | Fragmentation | Phase 8 |
| **§8.5** | **Discovery: SPDP, SEDP, builtin endpoints, lease durations** | Phase 7 |
| §8.7 | Feature summary / conformance | Phase 12 |
| §9.3 | PSM: mapping of the primitive types (GUID, `SequenceNumber_t`, `Time_t`, `Locator_t`, reserved `EntityId`s) | Phase 1 |
| **§9.4** | **Wire layout of every message and submessage** | Phase 2 |
| §9.6.1.1 | **Port number formula** (`PB`, `DG`, `PG`, `d0`–`d3`) and default locators | Phase 3 |
| §9.6.2 | Builtin endpoint GUIDs, default timing parameters | Phases 6–7 |
| §9.6.3 | **Parameter IDs (`PID_*`)** for discovery and inline QoS | Phase 7 |

Also useful: the **OMG issue tracker** at
<https://issues.omg.org/issues/spec/DDSI-RTPS?view=ALL>. When the spec seems
ambiguous, it frequently *is*, and the vendors have often argued it out there.

### DDS-XTypes v1.3 — the type system and data encoding

<https://www.omg.org/spec/DDS-XTypes/1.3/PDF>

| Section | Content | Read before |
| --- | --- | --- |
| §7.2 | Type system model; extensibility (`FINAL` / `APPENDABLE` / `MUTABLE`) | Phase 1 |
| §7.3 | IDL → language binding rules | Phase 11 |
| **§7.4** | **Data representation: XCDR1 and XCDR2 encoding rules.** Alignment, `DHEADER`, `EMHEADER`, length codes, optional members, encapsulation identifiers. | Phase 1 |
| §7.6.8 | **Key hash computation** (cross-reference RTPS §9.6.3.8) | Phase 8 |
| §7.6 | `TypeObject` / `TypeIdentifier` representation | Phase 12 (optional) |
| §7.2.4.4 | Type assignability | Phase 12 (optional) |
| §7.5 | Dynamic language binding (`DynamicData`) | out of scope |

### IDL 4.2

<https://www.omg.org/spec/IDL/4.2/PDF> (also ISO/IEC 19516:2020)

Read only the building blocks you implement in Phase 11: Core Data Types,
Extended Data Types, Anonymous Types, and Annotations — specifically `@key`,
`@optional`, `@extensibility`, `@id`, `@default`. Skip everything about
interfaces, valuetypes, and CORBA.

### DDS-Security v1.2 — deferred

<https://www.omg.org/spec/DDS-SECURITY/1.2/PDF> (formal, March 2024). Note the
current version is **1.2**, not 1.1 — it added NSA-approved algorithm suites,
pre-shared keys against DoS, and key revision for certificate revocation. Only
relevant after Phase 12.

---

## Tier 2 — Implementation guides and source to read

Where the spec says *what*, these say *how*.

- **OpenDDS Developer's Guide** — <https://opendds.readthedocs.io/> (also a
  [single PDF](https://downloads.opendds.org/OpenDDS/OpenDDS-latest.pdf)). The
  QoS chapter and the DDSI-RTPS chapter are the most useful. Its "Internal
  Documentation" section explains design choices you will face yourself.

- **RTI Connext Core Libraries User's Manual** — free at
  <https://community.rti.com/documentation>. The **QoS chapters are the best
  practical treatment of QoS that exists anywhere**, including the specs. Read
  them in Phase 9 even though the product is commercial.

- **eProsima Fast DDS docs — Discovery section.**
  <https://fast-dds.docs.eprosima.com/en/latest/fastdds/discovery/discovery.html>
  Concrete, readable SPDP/SEDP explanation. Read it alongside RTPS §8.5, which
  is much harder going.

- **Source code, in priority order:**
  1. **Eclipse Cyclone DDS**, `src/core/ddsi/` — the RTPS engine, in C,
     genuinely readable, and small enough to hold in your head.
     <https://github.com/eclipse-cyclonedds/cyclonedds>
  2. **eProsima Fast DDS**, `src/cpp/rtps/` — a C++ take with the
     DCPS/RTPS split made explicit.
     <https://github.com/eProsima/Fast-DDS>
  3. **OpenDDS**, `dds/DCPS/RTPS/` — a third opinion, useful when the other two
     agree and you want to know whether it is the spec or a convention.
  4. **Wireshark's RTPS dissector**, `epan/dissectors/packet-rtps.c` — an
     independent, exhaustive reading of the wire format, including the
     vendor-specific extensions nobody documents.
     <https://github.com/wireshark/wireshark/blob/master/epan/dissectors/packet-rtps.c>

  Read for understanding. Do not copy (see
  [02-decisions.md](02-decisions.md), Decision 9).

---

## Tier 3 — Fundamentals, as needed

Fill gaps; do not read cover to cover.

- **Stevens, *UNIX Network Programming, Vol. 1* (3rd ed.)** — Ch. 7 (socket
  options: `SO_RCVBUF`, `SO_REUSEADDR`, `IP_MULTICAST_*`), Ch. 8 (UDP), Ch. 21
  (multicast). The definitive treatment; Phase 3 is much easier with it.
- **Fall & Stevens, *TCP/IP Illustrated, Vol. 1* (2nd ed.)** — UDP, IP
  fragmentation, IGMP and multicast chapters. Read the fragmentation material
  before Phase 8.
- **Williams, *C++ Concurrency in Action* (2nd ed.)** — only if you deviate from
  the single-threaded recommendation in Decision 4.
- **Reliable multicast background** — skim **RFC 5740 (NORM)** and material on
  PGM/SRM. Not required, but it explains *why* RTPS chose NACK-based reliability
  with heartbeats instead of positive acknowledgement, and the design tensions
  (NACK implosion, heartbeat storms) are exactly the ones you will hit in
  Phase 7.
- **Kurose & Ross, *Computer Networking*** — a gentler substitute for Stevens if
  the networking material is genuinely new.

---

## Reading effort by phase

| Phase | Primary reading | Est. hours |
| --- | --- | --- |
| 0 | Tier 0, all of it | 6 |
| 1 | XTypes §7.4; RTPS §9.3 | 10 |
| 2 | RTPS §8.3, §9.4 | 14 |
| 3 | RTPS §9.6.1; Stevens Ch. 21 | 6 |
| 4 | RTPS §8.2 | 5 |
| 5 | RTPS §8.4.1–8.4.2, §8.4.7–8.4.8, §8.4.11–8.4.12 | 8 |
| 6 | RTPS §8.4.9, §8.4.13, §8.4.15 (×3 passes) | 20 |
| 7 | RTPS §8.5, §9.6.2–9.6.3; Fast DDS discovery docs | 14 |
| 8 | RTPS §8.4.14, §9.6.3.8; XTypes §7.6.8 | 8 |
| 9 | **DDS 1.4 §2.2.3 in full**; RTI QoS chapters | 20 |
| 10 | DDS 1.4 §2.2.1–2.2.5 | 16 |
| 11 | IDL 4.2 building blocks; XTypes §7.3 | 12 |
| 12 | DDS-Security §7–§9; XTypes §7.6, §7.2.4.4 | as needed |

Roughly **140 hours of reading** across the project, against a much larger
amount of coding. Front-load it: reading RTPS §8.3 carefully once is faster than
debugging a parser written from a skim.
