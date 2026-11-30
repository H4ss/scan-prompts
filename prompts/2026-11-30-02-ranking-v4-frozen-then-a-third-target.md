---
id: 2026-11-30-02
date: 2026-11-30
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Ranking v4: three corrections, a freeze, then a full run on a third target compared with lynceus

Maintainer lines (filled when pasting):
```
TARGET C: <a target never scanned by anduril> ; LYNCEUS REPORT C: <path> ; LYNCEUS FULL REPORT C: <report with every level, or none>
CHALLENGE EFFECT: <confidence | level>
```

## Goal
On the one pass that is valid, v4 agrees with lynceus more often than v3 and rates no pair above lynceus. The pairs still under-rated come from two causes that are ours, and both are corrected here. Then v4 is frozen and judged on a target that neither tool's comparison has touched: TARGET A and TARGET B served to build v4, so their numbers flatter it.

The replays are over. The pass on TARGET B is not run again; TARGET C takes its place as the check.

Keep in mind what the comparison is for: lynceus calibrates, it is not part of the product. The run on TARGET C is a normal anduril run. lynceus' report is opened only after it.

## Inputs
Those of the earlier ranking-v4 prompts, the commits of the corrections already made (challenge with the active ranking, the check of the new facts), the stored outputs of the valid pass on TARGET A.

## Steps

### Part 1 — three corrections (no pass; model calls only where said)

**X1. Who can reach an entry point: the one who controls the data, not the one who runs the code.**
For entry points that are not a web route (file import, command-line function, scheduled job), the rankers answered "who runs this code" and lynceus answers "who controls what enters it": the author of the imported file, anyone who can write to the repository or to the queue, the service that schedules the job. This is lynceus' convention and K1 asked for it.
- One sentence in the skill, next to `who_can_reach` in the output format, with one example per kind of non-web entry point, written in general terms. Quote it.
- No rule in Python maps a kind to a value. The ranker states the value with its evidence.

**X2. The most exposed entry point really wins.**
Two of the findings examined hold an entry point with an exposed value and were still computed with the least exposed one. Check how the order of exposure is computed: it must be an explicit ordered list of the values, never a comparison of strings. Test: for every pair of values, the more exposed one wins whatever the order in the list of entry points. Then recompute the stored facts of the valid pass and say how many levels changed.

**X3. A challenge that did not run lowers nothing.**
The one finding that reached the top of the tree was lowered because its challenge did not run, which the code read as a refutation.
- `not run` (failed unit, time limit, no answer): the level is kept, `confidence_missing` gets `challenge not run`.
- Among the findings counted as refuted in the valid pass: how many were really refuted with an argument, how many did not run.
- For the real refutations, the effect follows the maintainer line `CHALLENGE EFFECT`:
  - `confidence`: the level given by the tree is kept, confidence becomes `low`, `confidence_missing` gets `challenge refuted: <factor>`, and the report shows the finding as "to verify";
  - `level`: one level lower, as today.
  Reason for the question: most of the findings our challenge refuted are findings that lynceus proved with a proof of concept. Build the two behaviours behind one setting, with tests for both.

**X4. The check of the new facts becomes a gate.**
The send-back as built marks and logs; it does not ask the ranker again. Keep the mark, and add: at the end of the ranking phase under `ranking: v4`, if more than one confirmed finding in ten lacks the new facts, the triage ends as failed, with the count in its last line. A triage that fell back on old facts must not look finished.

**X5. The valid pass, recomputed.** Python only, from the stored facts, with X2 and X3: the table of pairs v2 / v3 / v4, the causes of the pairs still under-rated, the lynceus criticals one by one, for both values of `CHALLENGE EFFECT`. The sentence of X1 cannot be checked without ranking again: it is checked on TARGET C.

### Part 2 — freeze
One commit per correction, all tests green, then a tag `ranking-v4-frozen` on the scanner branch. From here to the end of this prompt: no change to the skill, the tree, the tables or the comparison rules. A defect found during Part 3 or 4 is reported, not fixed.

### Part 3 — a normal run on TARGET C
- The lynceus report of TARGET C is not opened, listed or read before the triage of TARGET C has ended. Print its checksum now, and again in Part 4.
- Scan and triage as the scheduler normally runs them, through the launcher, detached. One setting differs, for this run only: `stages.triage.ranking: v4`. The default stays `v2`.
- At the end of the triage, before anything else: confirmed findings with the new facts, the number of ranker sub-agents started, the duration of each phase, tokens. If the gate of X4 failed or no sub-agent ranked: stop and report.

