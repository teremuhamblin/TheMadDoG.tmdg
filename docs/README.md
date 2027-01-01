# Documentation — TheMadDoG.tmdg v1.6

> README court en surface, documentation complète ici. Contenu **autorisé et défensif uniquement**.

![Architecture v1.6 : dépôt, contrôles, sécurité et GitHub Pages](../assets/diagrams/architecture.svg)

![Écosystème des six projets du registre](../assets/diagrams/ecosysteme.svg)

![Cycle défensif en cinq étapes](../assets/diagrams/cycle.svg)

## Guides

| Guide | Contenu |
| --- | --- |
| [REGISTRE.md](REGISTRE.md) | Registre vivant : versions, statuts, cycle de mise à jour Mermaid |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Composants, flux Mermaid, thèmes, responsive |
| [PROJETS.md](PROJETS.md) | WebERA, BLUETeam, REDTeam et boucle de défense |
| [SECURITE.md](SECURITE.md) | Modèle défensif, CodeQL, Dependabot, secrets, 0 alerte |
| [DEPLOIEMENT.md](DEPLOIEMENT.md) | GitHub Pages, workflows, badges, vérification en ligne |
| [CHARTE_VISUELLE.md](CHARTE_VISUELLE.md) | Design 2026, SVG, sombre/clair, accessibilité |
| [STRUCTURE.md](STRUCTURE.md) | Arborescence complète du dépôt |
| [ROADMAP.md](ROADMAP.md) | Suite après v1.6 |

## Parcours de lecture

```mermaid
flowchart LR
    A[README FR / EN] --> B[Site Pages FR / EN v1.6]
    B --> C[Registre vivant JSON]
    C --> W[WebERA v3.1.0]
    C --> BL[BLUETeam v1.1.0]
    C --> R[REDTeam v1.1.0]
    C --> Z[ZERO-TRUST v1.0.0]
    C --> O[OsintFR v1.3]
    C --> U[ProjectUFW v1.3.0]
    A --> D[Documentation complète]
    D --> E[Architecture SVG]
    D --> F[Sécurité : 0 alerte]
    D --> G[Déploiement vérifié]
```

## Principes de publication

1. **Mandat explicite** : aucun périmètre implicite, aucune action non autorisée.
2. **Données minimales** : jamais de secret, donnée personnelle ou journal brut.
3. **Preuve** : chaque affirmation renvoie à une page, un workflow ou une release vérifiable.
4. **Registre honnête** : versions reprises des releases GitHub, jamais inventées.
