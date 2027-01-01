# Déploiement — v1.5

> **Site publié :** https://teremuhamblin.github.io/TheMadDoG.tmdg/
> **Source :** branche `main`, workflow `.github/workflows/deploy.yml`, GitHub Actions.

```mermaid
sequenceDiagram
    participant Dev as Branche v1.5
    participant PR as Pull request
    participant CI as Actions qualité
    participant Main as main
    participant Pages as GitHub Pages
    Dev->>PR: Ouvrir la PR
    PR->>CI: Documentation, liens, SVG, secrets
    CI-->>PR: Checks verts exigés
    PR->>Main: Fusion après revue
    Main->>Pages: Workflow deploy.yml
    Pages-->>Dev: URL publique vérifiée
```

## Workflows

| Workflow | Déclencheur | Rôle | Badge |
|---|---|---|---|
| `quality.yml` — Documentation | push, PR, manuel | Fichiers requis, liens relatifs, SVG valides, motifs de secrets | Vert exigé |
| `deploy.yml` — Pages | push `main`, manuel | Publier le site statique sur GitHub Pages | Vert exigé |
| `pr-labeler.yml` | PR | Étiquettes selon les chemins modifiés | Vert exigé |
| CodeQL (configuration par défaut) | push, PR, planifié | Analyse du code | 0 alerte |

## Vérification en ligne

Après fusion sur `main` :

1. Attendre la fin verte du workflow **Déploiement GitHub Pages**.
2. Ouvrir l’URL publique et vérifier le titre, le hero et les badges.
3. Basculer thème sombre puis clair ; contrôler les contrastes.
4. Réduire la fenêtre à une largeur mobile ; ouvrir le menu, vérifier l’absence de défilement horizontal.
5. Suivre les liens WebERA, BLUETeam, REDTeam et documentation.
6. Contrôler [Security and quality](https://github.com/teremuhamblin/TheMadDoG.tmdg/security) : 0 alerte ouverte.

## En cas de rouge

Lire le journal du job, identifier la cause exacte (fichier manquant, lien cassé, YAML invalide, action obsolète, alerte réelle), corriger cette cause dans la branche, relancer et ne fusionner qu’une fois les checks verts. Ne jamais désactiver un contrôle pour faire passer une release.

## Retour arrière

Republier le dernier commit vert de `main` ou restaurer la release stable précédente, puis ouvrir une issue décrivant la cause et la correction.
