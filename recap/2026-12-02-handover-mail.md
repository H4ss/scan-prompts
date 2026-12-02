# Mail de reprise, 2 décembre 2026

Texte à copier tel quel dans le mail (bouton de copie du bloc). Une seule ligne reste à compléter, entre crochets, au point 7.

```text
Objet : anduril, où on en est et comment reprendre

Salut,

Voici l'essentiel pour reprendre pendant mon absence. Le détail est dans le dossier progress/ (point 6).

1. QUI FAIT QUOI DANS LES DÉPÔTS

Scanner (dépôt anduril)
- anduril/ : le code Python. Pipeline, classement (ranking.py), assemblage du triage, audit du transport des faits (factflow.py), bac à sable (sandbox/), adaptateurs d'agents (runtimes/).
- .claude/skills/ : les consignes que les agents exécutent (vuln-scan, triage, triage-rank, critical-challenge, threat-model). Attention : modifier un skill change l'image, il faut relancer « anduril setup-sandbox ».
- bin/anduril : le lanceur.
- config/ : stages.yaml (les réglages) et backends.yaml (les secrets, jamais commité).
- docs/ : notes de design et mesures.
- progress/ : le suivi (point 6).
- reports/ : mesures locales, non versionnées. On n'y touche pas.
- tests/ : la suite de tests.

Scheduler (dépôt andurilctl)
- andurilctl/ : la CLI et le daemon qui programment les scans.
- reference_data/ : la comparaison avec lynceus. scripts/ et skills/ sont versionnés. apps/, lynceus_report/ et excels/ sont des résultats, jamais poussés.
- var/ : les résultats des scans programmés. On ne commite rien dedans.

2. LES ÉTAPES D'UN SCAN

1) Threat-model (obligatoire). Il décrit ce que l'application protège et qui peut l'attaquer. Un agent l'écrit au premier scan, ou on l'importe avec « tm-import ». Fichier : THREAT_MODEL.md à la racine de l'application.
2) Recon. Un agent lit le code et le découpe en zones. C'est lui qui décide des zones, Python n'en calcule aucune.
3) Gapfill. Il ajoute des zones pour le code qu'aucune zone ne couvre. Désactivé par défaut, activé sur les derniers runs. À rendre obligatoire.
4) Scan. Un agent par zone lit le code et signale des findings. Rien n'est vérifié à ce stade. Réglages utiles : concurrency (6), retry_policy: cause, checkpoint: true, order: size_desc. Environ une heure pour une grosse application.
5) Triage. Il transforme les findings bruts en findings confirmés et classés :
   - Ingestion : les findings sont rassemblés et mis au même format.
   - Déduplication : un agent marque les doublons.
   - Vérification : pour chaque finding, un agent sceptique relit le code et vote vrai ou faux positif. Un fichier de verdict par finding.
   - Classement : Python découpe les findings confirmés en lots. Un agent par finding écrit un fichier de faits, que Python contrôle.
   - Niveau : Python calcule la sévérité à partir des faits.
   - Challenge : un agent tente de réfuter chaque candidat critical. Une réfutation baisse la confiance, pas le niveau.
   - Rapport : Python assemble le fichier final et calcule le propriétaire de chaque fichier.

La règle derrière tout ça : le modèle juge, Python transporte, contrôle et calcule.

3. LE GAPFILL

- Python compte quels fichiers sont dans une zone. Il ne juge pas : un fichier dans une zone n'a pas forcément été lu.
- Dans les fichiers hors zone, Python cherche des indices par motifs de texte : point d'entrée, authentification, exécution, requête, fichier, désérialisation, template, appel sortant, secret.
- Les fichiers avec indices sont triés et donnés au modèle, qui les regroupe en nouvelles zones (gapfill_max_zones, 4 par défaut). Les zones de départ ne sont jamais modifiées.

Limite connue : le scan ne trouve qu'une partie de ce que lynceus trouve. C'est le premier chantier à reprendre.

4. LE RANKING

Principe : l'agent énonce des faits, Python calcule le niveau. L'agent ne choisit jamais la sévérité.

Pour chaque finding confirmé, l'agent répond à quatre questions, avec le fichier et la ligne qui le prouvent :
- qui peut atteindre le code (pour chaque point d'entrée) ;
- y a-t-il une condition forte ;
- que gagne l'attaquant ;
- faut-il un deuxième bug.

Les réponses sont des valeurs prises dans des listes fermées. Python applique ensuite un arbre : accessible sans compte, sans condition forte, compromission totale et sans chaîne donne critical. Chaque réponse moins grave fait descendre. Les preuves ne changent pas le niveau : elles donnent une confiance, qui trie les findings d'un même niveau.

Trois versions, réglage stages.triage.ranking (v2 par défaut) :
- v2 : nos anciennes règles, trop sévères.
- v3 : l'arbre de lynceus avec nos définitions.
- v4 : l'arbre de lynceus avec ses définitions. C'est la version à utiliser pour les tests.

Ce qui a été fiabilisé : chaque agent écrit lui-même un fichier par finding. Python le vérifie à l'écriture et renvoie les erreurs à l'agent. Avant, un modèle recopiait les réponses et des champs se perdaient sans que rien ne le signale. Un finding confirmé sans faits fait maintenant échouer le run.

Limites connues :
- le même finding classé deux fois ne reçoit pas toujours le même niveau ;
- les criticals de lynceus sont encore manqués, le plus souvent parce que le scan ne les trouve pas.

Pour tester : ranking-test-protocol.md, une page, à la racine du dépôt anduril.

5. LA COMPARAISON AVEC LYNCEUS

lynceus sert de référence pour mesurer. Il ne fait pas partie du produit : rien de lynceus n'est donné à un agent pendant un scan ou un triage, et son rapport n'est ouvert qu'après la fin du triage.

Le rapport lynceus d'une application se pose dans reference_data/lynceus_report/<app>.html. Puis, dans le dépôt du scheduler :

  andurilctl refdata update            (copie les runs dans reference_data/apps)
  andurilctl refdata list              (liste les applications et leurs runs)
  andurilctl refdata generate <app>    (paires, uniques, vérification, excel)

Un script calcule les paires. Un agent par finding vérifie ensuite ce résultat, avec seulement les quelques candidats lynceus de ce finding. Python liste tous les findings lynceus que personne n'a retenus.

Sorties :
- reference_data/apps/<app>/<run>/ : PAIRS.json, CHECKED.json, UNIQUE.json
- reference_data/excels/<app>_<run>.xlsx, et le global excels/GLOBAL_all.xlsx

On lit deux chiffres séparés : la couverture (ce que le scan a trouvé) et le classement (même niveau, en dessous, au-dessus).

Pour auditer le transport des faits d'un run : python -m anduril.factflow <run_dir>

6. LE DOSSIER progress/

C'est le point d'entrée pour une personne ou un agent qui reprend. À lire avant de toucher au code, à mettre à jour à chaque ticket.
- STATE.md : ce qui est mergé, chaque réglage avec sa valeur par défaut, qui fait quoi dans le triage.
- RESULTS.md : les chiffres par application, chacun avec le fichier d'où il vient.
- OPEN.md : ce qui n'est pas fait ou pas prouvé, le plus important d'abord.
- TICKET-TRACKING.md : tous les tickets au même format : identifiant, une ligne de description, statut (done, partial, dropped, open), commit.
- FEATURE.md : chaque fonctionnalité : ce qu'elle fait, son réglage et sa valeur par défaut, son statut (par défaut, derrière un réglage, retirée), et si elle a été prouvée sur un vrai run.

7. LE DOSSIER tools/

Il rassemble les scripts qui traînaient en vrac :
- la file d'attente : lancer plusieurs scans à la suite ;
- le rejeu d'une zone : relancer le scan d'une seule zone sans refaire tout le run ;
- [à compléter : les autres scripts].

Intérêt : un agent qui reprend trouve un script nommé, avec son usage en tête de fichier, au lieu d'en réécrire un. Règle : avant d'écrire un script, regarder dans tools/. Un script qui sert deux fois y va.

8. RESTE À FAIRE, DANS L'ORDRE

1) Lancer la suite de tests complète (environ dix minutes) : elle n'a pas tourné après le dernier merge. La commande est dans progress/STATE.md.
2) Vérifier que le meilleur score de v4 n'est pas une montée générale des niveaux : regarder les findings sans paire, et ceux classés au-dessus de lynceus.
3) Bruit du classement : même finding, niveaux différents selon le run. Tester le vote à trois.
4) Couverture du scan et gapfill : la plus grande part de l'écart avec lynceus.
5) Threat-model : il arrive vide au triage, et v4 ne s'en sert pas.
6) Vérification : faire écrire chaque vote dans un fichier et compter les votes en Python, comme pour le classement.
7) Décider si v4 devient le réglage par défaut.
```
