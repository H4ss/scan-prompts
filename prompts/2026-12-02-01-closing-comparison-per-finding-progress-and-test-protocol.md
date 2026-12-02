---
id: 2026-12-02-01
date: 2026-12-02
version: 2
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

### C0. Merge everything first
Before any other step: merge every branch of this work into the development branch, in both repositories, and delete nothing. List the branches merged and the commit of each merge. Defaults stay as they are.

- **Do not run the full test suite**: it takes about ten minutes and the maintainer has decided to merge without it. Run only the tests of the modules this work touched, if they finish in under a minute.
- A conflict is not resolved by guessing: stop and report it.
- Write in `progress/STATE.md` that the full suite was not run after the merge, with the command to run it. It is the first line of the test protocol for the colleague.

Every later step of this prompt is done on the development branch.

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
- `progress/TICKET-TRACKING.md`: every ticket and step of this work, oldest first: id, one line of what it was, status (`done`, `partial`, `dropped`, `open`), commit. If a tracking file already exists in the repository, follow its format and complete it;
- `progress/FEATURE.md`: every feature of the tool as it stands: one line of what it does, its setting and default, status (`default`, `behind a setting`, `removed`), and whether it was proved on a real run;
- `progress/RECAP.md`: the summary note for the colleague, in French, written from the template below.

**How to write `RECAP.md`.** It will be pasted into a mail as it is. Keep the headings and their order. Sentences already written stay as they are unless a file under `reports/` or the code contradicts one: then correct it and say so in the report. Replace each `<GLM : ...>` by what you know, in the same style: short sentences, one idea each, everyday words, no internal ticket id, no name of a target, no number that `RESULTS.md` does not hold. Two pages at most.

