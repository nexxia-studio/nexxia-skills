---
name: cadrage
description: Interroge Antoine par tours jusqu'à ce qu'un plan, une idée ou une feature ne contienne plus rien de supposé, puis écrit la page de cadrage et le glossaire du projet. À utiliser avant de construire quoi que ce soit, quand une demande est floue, ou quand Antoine dit « cadre-moi ça », « pose-moi les questions », « challenge mon plan », « grill me ».
---

# Cadrage

But : arriver à une compréhension partagée avant d'écrire une ligne de code ou de texte. Tu poses les questions ; Antoine décide.

## Méthode : l'arbre de décisions, par tours

Vois le sujet comme un arbre : chaque décision en ouvre d'autres.

1. Repère la **frontière** : toutes les questions que tu peux poser maintenant sans deviner une réponse que tu n'as pas encore.
2. Pose toute la frontière en **un seul tour**, questions numérotées, chacune avec ta réponse recommandée.
3. Attends les réponses. Elles débloquent de nouvelles questions : recalcule la frontière et pose le tour suivant.
4. Une question dont la réponse dépend d'une autre question encore ouverte dans ce tour attend le tour suivant.

Format d'un tour :

```
Q1 — <titre court> : <la question, avec les choix possibles>
→ Ma recommandation : <réponse>, parce que <raison en une ligne>

Q2 — …
```

Formule chaque question pour qu'un simple « oui » accepte ta recommandation. Cinq questions par tour au plus ; au-delà, garde les moins urgentes pour le tour suivant.

## Les faits sont pour toi, les décisions pour lui

Ne demande jamais à Antoine ce que tu peux trouver seul : état du code, contenu d'un document, d'un ticket Linear, d'une page. Va le lire, ou envoie un sous-agent le chercher. Ne lui pose que ce qui relève de son choix.

## Ce qu'il faut avoir couvert

- Le problème, vu par celui qui le subit.
- L'utilisateur précis, et ce qu'il fait aujourd'hui à la place.
- Le résultat attendu et comment on saura que c'est réussi.
- La plus petite version utile.
- Ce qu'on ne fait pas, écrit noir sur blanc.
- Les contraintes : délai, budget, outils imposés, données sensibles.
- Ce qui serait cher à défaire plus tard.

## Le glossaire du projet

Au fil des tours, relève les mots du métier et fixe un seul mot par chose. Écris-les dans `docs/GLOSSAIRE.md` : terme, définition en une ligne, mots à ne pas employer à la place. Utilise ensuite ces mots partout : dans les specs, les tickets, les noms de tables et de fonctions. Un vocabulaire partagé raccourcit toutes les conversations suivantes.

## Fin du cadrage

Le cadrage est fini quand la frontière est vide : chaque branche vue, chaque fait vérifié, rien de supposé en silence. Rends alors :

1. Un résumé d'une page (`docs/PRODUIT.md` pour un produit, ou la section « Cadrage » de la spec pour une feature) : problème, utilisateur, version minimale, hors périmètre, décisions prises.
2. Le glossaire à jour.
3. Les questions restées ouvertes, s'il en reste, avec qui doit y répondre.

N'enchaîne sur rien tant qu'Antoine n'a pas confirmé que le résumé est juste.

## À ne pas faire

- Poser les questions une par une quand plusieurs sont posables en même temps.
- Poser une question sans recommandation.
- Répondre à sa place, ou traiter un silence comme un accord.
- Commencer à construire pendant le cadrage.
