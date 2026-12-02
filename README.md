# scanner-prompts

Prompts datés et versionnés pour un agent de code piloté par opencode, revues de propositions, templates, et une dev-factory optionnelle (règles agent, scripts de gates). Aucun code du scanner ici.

Sujet en cours : classement des findings et sévérité CRITICAL — [revue](reviews/2026-11-25-critical-ranking-review.md), prompt à coller : `2026-11-25-06` (implémentation de bout en bout puis mesure avec et sans threat model). Les prompts `-03` à `-05` y sont intégrés.

En parallèle : `2026-11-25-07`, rapport comparatif HTML de tous les scans anduril (une ligne par scan, données dans `scans.jsonl`, branche et worktree séparés).

Nuit de mesure : `2026-11-25-09` (remplace `-08` : correctifs de l'étape scan derrière des réglages, file de huit scans au plus, comparaison avec lynceus, rapport central).

Nuit du 26 : `2026-11-26-10`, appliqué (reprises des unités de scan vérifiées sur un scan complet ; triage par lots, en série ou en parallèle, écarté au profit de la session unique).

Triage : `2026-11-27-01`, appliqué (remplace `-07`). Une seule session avec 16 sous-agents : surveillance sur tout l'arbre de sessions, un fichier par verdict, limite d'étapes non fatale, durée par phase dans les métriques. Mesuré par un rejeu du triage du scan de la nuit ; la session unique est retenue.

Classement : `2026-11-27-02` et `2026-11-27-04`, appliqués (v3 : l'arbre de sévérité de lynceus calculé en Python, preuves dans un champ confiance, jugé paire par paire ; puis mesures en lecture seule). Conclusion : la formule n'est plus réglée, ce sont les faits qui diffèrent.

En cours : `2026-11-29-01`, classement v4. L'arbre de v3 reçoit des faits énoncés par point d'entrée avec les définitions de lynceus (qui peut atteindre le point d'entrée, préconditions fortes seulement, chaîne nommée). Règle : un finding apparié à lynceus n'est jamais classé sous le plus haut niveau de sa paire. Mesuré par un rejeu de la seule phase de classement sur les findings confirmés déjà stockés ; les sorties vont dans `reports/`, hors versionnement. Le prompt laisse aussi le suivi un par un de chaque critical de lynceus, et un document de référence qui compare les deux systèmes de classement et ce que v4 change.

En cours, en réponse à la prédiction de `2026-11-29-01` : `2026-11-29-02`. On continue, avec le ticket K4 remplacé : l'impact est énoncé sur l'échelle de lynceus (un niveau entre le premier palier et « limité »), comme le reach et les préconditions ; trois points de la prédiction sont d'abord tranchés, et le rapport montre ce que ce changement fait aux findings sans paire.

Collé, mesure sans valeur (voir le suivant) : `2026-11-29-03`. Le build de v4 est accepté, feu vert pour la mesure. Quatre ajouts, sans appel au modèle : le verdict est calculé sur une population de paires fixe (celle de v3, celle que le mainteneur vérifie à la main), pour que v4 ne paraisse pas meilleur parce que des paires ont disparu ; chaque paire encore sous-classée reçoit une cause prise dans une liste fermée, dont le challenge qui réfute un finding que lynceus a prouvé ; la table qui fait passer du niveau d'impact à l'arbre est montrée avec la phrase de lynceus derrière chaque ligne ; le document de référence gagne une section sur ce qui reste dans le produit sans lynceus et les deux nombres qui diront quand arrêter la comparaison.

Appliqué en partie (une passe valide sur la petite cible, la passe sur la grande abandonnée) : `2026-11-30-01`. Les passes ont tourné mais les rankers n'ont pas écrit les nouveaux faits : le format de sortie de la phase de classement ne les demandait pas, donc v4 a calculé comme v3. Le prompt met les champs dans le format de sortie, fait refuser par Python une sortie sans eux, le prouve sur dix findings avant toute passe, puis ne relance que deux passes (une par cible) au lieu de six.

Appliqué (corrections, gel, run complet de la troisième cible ; la comparaison a d'abord échoué sur l'assemblage du fichier final, corrigé depuis) : `2026-11-30-02`. Sur la passe valide, v4 s'accorde plus souvent avec lynceus que v3 et ne classe aucune paire au-dessus. Trois corrections (qui peut atteindre un point d'entrée = celui qui contrôle la donnée, pas celui qui lance le code ; le point d'entrée le plus exposé gagne vraiment ; un challenge qui n'a pas tourné ne baisse rien), un choix du mainteneur sur l'effet d'un challenge réfuté (confiance ou niveau), puis v4 est gelé et jugé sur une troisième cible jamais scannée, par un run normal, avec la couverture du scan et le classement mesurés séparément.

Appliqué pour le classement (preuve passée sur la troisième cible ; la partie vérification n'est pas faite) : `2026-12-01-01`. v4 classe mieux que v2 et v3 sur deux cibles ; ce qui coûte des jours est le transport des faits entre l'agent et Python. Règle installée pour la phase de classement : l'agent qui énonce un fait l'écrit lui-même dans un fichier par finding, Python le vérifie à l'écriture (forme, valeurs fermées, références de fichiers citées) et renvoie les erreurs à l'agent, Python seul assemble, le coordinateur ne transmet qu'un identifiant. Le classement devient un petit skill et une unité à part, derrière un réglage (ancien chemin par défaut). Preuve en trois marches sur les verdicts déjà stockés de la troisième cible, sans scan ; puis la même règle pour les votes de la vérification si la preuve passe.

Mail de reprise pour le collègue : [recap/2026-12-02-handover-mail.md](recap/2026-12-02-handover-mail.md), texte à copier tel quel.

Collé dans la nuit du 2 décembre : `2026-12-02-01`, clôture. La vérification de la comparaison avec lynceus est faite finding par finding (Python découpe, aucune session ne croise tout), le rappel du propriétaire revient en Python, puis les documents de reprise : dossier `progress/` (état, résultats, restes ouverts, matière du mail de récap) et protocole de test d'une page. Aucun scan.

Collé dans la nuit du 1er décembre : `2026-12-01-02`. Le transport par fichiers marche, mais les mêmes findings classés deux fois n'ont le même niveau qu'un peu plus d'une fois sur deux, et le second classement s'accorde bien mieux avec lynceus. Le prompt vérifie d'abord sur les données stockées si ce meilleur score est réel ou si les niveaux ont monté partout (les rapports lynceus ne contiennent que les deux niveaux hauts), mesure le bruit d'un ranker sur six classements et l'effet d'un vote à trois, puis lance un run complet sur une quatrième cible. La comparaison avec lynceus est préparée en une commande et attend le mainteneur.

Brouillon, sujet suivant (couverture du scan) : `2026-11-27-03`, écarts entre deux scans du même code (zone absente, fichier non lu, lu sans rien signaler, perdu au triage), ce que le gap-fill apporte, puis deux passes de l'étape scan seule ; proposition sans construction.

À part : `2026-11-26-06` (relevé de faits, sans code, pour un futur script de contrôle des scans dans l'orchestrateur et le réveil d'opencode sur événement ; remplace `-03`).

- Design : [DEV-FACTORY.md](DEV-FACTORY.md)
- Règles agent (à copier dans le dépôt du scanner) : [AGENTS.md](AGENTS.md)
- Historique du contrat de cadrage : [CHANGELOG.md](CHANGELOG.md)

## Contenu

```
prompts/YYYY-MM-DD-NN-<slug>.md   prompts (en anglais pour GLM), un fichier par prompt
reviews/YYYY-MM-DD-<slug>.md       revues et décisions à prendre (en français)
templates/                         ticket, rapport agent, checklist de revue, prompt
AGENTS.md                          règles dures pour les agents (brouillon à copier)
opencode/agents/                   prompts système factory-dev et factory-review
opencode/global-opencode.example.jsonc   refus durs, partage désactivé, fournisseur GLM
factory/                           fx.py et modules (Python stdlib >= 3.7)
  local.example.json               réglages machine -> local.json (ignoré par git)
  gates.example.json               commandes de gates -> gates.json (ignoré)
  policy.json                      règles génériques ; policy.local.json (ignoré) pour le spécifique
tests/                             tests des scripts factory
```

Tests : `python3 -m unittest discover -s tests`. Lint des prompts : `python3 factory/lint_prompts.py` (avant chaque commit).

## Cycle de vie d'un prompt

| status | sens | qui |
|---|---|---|
| `draft` | en cours d'écriture, modifiable, `version` +1 à chaque modification | Claude |
| `ready` | figé, peut être appliqué | Claude, après accord du mainteneur |
| `applied` | appliqué au travail | Mainteneur |
| `superseded` | remplacé par un prompt dont `supersedes` pointe ici | Claude |
| `withdrawn` | abandonné | Claude ou le mainteneur |

- Nom : `prompts/<date>-<NN>-<slug>.md`, `NN` = ordre du jour ; `id` = `<date>-<NN>`, unique.
- Un prompt commité en `ready`, `applied`, `superseded` ou `withdrawn` ne change plus que par sa ligne `status` (le lint compare à `HEAD`). Toute correction = nouveau fichier avec `supersedes: <id>`, l'ancien passe `superseded`.
- `contract` = version du cadrage (AGENTS.md, templates, policy) supposée par le prompt.
- `target` : `opencode-plan` (agent `plan` intégré, lecture seule), `opencode-build` (agent `build` intégré, prompt collé tel quel), `factory-dev`, `factory-review`, `human`.
- Chaque prompt est autonome : il peut être copié-collé seul dans opencode.

## Appliquer un prompt au travail

1. Ouvrir le prompt dans ce dépôt (ou `git pull` si la machine de travail y a accès) et le copier.
2. Prendre le plus ancien prompt `ready` non appliqué (ou celui que le mainteneur désigne).
3. Selon `target` :
   - `opencode-plan` : dans le dépôt du scanner, `opencode` avec l'agent `plan`, coller le prompt.
   - `opencode-build` : même chose avec l'agent `build`, sur la branche nommée dans le prompt.
   - `factory-dev` : le prompt produit ou accompagne des tickets ; `fx.py start <ticket.md>` puis `opencode` dans le worktree (agent `factory-dev` par défaut).
   - `factory-review` : dans le worktree du ticket, agent `factory-review`.
4. Passer le prompt en `applied` (commit `applied: <id>`).

## Retour des résultats

- Le rapport de l'agent (format fixe) et le journal (`<journal>/<ID>/runs.jsonl` + logs) restent sur la machine de travail.
- Le mainteneur rapporte à Claude ce qu'il choisit (texte ou photo) : rapport agent, lignes de journal, résumé.
- Ce dépôt est public : les réponses n'y sont pas commitées, et aucun prompt ne contient de nom d'entreprise, d'application, de personne, d'URL interne ni de code scanné.

## Mise en place côté scanner (après validation du design)

```bash
cp factory/local.example.json factory/local.json     # repo, base, sandbox, model
cp factory/gates.example.json factory/gates.json     # commandes réelles du scanner
cp AGENTS.md "$SCANNER/AGENTS.md"                    # commit dans le scanner
python3 factory/fx.py start path/to/T-123.md
```

Puis la sonde de permissions et le ticket pilote (DEV-FACTORY.md, « Mise en service »).

Suivi des changements : `changes/`, un fichier par changement du pipeline (avant / après, statut `proposed`, `validated` ou `withdrawn`).
