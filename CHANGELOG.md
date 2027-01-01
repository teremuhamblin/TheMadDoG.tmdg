# Journal des versions

Toutes les évolutions notables de TheMadDoG.tmdg sont consignées ici. Format inspiré de Keep a Changelog ; versions sémantiques.

## [1.5] - 2027-01-01

### Ajouté

- Design 2026 complet : hero bento, verre dépoli, dégradés aurora, micro-interactions sobres.
- Visuels SVG refaits : bannière, logo, marque, favicon, orbite du hero, icônes WebERA/BLUETeam/REDTeam et schéma d’architecture.
- Thème sombre/clair avec préférence système et choix mémorisé localement.
- Responsive mobile vérifié : menu accessible, une colonne, cibles tactiles.
- Documentation complète avec diagrammes Mermaid et SVG affichés ; README raccourci.
- Projets reliés explicitement à WebERA, BLUETeam et REDTeam.
- Fichiers de gouvernance : `SECURITY.md`, `SUPPORT.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`.
- Workflow d’étiquetage des PR (`pr-labeler.yml`) et configuration `.github/labeler.yml`.

### Modifié

- Actions GitHub mises à jour : checkout v7, configure-pages v6, upload-pages-artifact v5, deploy-pages v5, dependency-review v5, labeler v7.
- Dependabot hebdomadaire groupé pour les actions GitHub.
- Workflow Documentation renforcé : fichiers requis, liens relatifs, SVG accessibles, workflows valides, motifs de secrets, marqueurs thème/mobile/projets.

### Corrigé

- Cause exacte du rouge Documentation : le workflow exigeait `structure.md` à la racine et `CONTRIBUTING.md`, absents ; chemins et fichiers corrigés.
- Cause exacte des workflows invalides : `label.yml` et `labeler.yml`, simples configurations, vivaient dans `.github/workflows/` ; déplacés/remplacés par une configuration et un vrai workflow.
- Contraste du terminal en thème clair et liens de documentation à casse incorrecte.
- Objectif Security and quality : 0 alerte CodeQL, Dependabot et secret scanning ; badges verts exigés avant release.

## [1.4] - 2026-12-03

### Ajouté

- Critères de déclenchement, statuts et dates de réévaluation dans `docs/ROADMAP.md`.
- Journal des décisions de la feuille de route.
- Liste de contrôle avant pull request et règles par zone dans `CONTRIBUTING.md`.

### Modifié

- Badge de documentation passé à v1.4.
- URL du site unifiée dans le README.
- Structure mise à jour avec l’historique.

### Inchangé

- `index.html` autonome, sans extraction CSS/JS.
- Statuts des projets déclaratifs.
