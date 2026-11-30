---
id: 2026-12-01-01
date: 2026-12-01
version: 2
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Triage: every fact is a file written by the agent that states it, checked by Python when it is written

Maintainer lines (filled when pasting):
```
RUN C: <the finished end-to-end run of TARGET C, with its verdict files and its ranking output>
NIGHT: <go | wait>
```

## Goal
Ranking v4 gives better levels than v2 and v3 on two targets. What costs days is not the ranking: it is the way a fact travels from the agent that states it to the file Python reads.

Today, in the ranking phase:
1. the coordinator copies the ranking prompt from the skill and pastes the finding into it;
2. the sub-agent answers with a block of labelled text;
3. the coordinator reads the block and copies the values into a JSON file, in a shape it chooses;
4. the coordinator, or Python when the coordinator was cut, writes the final file.

Steps 1, 3 and 4 are clerical work done by a model. Each failure of the last days sits there: fields dropped, a file shape Python did not expect, ids written two ways, two ways to build the final file that do not give the same result. And nothing fails before the end of a run.

The rule this prompt installs, for the ranking phase first:

- **A model judges. Python carries.** The agent that states a fact writes it itself, once, into one file per finding with a fixed shape.
- **Python checks the file when it is written**, and the agent that wrote it sees the errors and corrects them at once.
- **Python is the only one that assembles**, always, whether the coordinator finished or not.
- **The coordinator passes an id and nothing else.**
- **Every long run is preceded by the same run on three findings.**

No scan is run. TARGET C is not run again end to end: its confirmed findings and their verdicts are on disk, and the ranking phase alone is run on them. The old path stays available behind a setting, so that everything here can be switched off.

Argue with evidence where you disagree.

## Inputs
The triage skill and its `_lib` scripts, the pipeline code that launches the triage unit, assembles the triage file, applies the ranking, the challenge and the gate, `anduril/ranking.py`, the directory of `RUN C`, the comparison tool, the lynceus report of TARGET C (already opened; the rule that nothing of lynceus reaches an agent stands).

## Steps

### Part 0 — what is still owed on TARGET C (Python only, before anything else)
For each pair of TARGET C still under-rated under v4, one row, ids and values only in the versioned doc: family, our level and lynceus', then our four facts next to lynceus' (who can reach the most exposed entry point, strong preconditions, level of impact, chain), and the one that lowers. The same row for the lynceus critical that we cover. For the findings whose level of impact says the attacker gains nothing while lynceus rates them in its top two levels: the family, and the evidence line rewritten in general terms. One cause per pair from the closed list of `2026-11-29-03`; "the tree" is not a cause.

### Part 1 — facts (read-only) in `docs/triage-transport.md`
a. **The path of a fact today**, for phases 2, 3 and 4: who writes what, in which file, in which shape, and every place where a model copies a value from one place to another. One table, one row per copy.
b. **What a sub-agent can do** in this runtime: run a command, write a file, both, neither. Shown by a three-line test, not from memory.
c. **Who reads each field** the ranker writes today: for each field of the output block, the Python code or the later phase that reads it under `ranking: v4`, or `nobody`.
d. **What phases 5 and 6 do**, and whether anything in them needs a model.
e. **Ids**: every place where a finding id is written, and by whom. Where two spellings of the same id exist.
f. **Markup of the skill**: the example of the ranking output is displayed outside its block, and the merge section inside a code block. List every fence of the triage skill that does not close where it should.

### Part 2 — the contract, in Python: module `anduril/facts.py` and its command
One place that knows the shape of the ranking facts. Nothing else describes that shape: the skill and the tests read it from there.