```
Déjà, dans le repo, qui fait quoi :

<GLM : l'arborescence de premier niveau des deux dépôts, une ligne par dossier ou fichier, avec une phrase qui dit à quoi il sert. Signale les dossiers qu'on ne touche pas.>

Quelques sujets :

## En gros, quelles sont les étapes ?

Threat-model : obligatoire. Il décrit ce que l'application protège et qui peut l'attaquer. <GLM : qui l'écrit, où est le fichier, ce qui le lit ensuite.> À savoir : aujourd'hui il arrive vide au triage et le classement v4 ne s'en sert pas (voir TODO).
Recon : <GLM : ce que fait l'étape, en deux phrases : elle découpe le code en zones, qui décide des zones, ce qu'elle écrit.>
Gapfill : à activer, à rendre obligatoire. Il ajoute des zones pour le code qu'aucune zone ne couvre.
Scan : un agent par zone lit le code et signale des findings. Rien n'est vérifié à ce stade. <GLM : réglages utiles, durée typique.>
Triage : il transforme les findings bruts en findings confirmés et classés.
- Phase 1 : ingestion. Les findings du scan sont rassemblés et mis au même format.
- Phase 2 : déduplication. Un agent marque les doublons.
- Phase 3 : vérification. Pour chaque finding, un agent sceptique relit le code et vote vrai positif ou faux positif. Un fichier de verdict par finding.
- 4 : classement. Ce n'est plus une phase du coordinateur. Python découpe les findings confirmés en lots, et un agent par finding écrit un fichier de faits que Python contrôle.
- 5 : routage. Supprimé. Le rappel du propriétaire du fichier est calculé en Python.
- 6 : rapport. C'est Python qui assemble le fichier final, toujours.
Après le triage, Python calcule le niveau avec l'arbre, puis un agent tente de réfuter chaque candidat critical. Une réfutation baisse la confiance, pas le niveau.

## Comment marche le gapfill ?

Python compte quels fichiers du code sont dans une zone. Il ne juge pas : un fichier dans une zone n'a pas forcément été lu.
Dans les fichiers hors zone, Python cherche des indices simples par motifs de texte (point d'entrée, authentification, exécution, requête, fichier, désérialisation, template, appel sortant, secret).
Les fichiers avec indices sont triés et donnés au modèle, qui les regroupe en nouvelles zones, en nombre limité. Les zones de départ ne sont jamais modifiées.
<GLM : le réglage, la limite du nombre de zones, ce que le gapfill a rapporté sur les runs mesurés, en une phrase.>
Limite connue : le scan ne trouve qu'une partie de ce que lynceus trouve. C'est le premier chantier à reprendre.

## Comment marche le ranking ?

Principe : l'agent énonce des faits, Python calcule le niveau. L'agent ne choisit jamais la sévérité.
Pour chaque finding confirmé, l'agent répond à quatre questions, avec le fichier et la ligne qui le prouvent : qui peut atteindre le code (pour chaque point d'entrée), y a-t-il une condition forte, que gagne l'attaquant, faut-il un deuxième bug.
Les réponses sont des valeurs prises dans des listes fermées. Les définitions sont celles de lynceus.
Python applique un arbre : accessible sans compte, sans condition forte, compromission totale, sans chaîne donne critical. Chaque réponse moins grave fait descendre.
Les preuves ne changent pas le niveau. Elles donnent une confiance, qui trie les findings d'un même niveau.
Trois versions existent : v2 (anciennes règles, trop sévères), v3 (l'arbre de lynceus avec nos définitions), v4 (l'arbre de lynceus avec ses définitions). <GLM : le réglage et sa valeur par défaut.>
Ce qui a été fiabilisé : chaque agent écrit lui-même un fichier par finding, Python le vérifie à l'écriture et renvoie les erreurs à l'agent. Avant, un modèle recopiait les réponses et des champs se perdaient sans que rien ne le signale.
<GLM : les résultats, en trois phrases au plus, d'après RESULTS.md : accord avec lynceus pour v2, v3, v4 ; rien classé au-dessus de lynceus ou non ; ce que dit le contrôle d'inflation, ou « pas encore fait ».>
Limites connues : le même finding classé deux fois ne reçoit pas toujours le même niveau ; les criticals de lynceus sont encore manqués, le plus souvent parce que le scan ne les trouve pas.

## Générer les comparaisons avec lynceus

lynceus sert de référence pour mesurer, il ne fait pas partie du produit. Rien de lynceus n'est donné à un agent pendant un scan ou un triage, et son rapport n'est ouvert qu'après la fin du triage.
Un script calcule la comparaison : pour chaque finding, les findings lynceus au même endroit ou couverts par lui.
Un agent par finding vérifie ensuite ce résultat, avec seulement les quelques candidats lynceus de ce finding. Python liste tous les findings lynceus que personne n'a retenus.
On lit deux chiffres séparés : la couverture (ce que le scan a trouvé) et le classement (même niveau, en dessous, au-dessus).
<GLM : les commandes exactes, dans l'ordre, et où sortent les fichiers.>
Le protocole complet tient en une page : ranking-test-protocol.md.

TODO :

<GLM : la liste de OPEN.md, le plus important d'abord, une ligne chacun. Elle contient au moins, s'ils sont encore ouverts :>
- Vérifier que le meilleur score de v4 n'est pas une montée générale des niveaux (regarder les findings sans paire).
- Bruit du classement : même finding, niveaux différents selon le run. Tester le vote à trois.
- Couverture du scan et gapfill : la plus grande part de l'écart avec lynceus.
- Threat-model : il arrive vide au triage, et v4 ne s'en sert pas.
- Vérification : faire écrire chaque vote dans un fichier et compter les votes en Python, comme pour le classement.
- Décider si v4 devient le réglage par défaut.
- Un finding confirmé sans faits doit s'afficher « non classé, à revoir », pas avec un niveau par défaut.
```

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
Stop and ask the maintainer when: a merge of C0 conflicts; a number of `RESULTS.md` differs between two reports and the cause is not found; the three-finding proof of C1 fails.

## Report
```
C0: branches merged <list, with commits> ; conflicts <none | which> ; fast tests <passed/total> ; full suite <not run>
C1: candidates per finding <max> ; three-finding proof <n / 3> ; lynceus findings shown to no agent are listed <yes>
C2: owner hint from <owners file | committer>, tests <passed/total>
C3: files written <list> ; sentences of the RECAP template corrected <list, or none> ; measures of the last night: inflation <result | not done>, noise and vote <result | not done>, fourth target <result | not done>
C4: protocol written, <n> lines, every step with its command
OPEN, first three: <one line each>
DISAGREEMENTS: <points of this prompt you think are wrong, with evidence, or none>
```
