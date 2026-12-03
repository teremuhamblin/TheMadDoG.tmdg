# Guide de contribution

Merci de votre intérêt pour **TheMadDoG.tmdg**. Ce dépôt contient un portfolio statique (`index.html` autonome) et sa documentation. Ce guide décrit comment proposer une modification utile, sûre et facile à relire.

## Principes

- **Confidentialité d'abord :** aucune donnée sensible dans le dépôt (identifiants, clés, adresses IP, données client, preuves brutes, informations personnelles). Voir [docs/SECURITE.md](docs/SECURITE.md).
- **Aucune instruction d'exploitation :** le contenu présente des approches, des outils et des résultats. Il ne fournit pas de procédure d'intrusion, de charge utile ni de cible tierce.
- **Autorisation :** la présentation d'un outil ou d'une technique n'autorise pas son usage sur un système tiers.
- **Statuts déclaratifs :** les statuts de projets ne sont pas une validation indépendante. Ne les modifiez pas sans livrable public lié.
- **Simplicité :** une modification doit rester simple à relire et à maintenir.

## Signaler un problème

- **Vulnérabilité ou fuite de données :** ne créez pas de ticket public. Suivez la procédure de [docs/SECURITE.md](docs/SECURITE.md) (contact privé, à ajuster).
- **Bug d'affichage, lien cassé, faute, accessibilité :** ouvrez un ticket avec:
  - la page ou la section concernée (ancre, par exemple `#cycle`);
  - le navigateur, l'appareil et le thème (clair ou sombre);
  - les étapes pour reproduire et une capture d'écran si possible.

## Proposer une modification

1. Ouvrez un ticket pour les changements importants (structure, design, nouvelle section) avant de coder.
2. Créez une branche à partir de la branche principale, par exemple `docs/corrige-liens` ou `site/theme-sombre-contraste`.
3. Faites des changements ciblés, un sujet par pull request.
4. Vérifiez la liste de contrôle ci-dessous.
5. Ouvrez la pull request avec une description claire: contexte, changements, captures avant/après si l'affichage change.

### Convention de commits

Format recommandé: `type: résumé court à l'impératif`.

| Type | Usage |
|:--|:--|
| `feat` | Nouvelle fonctionnalité ou section |
| `fix` | Correction de bug ou de lien |
| `docs` | Documentation uniquement |
| `style` | Mise en forme sans effet fonctionnel |
| `refactor` | Réorganisation sans changement de comportement |
| `chore` | Maintenance |

## Règles par zone

### `index.html`

- Le fichier reste autonome (HTML, CSS et JavaScript intégrés) tant que la feuille de route n'en décide pas autrement. Voir [docs/ROADMAP.md](docs/ROADMAP.md).
- Aucune dépendance externe non justifiée (CDN, script tiers, traceur).
- Respectez la palette et la typographie de [docs/CHARTE_VISUELLE.md](docs/CHARTE_VISUELLE.md).
- Conservez les identifiants de section: ils servent d'ancres dans le README.
- Testez les thèmes clair et sombre.

### Accessibilité

- Navigation au clavier complète et focus visible.
- Lien d'accès direct au contenu conservé.
- Respect de `prefers-reduced-motion`.
- Contraste suffisant dans les deux thèmes.
- Texte alternatif pour les images et illustrations.

### Documentation (`README.md`, `docs/`)

- Rédigez en français clair et concis.
- Utilisez des liens relatifs pour les fichiers du dépôt.
- Gardez le README, `structure.md` et `docs/` cohérents entre eux.
- Si vous ajoutez, déplacez ou supprimez un fichier, mettez à jour `structure.md`.
- Si vous changez la documentation de façon notable, mettez à jour le numéro de version du badge « Documentation ».

### Illustrations (`assets/brand/`)

- Format SVG, créations originales ou libres de droits avec mention de la source.
- Mettez à jour `assets/brand/README.md` pour toute nouvelle illustration.
- Pas de métadonnées personnelles dans les fichiers.

## Liste de contrôle avant pull request

- [ ] Aucune donnée sensible ni information personnelle.
- [ ] Aucun contenu opérationnel d'exploitation.
- [ ] Le site s'ouvre sans erreur dans la console du navigateur.
- [ ] Thèmes clair et sombre vérifiés.
- [ ] Affichage mobile vérifié.
- [ ] Navigation clavier vérifiée.
- [ ] Liens et ancres fonctionnels.
- [ ] `structure.md` et la documentation à jour si nécessaire.
- [ ] Description de la PR complète.

## Revue et fusion

- Chaque pull request est relue avant fusion.
- Les retours portent sur le contenu, jamais sur la personne.
- Le responsable du dépôt peut demander des changements, reporter ou refuser une contribution qui ne respecte pas ces règles.
- Les pistes d'évolution suivent [docs/ROADMAP.md](docs/ROADMAP.md): une proposition hors feuille de route fait d'abord l'objet d'un ticket.

## Code de conduite

Soyez respectueux, factuel et constructif. Le harcèlement, les attaques personnelles et les contenus visant à nuire à des tiers sont exclus.

## Licence

En contribuant, vous acceptez que votre contribution soit publiée sous la licence du dépôt (à ajuster: aucune licence n'apparaît dans votre structure actuelle, pensez à en ajouter une).