### Part 4 — the comparison, two questions kept apart

**Q1. What the scan found (coverage).** One row per level of lynceus: findings of lynceus; covered by `same place`, by `covers`; `mention only`; nothing. For each finding of the top two levels with nothing: the furthest point it reached (file in no zone, file not read, read and nothing reported, reported in another family, reported then not confirmed). A finding that the scan never reported is a matter of coverage and is never counted against the ranking.

**Q2. How what was found is ranked.** On the pairs, with the rule of pairs used for TARGET A:
- our level against the highest lynceus level of the pair, under v2, v3 and v4. The three are computed in Python from the same stored facts of this one triage;
- same level, under by one, under by two or more, above. With a full report, above is measured against every level;
- one cause per pair still under-rated, from the closed list of `2026-11-29-03`;
- every lynceus critical, one by one;
- reach: on the pairs, the value of our most exposed entry point against lynceus' value, by kind of entry point. It is the check of X1.

**Q3. Our findings without a pair**, by level and confidence, with the list of those at the top two levels for the maintainer to read. With a full report: how many lynceus holds at a lower level.

**Q4. Time and cost** of the whole anduril run against lynceus on TARGET C, as a ratio, if lynceus' figures are stored somewhere readable; otherwise `not stored`.

Hand check: 20 pairs `covers` and 10 `mention only` of TARGET C, fixed seed, written under `reports/ranking-v4/target-c/handcheck/`. Do not wait for them.

Report file: `reports/ranking-v4/target-c/REPORT.md`, generated by a script. Then complete the reference document `docs/ranking-reference.md` with what TARGET C shows, sections R3 to R7.

### Verdict
The four conditions of `2026-11-29-01`, on TARGET C alone, each written `met`, `failed` with its numbers, or `not measured`. Thresholds unchanged.

## Constraints
- Those of the earlier ranking-v4 prompts.
- Nothing of lynceus about a target reaches a scan agent, a verifier or a ranker.
- No value, sentence or rule changes after the tag.
- No other scan or replay is started. A running one that is not part of this work is not touched.
- Everything under `reports/` stays on this machine and out of version control. The versioned documents hold ids, families and values only.

## Stop conditions
Stop and ask the maintainer when: the maintainer line `CHALLENGE EFFECT` is not filled; X2 shows that the order of exposure was wrong in the code (report the recomputed table before the freeze); the triage of TARGET C fails the gate of X4 or ranks without sub-agents; fewer than 20 pairs exist on TARGET C.

## Report
After Parts 1 and 2:
```
X1: sentence added <quote>
X2: order of exposure computed by <how> ; wrong before <yes | no> ; levels changed on the valid pass <n>
X3: counted as refuted <n>: really refuted <n>, not run <n> ; really refuted and proved by lynceus <n / N>
X4: gate built ; tests <passed/total>
X5: pairs v2 / v3 / v4, CHALLENGE EFFECT confidence | level: same <n / N each> ; under by 1 <n each>, by 2 or more <n each> ; above <n each> ; causes <cause: n> ; lynceus criticals <one line each>
FREEZE: tag <name> on <commit>
```
After Parts 3 and 4:
```
RUN C: findings <n> ; confirmed <n> ; with the new facts <n / N> ; ranker sub-agents <n> ; duration per phase <list> ; tokens <n>
LYNCEUS REPORT C: checksum before / after <same | differs> ; opened after the triage <yes | no>
Q1 COVERAGE: per lynceus level: findings <n>, same place <n>, covers <n>, mention only <n>, nothing <n> ; top two levels with nothing, by furthest point reached <list>
Q2 PAIRS: <n>, distinct findings <n> ; v2 / v3 / v4: same <n each> ; under by 1 <n each>, by 2 or more <n each> ; above <n each>
    still under-rated, by cause <cause: n>
    one line per lynceus critical: <id> ; <class> ; ours v2 / v3 / v4 ; held by <cause | not reported by the scan | not confirmed>
    reach, ours against lynceus, by kind of entry point <table>
Q3 WITHOUT PAIR: by level and confidence <table> ; top two levels <n>, list <path> ; held lower by lynceus <n | no full report>
Q4: duration and cost against lynceus <ratio | not stored>
VERDICT on C, per condition: <met | failed, numbers | not measured>
REFERENCE: docs/ranking-reference.md, sections completed <list>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
