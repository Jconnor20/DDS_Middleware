# DDS_Middleware — Learning Curriculum

This directory is the study plan and build plan for writing a DDS middleware
implementation from scratch. It contains no implementation code by design: the
point of the project is that you write every line yourself.

## How to use this

Read in this order, once, before starting:

| Document | What it is | When to read |
| --- | --- | --- |
| [01-orientation.md](curriculum/01-orientation.md) | What DDS actually is, the mental model, prerequisites, and what this project deliberately will **not** build | First, once |
| [02-decisions.md](curriculum/02-decisions.md) | Nine decisions to make before writing any code, with a recommendation for each | Before Phase 0 |
| [03-reading-list.md](curriculum/03-reading-list.md) | Annotated bibliography, tiered, mapped to build phases | Skim now, return per phase |
| [04-build-plan.md](curriculum/04-build-plan.md) | The build plan, Phases 0–13: goals, deliverables, definition of done, paired reading, known traps | The core document |
| [05-testing-strategy.md](curriculum/05-testing-strategy.md) | How you prove each phase actually works, plus tooling setup | Before Phase 0 |
| [06-pitfalls.md](curriculum/06-pitfalls.md) | The things that are easy to miss and expensive to discover late | Skim now, re-read before Phases 2, 6, 7 |
| [07-glossary.md](curriculum/07-glossary.md) | DDS/RTPS vocabulary | Reference |

Then work the phases in [04-build-plan.md](curriculum/04-build-plan.md) in order,
tracking yourself in [../PROGRESS.md](../PROGRESS.md).

## The one-paragraph version

You are building two layers. The lower layer is **RTPS** (the DDSI-RTPS wire
protocol): GUIDs, submessages on UDP, history caches, and reliability state
machines. The upper layer is **DCPS** (the DDS API): participants, topics,
readers, writers, QoS enforcement, and instance lifecycle. They have genuinely
different models, and the translation between them is where most of the design
work lives. You will validate every layer against a real, existing DDS
implementation running on the same network, because interoperability is the only
honest test of a protocol implementation.

## Working agreements

1. **No phase is done without a 60-second demo.** If you cannot show it, the
   phase was specified wrong.
2. **No spec constant goes in the code without a citation comment** naming the
   section it came from.
3. **Every knowing deviation from the spec gets a row** in the deviations
   register in [../PROGRESS.md](../PROGRESS.md).
4. **Every architectural decision gets an ADR** in [adr/](adr/).
5. **Read other implementations for understanding; do not copy their code.**
   See the licensing note in [02-decisions.md](curriculum/02-decisions.md).
