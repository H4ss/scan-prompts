---
date: 2026-12-01
status: proposed
prompt: 2026-12-01-01
subject: triage, phase 4 (classement)
---

# Triage, phase 4 : avant et après

Statut : **proposé**. Passe à `validated` si la preuve du prompt `2026-12-01-01` donne les résultats attendus, à `withdrawn` sinon. Tant que ce n'est pas validé, l'ancien chemin reste le défaut (`stages.triage.transport: legacy`).

## En une phrase

Avant, un modèle recopie les faits du ranker jusqu'au fichier final. Après, le ranker écrit lui-même son fichier, Python le vérifie à l'écriture et assemble.

## Ce qui ne change pas

- Le rôle de la phase : classer les findings confirmés par la vérification, et eux seuls.
- Le principe : l'agent énonce des faits avec leur preuve, Python calcule le niveau.
- Les définitions de v4 (qui peut atteindre un point d'entrée, précondition forte, niveaux d'impact, chaîne nommée), déplacées mot pour mot.
- L'arbre de sévérité, ses tables, le challenge.
- Les phases avant (ingestion, déduplication, vérification).

## Avant / après, étape par étape

| Étape | Avant | Après |
|---|---|---|
| Qui lance la phase | Le coordinateur du triage, dans la même session que les autres phases | Le pipeline Python, comme une unité à part, une fois la vérification finie |
| Où est la consigne du ranker | Dans le skill de triage ; le coordinateur la copie et y colle le finding | Dans Python ; le sous-agent la demande lui-même avec l'identifiant du finding |
| Ce que le coordinateur transmet | La consigne entière et le finding | Un identifiant |
| Ce que le ranker rend | Un bloc de texte à étiquettes, une vingtaine de champs | Un fichier JSON par finding, de forme fixe |
| Ce que le ranker calcule | Les faits, plus un niveau par un tableau, plus des champs que v4 ne lit pas | Les faits lus par Python sous v4, rien d'autre |
| Qui écrit les faits sur disque | Le coordinateur, qui relit les blocs et les recopie dans un fichier dont il choisit la forme | Le ranker lui-même |
| Quand une erreur est vue | À la fin du triage, par le garde-fou | À l'écriture du fichier ; le ranker corrige tout de suite |
| Ce qui est vérifié | La présence des nouveaux champs, à la fin | La forme, les valeurs fermées, l'existence des fichiers et des lignes cités |
| Qui assemble le fichier final | Le coordinateur s'il finit, Python sinon : deux chemins, deux résultats possibles | Python, toujours |
| Identifiants des findings | Deux écritures du même identifiant selon l'étape | Une seule fonction de normalisation, utilisée partout |
| Rejouer le classement seul | Un rejeu « depuis la phase de classement », peu fiable | Lancer l'unité sur le dossier d'un triage fini |
| Retour en arrière | Sans objet | Un réglage |

## Pourquoi

Les pannes observées venaient toutes du transport, pas du classement : champs perdus à la recopie, forme de fichier inattendue, identifiants écrits de deux façons, assemblage différent selon que le coordinateur finit ou non. Aucune ne se voyait avant la fin d'un run.

## Ce que le changement peut déplacer

- La consigne du ranker est plus courte. Des étapes de l'ancienne consigne disparaissent ; chacune est listée avec sa raison, et une étape qui sert au raisonnement est gardée.
- Le ranker a une tâche de plus : écrire son fichier et lancer la vérification.

Les deux peuvent modifier ses réponses. La preuve le mesure : les mêmes findings sont classés par l'ancien et par le nouveau chemin, et l'accord est compté fait par fait.

## Critères pour passer à `validated`

1. Au moins neuf findings confirmés sur dix ont un fichier valide dès le premier contrôle, et tous sont comptés à la fin.
2. Les fichiers sont écrits par les sous-agents ; le coordinateur n'en écrit aucun.
3. L'accord avec lynceus sur les paires n'est pas moins bon qu'avec l'ancien chemin, et rien n'est classé au-dessus de lynceus.
4. Les textes de raisonnement déplacés sont identiques, diff à l'appui.
5. Avec `legacy`, un triage se comporte comme avant.

## Suite prévue si c'est validé

La même règle pour la vérification : chaque vérificateur écrit son vote dans un fichier, Python compte les votes et écrit le verdict.
