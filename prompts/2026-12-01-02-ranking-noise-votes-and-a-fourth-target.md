---
id: 2026-12-01-02
date: 2026-12-01
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Ranking: is the better score real, how noisy is a ranker, then a full run on a fourth target

Maintainer lines (filled when pasting):
```
TARGET D: <a target never scanned by anduril> ; LYNCEUS REPORT D: <path, or "not on this machine">
NIGHT: <go | wait>
```

## Goal
The transport by files works: every confirmed finding of TARGET C has a valid ranking file, in minutes. Two results of that proof have to be understood before anything is concluded from them.

1. **The same findings, ranked twice, get the same level only a little more than half of the time.** So the level of a finding depends on which ranker happened to rank it. A score measured on one ranking is one draw.
2. **The second ranking agrees with lynceus much more often than the first.** Three explanations, and only one is good news:
   - the facts are stated better;
   - it is the noise of point 1, in the right direction this time;
   - the levels went up everywhere. The lynceus reports hold the top two levels only, so a ranker that rates everything high gets a good score, and "above lynceus" only sees our CRITICAL against their HIGH. Between the two rankings the instruction and the error messages changed: an agent corrected by a message that lists the accepted values may take the first one of the list.

Order of the night: the check of point 2 on stored data, then the measure of the noise and of a remedy (several rankers, Python takes the middle value), then a full run on TARGET D. The comparison of TARGET D with lynceus waits for the maintainer.

Also: the last report writes a condition of the verdict as passed while its own number is over the threshold. A condition is `met` or `failed`; there is no "almost".

## Inputs
Branch `feat/triage-transport`, `anduril/facts.py`, the skill `triage-rank`, the two rankings of TARGET C (the one of the end-to-end run, the one of the proof), the comparison tool.

## Steps

### N1. Is the better score real (Python only, stored data, first)
On the two rankings of TARGET C:
a. levels of the confirmed findings, one column per ranking, **for the findings with a pair and for those without**. If the findings without a pair went up as much as the paired ones, the score measures inflation;
b. the findings whose level differs: how many went up, how many down, and the fact that changed (who can reach, strong precondition, level of impact, chain);
c. for each fact, the table of values in the first ranking against the second;
d. in the second ranking: findings valid at the first check against findings corrected after an error; for the corrected ones, the value finally written, and how often it is the first value listed in the instruction or in the error message;
e. the lynceus critical that we cover: its facts in both rankings next to lynceus', with the evidence lines rewritten in general terms, and the one fact that holds it.

Then one line: `better score explained by <better facts | noise | inflation | not decidable>`, with the numbers.

If d shows a pull toward the first value listed: values are shown with their definition, in the order of the frozen skill, in the instruction and in every error message; an error message never suggests a value. Nothing else of the instruction changes.

### N2. How noisy is one ranker, and does a vote steady it
- Rank the confirmed findings of TARGET C five more times through the unit, one after the other, each in its own directory. With the ranking of the proof that makes six independent rankings on the same instruction (if N1 changed the messages, six new ones).
- Python, on the six:
  - for each fact and for the level: how often two rankings agree, over every pair of rankings;
  - the same after a vote of three: the six are split into two groups of three, each group gives one voted result, and the two voted results are compared;
  - the agreement with lynceus of each single ranking and of each voted result, with the levels of the findings without a pair next to it.
- The vote, in `anduril/facts.py`: for `who_can_reach` of the most exposed entry point and for `impact_level`, the middle value on the ordered scale; for the presence of a strong precondition and of a named chain, the majority. A finding whose three rankers gave three different values for a fact gets `facts not stable: <fact>` in `confidence_missing`. Evidence lines are kept from the ranker whose values are the voted ones.
- Setting `stages.triage.rank_votes: 1 | 3`, default 1. Tests without a model.

One line at the end: `rank_votes for TARGET D: <1 | 3>`, 3 if the vote clearly raises the agreement between two results, 1 otherwise. The numbers decide, not the wish.

### N3. A full run on TARGET D
- Merge `feat/triage-transport` into the development branch, tests green, defaults unchanged (`transport: legacy`, `ranking: v2`, `rank_votes: 1`).
- Before the run, the same three-finding proof as P2 on the installed sandbox of this run. If it fails, stop.
- One normal end-to-end run through the launcher, detached, with `transport: files`, `ranking: v4`, `rank_votes` as decided in N2, for this run only.
- Nothing of lynceus about TARGET D is on this machine during the run. If a report of TARGET D is found on the machine, do not open it and say so.
- At the end, without lynceus, `reports/target-d/REPORT.md`:
  - findings before triage, duplicates, confirmed, false positives;
  - ranking files: valid at the first check, after the rounds, never valid; errors by kind;
  - levels of the confirmed findings, by confidence; the list of those at the top two levels with their four facts, for the maintainer to read;
  - coverage of the code by the zones; duration and tokens per stage; ranker sub-agents started.

### N4. The comparison with lynceus, prepared, not run
One command, written and tested on TARGET C, that takes the run of TARGET D and the path of a lynceus report and writes: coverage per lynceus level with the furthest point reached by each uncovered finding of the top two levels; the pairs (same, under by one, by two or more, above) with one cause per under-rated pair; every lynceus critical one by one; our findings without a pair at the top two levels. Print the command. It is run only when the maintainer gives the path.

## Constraints
- The definitions of v4, the tree, the tables and the challenge are not changed. N1 may change the order and the wording of lists of values and of error messages, nothing else.
- No value is added to a closed list. If agents keep writing a value that has no place in a list, report it with its count.
- Rankings run one after the other, no artificial load on the gateway.
- A step that fails its gate ends the night: report, start nothing else.
- A summary never says that something works before the command that proves it has been run and its output quoted.
- Everything under `reports/` stays on this machine and out of version control.

## Stop conditions
Stop and ask the maintainer when: N1 concludes `inflation` (N2 and N3 would measure a biased instruction: report first); the three-finding proof of N3 fails; TARGET D gives fewer than ten confirmed findings.

## Report
```
N1: levels, first ranking -> second: with a pair <table> ; without a pair <table>
    changed <n / N>: up <n>, down <n> ; by fact <fact: n>
    corrected after an error <n>: first value listed chosen <n / N> ; valid at first check <n>
    lynceus critical we cover: held by <fact, ours in both rankings against theirs>
    better score explained by <better facts | noise | inflation | not decidable>
    messages changed <yes, quote | no>
N2: agreement between two single rankings: who_can_reach <x %>, impact_level <x %>, strong precondition <x %>, chain <x %>, level <x %>
    agreement between two voted results: the same five <x % each>
    agreement with lynceus: single rankings <min .. max>, voted results <both> ; levels without a pair <table>
    facts not stable <n / N> ; rank_votes for TARGET D <1 | 3>
N3: merged <commit> ; three-finding proof <n / 3> ; run D: findings <n>, confirmed <n> ; ranking files valid first check <n>, final <n> ; levels <table> ; top two levels <n>, list <path> ; coverage <x %> ; duration per stage <list> ; tokens <n>
N4: command <quote> ; tested on C <output identical to the earlier report: yes | no>
VERDICT lines: each condition <met | failed>, with its number
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
