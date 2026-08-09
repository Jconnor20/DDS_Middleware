# 07 — Glossary

DDS vocabulary is dense and overloaded — several terms mean different things at
the DCPS and RTPS layers. Where that happens it is called out explicitly.

## Layers and specifications

**DDS** — Data Distribution Service. Both the OMG specification family and the
core DCPS specification (v1.4).

**DCPS** — Data-Centric Publish-Subscribe. The application-facing layer:
participants, topics, readers, writers, QoS. Defined by DDS v1.4.

**DDSI-RTPS / RTPS** — Real-Time Publish-Subscribe, the interoperability wire
protocol (v2.5). What actually goes on the network. Has its own entity model
that does *not* match DCPS.

**DLRL** — Data Local Reconstruction Layer, DDS 1.4 §3. Effectively unimplemented
by any vendor. Out of scope.

**XTypes** — Extensible and Dynamic Topic Types (v1.3). Defines the DDS type
system and, critically for this project, the **XCDR** data encoding rules.

**PIM / PSM** — Platform-Independent Model / Platform-Specific Model. The specs
define behavior abstractly (PIM) then map it to concrete wire bytes and language
APIs (PSM). RTPS §8 is PIM, §9 is PSM — **§9 is where the actual byte layouts
live.**

## Core concepts

**Domain** — an isolation boundary identified by a small integer. Participants
in different domains never communicate. The domain ID feeds the port formula.

**DomainParticipant** — an application's entry point into a domain; the factory
for publishers, subscribers, and topics. Owns a `GuidPrefix`.

**Topic** — a named, typed channel. Identified by (name, type name) — both must
match for endpoints to communicate.

**Instance** — a distinct object within a topic, identified by the topic type's
**key** fields. A `Vehicle` topic keyed on `vehicle_id` has one instance per
vehicle. The middleware tracks instance lifecycle independently.

**Sample** — one value of one instance at one time.

**Key** — the member(s) of a type marked `@key`, which identify the instance.

**Instance handle** — a local identifier for an instance.

**Key hash** — the 16-byte on-the-wire instance identifier: the padded serialized
key if ≤ 16 bytes, otherwise its MD5.

## DCPS entities

**Publisher / Subscriber** — grouping entities owning writers and readers, and
the scope for `PARTITION` and `PRESENTATION`. **No RTPS equivalent exists.**

**DataWriter / DataReader** — the typed endpoints applications actually use.

**QoS policy** — one of ~22 configurable behaviors. Writers *offer*, readers
*request*.

**RxO** — Requested versus Offered. The compatibility relation determining
whether a reader and writer match. Incompatible QoS means silent
non-communication plus an incompatible-QoS status.

**SampleInfo** — per-sample metadata returned by `read`/`take`: sample state,
view state, instance state, validity, timestamps, generation counts, ranks.

**Sample state** — `READ` or `NOT_READ`, per reader.

**View state** — `NEW` or `NOT_NEW`, per instance per reader.

**Instance state** — `ALIVE`, `NOT_ALIVE_DISPOSED`, or `NOT_ALIVE_NO_WRITERS`.

**Listener / Condition / WaitSet** — the two notification mechanisms:
callbacks (listeners) versus wait-and-poll (conditions attached to a wait-set).

**Built-in topics** — `DCPSParticipant`, `DCPSPublication`, `DCPSSubscription`,
`DCPSTopic`. Discovery data exposed to applications as ordinary DDS topics.

## RTPS entities and structures

**GUID** — 16 bytes: a 12-byte `GuidPrefix` (per participant, globally unique)
plus a 4-byte `EntityId` (per entity within it). Some `EntityId` values are
reserved by the spec for builtin discovery endpoints.

**RTPS Writer / Reader** — the protocol-level endpoints. **Not** `DataWriter`
and `DataReader` — no QoS enforcement, no instance semantics, no read/take.

