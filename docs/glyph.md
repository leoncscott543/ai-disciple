# Glyph protocol sketch

**Draft 0.** The portable unit is a candidate decision procedure. A behavioral profile describes the choices a teacher has made. Turning those observations into a useful procedure requires specifying the evidence that should trigger a choice and testing its effect on a different problem.

## Record and execution

A Glyph is immutable. Its inputs and branches describe a stateless computation. A separate run record holds observations, branch choices, remaining budget and results. The same Glyph can be used by two apprentices without sharing their working memory.

| Field | Meaning |
| --- | --- |
| `format`, `id`, `revision` | Identify the representation and an exact revision of the procedure. |
| `intent` | Describe the decision in plain language for review. |
| `inputs` | Name the data a caller must supply. |
| `entry`, `nodes` | Define the starting node and operations. Each named result selects an explicit destination. |
| `outcomes` | Return a recommendation to the caller. The runtime owns any side effects. |
| `provenance` | Identify the origin, validation status and evidence references. |

An unknown operation, an unsupported format or a missing destination makes a record invalid. Missing observations are valid data and must have an explicit handling path. A teacher's suggestion remains a candidate until independently checked. Proposed revisions preserve the earlier version and its evidence.

## A worked decision

[Snapshot comparison](../examples/snapshot-comparison.glyph.json) expects two counts for the same quantity, population and unit. A snapshot key is the pair `(run, revision)`. In this example the source guarantees that a key identifies one immutable snapshot. Each `snapshot_count` contains a `run` string, a `revision` integer and a `count` integer. Use `null` for a missing key component.

| Left | Right | Recommendation |
| --- | --- | --- |
| A/17, count 9 | A/18, count 11 | Acquire comparable observations. |
| A/17, count 9 | B/17, count 11 | Acquire comparable observations. |
| A/17, count 9 | A/?, count 11 | Request the missing key. |
| A/17, count 9 | A/17, count 11 | Investigate the discrepancy. |
| A/17, count 9 | A/17, count 9 | Report agreement for this snapshot. |

The first node checks for missing key components before comparing the pairs. Only equal keys lead to the count comparison. A mismatch alone cannot establish why the counts differ.

## How a model contributes

1. Present a controlled problem and record the apprentice's observable choices.
2. Have the master identify the first unsupported decision and propose an alternative check. Record when that check would be unnecessary or misleading.
3. Extract an explicit procedure. Link its evidence, test the branches, and reject shortcuts that depend on the original answer.
4. Evaluate the procedure on new examples before enabling it. Track its revision, cost and regressions so the runtime can roll back a change.

## Encoding choices still open

Begin with named operations and explicit references. Repeated subgraphs could share a versioned definition. A learned representation could later rank likely procedures for a given situation. The symbolic record would still support inspection and replay of the chosen actions.

A 12,288 × 12,288 RGB8 layout has 432 MiB of raw capacity. That is a possible storage budget. A square image by itself establishes neither compression nor transfer. Measure total bytes including dictionaries, model-specific decoders and updates. A compact reference only works when the receiver has a compatible definition.

Closed teachers can contribute observable decisions, critiques and examples. Deeper model integrations depend on the interfaces available. This draft makes no claim to recover private weights or an exact internal reasoning process.
