# Journal des versions

Toutes les évolutions notables de TheMadDoG.tmdg sont consignées ici. Format inspiré de Keep a Changelog ; versions sémantiques.

## [1.6] - 2027-01-01

### Ajouté

- Registre vivant des projets : `data/projects.json` (source unique), cartes WebERA v3.1.0, BLUETeam v1.1.0, REDTeam v1.1.0, ZERO-TRUST v1.0.0, OsintFR v1.3 et ProjectUFW v1.3.0, versions/statuts/dates vérifiés le 2027-01-01, repli statique aligné.
- Schémas SVG `assets/diagrams/cycle.svg` et `assets/diagrams/ecosysteme.svg`, affichés avec l’architecture sur le site et dans la documentation.
- Version anglaise du site (`en/index.html`, hreflang FR/EN) et du README (`README.en.md`).
- Guide `docs/REGISTRE.md` : état vérifié, cycle Mermaid de mise à jour, règles anti-invention de version.

### Modifié

- Accessibilité : contrastes renforcés dans les deux thèmes, focus visible, cibles 44 px, menu mobile `aria-expanded`, mouvement réduit.
- Performance : bannière `fetchpriority`, images `loading="lazy"` avec dimensions, `content-visibility:auto`, aucune ressource tierce.
- README FR : tableau du registre vivant et liens FR/EN ; workflow Documentation étendu au registre, aux schémas et aux marqueurs bilingues.

### Sécurité

- Objectif maintenu : 0 alerte ouverte CodeQL, Dependabot et secret scanning ; workflows et badges verts avant release.

## [1.5] - 2027-01-01

### Ajouté

- Design 2026 complet, visuels SVG refaits, thème sombre/clair, responsive mobile, documentation Mermaid/SVG, README raccourci.
- Projets reliés à WebERA, BLUETeam et REDTeam ; gouvernance SECURITY, SUPPORT, CONTRIBUTING, CODE_OF_CONDUCT, LICENSE.
- Workflow d’étiquetage des PR et configuration `.github/labeler.yml`.

### Modifié

- Actions GitHub mises à jour (checkout v7, configure-pages v6, upload-pages-artifact v5, deploy-pages v5, dependency-review v5, labeler v7), Dependabot hebdomadaire groupé, workflow Documentation renforcé.

### Corrigé

- Causes exactes des rouges : fichiers requis absents, configurations d’étiquettes dans `.github/workflows/`, liens relatifs, badge labeler.

## [1.4] - 2026-12-03

### Ajouté

- Critères de déclenchement, statuts et dates de réévaluation dans `docs/ROADMAP.md`, journal des décisions, liste de contrôle avant PR.
