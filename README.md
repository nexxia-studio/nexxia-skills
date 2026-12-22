# Nexxia Skills

Les skills Claude de Nexxia : deux skills généraux et des sous-skills par catégorie. Source unique, privée. Le kit `nexxia-claude-kit` garde les skills de code propres à un repo (`/feature`, `/qa`, `/handoff`, `/decision`, `nexxia-design`, `nexxia-seo`) ; ce dépôt porte le pilotage et les métiers.

## Contenu

| Skill | Niveau | Rôle | État |
| --- | --- | --- | --- |
| `project-lead` | Général | Oriente vers le bon skill, applique la check-list sécurité, relie la veille aux skills | v0.3 |
| `saas-builder` | Général (parcours) | Mène un SaaS de l'idée au lancement, phase par phase, avec un fichier de suivi | v0.3 |
| `scoping` | Sous-skill | Interrogatoire par tours et glossaire du projet | v0.3 |
| `market-validation` | Sous-skill | Besoin client, panel de faux clients, prix, expérience minimale | v0.3 |
| `feature-breakdown` | Sous-skill | Découpe un module en features (tranches verticales) et en tickets Linear | v0.3 |
| `decision-map` | Sous-skill | Carte de décisions pour un chantier trop gros pour une session | v0.3 |

Deuxième vague, pas encore écrite : `creation-site-web`, `seo-geo`, `prospection`, `boutique-ecommerce`, `voix-de-marque`, `contenu-reseaux`.

## Répartition avec le kit

| Niveau | Où | Qui écrit |
| --- | --- | --- |
| Produit, validation, marque, architecture | claude.ai, puis `docs/` du repo | `saas-builder` et ses sous-skills |
| Module | claude.ai | `feature-breakdown` : `docs/modules/<module>.md` et tickets Linear |
| Feature | Claude Code, dans le repo | `/feature` du kit : `docs/features/<nom>/spec.md` et `plan.md` |
| Tâche | Claude Code | les agents du kit (`implementer`, `reviewer`, `security-auditor`, `qa-tester`, `scribe`) |

La spec d'une feature est toujours celle de `/feature`. Les documents gardent les noms du kit : `PRODUCT.md` et `DESIGN.md` à la racine, `docs/architecture.md`, `docs/decisions/`, `docs/handoff.md`, `docs/features/`. Un nouveau projet a son repo, créé depuis le kit, dès la phase 1 du parcours.

## Deux règles de construction

1. Un parcours (`saas-builder`) appelle des sous-skills, jamais un autre parcours. `project-lead` oriente, il n'exécute pas.
2. Rien n'est copié d'un skill tiers. On reprend une idée, on la réécrit pour le kit Nexxia, Linear et la Belgique, et on note la source dans le journal.

## Installer

- **Claude Code, tous les projets** : cloner ce dépôt une fois (`~/nexxia-skills`), puis relier chaque dossier de `skills/` dans `~/.claude/skills/` par un lien symbolique. Mise à jour par `git pull`, comme le kit. Pas de copie dans les repos.
- **claude.ai** : les skills qui cadrent (`project-lead`, `saas-builder`, `scoping`, `market-validation`, `feature-breakdown`, `decision-map`). Zipper le dossier d'un skill, `SKILL.md` à la racine du zip, et l'ajouter dans les skills du compte. À refaire à chaque nouvelle version.

## Faire évoluer un skill

1. La veille (ERP « Veille Nexxia ») remonte une trouvaille et la relie à un skill.
2. Antoine la passe en « Retenu pour un skill ».
3. Claude propose la modification du `SKILL.md` ; Antoine valide. Aucun skill ne se modifie seul.
4. La version monte et une ligne s'ajoute au journal ci-dessous et dans l'ERP.

## Sources d'inspiration

Idées reprises et réécrites, aucun texte copié :

- `wondelai/skills` (MIT) : parcours guidés par phases, fichier de suivi, statut « en attente de preuve ».
- `mattpocock/skills` : interrogatoire par tours, glossaire partagé, spec, tickets en tranches verticales, carte de décisions.
- `Jakeschincariol/founder-skill` (MIT) : panel d'acheteurs simulés, prix à quatre questions, verdict calculé.
- Guide ExplorIA sur l'étude PyMC Labs × Colgate : réaction en mots avant tout score.
- PDF « Les 10 skills les plus installés » : check-list sécurité avant d'installer un skill tiers.

## Journal

- 2026-12-22 — v0.1 : première vague, six skills.
- 2026-12-22 — v0.2 : alignement sur le kit après lecture de son `CLAUDE.md`, de `/feature` et de `/brief-client`. `spec-et-tickets` devient `feature-breakdown` (la spec d'une feature reste à `/feature`). Noms de documents du kit. Repo créé depuis le kit dès la phase 1. Stack choisie en phase 4, plus de stack par défaut.
- 2026-12-22 — v0.3 : noms des skills et des fichiers en anglais, contenu en français (règle du kit). `chef-de-projet` → `project-lead`, `creation-saas` → `saas-builder`, `cadrage` → `scoping`, `validation-marche` → `market-validation`, `decoupage-en-features` → `feature-breakdown`, `carte-de-decisions` → `decision-map`.
- 2026-12-22 — v0.2.1 : stack au cas par cas avec React + Supabase comme point de départ ; `/feature` reçoit l'identifiant du ticket.
