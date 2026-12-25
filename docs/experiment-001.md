# Experiment 001 · Does the apprentice transfer a decision strategy?

**Proposed, unrun.** Hold the apprentice checkpoint fixed. Teach it to check whether observations are comparable before explaining a discrepancy. Measure whether it makes better decisions on unfamiliar tasks with the master disconnected.

## Separate teaching and evaluation

1. Collect teaching examples from one domain, such as counters sampled from a changing process. Retain the attempted action, first observable failure, teacher correction and independently verified outcome.
2. Use a separate development split to set thresholds and budgets. Freeze the procedures, switchboard, prompts and retrieval corpus before opening the test set.
3. Hold out whole task families. For example, test document reconciliation with different revision schemes. Include aligned observations, mismatched revisions, missing evidence and cases in which an unrelated error is the cause.
4. Ask for the next action and final conclusion. Score both against an independent oracle. Keep evaluation cases and hidden checks out of training, retrieval and retry feedback.

The public snapshot example is a design fixture. Exclude it from scored results.

## Comparisons

| Condition | What it isolates |
| --- | --- |
| Frozen apprentice with fresh attempts | Benefit available from spending the same budget on additional samples. |
| Apprentice with written lessons | How much the teaching content alone helps. |
| Apprentice with Glyph and switchboard | Incremental value of selecting and executing the procedure. |
| Apprentice with unrelated, size-matched Glyphs | Whether performance depends on the lesson supplied. |
| Direct application of a fixed rule | Whether the task is fully explained by a simple deterministic check. |

Keep the underlying evidence and tools equivalent. Give each condition the same opportunity to abstain. For the teacher-free comparison, disallow live master calls. Test escalation in a separate deployment run.

## Measurements and interpretation

- Predeclare a common wall-clock deadline and workload. Count late answers as missed. Report independently correct outcomes by deadline, incorrect acceptances, abstentions, median and p99 latency.
- Run a separate comparison at matched compute. Account for prompt processing, generation, selection and verification. Log hardware, model revision, quantization, attempt counts and seeds.
- Pair results on identical cases. Report uncertainty by held-out family and inspect cases where a valid answer became wrong. Do not infer tail latency from a handful of examples.
- As a follow-up, vary retrieval noise and retry limits independently. Compare a static index with broader retrieval and two or three verifier-gated attempts with deeper revision. Measure escalation frequency and cost per verified success.

Evidence for system-level transfer requires an advantage on unseen families that survives the relevant controls. If gains disappear when the switchboard is removed, the capability resides in the composite system. To claim portability, repeat with a different apprentice and the same frozen Glyph. To claim retention in model weights, evaluate the model alone after a separate weight update.
