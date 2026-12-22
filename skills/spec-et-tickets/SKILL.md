---
name: spec-et-tickets
description: Transforme une discussion ou un cadrage en spec au gabarit fixe, puis la découpe en tickets Linear en tranches verticales avec leurs dépendances. À utiliser quand Antoine dit « fais la spec », « découpe en tickets », « prépare ça pour Claude Code », « mets ça dans Linear », ou avant de lancer /feature sur un module. Ne refait pas le cadrage : si la demande est encore floue, passer par le skill cadrage.
---

# Spec et tickets

Deux temps : écrire la spec à partir de ce qui a déjà été décidé, puis la découper en tickets. Tu ne réinterroges pas Antoine sur le fond : tu synthétises. S'il manque une décision, tu la listes et tu renvoies vers `cadrage`.

Avant de commencer : lis l'état du repo si tu y as accès, `docs/GLOSSAIRE.md` et les décisions dans `docs/decisions/`. Emploie les mots du glossaire partout.

## Temps 1 — La spec

Écris `docs/features/<nom>/spec.md` avec ce gabarit :

```
# <Nom de la feature>

## Problème
Ce que vit l'utilisateur aujourd'hui, de son point de vue.

## Solution
Ce qui change pour lui, de son point de vue.

## Récits utilisateur
Liste numérotée et longue : « En tant que <qui>, je veux <quoi>, pour <bénéfice>. »
Couvrir les cas normaux, les cas vides, les erreurs, le mobile.

## Décisions de réalisation
Modules touchés, changements de données, règles d'accès, contrats entre parties.
Pas de chemin de fichier ni d'extrait de code : ça vieillit trop vite.

## Décisions de test
Ce qu'on teste (le comportement visible, pas les détails internes), où, et sur quel exemple existant on se cale.

## Sécurité
Ce qui touche une migration, les règles d'accès, l'authentification, une action qui écrit, les paiements. Chaque point est marqué [sécurité].

## Hors périmètre
Ce que cette spec ne couvre pas.

## Notes
```

Avant d'écrire les décisions de test, dis en deux lignes à quel endroit du code la feature sera testée, et vérifie avec Antoine que ça lui convient. Moins il y a de points de test, mieux c'est.

Montre la spec à Antoine. Pas de tickets tant qu'il ne l'a pas validée.

## Temps 2 — Les tickets

### Tranches verticales

- Chaque ticket traverse toutes les couches (données, logique, écran, tests) sur un chemin étroit mais complet. Jamais un ticket « toute la base de données » puis un ticket « tous les écrans ».
- Un ticket fini se montre ou se vérifie seul.
- Un ticket tient dans une session Claude Code.
- S'il faut préparer le terrain (rangement de code), ce ticket passe en premier.
- Chaque ticket déclare ce qui le **bloque**. Un ticket sans bloqueur peut démarrer tout de suite.

Exception : un changement mécanique qui touche tout le code (renommer une colonne partout). On le fait en trois temps : ajouter la nouvelle forme à côté de l'ancienne, migrer par lots, supprimer l'ancienne quand plus rien ne l'utilise. Un ticket par temps et par lot.

### Validation du découpage

Présente la liste numérotée : titre, bloqué par, ce que le ticket rend possible. Demande :

1. Le grain est-il bon, trop gros ou trop fin ?
2. Les dépendances sont-elles justes ?
3. Faut-il fusionner ou couper des tickets ?

Itère jusqu'à l'accord.

### Publication dans Linear

Seulement après l'accord d'Antoine sur le découpage :

- Dans l'équipe Linear du projet, jamais dans celle d'un autre projet.
- Dans l'ordre des dépendances, bloqueurs d'abord, avec la relation « bloque / bloqué par » de Linear.
- Si la spec part d'un ticket existant, les nouveaux en sont des sous-tickets. Ne ferme et ne modifie pas le ticket parent.
- Les tickets marqués [sécurité] le portent dans le titre.

Gabarit d'un ticket :

```
## À construire
Le comportement de bout en bout que ce ticket rend possible, vu par l'utilisateur.

## Critères d'acceptation
- [ ] …
- [ ] …

## Bloqué par
Référence des tickets bloquants, ou « Rien, peut démarrer ».
```

Sans accès à Linear, écris un fichier par ticket dans `docs/features/<nom>/tickets/<NN>-<titre>.md`, numérotés dans l'ordre des dépendances, et dis-le.

## Ce que tu rends

- Le lien de la spec.
- La liste des tickets avec leurs dépendances, et lesquels peuvent démarrer maintenant.
- La phrase à coller dans Claude Code pour lancer le premier ticket avec `/feature`.