- **`canonical_id(text)`**: one function for finding ids, used by the merge of the scan, the verdict files, the ranking files and the assembly. Two spellings of one id are the same id. Test with every spelling found in e.
- **Schema of one ranking file** `<run>/out/triage/ranking/<id>.json` under v4: the id; `entry_points` (one to eight, each with file, handler, kind, who_can_reach, auth_evidence); `preconditions` (tag, text, `default` for a `[config]`, the named vulnerability for a `[chain]`); `impact_level` and `impact_evidence`; and the fields that Part 1c shows are read by Python under v4. A field that nobody reads is not asked. Values come from closed lists held in this module.
- **`facts brief <id>`** prints the whole instruction for one finding: what to state, the definitions, the finding with its verdict and its evidence from phase 3, the path of the file to write, one filled example, and the command to run when the file is written. The definitions are those of the frozen skill, word for word; they move, they are not rewritten. The agent no longer computes a level by a table: under v4 Python does it.
- **`facts check <id>`** reads the file and prints `OK` or one line per error, written for the agent that has to correct it (the field, what was found, what is accepted). It checks the shape, the closed values, and the references:
  - `error`: the file of an entry point or of an evidence does not exist in the repository; a line is beyond the end of the file; the id is not a confirmed finding of this triage;
  - `warning`, kept in the file under `checks` and counted, never blocking: the handler named is not found in the file named.
  This reads the code only to check what an agent cited. It finds nothing by itself.
- **`facts status`** prints, for the confirmed findings of the triage: valid, invalid with the errors, missing. Exit code non-zero while one is not valid.
- **`facts assemble`** builds the ranking part of the final file from the ranking files alone. A confirmed finding without a valid file is listed and the assembly says so in its last line.
- If Part 1b shows that a sub-agent cannot run a command: `facts brief` writes one brief file per finding beforehand, the sub-agent reads it and writes its file, and the coordinator runs `facts status` after each batch. Say which variant is built.
- Tests without a model: the schema on each side of every rule; each error message; ids; `assemble` on the ranking output of `RUN C` converted to files gives exactly the facts and the levels already reported for TARGET C.

### Part 3 — the ranking phase as its own small skill and its own unit
- Skill `triage-rank`, short enough to be read in one screen:
  1. run `facts status`; for each finding not valid, start one sub-agent, in batches, with this prompt and nothing else: the id, and "run `facts brief <id>`, do what it says";
  2. after each batch run `facts status`; start once more the sub-agents of the findings still not valid;
  3. stop. The coordinator writes no fact and no JSON.
- The sub-agent ends when `facts check <id>` prints `OK`, or after three corrections, and answers with one line: the id and `OK` or the remaining errors.
- The pipeline starts this unit after the verification, as it starts the other units. It needs only the verdict files: started on the directory of a finished triage, it ranks that triage. This replaces the replay from the ranking phase.
- After the unit, Python: `facts assemble`, the severity of the active ranking, the challenge, the gate. The gate of the new facts reads the ranking files.
- Phases 5 and 6: Python where Part 1d shows no model is needed; otherwise they stay as they are, started after the assembly. Say which.
- Setting `stages.triage.transport: legacy | files`, default `legacy`. With `legacy`, nothing of today's path changes. The ranking prompt of the old skill is left as it is, apart from the fences of Part 1f.

### Part 4 — the proof, in three steps, each one gated
Only if `NIGHT: go`. Through the launcher, detached, `transport: files`, `ranking: v4`, on `RUN C`'s verdicts, outputs in new directories, source read-only (checksum before and after).

| step | what runs | gate to go on |
|---|---|---|
| P1 | no model: the tests, and `assemble` on the converted output of `RUN C` | same facts and same levels as already reported |
| P2 | the unit on three confirmed findings of TARGET C | three valid files, written by the sub-agents themselves; the coordinator wrote none |
| P3 | the unit on every confirmed finding of TARGET C | at least nine in ten valid at the first status, all accounted for at the end |

After P3, in `reports/triage-transport/REPORT.md`:
1. valid at the first status, after the second round, never valid; errors by kind; warnings by kind;
2. sub-agents started, duration, tokens, against the ranking phase of `RUN C`;
3. **the same findings ranked twice** (the ranking of `RUN C` and this one): for each fact, how often the two agree; how often the level agrees. It is the measure of stability that was never obtained;
4. the pairs of TARGET C under this ranking: same, under by one, by two or more, above, next to the table of Part 0; the lynceus criticals one by one;
5. reach by kind of entry point, ours against lynceus: the check of the sentence "the one who controls what enters".

