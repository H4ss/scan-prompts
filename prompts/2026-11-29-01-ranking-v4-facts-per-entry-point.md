---
id: 2026-11-29-01
date: 2026-11-29
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: draft
supersedes: null
---

# Ranking v4: the tree of v3 fed with facts stated per entry point, with lynceus' definitions; judged on pairs by a replay of the ranking phase alone

Maintainer lines (filled when pasting):
```
SCANNER BRANCH: <branch that holds ranking v3 and the single-session triage>
TARGET A: <target used to tune> ; TRIAGES A: <every finished triage of the target: runs and replays> ; LYNCEUS REPORT A: <path> ; LYNCEUS FULL REPORT A: <report with every level, or none>
TARGET B: <target used to check> ; TRIAGES B: <same> ; LYNCEUS REPORT B: <path> ; LYNCEUS FULL REPORT B: <path, or none>
RANKING REPLAYS: <go | wait>
```

## Goal
The measures are read. Three conclusions, decided:

1. **The lynceus reports used so far hold its two highest levels only.** On a pair, "same level as lynceus" therefore means "we also say HIGH", and a finding of ours rated too high cannot be seen with these reports.
2. **The formula is no longer tuned.** Every variant simulated moves fewer pairs than the number of findings whose severity changes between two triages of the same findings. The tree of v3 is kept as it is.
3. **What differs is the facts.** Who can reach the code, which preconditions count, what is called a chain: our rankers state them with our own definitions and for one place of the finding. lynceus states them for each entry point, with its definitions.

The rule of the maintainer, which replaces every earlier target:

- A finding of ours paired with lynceus findings, one for one or one for several, must not be rated under the highest lynceus level of its pair. lynceus is the reference; it is not challenged here.
- Where the two tools follow different conventions (a message consumer: who can reach it?), lynceus' convention is taken.
- Our findings without a pair are free: they may go up or down. What is wanted for them is a clear order of how well each one is proved, to find the false positives.

So ranking `v4` is the tree of v3 with facts stated the way lynceus states them. The number that judges it: **under-rated pairs**, pairs where our level is under the highest lynceus level of the pair.

No scan and no full triage in this prompt. The ranking phase alone runs again, on confirmed findings that are already stored. Argue with evidence where you disagree.

## Inputs
Branch `feat/ranking-v3` of both repositories, `docs/ranking-v3-facts.md`, `docs/ranking-v3-measures.md` and its analysis scripts, the pairs files, the triage files of the triages named above, the lynceus reports and lynceus' hunt prompt (read-only), the triage skill, the replay command and the launcher, `reports/triage-single-session/REPORT.md`.

## Steps

## Part 0 — where results live

### H1. One folder, outside version control
Every output of this prompt that holds ids, titles or files of findings goes under `reports/ranking-v4/`. By convention of the maintainer, `reports/` is not versioned: check it (`git check-ignore`). If it is tracked, add `reports/ranking-v4/` to the ignore file in the commit of H1 and say so. Nothing under it is committed.

Versioned, in `docs/ranking-v4.md`: definitions, decision tables and counts only.

### H2. The hand-check files
Move the two hand-check files there, as `reports/ranking-v4/handcheck/covers.json` and `reports/ranking-v4/handcheck/mention-only.json`: the one left in the temporary directory (rebuild it with the same seed if it is gone), and the one written under `docs/` (out of the index, kept on disk). Print the two paths. The maintainer fills them; do not wait for them.

## Part 1 — numbers closed, and a prediction (Python, read-only, no model call)

Write the tables in `docs/ranking-v4.md`.

### A1. One population of pairs
Fix the definition and use it in every table of this prompt: a pair is one anduril finding of one triage, with the lynceus findings it covers by `same place` or `covers`. Give the number of pairs per triage, and the number of distinct findings behind them for the target (same file, same category, overlapping lines). Then explain, with the corrected tables, the two points of the measures report that do not add up:
- the level table whose rows do not sum to its number of pairs;
- the lynceus findings of the top two levels counted as covered in one section, and the number left when the uncovered ones are subtracted from the total in another.

