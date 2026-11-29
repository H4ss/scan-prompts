---
id: 2026-11-29-03
date: 2026-11-29
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Ranking v4, go for the measure: verdict on a fixed population of pairs, causes from a closed list, and what stays without lynceus

## Goal
The build is read and accepted: K1 to K5 and the impact level, as reported. Go on with K6, the replay of the ranking phase alone, the three passes, the report and the reference document, as written in `2026-11-29-01` and `2026-11-29-02`.

C1 found that the pairs still under-rated with lynceus' facts are held by something the table of the prediction did not name. That was a stop condition. The correction you committed is accepted and the build did not depend on it; the measure does, so it is handled in G2.

What this work is for, to keep in mind in every table: lynceus is the point of calibration, not a part of the product. anduril has to give the right level to the most severe findings by itself, for a fraction of the time and of the cost. The comparison is there to tell when that is true, and then it stops.

Four additions before the passes start. All of them are Python on outputs; none adds a model call.

## Inputs
Those of `2026-11-29-01` and `2026-11-29-02`, the commits of the build, `docs/ranking-v4.md`.

## Steps

### G1. The verdict is computed on a fixed population of pairs
K6 changes the rule of `covers` for findings that hold `entry_points`. A ranker that states fewer entry points then loses pairs, and a lost pair can no longer be under-rated: v4 could look better only because the population moved.

- The pairs of the verdict are those of A1: the same findings, paired by the rule used under v3. The replay ranks stored findings, so each one keeps its pairs. The columns v2, v3 and v4 of point 1 of the report, and the four conditions of the verdict, use this population. It is also the one the maintainer checks by hand.
- The population by entry point is given next to it, never instead: pairs kept, lost, gained. For the lost ones: how many were under-rated under v3, and their level under v4.
- A finding of the fixed population whose `entry_points` do not hold the entry point of its lynceus finding is counted, per pass: `entry point not stated`. It says how complete the list of the ranker is.

### G2. Why a pair is still under-rated: one cause, from a closed list
Point 2 of the report gives one cause per pair:

| cause | meaning |
|---|---|
| `impact level` | the level of impact stated keeps the finding under lynceus |
| `reach: entry point not stated` | the entry point of the lynceus finding is not in our list |
| `reach: stated less exposed` | it is in our list, with a less exposed value than lynceus' |
| `strong precondition` | a `[config]` with `default: no` |
| `named chain` | a chain that names its second vulnerability |
| `challenge refuted` | the challenge lowered the finding by one level |
| `old facts` | computed as v3, the new facts are missing |
| `other` | with one line |

- For `challenge refuted`: the level before the challenge, the factor refuted, and the proof status that lynceus stores for the pair. A challenge that refutes a factor on a finding lynceus proved is counted apart. It is the first measure of how often our challenge is wrong. The challenge itself is not changed here.
- C1 also names the way lynceus' reach was read. Say whether that reading exists only in the prediction script, or also on a path of the comparison tool. In the measure, reach is compared value against value: the values are the same on both sides since K1, and the table is in the doc.

### G3. From the level of impact to the tree: the table, shown
The values of `impact_level` are names; the tree needs an order. Print in `docs/ranking-v4.md`, and in R2 of the reference document, the table that gives for each value the line of the tree it satisfies, with the sentence of lynceus' tree that says so next to it.

A row with no sentence of lynceus behind it is marked `ours`. The measure gives the number of findings whose level depends on such a row. This table is the one place where a choice of ours could hide: it is not tuned after `A-1`.

### G4. What stays without lynceus: section R7 of the reference document
One table. Rows: the definitions in the skill, `entry_points`, the rule on preconditions, named chains, `impact_level`, confidence, the comparison tool, the pairs, the hand checks, the report of the measure. Columns: `product` or `calibration`; what reads it during a scan or a triage; what happens to it the day lynceus is no longer run.

Under the table:
- the files read by the ranking phase under `ranking: v4`, and the search of the code that shows the scanner opens no file of lynceus and imports nothing from the comparison tool;
- two numbers per target, the ones that will say when the comparison can stop:
  1. the share of lynceus' findings of the top two levels covered by our confirmed findings, per triage and for the union of the triages (from point 7 of the report);
  2. duration and cost of a whole anduril run, scan and triage, against lynceus on the same target, as a ratio. Only if lynceus' duration and cost are stored somewhere readable; if not, write `not stored` and guess nothing.

### G5. Then the passes
As written. Before `A-1` starts, print again line A6 of the first report: what the pipeline already stores about entry points, and whether the ranker picks in that list.

## Constraints
- Those of `2026-11-29-01` and `2026-11-29-02`, all of them.
- The thresholds of the verdict are not changed, whatever the prediction says. The verdict is given per condition and per target; if one fails, the maintainer decides with the list of causes.
- The correction round after `A-1` may change a sentence of the skill. It does not change the tree, the table of G3 or the challenge.
- Nothing of lynceus about the target reaches a ranker.

## Stop conditions
Stop and ask the maintainer when: the fixed population cannot be rebuilt for the findings of a replay (ids or places changed by the replay); a pass ends with more findings computed as `old facts` than with the new facts (the skill is not followed: report before the next pass).

## Report
Before the passes:
```
G1: fixed population <pairs / distinct findings, per target>
G2: the reading of lynceus' reach exists in <the prediction script only | also in ...>
G3: impact_level -> line of the tree <table, with the sentence of lynceus or `ours`>
A6: <the line of the first report>
```
After the measure, added to the report of `2026-11-29-01`:
```
POPULATION BY ENTRY POINT: kept <n>, lost <n> (under-rated under v3 <n>), gained <n>, per target ; entry point not stated <n / N per pass>
STILL UNDER-RATED, BY CAUSE: <cause: n, per target>
CHALLENGE: refuted on a finding lynceus proved <n / N>
IMPACT TABLE: rows marked ours <n> ; findings that depend on them <n>
WITHOUT LYNCEUS: R7 written ; files read by the ranking phase <list> ; top two levels of lynceus covered <per triage, union> ; duration and cost against lynceus <ratio | not stored>
VERDICT, per condition and per target: <met | failed, with the numbers>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
