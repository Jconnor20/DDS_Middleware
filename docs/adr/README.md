# Architecture Decision Records

One file per significant decision. Two paragraphs is usually enough — the value
is not the document, it is that the reasoning survives long enough to be
reconsidered deliberately rather than forgotten.

## When to write one

- Any of the nine decisions in
  [../curriculum/02-decisions.md](../curriculum/02-decisions.md).
- Any **deviation from a specification**, including temporary ones. Also add a
  row to the deviations register in [../../PROGRESS.md](../../PROGRESS.md).
- Any **reversal** of an earlier decision. Do not edit the original — write a
  new ADR, mark it as superseding, and set the original's status to
  `Superseded by NNNN`.
- Any choice you spent more than an hour deciding.

## Naming

`NNNN-short-slug.md`, sequential, zero-padded to four digits. Never renumber.

## The initial set

Write these before Phase 0:

| # | Decision |
| --- | --- |
| 0001 | Language and C++ standard |
| 0002 | Dependency policy |
| 0003 | Scope contract and anti-goals |
| 0004 | Threading model and event loop |
| 0005 | Clock abstraction |
| 0006 | Transport abstraction and simulated network |
| 0007 | Error handling strategy |
| 0008 | Memory and allocation strategy |
| 0009 | License and third-party IP hygiene |

## Index

_(Add rows as ADRs are written.)_

| # | Title | Status | Date |
| --- | --- | --- | --- |
| — | — | — | — |