### A2. The pairs that lynceus rates critical
Each of them: our level under v2 and v3, the line of the tree where it stopped, the factor that lowered it. The measures report gives such pairs and no CRITICAL of ours: say which of the two statements was wrong.

### A3. Preconditions by kind, read again
With reports that hold the two highest levels only, "kinds of preconditions that lynceus rates lower" cannot be read from the pairs. Say what that table compared. If a full report is given, redo it on every level.

### A4. Prediction: what each factor can free
For every pair under-rated by v3, recompute v3 after replacing, in turn and together:
- our reach by lynceus' own value for the entry point (the most exposed of the lynceus findings of the pair);
- our counted preconditions by the preconditions lynceus stored.

For the pairs still under-rated with both: neutralise chaining, then impact, to see which of the two holds them.

One table, pairs freed by: reach alone; preconditions alone; both needed; chaining needed as well; impact needed as well. It is the upper bound of what K1 to K4 can bring, written before the build.

### A5. With a full report (if one is given)
Pairs against every lynceus level, under v2 and v3: the table of our level against theirs, and the pairs where we are above. It is the first measure of over-rating.

## Part 2 — build: `stages.triage.ranking: v4`

Branch `feat/ranking-v4` from `feat/ranking-v3`, in each repository, each in its own worktree. One commit per ticket, subject `ranking-v4 <ticket>: <what>`. Changes to the triage skill are limited to the ranking phase; quote every sentence added or changed.

### K1. Reach: per entry point, with lynceus' definitions
- The ranker lists the entry points through which the vulnerability is triggered: `entry_points`, eight at most, each with `file`, `handler` (the route, queue, job or function as named in the code), `kind`, `who_can_reach`, and `auth_evidence` (file and line of the check, or of the place where a check is missing).
- The values of `kind` and `who_can_reach` and their definitions are those lynceus uses for its own entry points, copied from its hunt prompt, not rewritten. Quote them in `docs/ranking-v4.md`.
- Entry points that are not a web route (message consumer, scheduled job, file import): rated as lynceus rates them. If its prompt does not say, take the value its stored findings show most often for that kind, and write the table kind against value.
- Python: the reach of each entry point comes from `who_can_reach` by the mapping of v3; **the reach of the finding is that of its most exposed entry point**, and the trace names it. lynceus reports one finding per entry point and we compare with the highest of them: this is the same rule on our side.
- One entry point, one value inside a triage: Python gathers every entry point stated by the rankers in `entry_points.json` (key: file and handler). An entry point stated with two values by two findings is a conflict: counted, listed, resolved by the most frequent value, the more exposed on a tie; the findings are computed with the resolved value.

### K2. Preconditions: only the strong ones lower
The tree lowers a finding under HIGH for strong preconditions only, and names them: privileged access, a configuration that is not the default, a chain. The others commonly hold and leave the finding at HIGH. v3 counts them all alike.

- Privileged access is already the reach; the chain is K3. What is left is configuration.
- A `[config]` precondition carries `default: yes | no | unknown`, with evidence (the setting in the configuration kept in the repository, or the default of the framework).

| stated | effect |
|---|---|
| `default: yes` | not a precondition: Python drops it, the trace says so |
| `default: no` | strong: lowers as the tree says |
| `default: unknown` | not strong; `confidence_missing` gets `configuration not shown` |
| `[victim]`, `[race]`, `[knowledge]`, `[other]` | common: never lowers under HIGH, still prevents CRITICAL |

- Two things are no longer written as preconditions: the access level already given by the reach, and a state of the application that holds in normal operation. In the measure judged by reading they were most of the `other` kind.

### K3. Chain: only with a second vulnerability that is named
The share of findings with a `[chain]` precondition differs widely between two triages of the same target: it is not a fact yet. A `[chain]` precondition names the other vulnerability: the id of another finding of the triage, or one line with its file. Without a name, Python does not read it as a chain: it counts as common and the trace says so. The chaining factor comes from named chains only.

