# AI Disciple overview

Can a small, frozen model learn **when to use a reasoning strategy** from a more capable teacher, then apply it to an unfamiliar problem after the teacher disconnects?

AI Disciple is a proposed runtime for testing that question. The first target is a roughly one-billion-parameter apprentice working on tasks with independently checkable answers. Its base weights stay fixed. The runtime can retain procedures, evidence and decisions about when to intervene.

**Status** — Design stage. This repository contains a protocol sketch, an illustrative record and an experiment plan. There is no inference engine, trained model or benchmark result yet.

## Start with a failure

Two counters disagree. The apprentice proposes fixing the arithmetic. The teacher asks whether the counters came from the same snapshot. They came from different revisions.

The transferable lesson is to **establish comparability before explaining a discrepancy**. A later test might involve document versions instead of counters. It should include cases where the versions really do match and the arithmetic actually is wrong.

- [Glyph protocol](glyph.md) describes the proposed representation.
- [Example Glyph](../examples/snapshot-comparison.glyph.json) shows a decision with explicit inputs, branches and evidence.
- [First experiment](experiment-001.md) separates strategy transfer from recall, extra computation and teacher assistance.

## How the pieces fit

| Component | Responsibility |
| --- | --- |
| AI Disciple runtime | Schedules inference, enforces budgets and records outcomes. |
| Apprentice | Proposes actions and solutions using its own knowledge and the evidence available. |
| Master | Reviews a failed attempt during apprenticeship and suggests a correction that can be tested. |
| Glyph | Carries a versioned procedure, its conditions of use and the evidence supporting it. |
| Switchboard | Chooses whether to apply a procedure, request evidence, retry, escalate or stop. |
| Hive | Maintains shared experience and procedures across model replacements. |

The runtime separates short-lived working state from durable lessons. A model swap can preserve the stored records. Whether the replacement can use them is a separate, measurable question.

## Development

WSL 2 with the checkout on the Linux filesystem is the preferred Windows setup. The working directory convention is `~/Projects/ai-disciple`. The current materials need only Git and a text editor.

Keep local model files, credentials and raw traces outside version control. Use small, synthetic examples for shared tests.
