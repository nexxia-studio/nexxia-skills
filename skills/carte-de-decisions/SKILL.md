---
name: carte-de-decisions
description: Planifie un chantier trop gros ou trop flou pour une seule session sous forme d'une carte de décisions à prendre, résolues une par une jusqu'à ce que la route soit claire. À utiliser quand Antoine dit « c'est un gros chantier », « je ne sais pas par où commencer », « il y a trop d'inconnues », pour une migration, une refonte, un nouveau module complexe, ou pour reprendre une carte existante. Sert à décider, pas à construire.
---

# Carte de décisions

Une idée arrive, trop grosse pour une session et pleine d'inconnues. On ne fonce pas vers le but : on trace la route. La carte liste les **décisions** à prendre ; on en résout une par session, jusqu'à ce qu'il ne reste rien à décider avant de construire.

Si tout tient dans une session et qu'aucune inconnue ne bloque, il ne faut pas de carte : dis-le et propose `cadrage` puis `decoupage-en-features`.

## On planifie, on ne construit pas

Chaque ticket de la carte résout une question. L'envie de « juste le faire » est le signe qu'on est au bord de la carte : il est temps de passer la main à `decoupage-en-features`.

## Où vit la carte

Un ticket parent dans Linear, dans l'équipe du projet, intitulé « Carte — <destination> ». Chaque décision est un sous-ticket, avec les relations « bloque / bloqué par » de Linear. Sans accès à Linear : `docs/cartes/<nom>/CARTE.md` et un fichier par décision.

La carte est un index, pas un entrepôt : une décision vit dans son ticket, la carte n'en garde qu'une ligne et le lien. Dans tout ce qu'Antoine lit, désigne un ticket par son titre, jamais par son seul numéro.

Corps de la carte :

```
## Destination
Ce à quoi ressemble l'arrivée : une spec à remettre, une décision à verrouiller, un changement fait. Une ou deux lignes.

## Notes
Domaine, skills à consulter, préférences valables pour tout le chantier.

## Décisions prises
- <titre du ticket fermé> : <la réponse en une ligne>

## Pas encore précisé
Ce qu'on sent venir sans pouvoir encore le formuler en question nette.

## Hors périmètre
Ce qu'on a écarté de ce chantier, avec la raison.
```

## Types de tickets

| Type | Qui | Contenu |
| --- | --- | --- |
| Recherche | l'agent seul | Lire une doc, une API, un repo, pour établir un fait dont une décision dépend. Bloque toujours un ticket d'interrogatoire où l'on discute le résultat. |
| Prototype | avec Antoine | Une maquette jetable pour trancher « à quoi ça ressemble » ou « comment ça se comporte ». |
| Interrogatoire | avec Antoine | Le cas par défaut : une décision prise avec le skill `cadrage`. |
| Tâche | l'un ou l'autre | Un geste manuel sans lequel on ne peut pas décider : créer un compte pour juger une API, obtenir un accès, regarder la forme des données. |

Un ticket « avec Antoine » ne se résout que dans l'échange avec lui. L'agent ne répond jamais à sa place.

## Ticket ou « pas encore précisé » ?

Le test : peut-on formuler la question précisément **maintenant** ? Pas : peut-on y répondre maintenant.

- Question nette, même bloquée : c'est un ticket.
- Question encore vague : elle va dans « Pas encore précisé », sans la prédécouper.

Ce qui sort du but du chantier va dans « Hors périmètre » et n'en revient que si la destination change.

## Deux façons d'appeler ce skill

### Tracer la carte (une session)

1. **Nommer la destination** avec `cadrage`. Elle fixe le périmètre, donc elle vient en premier.
2. **Balayer large** : un second tour de questions, en largeur cette fois, pour faire sortir les décisions ouvertes et les premiers pas possibles.
3. **Créer la carte** : destination et notes remplies, « Décisions prises » vide, le flou noté dans « Pas encore précisé ».
4. **Créer les tickets formulables maintenant**, puis poser les dépendances dans un second passage, une fois que les tickets existent.
5. **Lancer les recherches** : pour chaque ticket de recherche, un sous-agent au contexte neuf, en parallèle. Il rend des faits sourcés, pas une décision.
6. S'arrêter. Tracer la carte est le travail d'une session ; on n'y résout rien d'autre.

### Avancer sur la carte (une décision par session)

1. Lire la carte, pas tous les tickets.
2. Choisir le ticket : celui qu'Antoine nomme, sinon le premier qui n'est ni bloqué ni déjà pris. S'il n'en reste aucun, demander comment transformer « Pas encore précisé » en tickets : la carte n'est finie que quand cette section est vide.
3. Le résoudre selon son type. Ouvrir les tickets liés seulement si nécessaire.
4. Noter la réponse dans le ticket, le fermer, ajouter une ligne dans « Décisions prises ».
5. Créer les tickets que la réponse fait apparaître, sortir du flou ce qui est devenu formulable, écarter ce qui se révèle hors périmètre, corriger les tickets que la décision rend caducs.

Ne jamais résoudre plus d'une décision par session, sauf les recherches.

## Fin de la carte

Plus de ticket ouvert, « Pas encore précisé » vide : la route est claire. Résume les décisions en une page et passe à `decoupage-en-features`.
