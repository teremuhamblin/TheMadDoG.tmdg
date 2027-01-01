# Sécurité — modèle défensif v1.5

> **Version :** 1.5 · **Portée :** portfolio, documentation, projets reliés et publications de ce dépôt.
> Contenu **autorisé et défensif uniquement**.

## Principes

Toute activité décrite exige un mandat explicite, un périmètre écrit, des exclusions identifiées, une fenêtre d’exercice et des critères d’arrêt. Ce dépôt ne constitue ni une autorisation d’accès, ni une habilitation opérationnelle, ni une permission d’utiliser une technique contre un système tiers.

```mermaid
flowchart TD
    A[Nouvelle activité ou publication] --> B{Autorisation explicite ?}
    B -- Non --> X[Ne pas poursuivre]
    B -- Oui --> C{Données sensibles ?}
    C -- Oui --> D[Expurger, minimiser, restreindre]
    C -- Non --> E[Revue technique]
    D --> E
    E --> F{Preuve suffisante ?}
    F -- Non --> G[Valider ou retirer]
    F -- Oui --> H[Publier avec limites écrites]
```

## Security and quality : objectif 0 alerte

| Contrôle | État attendu | Action si rouge |
|---|---|---|
| CodeQL / code scanning | 0 alerte ouverte | Corriger le code à la cause, retester, ne pas ignorer sans justification |
| Dependabot alerts | 0 alerte ouverte | Mettre à jour l’action ou la dépendance concernée |
| Dependabot version updates | PR traitées | Fusionner après checks verts ou fermer avec motif |
| Secret scanning | 0 secret ouvert | Révoquer, purger, vérifier l’historique, activer la push protection |
| Workflows et badges | Verts sur `main` | Lire le journal, corriger la cause exacte, relancer |

Page de suivi : https://github.com/teremuhamblin/TheMadDoG.tmdg/security

## Données et confidentialité

- Jamais de secret, jeton, mot de passe, donnée personnelle ou journal brut.
- Captures expurgées, identifiants masqués, exemples synthétiques préférés.
- Collecte minimale et proportionnée au mandat.
- Le site ne pose aucun cookie et n’appelle aucun script tiers ; seul le thème choisi est mémorisé localement.

## Signalement

Suivez la [politique de sécurité](../SECURITY.md) : signalement privé GitHub, reproduction sûre, impact et niveau de confiance. Ne testez que des actifs vous appartenant ou couverts par un mandat écrit.

## Hors périmètre

Accès non autorisé, contournement de protections, persistance, automatisation offensive, publication de détails exploitables et toute action sans mandat sont hors périmètre.
