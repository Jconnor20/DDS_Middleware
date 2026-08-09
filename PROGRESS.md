# Progress tracker

Working document. Update as you go — this is the single place that answers
"where am I and what did I decide."

See [docs/curriculum/04-build-plan.md](docs/curriculum/04-build-plan.md) for what
each phase contains.

---

## Pre-flight

- [ ] Read all of Tier 0 ([docs/curriculum/03-reading-list.md](docs/curriculum/03-reading-list.md))
- [ ] Downloaded DDS 1.4, DDSI-RTPS 2.5, DDS-XTypes 1.3, IDL 4.2 PDFs
- [ ] Made all nine decisions in [docs/curriculum/02-decisions.md](docs/curriculum/02-decisions.md)
- [ ] Wrote ADRs 0001–0009
- [ ] Added a `LICENSE` file

## Phases

| # | Phase | Est. | Status | Started | Done | Demo |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Scaffolding, harness, ground truth | 1 wk | ☐ | | | |
| 1 | Core types + CDR/XCDR | 2 wk | ☐ | | | |
| 2 | RTPS message parse/serialize | 2 wk | ☐ | | | |
| 3 | UDP transport + simulated network | 1 wk | ☐ | | | |
| 4 | RTPS entity model + HistoryCache | 1 wk | ☐ | | | |
| 5 | Best-effort stateless writer/reader | 1.5 wk | ☐ | | | 🏁 A |
| 6 | Reliability: stateful writer/reader | 3 wk | ☐ | | | 🏁 B |
| 7 | Discovery: SPDP + SEDP | 2.5 wk | ☐ | | | 🏁 C |
| 8 | Keys, instances, fragmentation | 2 wk | ☐ | | | |
| 9 | QoS engine | 3 wk | ☐ | | | |
| 10 | DCPS API layer | 2.5 wk | ☐ | | | 🏁 D |
| 11 | IDL → C++ code generation | 2.5 wk | ☐ | | | |
| 12 | Hardening, performance, interop | 3 wk | ☐ | | | 🏁 E |
| 13 | Optional extensions | open | ☐ | | | |

Status key: ☐ not started · ◐ in progress · ☑ done

## Milestones

| | Milestone | Phase | Achieved |
| --- | --- | --- | --- |
| 🏁 A | Unmodified Cyclone/Fast DDS receives a sample from your writer, and vice versa | 5 | |
| 🏁 B | Reliable interop with zero loss under 10% induced packet loss | 6 | |
| 🏁 C | Automatic discovery and endpoint matching, no static config | 7 | |
| 🏁 D | Examples read like idiomatic DDS against your own API | 10 | |
| 🏁 E | `ros2 topic echo` reads a topic your middleware publishes | 12 | |

---

## Interop matrix

Fill in as scenarios pass. `C` = Cyclone DDS, `F` = Fast DDS, `O` = OpenDDS.

| Scenario | → C | C → | → F | F → | → O | O → |
| --- | --- | --- | --- | --- | --- | --- |
| Best-effort, unkeyed | | | | | | |
| Reliable, unkeyed | | | | | | |
| Reliable @ 10% loss | | | | | | |
| Discovery, no static config | | | | | | |
| Keyed + dispose/unregister | | | | | | |
| Fragmented (5 MB sample) | | | | | | |
| Transient-local late joiner | | | | | | |
| Incompatible QoS reported correctly | | | | | | |
| Large fan-out (1→20) | | | | | | |
| ROS 2 pub/echo | | | | | | |

---

## Spec deviations register

Every knowing divergence from a specification. If it is temporary, say what
would close it.

| # | Spec + section | Deviation | Why | Temporary? | ADR |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

---

## Open questions

Things the spec left ambiguous, or that you have not resolved. Move them out
when answered, noting how — capture evidence, another implementation's
behavior, or an OMG issue-tracker entry.

| Question | Phase | Resolution |
| --- | --- | --- |
| | | |

---

## Benchmarks

Record each time you measure, so regressions are visible.

| Date | Phase | Latency p50 / p99 | Throughput | Discovery time | Notes |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
