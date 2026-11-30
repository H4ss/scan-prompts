---
id: 2026-11-30-01
date: 2026-11-30
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Ranking v4: the new facts enter the output format, proved on ten findings before any pass

## Goal
The passes ran, and the rankers wrote neither `entry_points` nor `impact_level`: the instructions of K1 to K3 and C2 sit before the scoring prompt, and the output format of the ranking phase does not ask for these fields. Every finding was computed with the old facts, so v4 gave what v3 gives. Nothing was measured.

Your diagnosis is accepted. Not accepted: running every pass again at once. The correction is first proved on ten findings, which takes minutes, and the passes are then cut to the two that answer the question.

One more point. A stop condition of `2026-11-29-03` said: a pass that ends with more findings on old facts than on new facts is reported before the next pass. The first pass was in that case and the others ran. From now on the check is made by Python, not by reading a log.

## Inputs
Those of `2026-11-29-01` to `2026-11-29-03`, the outputs of the passes already run (read-only).

## Steps

### F1. The fields are in the output format
In the skill, the section that describes the JSON written by the ranker asks for `entry_points` (with its five keys), `impact_level`, `impact_evidence`, the tags of the preconditions with `default` for `[config]`, and the named second vulnerability of a `[chain]`. The definitions stand next to the field they define, not in a preamble. One filled example of the whole object, written in general terms. Quote the section before and after.

### F2. Python refuses an output without the new facts
Under `ranking: v4`, when the output of a ranker is read: a confirmed finding without `entry_points` or without `impact_level` is sent back once to the ranker, with the name of the missing field. Still missing after that: computed as v3, marked `old facts`, counted. At the end of every ranking phase, one line in the log: findings with the new facts, sent back, left on old facts. Tests without a model.

### F3. Proof on ten findings
Ten confirmed findings of TARGET A, drawn with a fixed seed, one ranking phase. Print one row per finding: number of entry points, `who_can_reach` of the most exposed, `impact_level`, preconditions by tag, level under v3 and under v4.

Gate: the ten findings hold the new facts. If not, stop and report; no pass starts.

### F4. Three explanations, before the passes
From the logs of the passes already run, without a model call:
- why the pass on TARGET B took several times less time per finding than the passes on TARGET A, and whether every finding of B was really ranked again;
- why passes of TARGET A reached their time limit, against the prediction of M1;
- what the earlier summary checked when it said that the rankers stated the new facts.

### F5. Two passes, not six
- Pass 1: the confirmed findings of the single-session triage of TARGET A, once.
- Pass 2: TARGET B, once.
- Time limit of each: from the time measured on the passes already run, with a margin, and resumed automatically if cut.
- After pass 1, the line of F2 is printed. More than one finding in ten on old facts: stop and report, pass 2 does not start.
- The other triages of TARGET A and the second ranking of the same input are not run now. The maintainer decides after reading the report.
- The correction round of `2026-11-29-01` is kept for later as well: nothing is changed between pass 1 and pass 2.

Then the report of M3 with the additions of `2026-11-29-03`, on these two passes. The condition of the verdict on agreement between two triages is written `not measured`.

## Constraints
- Those of `2026-11-29-01` to `2026-11-29-03`.
- The tree, the table from impact level to the tree and the challenge are not changed.
- Nothing of lynceus about the target reaches a ranker.
- The outputs of the passes already run are kept, in a directory named as failed, and enter no table.

## Stop conditions
Stop and ask the maintainer when: the gate of F3 fails; pass 1 ends with more than one finding in ten on old facts; F4 shows that findings of TARGET B were not ranked again.

## Report
Before the passes:
```
F1: output format changed <quote of the fields added>
F2: tests <passed/total>
F3: findings with the new facts <n / 10> ; table <one row per finding>
F4: pass on B faster because <one line> ; every finding ranked again <yes | no> ; time limit reached because <one line> ; the earlier summary checked <what>
```
After the passes: the report of `2026-11-29-01` and the lines of `2026-11-29-03`, plus
```
NEW FACTS: pass 1 <with new facts n / N, sent back n, old facts n> ; pass 2 <same>
NOT RUN: other triages of A, second ranking of the same input
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
