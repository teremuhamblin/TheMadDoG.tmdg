# Feuille de route

> Pistes d'évolution de **TheMadDoG.tmdg**. Chaque piste est conditionnelle: elle n'est lancée que si son critère de déclenchement est atteint. Les engagements de confidentialité de [SECURITE.md](SECURITE.md) priment sur toute amélioration.

**Dernière mise à jour :** 2026-12-03
**Prochaine réévaluation globale :** 2027-03-03 (trimestrielle)

## Statuts

| Statut | Signification |
|:--|:--|
| À évaluer | Idée identifiée, critère de déclenchement non atteint. |
| Décidé | Critère atteint, travail planifié. |
| En cours | Implémentation commencée. |
| Terminé | Livré et documenté. |
| Rejeté | Écarté, avec justification consignée. |

## Vue d'ensemble

| # | Piste | Priorité | Statut | Responsable | Réévaluation |
|:--:|:--|:--:|:--|:--|:--|
| 1 | Test visuel léger (thèmes clair et sombre) | 1 | À évaluer | @teremuhamblin | 2027-03-03 |
| 2 | Aperçus automatisés des pull requests | 2 | À évaluer | @teremuhamblin | 2027-03-03 |
| 3 | Automatisations de vérification documentaire | 3 | À évaluer | @teremuhamblin | 2027-03-03 |
| 4 | Extraction CSS/JavaScript | 4 | À évaluer | @teremuhamblin | 2027-06-03 |
| 5 | Archive expurgée de rapports ou validations | 5 | À évaluer | @teremuhamblin | 2027-06-03 |
| 6 | Traduction | 6 | À évaluer | @teremuhamblin | 2027-06-03 |

## Détail des pistes

### 1. Test visuel léger (thèmes clair et sombre)

- **Objectif :** détecter les régressions d'affichage entre les thèmes clair et sombre.
- **Critère de déclenchement :** une régression visuelle a été constatée, ou `index.html` a reçu 3 modifications de style ou plus en un trimestre.
- **Action prévue :** Playwright sur `index.html`, avec `colorScheme` clair puis sombre, `reducedMotion: 'reduce'`, 2 à 4 captures (bureau et mobile). Exécution manuelle d'abord, puis GitHub Actions.
- **Critère d'abandon :** faux positifs fréquents ou maintenance supérieure au bénéfice.
- **Statut :** À évaluer

### 2. Aperçus automatisés des pull requests

- **Objectif :** relire le rendu d'une PR sans la cloner.
- **Critère de déclenchement :** au moins 3 PR par trimestre modifient `index.html`, ou il y a des contributeurs externes.
- **Action prévue :** workflow GitHub Actions publiant un artefact; service d'aperçu externe seulement si l'artefact est insuffisant.
- **Contrainte :** aucun secret ni donnée sensible exposé dans les aperçus.
- **Statut :** À évaluer

### 3. Automatisations de vérification documentaire

- **Objectif :** garder la documentation cohérente.
- **Critère de déclenchement :** critères de vérification stables et écrits (liens, arborescence, version).
- **Action prévue :** contrôle des liens Markdown cassés, cohérence entre `structure.md` et l'arborescence réelle, cohérence du numéro de version de la documentation (badge v1.3).
- **Critère d'abandon :** contrôles trop bruyants ou régulièrement ignorés.
- **Statut :** À évaluer

### 4. Extraction CSS/JavaScript

- **Objectif :** simplifier la maintenance de `index.html`.
- **Critère de déclenchement :** `index.html` dépasse environ 1500 lignes, ou les conflits de fusion deviennent fréquents.
- **Compromis :** le fichier autonome est un avantage de portabilité; l'extraction ne se fait que si elle simplifie réellement la maintenance.
- **Impact documentaire :** mettre à jour `ARCHITECTURE.md`, `structure.md` et `README.md`.
- **Statut :** À évaluer

### 5. Archive expurgée de rapports ou validations

- **Objectif :** montrer des exemples de livrables sans risque.
- **Critère de déclenchement :** une liste de contrôle d'expurgation validée et conforme à [SECURITE.md](SECURITE.md).
- **Garde-fous :** aucune donnée client, adresse IP, identifiant ni preuve brute; accord écrit de la partie concernée; relecture avant toute publication.
- **Critère d'abandon :** impossibilité de garantir l'anonymisation.
- **Statut :** À évaluer

### 6. Traduction

- **Objectif :** élargir l'audience.
- **Critère de déclenchement :** un plan de mise à jour est défini et un responsable identifié.
- **Périmètre minimal :** `README.md` et page d'accueil, avec mention de la date de dernière synchronisation.
- **Critère d'abandon :** version traduite en retard de plus d'un trimestre.
- **Statut :** À évaluer

## Journal des décisions

| Date | Piste | Décision | Justification |
|:--|:--|:--|:--|
| 2026-12-03 | Toutes | Création de la feuille de route | Format avec critères de déclenchement mesurables. |

## Règles de maintenance

- Réévaluer chaque piste à sa date prévue et mettre à jour le statut.
- Consigner toute décision, y compris les rejets, dans le journal.
- Ne pas lancer une piste dont le critère de déclenchement n'est pas atteint.
- Mettre à jour `structure.md` et le badge de version de la documentation après chaque changement notable.
