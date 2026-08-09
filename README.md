# DDS_Middleware

This project is for learning DDS by building middleware components from scratch.
Implementation work stays manual and learner-driven — the repository holds the
plan, the structure, and eventually your own code, but no generated or borrowed
implementation.

## Start here

**→ [docs/README.md](docs/README.md) — the learning curriculum.**

It contains the orientation material, the up-front architectural decisions, an
annotated reading list mapped to the OMG specifications, a phased build plan with
milestones and definitions of done, a testing strategy, and a catalogue of known
pitfalls.

Track yourself in [PROGRESS.md](PROGRESS.md).

## What is being built

Two layers, and the translation between them:

- **RTPS** (OMG DDSI-RTPS v2.5) — the wire protocol. GUIDs, submessages over
  UDP, history caches, reliability state machines, SPDP/SEDP discovery.
- **DCPS** (OMG DDS v1.4) — the application API. Participants, topics, readers,
  writers, QoS enforcement, instance lifecycle, wait-sets and listeners.

Success is defined as **interoperability**: an unmodified Eclipse Cyclone DDS or
eProsima Fast DDS application exchanging keyed, reliable data with this one over
a real network.

## Current project structure

```text
DDS_Middleware/
├── include/dds_middleware/   # Public headers
├── src/                      # Source implementation files
├── idl/                      # DDS Interface Definition Language files
├── tests/                    # Test files
├── examples/                 # Example publisher/subscriber applications
├── docs/                     # Curriculum, ADRs
│   ├── curriculum/
│   └── adr/
├── PROGRESS.md
└── README.md
```

## Target structure

The layout the build plan grows into. Create directories as the phases reach
them rather than all at once.

```text
include/dds_middleware/
├── util/          # clock, logging, GUID, time conversion       (Phase 0)
├── cdr/           # CDR / XCDR serialization                    (Phase 1)
├── rtps/          # messages, entities, behavior, discovery     (Phases 2, 4–8)
├── transport/     # UDP and simulated transports                (Phase 3)
├── qos/           # QoS types and RxO compatibility             (Phase 9)
└── dds/           # DCPS API                                    (Phase 10)

src/               # mirrors include/
tools/             # IDL compiler, spy/record/replay             (Phases 11, 13)
tests/
├── unit/
├── golden/        # wire vectors extracted from real captures
├── sim/           # simulated-network protocol tests
├── interop/       # scripted tests against Cyclone / Fast DDS
└── bench/
testdata/          # .pcapng captures and golden byte vectors
```

## Working agreements

1. No phase is done without a 60-second demo.
2. No spec constant enters the code without a citation comment naming its
   section.
3. Every knowing spec deviation gets a row in [PROGRESS.md](PROGRESS.md).
4. Every architectural decision gets an ADR in [docs/adr/](docs/adr/).
5. Read other implementations for understanding; implement from the OMG specs.

## Specifications

All are free to download from the OMG.

| Spec | Version | Role |
| --- | --- | --- |
| [DDS](https://www.omg.org/spec/DDS/1.4/PDF) | 1.4 | DCPS API and semantics |
| [DDSI-RTPS](https://www.omg.org/spec/DDSI-RTPS/2.5/PDF) | 2.5 | Interoperability wire protocol |
| [DDS-XTypes](https://www.omg.org/spec/DDS-XTypes/1.3/PDF) | 1.3 | Type system and XCDR encoding |
| [IDL](https://www.omg.org/spec/IDL/4.2/PDF) | 4.2 | Interface definition language |
| [DDS-Security](https://www.omg.org/spec/DDS-SECURITY/1.2/PDF) | 1.2 | Deferred — Phase 13 |
