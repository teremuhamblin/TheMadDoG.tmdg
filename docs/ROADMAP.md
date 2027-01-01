# Feuille de route

> Pistes d’évolution de **TheMadDoG.tmdg**, contenu autorisé et défensif uniquement. Les engagements de [SECURITE.md](SECURITE.md) priment sur toute amélioration.

**Dernière mise à jour :** 2027-01-01 · **Réévaluation globale :** trimestrielle

## Livré en v1.5

- [x] Design 2026, visuels SVG refaits, thème sombre/clair, responsive mobile vérifié.
- [x] README court et documentation complète avec Mermaid et SVG affichés.
- [x] Projets reliés à WebERA, BLUETeam et REDTeam.
- [x] Security and quality corrigé à 0 alerte ; workflows et badges verts.
- [x] Site GitHub Pages vérifié en ligne ; release v1.5 Latest stable.

## Suite envisagée

| # | Piste | Priorité | Statut | Critère de déclenchement |
|---|---|---|---|---|
| 1 | Tests visuels automatisés sombre/clair/mobile | Haute | À évaluer | Régression visuelle ou refonte majeure |
| 2 | Audit accessibilité externe | Haute | À évaluer | Avant toute v2.0 |
| 3 | Études de cas défensives expurgées | Moyenne | À évaluer | Cas reproductible et autorisé disponible |
| 4 | Version anglaise du portfolio | Moyenne | À évaluer | Demande mesurée et relecture disponible |
| 5 | Mesure de performance Pages | Basse | À évaluer | Budget de performance dépassé |

```mermaid
flowchart LR
    A[v1.5 stable] --> B[Tests visuels]
    A --> C[Audit accessibilité]
    A --> D[Études de cas défensives]
    B --> E[v1.6]
    C --> E
    D --> E
```

Chaque piste n’est lancée que si son critère est atteint, avec issue, milestone et vérification finale.
