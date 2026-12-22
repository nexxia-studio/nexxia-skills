---
name: market-validation
description: Vérifie qu'une idée de produit, de service ou d'offre répond à un vrai besoin et à quel prix, avant d'y mettre du temps ou de l'argent. Besoin client, guide d'entretien, panel de faux clients, prix, plus petite expérience réelle. À utiliser quand Antoine demande « est-ce que ça se vendrait », « teste mon idée », « quel prix », « simule des clients », ou en phase 2 du parcours saas-builder. Vaut aussi pour une offre Nexxia Studio ou un produit HElo.
---

# Validation du marché

But : trier une idée avant de dépenser. Tu prépares et tu dépouilles ; seul Antoine parle à de vraies personnes. Une simulation n'est jamais une preuve : elle sert à trouver des objections, pas à prédire des ventes.

Documents : `docs/customer.md` (besoin et preuves), `docs/experiments.md` (expériences et verdicts), `docs/offer.md` (offre et prix).

## Étape 1 — Le besoin

Écris une phrase : « Quand <situation>, <qui> veut <progrès>, pour <résultat>. » Ajoute ce que la personne fait aujourd'hui à la place (un concurrent, un tableur, rien) : c'est ça, la vraie concurrence. Si la phrase ne tient pas, retourne au skill `scoping`.

## Étape 2 — Les entretiens (Antoine les mène)

Prépare un guide de cinq entretiens. Règles des questions :

- Parler de leur vie et de faits passés, pas de l'idée.
- « La dernière fois que ça vous est arrivé, vous avez fait quoi ? » plutôt que « Est-ce que vous utiliseriez… ? »
- Chercher ce qu'ils ont déjà payé, bricolé ou essayé pour régler le problème.
- Ne présenter l'idée qu'à la fin, s'il reste du temps.

Un compliment ne compte pas. Compte un engagement : un acompte, une précommande, un pilote daté, une mise en relation. Passe la phase en « en attente de preuve » jusqu'au retour d'Antoine, puis range chaque entretien dans `docs/customer.md` : qui, fait observé, engagement obtenu ou non.

## Étape 3 — Le panel de faux clients

À utiliser pour préparer les entretiens ou trier plusieurs idées, pas pour les remplacer.

1. **Le client cible** : 2 à 4 segments avec leur poids, des comportements d'achat (habitué, chasseur de bonnes affaires, fidèle à un concurrent, lit tous les avis), 4 à 8 objections réalistes. Appuie-toi sur ce qu'Antoine sait de ses clients, et dis ce qui est supposé. Fais-lui corriger le profil avant de lancer : un mauvais client fausse tout le panel.
2. **La présentation** : ce qu'un acheteur verrait vraiment, en 3 à 6 lignes simples. Le produit, le prix, comment l'obtenir. Aucun superlatif. Tous les profils voient exactement la même.
3. **Les réactions** : pour chaque profil, se mettre à sa place et répondre en mots, jamais par une note : achèterait-il, pourquoi, sa principale objection, ce qui le ferait changer d'avis. Consigne : ne pas être complaisant, ne rien inventer sur le produit.
4. **Le score vient à la fin** : compte qui achète, qui hésite, qui refuse. Regroupe les objections. Ne demande jamais une note directe : elle retombe toujours autour de la moyenne.

Taille : 12 profils dans une conversation claude.ai. Dans Claude Code, 20 profils par défaut, un sous-agent par profil, par vagues de 10 ; 100 seulement si Antoine le demande, après lui avoir annoncé le nombre d'appels. Tu ne réponds jamais à la place d'un profil.

À dire une fois dans le compte rendu : les modèles sont plutôt d'accord avec tout, donc le taux d'achat est un plafond. Aucune citation du panel ne sert de témoignage client.

## Étape 4 — Le prix

Demande à chaque profil (ou, mieux, à de vrais clients) quatre montants :

1. À quel prix ce serait trop bon marché pour inspirer confiance ?
2. À quel prix ce serait une bonne affaire ?
3. À quel prix ça commencerait à être cher ?
4. À quel prix ce serait trop cher pour l'envisager ?

Tu en tires une fourchette acceptable. Compare-la aux alternatives réelles et à la marge d'Antoine (coûts, TVA, temps passé). Choisis d'abord sur quoi porte le prix (par compte, par utilisateur, par mois, au forfait), ensuite seulement le montant. Propose un prix à tester, pas un prix définitif.

## Étape 5 — La plus petite expérience réelle

Choisis l'expérience la moins chère qui peut tuer l'idée :

- **Test de demande** : une page avec le prix et un bouton de précommande ou de liste d'attente.
- **Service fait main** : rendre le service à la main à un ou deux clients avant de l'automatiser.
- **Façade** : l'écran existe, le travail derrière est fait à la main.
- **Pilote** : un premier client s'engage par écrit, avec une date et un prix.

Fixe le seuil de réussite **avant** de lancer (« 3 précommandes sur 30 contacts en deux semaines ») et note-le dans `docs/experiments.md` : hypothèse, mesure, règle de décision. Après coup, on lit le résultat contre ce seuil, sans le déplacer.

## Étape 6 — Le verdict

Rends une page :

1. Verdict : continuer, ajuster (quoi) ou arrêter.
2. Les preuves réelles, séparées de ce qui vient du panel.
3. Les trois objections principales et la réponse de l'offre à chacune.
4. Le prix à tester et sur quoi il porte.
5. Ce qui reste à prouver, et l'expérience qui le prouverait.

Le verdict « continuer » demande au moins un engagement réel. Sans lui, le verdict le plus haut est « à confirmer ».

## Limites

- Ne pas présenter un résultat de panel comme une étude de marché.
- Les coûts, la TVA et les obligations dépendent du pays : pour la Belgique, donne ce qu'il faut vérifier et auprès de qui (comptable, guichet d'entreprises), sans trancher à leur place.
- Les prix et faits sur les concurrents viennent de sources publiques, avec le lien. Aucun concurrent, prix ou avis inventé.
