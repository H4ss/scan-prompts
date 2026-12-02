---
id: 2026-12-02-01
date: 2026-12-02
version: 1
contract: "0.2"
target: opencode-build
tickets: []
status: ready
supersedes: null
---

# Closing: the lynceus comparison checked finding by finding, the progress folder, the test protocol

## Goal
This part is closed today. The maintainer is away after it and a colleague takes over. No scan and no long run in this prompt: the work is one change to the comparison check, one small loss repaired, and the documents that let someone who did not follow continue.

## Inputs
The development branch of both repositories, the comparison script and its precomputed result, `anduril/facts.py`, the unit `triage-rank`, the reports under `reports/`.

## Steps

### C1. The comparison check, for every finding, without one session holding everything
The check of the precomputed comparison fails on the main model: one session is asked to cross every finding of ours with every finding of lynceus, and its reasoning uses the whole output budget before the first tool call. The ranking had the same shape of problem and the same remedy applies.

- **Every finding is checked, on both sides.** Python cuts the work; no finding is left out.
- For each finding of ours, Python selects the lynceus candidates worth reading: those the script already paired with it, plus the nearest others (same family, same file or a neighbouring file), a handful at most. One fresh sub-agent per finding receives its finding and its candidates only, and writes one file: for each candidate, `same vulnerability`, `related, not the same`, or `unrelated`, with one line of reason. Python checks the file when it is written, as for the ranking; batches cut by Python.
- The other side is Python alone: every lynceus finding that no finding of ours kept as `same vulnerability` is listed as not covered, with the furthest point it reached in our run. A lynceus finding that was a candidate of nobody is listed too: nothing disappears because it was never shown to an agent.
- Python assembles the checked comparison and counts where the agents disagree with the script.
- Proof: unit tests, then three findings. No full comparison is run today; the first full use is step 4 of the protocol below.

### C2. The owner hint, in Python
The route phase is gone and the HTML report lost its owner line. Rebuild it without a model: the owners file of the repository first, the most frequent committer of the file otherwise. Test on a small tree.

### C3. Folder `progress/` (versioned, the maintainer commits it)
Short files, tables first, ids and values only, no text of a finding, no name or path of a target:
- `progress/STATE.md`: what is merged; every setting with its default and the value used in the last runs; the shape of the triage today, one line per step with who does it (model or Python);
- `progress/RESULTS.md`: per target, one table: findings, confirmed, coverage of lynceus, pairs at the same level / under / above for v2, v3 and v4, the lynceus criticals one by one. Under it, the three measures of the last night as they came out, or `not done`: whether the better score is real or inflation; the agreement between two rankings of the same findings, alone and with a vote of three; the run on the fourth target;
- `progress/OPEN.md`: what is not done or not proved, most important first, one line each with the reason it matters;
- `progress/RECAP.md`: the material for a summary mail, one page: where we started, what changed, what the numbers say, what remains, what a decision is needed on. Plain sentences, no claim that a table of `RESULTS.md` does not hold.

### C4. `ranking-test-protocol.md` (versioned, one page)
For a colleague who did not follow. The steps below, each with its exact command and the line to read in its output:
1. three findings through the ranking unit before any run: three valid files;
2. a full run with the file transport and ranking v4; the lynceus report of the target is not opened before the triage has ended;
3. end check: every confirmed finding has a valid ranking file, otherwise the run is failed;
4. the comparison with lynceus, then its check finding by finding (C1); two numbers read apart: coverage, and ranking;
5. inflation check: the levels of our findings without a pair. If nearly all of them sit at the top, the ranking score means nothing;
6. every lynceus critical, one by one: found or not, our level, the fact that holds it;
7. duration and tokens per step.
Stop at the first step that fails. A condition is met or failed, never "almost".

## Constraints
- No scan, no end-to-end run, no change to the definitions of v4, the tree, the tables or the challenge.
- A number written in `progress/` comes from a file under `reports/`, with its path next to it. A number that cannot be traced is not written.
- What was not measured is written `not done`, never guessed.
- Nothing of lynceus reaches a scan agent, a verifier or a ranker. The sub-agents of C1 are comparison agents: they run after the triage, never inside it.
- One commit per step, subject `closing <step>: <what>`.

## Stop conditions
Stop and ask the maintainer when: a number of `RESULTS.md` differs between two reports and the cause is not found; the three-finding proof of C1 fails.

## Report
```
C1: candidates per finding <max> ; three-finding proof <n / 3> ; lynceus findings shown to no agent are listed <yes>
C2: owner hint from <owners file | committer>, tests <passed/total>
C3: files written <list> ; measures of the last night: inflation <result | not done>, noise and vote <result | not done>, fourth target <result | not done>
C4: protocol written, <n> lines, every step with its command
OPEN, first three: <one line each>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