### K4. Impact: the mapping moves only on evidence
The skill is not changed for impact. The mapping changes only if A4 shows pairs held by impact, and then only by the variant already simulated in the measures that frees them without rating any pair above lynceus on TARGET A. Otherwise it stays; say which case applies.

### K5. Python and tests
- Setting `stages.triage.ranking: v2 | v3 | v4`, default unchanged. v2 and v3 keep their code path: the stored triage files give exactly the statistics they gave before.
- v4 calls the tree of v3. One function builds the four factors from the facts of K1 to K4; the tree is not duplicated.
- A finding that holds the old facts only is computed as v3 computes it, marked `facts: old` in the trace, and counted.
- Confidence as in v3, with the new missing proofs: an entry point without authentication evidence, a configuration not shown, a chain not named. Confidence never changes the severity.
- New outputs: `entry_points`, `reach_from` (the entry point that gave the reach).
- Tests, without a model: each side of every rule of K1 to K3; the most exposed entry point wins; a conflict is resolved the same way whatever the order; property test over every combination of facts: a common precondition never gives a level under HIGH by itself, CRITICAL only at the top of the tree, confidence never changes a severity.

### K6. Comparison tool (scheduler repository)
- `covers`, for findings that hold `entry_points`: same family, and the entry point of the lynceus finding (file and handler) is one of ours. The old rule stays for findings with the old facts. Count the pairs that change class.
- Per triage, three lists: paired (our level, their highest level, our confidence); `mention only`; without pair, ordered by level then confidence, with `confidence_missing`. The third list is the one to read to find false positives.
- With a full report: pairs against every level, and among our findings without a pair in the top two levels, those lynceus holds at a lower level.

## Part 3 — the measure (only if `RANKING REPLAYS: go`, scheduler free)

### M1. Prediction, written before the start
Duration, from the time of the ranking phase per confirmed finding in the single-session report. Under-rated pairs expected, from A4.

### M2. The ranking phase alone, on stored findings
- Input: the confirmed findings of the triages named, with what their verifier wrote. Verdicts are not judged again. If the replay command cannot start at a phase, add `--from-phase ranking`: it reads the phase outputs and verdict files where they exist, and builds the same inputs from the triage file for older triages. Source triages are read-only (checksum before and after); outputs go to new directories.
- Same model and settings as the single-session triage, 16 sub-agents, `ranking: v4`.
- **The rankers never receive anything from lynceus about the target**: no report, no pair, no level. Only the definitions of K1 to K3 enter the skill.

| pass | findings | it gives |
|---|---|---|
| `A-1` | confirmed findings of every triage of TARGET A | the pairs under v4 |
| `A-2` | the confirmed findings of the single-session triage of TARGET A, a second time | same input ranked twice: stability of the facts |
| `B` | confirmed findings of every triage of TARGET B, once, last | the check |

- One round of correction is allowed on TARGET A after `A-1`: read the pairs still under-rated, change a sentence or a mapping value, then rank again those pairs and a fixed sample of 30 findings without pair. Every change is listed with the number of pairs it moved and what it did to the sample. Nothing changes after `B` has started.
- Through the launcher, detached, one pass at a time, time limit of twice the prediction. No artificial load on the gateway.

### M3. Report `reports/ranking-v4/REPORT.md`, generated by a script
1. **Pairs**, per target, v2, v3 and v4 side by side: number of pairs; same level; under-rated by one level, by two or more; above. Then the same for `same place` alone.
2. **Each pair still under-rated under v4**, in a local list: the factor that holds it, the fact stated with the reference of its evidence, and lynceus' value for that factor where it is stored.
3. **The pairs lynceus rates critical**: our level under v4.
4. **Facts against lynceus, v3 then v4**: reach agreement on the pairs; agreement on the number of preconditions; share of findings with a chain, per triage; conflicts between entry points, and how they were resolved.
5. **Stability**: `A-1` against `A-2` on the same input (same reach, same preconditions, same chain, same severity); and the same finding confirmed by two triages, v3 against v4.
6. **The other side**: findings without a pair by level and confidence, v3 against v4; those that rise to HIGH or CRITICAL under v4, by family. With a full report: the pairs where we are above lynceus.
7. **Coverage restated** with `covers` by entry point: pairs that changed class, `mention only` left, coverage of the top two lynceus levels.
8. **Cost** of the ranking phase per finding, duration and tokens, v3 facts against v4 facts.

