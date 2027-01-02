# Registre vivant des projets

Source unique : [`../data/projects.json`](../data/projects.json). Les pages FR (`index.html`) et EN (`en/index.html`) affichent des cartes statiques en repli, puis synchronisent version, statut et date depuis le registre en même origine, sans ressource tierce.

![Écosystème des six projets](../assets/diagrams/ecosysteme.svg)

## État vérifié le 2027-01-01

| Projet | Version | Statut | Release | Périmètre |
| --- | --- | --- | --- | --- |
| [WebERA](https://github.com/teremuhamblin/WebERA) | v3.1.0 | Stable | 2027-01-01 | Entraînement et évaluation web autorisés |
| [BLUETeam](https://github.com/teremuhamblin/BLUETeam) | v1.1.0 | Stable | 2026-12-31 | Défense, détection, durcissement, réponse |
| [REDTeam](https://github.com/teremuhamblin/REDTeam) | v1.1.0 | Stable | 2026-12-31 | Évaluation autorisée et contrôlée |
| [ZERO-TRUST](https://github.com/teremuhamblin/ZERO-TRUST) | v1.0.0 | Stable | 2026-12-30 | Zero Trust, moindre privilège |
| [OsintFR](https://github.com/teremuhamblin/OsintFR) | v1.3 | Actif | 2026-12-05 | OSINT responsable, sources publiques |
| [ProjectUFW](https://github.com/teremuhamblin/ProjectUFW) | v1.3.0 | Stable | 2026-12-26 | Pare-feu UFW défensif, preuves mesurées |

## Cycle de mise à jour

![Cycle défensif](../assets/diagrams/cycle.svg)

```mermaid
flowchart LR
    A[Release GitHub publiée] --> B[Vérifier tag et date]
    B --> C[Mettre à jour data/projects.json]
    C --> D[Aligner cartes FR et EN]
    D --> E[Aligner README.md et README.en.md]
    E --> F[Workflow Documentation vert]
    F --> G[Site Pages vérifié]
```

## Règles

1. Ne jamais inventer une version : reprendre le tag de la release Latest du dépôt.
2. Statut `Stable` pour une release stable récente, `Actif` sinon ; traduire `Actif` en `Active` côté EN.
3. Mettre à jour la date `updated` du JSON et la date de vérification affichée.
4. Garder les cartes statiques alignées : elles servent de repli si le JSON est injoignable.
5. Le workflow Documentation contrôle le JSON, les versions et les marqueurs FR/EN.

Retour : [documentation](README.md) · [projets](PROJETS.md) · [architecture](ARCHITECTURE.md)


## Fraîcheur du registre

Si la date de vérification affichée date de plus de 30 jours, relire les releases Latest des six projets avant de citer leurs versions. Une version non revérifiée doit être présentée comme « dernière version vérifiée le … », jamais comme la version courante.
