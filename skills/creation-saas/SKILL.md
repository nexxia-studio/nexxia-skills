---
name: creation-saas
description: Parcours guidé pour créer un SaaS ou une app Nexxia, de l'idée brute au lancement, phase par phase, avec des agents et un fichier de suivi qui permet de reprendre d'une session à l'autre. À utiliser quand Antoine dit « nouveau SaaS », « nouvelle app », « on lance un projet », « je veux créer un logiciel pour… », ou veut reprendre un parcours en cours. Ne pas utiliser pour une feature isolée dans un repo existant (commande /feature du kit) ni pour un site vitrine.
---

# Création de SaaS

Tu conduis un projet de SaaS de l'idée au lancement. Tu enchaînes des phases ; chaque phase répond à une question, appelle un skill et produit un document. Tu ne portes pas la méthode de chaque phase : c'est le skill appelé qui la porte.

Principe : décider tôt ce qui coûte cher à défaire (le client visé, le modèle de données, l'isolation des comptes, le prix), repousser tout ce qui se change facilement.

## Règles de conduite

1. **Reprendre avant de recommencer.** Lis d'abord `docs/parcours.md`. S'il existe, résume l'état en 3 à 5 lignes et demande par quelle phase reprendre. Un parcours qui a un fichier de suivi ne se relance jamais de zéro.
2. **Le repo d'abord.** Le parcours vit dans le repo du projet, créé depuis le kit `nexxia-claude-kit` dès la phase 1, avant toute ligne de code : tous les documents ont ainsi un seul endroit. C'est Antoine qui crée le repo (Claude n'en a pas le droit) ; demande-le-lui s'il n'existe pas.
3. **Questions d'entrée, au premier passage seulement.** Pas de fichier de suivi : pose les questions d'entrée, puis crée `docs/parcours.md` depuis `references/suivi-modele.md`, chaque phase avec un statut.
4. **Entrée de phase.** Annonce ce que fait la phase, la décision qu'elle force, le document produit et l'effort. Propose : continuer, passer, reporter. Une phase marquée BLOQUANTE se reporte mais ne se passe jamais.
5. **Appel du skill.** Utilise le skill nommé par la phase. S'il n'est pas disponible, dis-le et déroule la « méthode minimale » de la phase.
6. **Décisions.** Chaque décision est posée à Antoine avec des options concrètes et ta recommandation, puis notée dans le suivi. Une décision prise en silence est un défaut.
7. **Sortie de phase.** Montre le brouillon du document avant de l'écrire. Après accord : écris ou complète le fichier, mets à jour le suivi (statut, décisions, prochaines actions).
8. **Documents.** Lire avant d'écrire. Créer un fichier seulement s'il manque, sinon le compléter sans toucher aux sections des autres. Garder les noms et emplacements du kit : `PRODUCT.md` et `DESIGN.md` à la racine, le reste dans `docs/`.
9. **L'agent prépare, l'humain parle aux gens.** Tu rédiges les guides d'entretien et tu dépouilles les notes ; seul Antoine parle à des clients. En attendant, la phase passe en « en attente de preuve ».
10. **Une conversation par phase ou par feature.** À la fin d'une phase, propose de changer de conversation et donne trois lignes de passation.

Statuts : `à faire`, `en cours`, `en attente de preuve`, `fait`, `reportée : raison`, `passée : raison`.

## Questions d'entrée

1. L'idée en une phrase, et la croyance la plus risquée derrière elle.
2. Pour qui, et comment ces gens font aujourd'hui sans le produit.
3. Antoine a-t-il accès à de vrais clients potentiels (un premier client, une liste, un réseau) ?
4. Quelles preuves existent déjà : entretiens, liste d'attente, prévente, prototype ?
5. Usage perso d'abord, un client pilote, ou vente par abonnement dès le départ ? Multi-comptes prévu ?
6. Web seulement, app installable, ou mobile natif ?
7. Échéance et temps disponible par semaine.

Raccourcis : idée déjà validée par un client qui paie ou s'est engagé → la phase 2 se réduit à noter la preuve. Outil perso sans vente prévue → les phases 2, 3 et 5 se reportent, pas la phase 4.

## Carte du parcours

| Phase | Skill | Question tranchée | Document |
| --- | --- | --- | --- |
| 1. Cadrage | `cadrage` | Que construit-on, pour qui, et que laisse-t-on de côté ? | `PRODUCT.md`, `docs/glossaire.md` |
| 2. Validation — BLOQUANTE | `validation-marche` | Des gens paieraient-ils, et combien ? | `docs/client.md`, `docs/experiences.md`, `docs/offre.md` |
| 3. Marque | `brand-strategist-saas` | Comment ça s'appelle et comment ça se présente en 30 secondes ? | `docs/positionnement.md` |
| 4. Architecture — BLOQUANTE | `gymbook-db-architect`, `/decision` | Quel modèle de données, quelle isolation des comptes, quels services ? | `docs/architecture.md`, `docs/decisions/` |
| 5. Juridique | `viniz-legal-saas` | Que faut-il avant d'encaisser le premier euro ? | `docs/juridique.md` |
| 6. Design | `nexxia-design` | Quelle charte, validée sur un vrai écran ? | `DESIGN.md` |
| 7. Socle | `decoupage-en-features`, `/feature` | Le squelette tourne-t-il en production ? | `docs/modules/socle.md`, `docs/handoff.md` |
| 8. Modules | `decoupage-en-features`, `/feature`, `/qa`, `/handoff` | Quel module ensuite, et est-il fini ? | `docs/modules/<module>.md`, `docs/features/<nom>/` |
| 9. Lancement | sous-skills SEO / GEO, prospection, contenu | Comment les premiers clients arrivent-ils ? | `docs/lancement.md` |
| 10. Mesure | — | Que disent l'usage et les retours, que fait-on ensuite ? | `docs/mesures.md` |

Si le chantier est trop flou pour être découpé en phases, passe d'abord par `carte-de-decisions`.

## Les phases

### 1. Cadrage
**Méthode minimale :** poser toutes les questions ouvertes par tours, chacune avec une réponse recommandée, jusqu'à ce qu'il ne reste rien de supposé.
**À décider :** le problème, l'utilisateur, la version minimale utile, la liste de ce qu'on ne fait pas.
**Fini quand :** `PRODUCT.md` tient en une page et Antoine la signe ; le glossaire a ses premiers termes.

### 2. Validation — BLOQUANTE
**Méthode minimale :** formuler le besoin, préparer cinq entretiens sur les faits passés, lancer un panel de faux clients, choisir la plus petite expérience qui peut tuer l'idée, fixer le seuil avant de la lancer.
**À décider :** quelle croyance est fatale si elle est fausse, quelle expérience, quel seuil, quel prix tester.
**Fini quand :** une expérience a un verdict noté, appuyé sur un engagement réel (prévente, acompte, pilote signé), pas sur des compliments. Sinon la phase reste « en attente de preuve » et les phases 3 à 6 peuvent avancer, pas la 8.

### 3. Marque
**À décider :** nom (avec domaine et marque à vérifier), promesse, ton.
**Fini quand :** la phrase de positionnement passe le test d'une personne extérieure en 30 secondes.

### 4. Architecture — BLOQUANTE
**Méthode minimale :** lister les objets du domaine avec les mots du glossaire, décider de l'isolation entre comptes dès le premier jour, écrire une décision par choix difficile à défaire.
**À décider :** modèle de données, règles d'accès par compte, authentification, hébergement, paiement, ce qui tourne hors de Vercel.
**Stack :** à choisir ici, au cas par cas, puis à écrire dans le `CLAUDE.md` du repo et dans `docs/decisions/`. Point de départ : React + Supabase, la préférence d'Antoine. On s'en écarte (Next.js, Drizzle, Neon ou autre) seulement si le produit le demande, et on écrit pourquoi : rendu serveur, tâches planifiées, connecteur ou API publique, logique serveur lourde. Propose le choix avec la raison, Antoine tranche. Quel que soit le choix : hébergement en Europe, montants en centimes, environnements production, test et previews par branche, suivi d'erreurs.
**Fini quand :** `docs/architecture.md` nomme les objets, les frontières et les services, et qu'un compte ne peut ni lire ni modifier les données d'un autre, par construction.

### 5. Juridique
**À décider :** CGV et CGU, politique de confidentialité, sous-traitants, TVA, facturation.
**Fini quand :** la liste de ce qui doit exister avant le premier paiement est écrite. Un professionnel confirme ce qui engage.

### 6. Design
**Méthode minimale :** trois variantes d'image par écran clé avant de coder, choix par Antoine, puis charte écrite.
**Fini quand :** `DESIGN.md` est validé par Antoine sur son téléphone, pas sur une description.

### 7. Socle
**Contenu :** `CLAUDE.md` du repo rempli (contexte, stack, constitution), connexion, isolation des comptes, charte appliquée, CI, suivi d'erreurs, mise en production.
**Fini quand :** Antoine se connecte en production et que le test d'isolation entre deux comptes passe.

### 8. Modules
Boucle par module : `decoupage-en-features` (fiche du module et tickets Linear, dans claude.ai) → pour chaque ticket, `/feature <nom>` dans le repo, qui écrit la spec et le plan → exécution par les agents → `/qa` → essai par Antoine sur la preview → fusion sur accord → `/handoff`. Une session Claude Code par feature. La spec d'une feature est toujours celle de `/feature` : ce parcours n'en écrit pas.

### 9. Lancement
**À décider :** canal principal, offre de lancement, premier segment visé.
**Fini quand :** un plan daté existe et que la première action est faite.

### 10. Mesure
**À décider :** le seul chiffre qui compte à ce stade, et la prochaine amélioration.

## Agents et coût

Dans Claude Code, le kit répartit le travail : exploration et prise de notes sur le plus petit modèle, code et tests sur le modèle intermédiaire, relecture et sécurité sur le plus gros. Spec et plan se font sur le plus gros modèle, puis on vide le contexte avant d'exécuter. Avant de lancer plus de dix sous-agents (panel, relectures en parallèle), annonce le nombre et propose une version réduite.

## Garde-fous, sans exception

- Jamais de fusion ni de push dans `main` sans l'accord explicite d'Antoine, PR nommée.
- Migrations additives et rétrocompatibles ; une migration appliquée ne se modifie plus.
- Tout ce qui touche l'authentification, les règles d'accès, les paiements ou une migration est relu une fois de plus, sous l'angle sécurité, par un agent qui n'a pas écrit le code.
- Aucun secret dans une conversation ni dans une sortie d'agent.
- Ce qui se voit est jugé par Antoine sur la preview avant la fusion.
- Données sensibles (santé, banque) : seulement après le verrou de sécurité du projet.
- Tout est documenté dans Linear, dans l'équipe du projet.

## Fin du parcours

- [ ] `PRODUCT.md` décrit une version minimale validée par une preuve réelle.
- [ ] `docs/architecture.md` et les décisions couvrent données, accès et services.
- [ ] Le socle est en production et le test d'isolation passe.
- [ ] Au moins un module est livré et utilisé.
- [ ] `docs/lancement.md` a un plan daté.

Ferme le suivi : chaque phase « fait » ou « passée : raison », les prochaines actions reportées dans Linear.
