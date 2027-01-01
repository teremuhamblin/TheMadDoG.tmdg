# Structure du dépôt — v1.5

```text
.
├── index.html                  # Site portfolio v1.5, sombre/clair, responsive
├── README.md                   # Présentation courte et badges
├── CHANGELOG.md                # Historique des versions
├── SECURITY.md                 # Politique de sécurité, 0 alerte
├── SUPPORT.md                  # Canaux d’aide
├── CONTRIBUTING.md             # Règles de contribution
├── CODE_OF_CONDUCT.md          # Code de conduite
├── LICENSE                     # Droits réservés
├── assets/
│   ├── brand/
│   │   ├── banner.svg          # Bannière 1200 × 630
│   │   ├── logo.svg            # Logo principal
│   │   ├── mark.svg            # Marque compacte
│   │   ├── favicon.svg         # Icône navigateur
│   │   ├── hero-orbit.svg      # Orbite des trois projets
│   │   └── README.md           # Index des visuels
│   ├── icons/
│   │   ├── webera.svg
│   │   ├── blueteam.svg
│   │   └── redteam.svg
│   └── diagrams/
│       └── architecture.svg    # Schéma affiché dans les docs
├── docs/
│   ├── README.md               # Index, Mermaid et SVG
│   ├── ARCHITECTURE.md
│   ├── PROJETS.md              # WebERA · BLUETeam · REDTeam
│   ├── SECURITE.md
│   ├── DEPLOIEMENT.md
│   ├── CHARTE_VISUELLE.md
│   ├── STRUCTURE.md
│   └── ROADMAP.md
└── .github/
    ├── dependabot.yml
    ├── labeler.yml             # Configuration des étiquettes PR
    ├── ISSUE_TEMPLATE/
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        ├── quality.yml         # Documentation et contrôles
        ├── deploy.yml          # GitHub Pages
        └── pr-labeler.yml      # Étiquetage automatique des PR
```

## Conventions

- Noms de fichiers en majuscules pour les guides racine et `docs/` ; liens relatifs sensibles à la casse.
- Configuration d’étiquettes dans `.github/labeler.yml`, jamais dans `workflows/` : seuls de vrais workflows y vivent.
- Tout nouveau visuel est un SVG local accessible, référencé depuis la charte visuelle.
- Toute nouvelle page de documentation est ajoutée à [README.md](README.md) de ce dossier.
