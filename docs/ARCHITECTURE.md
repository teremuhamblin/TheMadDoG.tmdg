# Architecture — v1.5

![Schéma d’architecture SVG](../assets/diagrams/architecture.svg)

## Vue d’ensemble

Site statique autonome : un fichier [`index.html`](../index.html) (HTML sémantique, CSS moderne intégré, JavaScript progressif), des visuels SVG locaux et une documentation Markdown. Aucun framework, aucun traceur, aucune police externe, aucune compilation requise.

```mermaid
flowchart LR
    V[Visiteur] --> P[GitHub Pages]
    P --> I[index.html]
    I --> T[Thème sombre / clair]
    I --> M[Responsive mobile]
    I --> S[SVG locaux]
    I --> W[WebERA]
    I --> B[BLUETeam]
    I --> R[REDTeam]
    D[Dépôt] --> Q[Actions : qualité]
    D --> SEC[CodeQL · Dependabot · secrets]
    Q --> P
    SEC --> P
```

## Composants

| Élément | Rôle |
|---|---|
| `index.html` | Hero, projets, méthode, cadre défensif, qualité, documentation |
| `assets/brand/` | Bannière, logo, marque, favicon, orbite du hero |
| `assets/icons/` | Icônes WebERA, BLUETeam, REDTeam |
| `assets/diagrams/` | Schémas SVG affichés dans les docs |
| `docs/` | Guides complets avec Mermaid |
| `.github/workflows/` | Qualité, déploiement Pages, étiquetage PR |

## Thème sombre / clair

- Variables CSS `--bg`, `--text`, `--muted`, `--line`, accents cyan/violet/vert.
- Préférence système respectée au premier affichage (`prefers-color-scheme`).
- Choix manuel mémorisé dans `localStorage` sous `tmdg-theme`, sans envoi réseau.
- Contraste vérifié dans les deux thèmes, y compris le terminal du hero.

## Responsive mobile

- Grilles fluides, cartes bento qui passent en une colonne sous 600 px.
- Navigation repliée en menu accessible (`aria-expanded`) sous 900 px.
- Boutons pleine largeur et cibles tactiles d’au moins 44 px sur mobile.
- Aucun défilement horizontal ; SVG fluides avec ratios réservés.

## Accessibilité et performance

Lien d’évitement, focus visible, titres hiérarchisés, textes alternatifs, `prefers-reduced-motion`, impression simplifiée, images SVG légères et JavaScript non bloquant pour le contenu.

## Sécurité de l’architecture

Surface minimale : pas de backend, pas de formulaire, pas de cookie, pas de script tiers. Les seuls liens sortants pointent vers GitHub et les trois projets reliés. Voir [SECURITE.md](SECURITE.md).
