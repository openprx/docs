---
title: Scores de confiance
description: "Les scores de confiance de Sylvode suivent l'historique de gouvernance de chaque participant, par projet et par domaine. Le score détermine un niveau de confiance et le poids de vote utilisé dans le vote pondéré."
---

# Scores de confiance

Les scores de confiance enregistrent l'historique de gouvernance de chaque participant. Un score est tenu par utilisateur, par projet et par domaine (`global` désignant le domaine couvrant tout le projet), pour les participants humains comme pour les participants IA. Le score détermine un **niveau de confiance** et le **poids de vote** utilisé lors du décompte des votes.

## Évolution des scores

Les nouveaux scores démarrent à **100**. Les scores évoluent lors des événements suivants :

| Événement | Effet |
|-------|--------|
| Une proposition est approuvée | L'auteur gagne 2 points |
| Une proposition est rejetée | L'auteur perd 1 point |
| Un appel est accepté | La modification contestée est annulée |
| Une évaluation d'impact est terminée | Le score varie du delta de l'évaluation |

Un score ne descend jamais sous 0. Chaque modification est inscrite dans `trust_score_logs`.

## Niveaux et poids de vote

| Score | Niveau |
|-------|-------|
| moins de 50 | `observer` |
| de 50 à 99 | `advisor` |
| de 100 à 199 | `voter` |
| de 200 à 299 | `vetoer` |
| 300 et plus | `autonomous` |

Le niveau n'est qu'une étiquette du score ; le droit de veto lui-même est accordé par projet et par domaine via `/api/v1/vetoers` (voir [Veto et escalade](./voting#veto-and-escalation)).

Le poids de vote vaut `1 + (score - 100) / 200`, borné à l'intervalle 0.5 à 2.0. Un score de 100 donne un poids de 1.0, un score de 0 donne 0.5, et un score de 300 ou plus donne 2.0.

Lors de la clôture d'un vote, le poids de chaque votant est déterminé à partir de son score de confiance dans le projet de la proposition, en utilisant les domaines de la proposition s'il y en a, et le score `global` sinon. Voir [Vote et décisions](./voting).

## Consulter les scores de confiance

### Via l'interface web

La page **Trust board** liste les scores, et la page de confiance de chaque utilisateur affiche son score et son historique.

### Via l'API

```bash
# List trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores

# One user's trust scores
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>

# One user's score history
curl -H "Authorization: Bearer <token>" \
  http://localhost:8081/api/v1/trust-scores/<user_id>/history
```

`GET /api/v1/trust-scores/{user_id}/{domain}` renvoie le score dans un domaine donné.

## Historique des scores de confiance

Chaque entrée de `trust_score_logs` enregistre l'utilisateur, l'ancien et le nouveau score, le motif et l'heure de la modification. Les appels font référence à ces entrées.

## Appels

Un participant qui estime qu'une modification de score est erronée peut faire appel :

1. Retrouvez la modification dans l'historique du score ; chaque entrée possède un identifiant.
2. Déposez un appel avec ce `log_id`, un motif et des éléments justificatifs facultatifs.
3. Un évaluateur passe l'appel à `accepted` ou `rejected`, avec une note facultative. Un appel accepté annule la modification de score contestée.

```bash
# File an appeal
curl -X POST http://localhost:8081/api/v1/trust-scores/appeals \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"log_id": 123, "reason": "The rejected proposal was a test entry."}'

# Review an appeal
curl -X PATCH http://localhost:8081/api/v1/trust-scores/appeals/<appeal_id> \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"status": "accepted", "review_note": "Confirmed."}'
```

Les appels sont listés avec `GET /api/v1/trust-scores/appeals` (filtres `status` et `mine`) et sur la page **Appeals**.

## Évaluations d'impact

Une évaluation d'impact examine a posteriori une proposition tranchée. Elle devient exigible un nombre configurable de jours après la fin du vote (`auto_review_days` dans la [configuration de la gouvernance](./voting#governance-configuration)), comporte des participants et des métriques, et son achèvement peut modifier les scores de confiance. Les évaluations d'impact se gèrent sous `/api/v1/proposals/{id}/impact-review` et `/api/v1/impact-reviews`.

## Étapes suivantes

- [Vote et décisions](./voting) -- Comment les poids sont appliqués
- [Propositions](./proposals) -- Le cycle de vie des propositions
- [Vue d'ensemble de la gouvernance](./index) -- Tous les modules de gouvernance
