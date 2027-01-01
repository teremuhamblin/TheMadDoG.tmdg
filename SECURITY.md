# Politique de sécurité

## Périmètre

Ce dépôt est un portfolio statique au contenu **autorisé et défensif uniquement**. Il ne contient ni secret, ni donnée personnelle, ni instruction facilitant un accès non autorisé.

## Versions suivies

| Version | Suivi |
|---|---|
| 1.5.x | Oui — version stable courante |
| < 1.5 | Non — mettre à jour vers la dernière release |

## Signaler une vulnérabilité

Utilisez le signalement privé GitHub : **Security and quality → Report a vulnerability** sur ce dépôt. N’ouvrez pas d’issue publique contenant un secret, une donnée personnelle ou un détail exploitable.

Indiquez : page ou fichier concerné, impact observé, étapes de reproduction sûres, date et niveau de confiance. Ne testez que des actifs vous appartenant ou couverts par un mandat écrit.

## Contrôles permanents

- CodeQL (code scanning) activé ; objectif **0 alerte ouverte**.
- Dependabot alerts et version updates activés ; objectif **0 alerte ouverte**.
- Secret scanning et push protection activés ; objectif **0 secret ouvert**.
- Workflows GitHub Actions à permissions minimales ; badges verts exigés avant release.
- Tout rouge est corrigé à sa cause exacte, jamais masqué ni ignoré sans justification écrite.

Voir aussi [docs/SECURITE.md](docs/SECURITE.md).