### Part 5 — the same rule for the verification phase (only if P3 passed)
Today the verifier answers with a block, and the coordinator counts the votes and writes the verdict. Counting is arithmetic.
- Each verifier writes `<run>/out/triage/votes/<id>.<k>.json` with the same pattern: brief from Python, check when written.
- Python tallies: majority, confidence, reasons, the verdict file. The coordinator of the verification passes ids.
- Proof: tests on stored verdicts; then ten candidates of TARGET C verified through the new path. No full verification is run tonight.
Behind the same setting.

## Constraints
- No scan. No end-to-end run. The only model calls are those of Part 4 and the ten candidates of Part 5.
- The definitions of v4, the tree, the tables and the challenge are not changed. What moves is where the instruction lives and how the answer is written.
- **The texts that make an agent reason are never rewritten or summarised**: the procedure and the exclusion rules of the verifier, the definitions of the ranker. They are moved word for word. For each text moved, show a diff that proves it is identical.
- For the ranker, list each step of the old prompt that is removed, with the reason. A step that serves the reasoning, and not only the filling of a field, is kept: say which ones were kept for that reason.
- In doubt, keep the text.
- With `transport: legacy` every test that passed still passes and a triage behaves as before.
- Nothing of lynceus reaches an agent. `facts check` never reads a lynceus file.
- A gate that fails ends the night there: report, do not work around it, do not start the next step.
- A summary never says that something works before the command that proves it has been run and its output quoted.
- One commit per part, subject `triage-transport <part>: <what>`. Work on a branch `feat/triage-transport` of each repository concerned.
- Everything under `reports/` stays on this machine and out of version control.

## Stop conditions
Stop and ask the maintainer when: a sub-agent can neither run a command nor write a file; a field that Python reads under v4 cannot be stated in a file with closed values; a gate of Part 4 fails; the pipeline cannot start a second unit on a triage without changing how the scan units are started.

## Report
After Parts 0 to 3:
```
PART 0: still under-rated on C, by cause <cause: n> ; lynceus critical we cover: held by <fact, ours against theirs> ; "no gain" against lynceus' top levels <n>, families <list>
1a: places where a model copies a value <n>, by phase <list>
1b: a sub-agent can <run a command | write a file | both | neither>, shown by <test>
1c: fields of the ranking output <n> ; read by Python under v4 <list> ; read by nobody <list>
1d: phases 5 and 6 need a model <yes, for what | no>
1e: spellings of one id <list>, written by <who>
1f: fences repaired <n>
PART 2: variant built <command | brief files> ; tests <passed/total>
TEXTS MOVED: <text: identical, proved by diff> ; ranker steps removed <step: reason> ; kept for the reasoning <list>
PART 3: skill triage-rank <lines> ; setting <name>, default legacy ; legacy unchanged <proof>
```
After Parts 4 and 5:
```
P1: <passed | failed, difference>
P2: valid <n / 3> ; files written by <sub-agents | coordinator>
P3: confirmed <n> ; valid at first status <n> ; after second round <n> ; never valid <n> ; errors by kind <list> ; warnings by kind <list>
    sub-agents <n> ; duration <min> ; tokens <n> ; against the ranking phase of RUN C <duration, tokens>
STABILITY: same value in both rankings: who_can_reach <n / N>, impact_level <n / N>, strong preconditions <n / N>, chain <n / N> ; same level <n / N>
PAIRS C: this ranking against the one of RUN C: same <n / n> ; under by 1 <n / n>, by 2 or more <n / n> ; above <n / n>
    one line per lynceus critical: <id> ; <class> ; ours <level> ; held by <cause>
REACH BY KIND: <table, ours against lynceus>
PART 5: <built and proved on ten candidates: n valid | not started, because>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
