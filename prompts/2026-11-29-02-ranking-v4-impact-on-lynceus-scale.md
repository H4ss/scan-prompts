---
id: 2026-11-29-02
date: 2026-11-29
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Ranking v4, answer to the prediction: continue, with impact stated on lynceus' scale (replaces K4 of 2026-11-29-01)

## Goal
The prediction of Part 1 is read. The answer is: go on with the build and the measure of `2026-11-29-01`, with K4 replaced and three points of the prediction settled first.

What the prediction shows:
- preconditions free the most pairs on one target, reach on the other: K1 and K2 are both needed;
- **impact holds more under-rated pairs than any other factor on one target, and a clear share on the other**; the one lynceus critical that we cover is held by impact as well;
- every variant of the impact mapping rates pairs above lynceus.

K4 as written leaves impact alone, so v4 could not reach those pairs. And the mapping is not the lever, for the same reason as for reach and preconditions: the fact itself is stated on another scale. Our impact values go from the first tier straight to `limited`. The tree of lynceus has a level between the two, a substantial impact, and that level is the one that keeps a finding at HIGH. A finding with a real but not total impact has no value of ours to land on.

So impact gets the treatment of K1 to K3: stated by the ranker with lynceus' definitions, computed by the same tree. Everything else of `2026-11-29-01` stands: its constraints, its measure, its verdict, its reference document.

## Inputs
Those of `2026-11-29-01`, the two commits of its Parts 0 and 1, `docs/ranking-v4.md`.

## Steps

### C1. Three points of the prediction, settled before the build (Python, no model call)
Add them to `docs/ranking-v4.md`.

a. **The pairs that stay under-rated even with lynceus' facts.** In that row reach and preconditions are those of lynceus, and chaining and impact are neutralised: only reach or preconditions can still hold these pairs. Your summary says impact or chaining decides for them. Say which is right: for each of these pairs, the line of the tree that stops it, with lynceus' values. Then recompute them with the rule of K2 applied to lynceus' stored preconditions (only a strong one lowers): how many are left.

b. **The ceiling.** Your summary counts the pairs held by impact as reachable, while K4 was left unchanged. Give two numbers per target: pairs freed by K1 to K3 alone; pairs freed with impact as well.

c. **The impact variants.** Which variants were simulated, and what "above lynceus" means for each, with reports that hold the top two levels only: our CRITICAL against their HIGH, or something else.

d. Every table of pairs gives two counts: pairs, and distinct findings behind them. The same finding counted in several triages must not look like several pieces of evidence.

### C2. K4 replaced: impact stated on lynceus' scale
- The ranker states `impact_level`. Its values are the levels of impact that the tree of lynceus names, with lynceus' definitions copied from its hunt prompt, not rewritten. Quote them in `docs/ranking-v4.md`.
- With it, `impact_evidence`: one line that says what the attacker obtains and for whom (one account, any account, the whole system), with file and line.
- Our `impact` value is still stated, unchanged. v2 and v3 read it; reports keep it.
- Python, under `ranking: v4`: the impact factor of the tree comes from `impact_level`. No mapping is tuned.
- A finding where the two values point in opposite directions (for example `impact: none` with a level above the lowest) is counted and listed; its severity follows `impact_level`, and `confidence_missing` gets `impact not coherent`.
- A finding with the old facts only keeps the mapping of v3, as for the other factors.
- Tests, without a model: each level on each side of the limits of the tree; the incoherent case; a finding without `impact_level` is computed as v3 computes it.
- Quote every sentence added to the ranking phase of the skill. Commit subject `ranking-v4 K4: impact stated on lynceus' scale`.

### C3. The guard: what impact does to findings without a pair
Stating impact on a scale with one more level can push many findings to HIGH. Three additions to the report of the measure:
1. the table of our `impact` against `impact_level`, over all findings ranked;
2. `impact_level` in pass `A-1` against pass `A-2` on the same input: how often it is the same;
3. the findings without a pair that reach HIGH or CRITICAL under v4 and would not with the impact of v3: their number by family, and their list in `reports/ranking-v4/` for the maintainer to read.

### C4. Then continue
K1, K2, K3, K5, K6, the measure and the reference document, as written in `2026-11-29-01`. In the reference document, impact gets its row in R2 and in R3 like the other factors. The lynceus critical that we cover is followed in the one-by-one table with its `impact_level` and the evidence line.

## Constraints
- Those of `2026-11-29-01`, all of them.
- The rankers receive lynceus' definitions only, never a report, a pair or a level of lynceus about the target.
- The tree is not changed. No value of the mapping is tuned to free a pair.

## Stop conditions
Stop and ask the maintainer when: C1a shows that these pairs are held by something else than reach or preconditions (the table of the prediction is then wrong: correct it first); lynceus' prompt holds no definition of its levels of impact that can be copied as it is (report what it says instead).

## Report
Added to the report before the measure:
```
C1a: still under-rated with lynceus' facts: held by reach <n>, by preconditions <n> ; left with the rule of K2 <n> ; the summary or the table was right <which>
C1b: freed by K1 to K3 alone <n / N per target> ; with impact as well <n / N per target>
C1c: impact variants simulated <list> ; "above lynceus" means <one line>
C1d: pairs <n>, distinct findings <n>, per target
C2: values of impact_level <list> ; sentences changed <quotes> ; tests <passed/total>
```
Added to the report after the measure:
```
IMPACT: our impact against impact_level <table> ; same level in both passes <n / N> ; incoherent <n>
WITHOUT PAIR, RAISED BY IMPACT: <n / N>, by family <list> ; list <path>
STILL UNDER-RATED, HELD BY IMPACT: <n per target>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
