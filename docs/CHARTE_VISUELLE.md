# Charte visuelle — design 2026 v1.5

![Bannière TheMadDoG.tmdg v1.5](../assets/brand/banner.svg)

![Logo](../assets/brand/logo.svg) ![Marque](../assets/brand/mark.svg) ![Orbite du hero](../assets/brand/hero-orbit.svg)

## Direction artistique

Tendances 2026 appliquées avec sobriété : verre dépoli (`backdrop-filter`), dégradés aurora cyan → violet → vert, cartes bento, grands titres resserrés, micro-interactions au survol, révélation douce au défilement et respect de `prefers-reduced-motion`. Aucun effet ne doit nuire à la lisibilité ni à la preuve.

## Palette

| Rôle | Sombre | Clair |
|---|---|---|
| Fond | `#07111f` → `#0b1a2e` | `#f4f8fd` → `#e8f1fb` |
| Texte | `#eef6ff` | `#10233c` |
| Texte secondaire | `#a9bdd3` | `#4c637e` |
| Accent cyan | `#22d3ee` | `#0369a1` |
| Accent violet | `#a78bfa` | `#6d28d9` |
| Succès | `#34d399` | `#047857` |
| Focus | `#fbbf24` | `#b45309` |

## Thème sombre / clair

Préférence système au premier affichage, bascule manuelle mémorisée localement, contrastes vérifiés dans les deux thèmes — y compris le terminal, les badges et les cartes.

## Visuels SVG

| Fichier | Usage |
|---|---|
| `assets/brand/banner.svg` | README, hero, partage social (1200 × 630) |
| `assets/brand/logo.svg` | Navigation, README, carte portfolio |
| `assets/brand/mark.svg` | Marque compacte |
| `assets/brand/favicon.svg` | Icône du navigateur |
| `assets/brand/hero-orbit.svg` | Orbite WebERA / BLUETeam / REDTeam |
| `assets/icons/webera.svg` | Carte WebERA |
| `assets/icons/blueteam.svg` | Carte BLUETeam |
| `assets/icons/redteam.svg` | Carte REDTeam |
| `assets/diagrams/architecture.svg` | Schéma dans la documentation |

Chaque SVG porte un titre et une description accessibles, des dégradés définis localement et aucun script ni ressource externe.

## Responsive et accessibilité

- Mobile d’abord : une colonne sous 600 px, menu accessible sous 900 px.
- Cibles tactiles ≥ 44 px, focus visible, lien d’évitement, ordre de titres logique.
- Textes alternatifs significatifs ; visuels décoratifs masqués aux lecteurs d’écran.
- Animations désactivées si l’utilisateur préfère les mouvements réduits.

```mermaid
flowchart LR
    S[Système sombre ou clair] --> T[Thème initial]
    T --> U[Bascule manuelle]
    U --> L[Choix mémorisé localement]
    T --> C[Contrastes vérifiés]
    C --> M[Mobile et bureau]
```