**HistoryCache** — the store of `CacheChange`s an RTPS endpoint holds.

**CacheChange** — one change to the data: kind (alive, disposed, unregistered),
writer GUID, instance handle, sequence number, payload.

**Locator** — where to send: kind (UDPv4, UDPv6, …), port, and 16-byte address.

**Stateless vs. stateful endpoint** — stateless keeps no per-remote-peer state
(best-effort only); stateful tracks a proxy per matched remote endpoint and is
required for reliability.

**ReaderProxy / WriterProxy** — a stateful endpoint's record of one matched
remote peer, holding per-change delivery state.

**ChangeForReader / ChangeFromWriter** — per-(peer, sequence number) state:
`UNSENT`/`UNACKNOWLEDGED`/`REQUESTED`/`ACKNOWLEDGED` on the writer side,
`UNKNOWN`/`MISSING`/`RECEIVED`/`LOST` on the reader side.

**Receiver** — the per-message parsing context holding source/destination GUID
prefixes, protocol version, vendor ID, reply locators, and current timestamp.
Mutated by `INFO_*` submessages; reset per datagram.

## Wire protocol elements

**Submessage** — the unit of an RTPS message. One datagram contains a `Header`
followed by any number of submessages.

**DATA / DATA_FRAG** — carry a sample, or one fragment of a large one.

**HEARTBEAT / HEARTBEAT_FRAG** — a writer announcing which sequence numbers (or
fragments) it holds; drives NACK-based reliability.

**ACKNACK / NACK_FRAG** — a reader acknowledging received and requesting missing
sequence numbers (or fragments), as a bitmap.

**GAP** — a writer declaring sequence numbers the reader will never receive.

**INFO_TS / INFO_SRC / INFO_DST / INFO_REPLY** — set timestamp, source, intended
destination, and reply locators for the submessages that follow.

**SequenceNumberSet** — a base sequence number plus a bounded bitmap (max 256
bits). The encoding of ACKNACK and GAP contents.

**ParameterList** — a `{ id, length, value }` sequence terminated by
`PID_SENTINEL`. How discovery data and inline QoS are encoded.

**PID** — Parameter ID. The identifier within a `ParameterList` (e.g.
`PID_PARTICIPANT_GUID`, `PID_TOPIC_NAME`). Tabulated in RTPS §9.6.3.

**Inline QoS** — QoS parameters attached to an individual `DATA` submessage
rather than exchanged during discovery.

**Encapsulation** — the 4-byte prefix on a serialized payload identifying its
encoding and endianness (`CDR_LE`, `PL_CDR_BE`, the XCDR2 variants, …).

## Serialization

**CDR** — Common Data Representation. The alignment-based binary encoding
inherited from CORBA.

**XCDR1 / XCDR2** — the XTypes encoding versions. XCDR2 adds `DHEADER` and
`EMHEADER` to support type evolution.

**DHEADER** — a length prefix on appendable/mutable aggregated types, letting a
reader skip members it does not know.

**EMHEADER** — the per-member header in mutable types, carrying member ID and a
length code.

**Extensibility** — `FINAL` (no evolution), `APPENDABLE` (members may be added
at the end), `MUTABLE` (members carry IDs and may be added, removed, reordered).

**TypeObject / TypeIdentifier** — the wire representation of a type definition,
enabling remote type discovery and assignability checking.

## Discovery

**SPDP** — Simple Participant Discovery Protocol. Best-effort, periodic,
multicast participant announcements. How participants find each other.

**SEDP** — Simple Endpoint Discovery Protocol. **Reliable** exchange of
reader/writer metadata between already-discovered participants. How endpoints
match.

**Builtin endpoints** — the reserved-GUID writers and readers implementing SPDP
and SEDP.

**Lease duration** — how long a participant remains considered alive without a
further announcement.

**Metatraffic vs. user traffic** — discovery traffic versus application data;
they use separate ports derived from the same formula.