### Verdict
v4 is proposed as the default if, on both targets:
- no pair that lynceus rates critical is rated lower;
- under-rated pairs are fewer than under v3, and under one pair in ten;
- two triages of the same finding agree on its severity at least as often as under v3;
- every pair still under-rated is listed with its cause.

Otherwise say which condition failed, with the numbers. The default does not change until the maintainer has read the report.

## Constraints
- The tree of v3 is not changed and no threshold is tuned. The work is on the facts and on their mapping.
- No scan, no verification phase, no change to the verifier instructions, the vote count or the challenge.
- lynceus, its reports and its prompt are read-only. Its definitions are copied into the skill and the doc of this repository, nowhere else.
- A rule may never use the fact that a finding has a pair: ranking runs without lynceus.
- TARGET B is ranked once and reported as it comes.
- A running scan or replay that is not part of this work is not touched.
- Everything under `reports/` stays on this machine and out of version control.

## Stop conditions
Stop and ask the maintainer when: `RANKING REPLAYS` is `wait` (do Parts 0 to 2, then report); A4 shows that most under-rated pairs stay under-rated even with lynceus' own reach and preconditions (report before building: the gap is then not in these facts); the ranking phase cannot run alone because it needs something of the verification that was not stored; lynceus' prompt does not say who can reach each kind of entry point and its stored findings show no steady value per kind; `reports/` is versioned and cannot be ignored without touching files that are not part of this work.

## Report
Before the measure:
```
H: reports/ versioned <yes | no> ; hand-check files <two paths>, filled <yes | no>
A1: pairs per triage <n each> ; distinct findings <n per target> ; the two sums explained <one line each>
A2: pairs with a lynceus critical <n> ; our level v2 / v3 <list> ; held by <factor>
A3: the table compared <what>
A4: under-rated under v3 <n / N> ; freed by reach alone <n>, preconditions alone <n>, both <n>, chaining as well <n>, impact as well <n>
A5: full report <given | none> ; pairs where we are above <n / N>
K1: values of kind <list> ; values of who_can_reach <list> ; entry points that are not a web route rated <table> ; sentences changed <quotes>
K2: sentences changed <quotes>
K3: sentences changed <quotes>
K4: impact mapping <unchanged | changed: value, pairs freed>
K5: tests <passed/total> ; v2 and v3 unchanged <proof>
K6: covers by entry point <built> ; lists <path>
PREDICTION: duration <n per pass> ; under-rated pairs expected <n / N>
```
After the measure:
```
PAIRS A: v2 / v3 / v4: same <n / N each> ; under-rated by 1 <n each>, by 2 or more <n each> ; above <n each>
PAIRS B: <same line>
CRITICAL FOR LYNCEUS: <n pairs> ; our level under v4 <list>
STILL UNDER-RATED: held by reach <n>, preconditions <n>, chaining <n>, impact <n>
FACTS: reach agreement v3 -> v4 <n / N -> n / N> ; preconditions <same> ; chain share per triage <n / N each> ; entry point conflicts <n>
STABILITY: same input twice, same severity <n / N> ; two triages, same severity v3 <n / N>, v4 <n / N>
WITHOUT PAIR: HIGH and above v3 <n / N>, v4 <n / N> ; by confidence <high n, medium n, low n>
COVERAGE: pairs that changed class <n> ; mention only left <n> ; top two lynceus levels covered <n / N per target>
COST: ranking phase per finding v3 <duration, tokens>, v4 <duration, tokens>
CORRECTION ROUND: <changes with the number each moved, or none>
VERDICT: v4 <proposed as default | not, condition failed>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
