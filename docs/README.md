# Documentation — TheMadDoG.tmdg v1.5

> README court en surface, documentation complète ici. Contenu **autorisé et défensif uniquement**.

![Architecture v1.5 : dépôt, contrôles, sécurité et GitHub Pages](../assets/diagrams/architecture.svg)

## Guides

| Guide | Contenu |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Composants, flux Mermaid, thèmes, responsive |
| [PROJETS.md](PROJETS.md) | WebERA, BLUETeam, REDTeam et boucle de défense |
| [SECURITE.md](SECURITE.md) | Modèle défensif, CodeQL, Dependabot, secrets, 0 alerte |
| [DEPLOIEMENT.md](DEPLOIEMENT.md) | GitHub Pages, workflows, badges, vérification en ligne |
| [CHARTE_VISUELLE.md](CHARTE_VISUELLE.md) | Design 2026, SVG, sombre/clair, accessibilité |
| [STRUCTURE.md](STRUCTURE.md) | Arborescence complète du dépôt |
| [ROADMAP.md](ROADMAP.md) | Suite après v1.5 |

## Parcours de lecture

```mermaid
flowchart LR
    A[README court] --> B[Site Pages v1.5]
    B --> C{Projets}
    C --> W[WebERA]
    C --> BL[BLUETeam]
    C --> R[REDTeam]
    A --> D[Documentation complète]
    D --> E[Architecture]
    D --> F[Sécurité : 0 alerte]
    D --> G[Déploiement vérifié]
```

## Principes de publication

1. **Mandat explicite** : aucun périmètre implicite, aucune action non autorisée.
2. **Données minimales** : jamais de secret, donnée personnelle ou journal brut.
3. **Preuve** : faits, hypothèses et limites sont séparés ; chaque rouge est corrigé à sa cause exacte.
4. **Défense d’abord** : détection, durcissement, réponse et remédiation priment.
5. **Accessibilité** : sombre/clair, mobile, clavier, focus visible, animations réduites respectées.

## Vérification avant release

- [ ] Workflows et badges verts sur `main`.
- [ ] Security and quality : 0 alerte CodeQL, Dependabot et secret scanning.
- [ ] Site Pages vérifié en ligne, thème sombre et clair, mobile et bureau.
- [ ] Liens relatifs, Mermaid et SVG affichés dans GitHub.
- [ ] Changelog, release Latest stable, wiki, discussion épinglée et Project à jour.

Retour au [README](../README.md) · [Site](https://teremuhamblin.github.io/TheMadDoG.tmdg/) · [Sécurité](../SECURITY.md) · [Contribution](../CONTRIBUTING.md)
