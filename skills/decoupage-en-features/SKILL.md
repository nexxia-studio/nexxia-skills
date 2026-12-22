---
name: decoupage-en-features
description: Découpe un module ou un produit cadré en features, chacune étant une tranche verticale avec ses dépendances, et les publie comme tickets Linear prêts pour la commande /feature du kit. À utiliser quand Antoine dit « découpe ce module », « par quoi on commence », « prépare les tickets », « mets ça dans Linear », après un cadrage ou une carte de décisions. N'écrit pas la spec d'une feature : c'est /feature qui le fait, dans le repo.
---

# Découpage en features

Ce skill travaille un cran au-dessus de `/feature`. Il prend un module cadré (« les listes », « la finance », « la réservation ») et le coupe en features. Chaque feature devient un ticket Linear, puis une session Claude Code lancée par `/feature <nom>`.

Répartition, à ne pas brouiller :

| Niveau | Qui | Produit |
| --- | --- | --- |
| Module | ce skill, dans claude.ai | `docs/modules/<module>.md` et les tickets Linear |
| Feature | `/feature`, dans le repo | `docs/features/<nom>/spec.md` et `plan.md` |
| Tâche | le plan de `/feature` | tâches de 1 à 2 h, exécutées par les agents |

Tu n'écris jamais `spec.md` ni `plan.md`. `/feature` les écrit après que l'agent `explorer` a lu le code, et son gabarit de spec alimente `/qa`.

Tu ne réinterroges pas Antoine sur le fond. S'il manque une décision, tu la listes et tu renvoies vers `cadrage` ou `carte-de-decisions`.

## Avant de commencer

Lis ce qui existe : `PRODUCT.md`, `docs/glossaire.md`, `docs/architecture.md`, `docs/decisions/`, `docs/handoff.md`, et les tickets Linear ouverts de l'équipe du projet. Emploie les mots du glossaire.

## Étape 1 — La fiche du module

Écris `docs/modules/<module>.md`, une page :

```
# <Module>

## Pour qui, pour quoi
Le problème réglé, vu par l'utilisateur.

## Ce que le module permet
La liste des choses qu'on pourra faire, en phrases simples.

## Décisions déjà prises
Celles du cadrage et des décisions d'architecture qui s'appliquent ici, avec le lien.

## Hors périmètre
Ce que ce module ne fait pas, ou pas maintenant.

## Points sensibles
Ce qui touche une migration, les règles d'accès, l'authentification, une action qui écrit, les paiements, des données personnelles.

## Questions ouvertes
Ce qui reste à trancher, et par qui.
```

Pas de chemin de fichier ni d'extrait de code : ça vieillit trop vite.

## Étape 2 — Les features, en tranches verticales

- Chaque feature traverse toutes les couches (données, logique, écran, tests) sur un chemin étroit mais complet. Jamais une feature « toute la base de données » puis une feature « tous les écrans ».
- Une feature finie se montre à Antoine sur la preview et s'utilise seule.
- Une feature tient dans une session `/feature` : une spec, un plan, une branche, une PR.
- La première tranche est la plus fine possible qui marche de bout en bout. L'encodage manuel vient avant toute synchro automatique.
- Une seule feature avec migration à la fois.
- Chaque feature déclare ce qui la **bloque**. Sans bloqueur, elle peut démarrer tout de suite.

Exception : un changement mécanique qui touche tout le code (renommer une colonne partout). On le fait en trois temps : ajouter la nouvelle forme à côté de l'ancienne, migrer par lots, supprimer l'ancienne quand plus rien ne l'utilise. Un ticket par temps et par lot.

## Étape 3 — Validation du découpage

Présente la liste numérotée : nom de la feature, bloquée par, ce qu'elle rend possible. Demande :

1. Le grain est-il bon, trop gros ou trop fin ?
2. Les dépendances sont-elles justes ?
3. Faut-il fusionner ou couper des features ?
4. Dans quel ordre Antoine veut-il les voir arriver ?

Itère jusqu'à l'accord. Rien ne part dans Linear avant.

## Étape 4 — Publication dans Linear

- Dans l'équipe Linear du projet, jamais dans celle d'un autre projet.
- Dans l'ordre des dépendances, bloqueurs d'abord, avec la relation « bloque / bloqué par » de Linear.
- Si le module part d'un ticket existant, les nouveaux en sont des sous-tickets. Ne ferme et ne modifie pas le ticket parent.
- Un ticket qui touche un point sensible porte `[sécurité]` dans son titre : `/feature` marquera les tâches correspondantes `[security]` dans le plan.

Gabarit d'un ticket :

```
## À construire
Le comportement de bout en bout que cette feature rend possible, vu par l'utilisateur.

## Critères d'acceptation
- [ ] …
- [ ] …

## Décisions déjà prises
Ce que /feature n'a pas à redemander, avec le lien vers la fiche du module.

## Bloqué par
Les tickets bloquants, ou « Rien, peut démarrer ».
```

Sans accès à Linear, écris la liste dans la fiche du module, section « Features », et dis-le.

## Ce que tu rends

- Le lien de la fiche du module.
- La liste des features avec leurs dépendances, et lesquelles peuvent démarrer maintenant.
- La ligne à coller dans Claude Code pour la première : `/feature <nom> <identifiant du ticket Linear>`. `/feature` lit le ticket et la fiche du module avant de questionner, et ne redemande pas ce qui y est tranché. Un ticket complet coûte donc moins de tokens : mets-y les critères d'acceptation et les décisions.
