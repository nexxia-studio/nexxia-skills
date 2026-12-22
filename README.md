# Nexxia Skills

Les skills Claude de Nexxia : deux skills généraux et des sous-skills par catégorie. Source unique, privée. Le kit `nexxia-claude-kit` garde les skills de code propres à un repo (`/feature`, `/qa`, `/handoff`, `/decision`, `nexxia-design`, `nexxia-seo`) ; ce dépôt porte le pilotage et les métiers.

## Contenu

| Skill | Niveau | Rôle | État |
| --- | --- | --- | --- |
| `chef-de-projet` | Général | Oriente vers le bon skill, applique la check-list sécurité, relie la veille aux skills | v0.1 |
| `creation-saas` | Général (parcours) | Mène un SaaS de l'idée au lancement, phase par phase, avec un fichier de suivi | v0.1 |
| `cadrage` | Sous-skill | Interrogatoire par tours et glossaire du projet | v0.1 |
| `validation-marche` | Sous-skill | Besoin client, panel de faux clients, prix, expérience minimale | v0.1 |
| `spec-et-tickets` | Sous-skill | Spec au gabarit fixe, puis tranches verticales dans Linear | v0.1 |
| `carte-de-decisions` | Sous-skill | Carte de décisions pour un chantier trop gros pour une session | v0.1 |

Deuxième vague, pas encore écrite : `creation-site-web`, `seo-geo`, `prospection`, `boutique-ecommerce`, `voix-de-marque`, `contenu-reseaux`.

## Deux règles de construction

1. Un parcours (`creation-saas`) appelle des sous-skills, jamais un autre parcours. `chef-de-projet` oriente, il n'exécute pas.
2. Rien n'est copié d'un skill tiers. On reprend une idée, on la réécrit pour la stack Nexxia (Next.js, Drizzle, Neon, Vercel, Linear) et pour la Belgique, et on note la source dans le journal.

## Installer

- **Claude Code, tous les projets** : copier les dossiers de `skills/` dans `~/.claude/skills/`.
- **Claude Code, un seul projet** : les copier dans `.claude/skills/` du repo.
- **claude.ai** : zipper le dossier d'un skill (avec `SKILL.md` à la racine du zip) et l'ajouter dans les skills du compte.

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
