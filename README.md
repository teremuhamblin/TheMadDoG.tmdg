<div align="center">

# ⟢ TheMadDoG.tmdg
### Portfolio sécurité · Red Team autorisée · Threat Intelligence

**Comprendre les systèmes. Réduire les risques. Rendre chaque résultat vérifiable.**

---

[![Site web](https://img.shields.io/badge/SITE%20WEB-en%20ligne-059669?style=for-the-badge)](https://teremuhamblin.github.io/TheMadDoG.tmdg/)
[![Périmètre](https://img.shields.io/badge/PÉRIMÈTRE-autorisé-059669?style=for-the-badge)](#-principes-opérationnels)
[![Approche](https://img.shields.io/badge/APPROCHE-validate--first-059669?style=for-the-badge)](#-méthode)
[![Docs](https://img.shields.io/badge/DOCUMENTATION-v1.4-059669?style=for-the-badge)](docs/README.md)
[![Version](https://img.shields.io/badge/VERSION-1.4%20stable-059669?style=for-the-badge)](CHANGELOG.md)

---

[🚀 Visiter le portfolio](https://teremuhamblin.github.io/TheMadDoG.tmdg/) · [Architecture](docs/ARCHITECTURE.md) · [Déploiement](docs/DEPLOIEMENT.md) · [Projets](docs/PROJETS.md) · [Feuille de route](docs/ROADMAP.md)

</div>

![Bannière abstraite du portfolio TheMadDoG.tmdg, motif géométrique violet et cyan](assets/brand/banner.svg)

> **À propos de ce dépôt :** `index.html` est l’interface web principale : autonome, responsive, avec HTML, CSS et JavaScript intégrés. Ce README sert de porte d’entrée, de résumé textuel accessible et d’index des ressources du projet.

## ◈ En bref

- **Nature :** portfolio statique publié sur GitHub Pages, sans dépendance de build.
- **Domaines :** sécurité applicative, émulation d’adversaire, threat intelligence, architecture défensive.
- **Cadre :** toute activité décrite suppose un mandat explicite et un périmètre borné.
- **Version :** 1.4 stable. Voir le [journal des versions](CHANGELOG.md).

---

## ◈ Navigation

| ID | Section du site | Ancre |
|:--:|:--|:--|
| `00` | Synthèse | [`#synthese`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#synthese) |
| `01` | Identité | [`#identite`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#identite) |
| `02` | Cycle de travail | [`#cycle`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#cycle) |
| `03` | Arsenal | [`#arsenal`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#arsenal) |
| `04` | Registre des projets | [`#operations`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#operations) |
| `05` | Validation | [`#validation`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#validation) |
| `06` | Collaboration | [`#communications`](https://teremuhamblin.github.io/TheMadDoG.tmdg/#communications) |

> **Légende :** les ancres suivent les identifiants de section du site. Les statuts et exemples restent déclaratifs tant qu’ils ne sont pas corroborés par des preuves publiques autorisées. Les badges ne constituent ni habilitation ni certification.

---

## ◈ Manifeste

Ce portfolio rassemble des axes de pratique en sécurité des systèmes, recherche, émulation d’adversaire et amélioration défensive. L’approche privilégie un mandat explicite, un périmètre borné, une validation proportionnée et une restitution utile.

> **Principe directeur :** travailler uniquement avec autorisation et transformer les constats en recommandations vérifiables.

Le site propose un thème sombre et clair, une navigation adaptée aux petits écrans, des repères visuels et des animations discrètes. Les préférences du navigateur peuvent influer sur l’affichage.

## ◈ Principes opérationnels

| Principe | Application |
|:--|:--|
| **Autorisation d’abord** | Accord explicite et règles d’engagement définis avant toute activité. |
| **Périmètre borné** | Cibles, comptes, environnements, calendrier et exclusions consignés. |
| **Impact minimal** | Approche non destructive et arrêt en cas d’effet inattendu. |
| **Données protégées** | Aucune donnée sensible dans les contenus publics ; collecte minimale. |
| **Divulgation responsable** | Coordination avec les responsables concernés avant publication. |
| **Résultats vérifiables** | Constats, limites et recommandations clairement documentés. |

> **Garde-fou :** la présentation d’un outil ou d’une technique n’autorise pas son utilisation sur un système tiers. Voir la [politique de sécurité](docs/SECURITE.md).

## ◈ Méthode

Le site illustre un cycle allant du cadrage à la restitution. Une activité s’arrête si l’autorisation, le périmètre ou les règles ne sont pas suffisamment clairs. Le schéma n’est pas une procédure technique d’intrusion.

```mermaid
flowchart LR
    A[Demande] --> B{Mandat et périmètre validés ?}
    B -- Non --> X[Stop · clarifier ou refuser]
    B -- Oui --> C[Cadrage et exclusions]
    C --> D[Observation proportionnée]
    D --> E{Vérification autorisée ?}
    E -- Non --> X
    E -- Oui --> F[Validation contrôlée]
    F --> G[Preuves minimales]
    G --> H[Rapport et remédiation]
    H --> I[Suivi et clôture]
```

> **Légende :** les losanges sont des contrôles d’autorisation. Le chemin `Stop` signifie qu’aucun test ne continue sans clarification.

## ◈ Domaines et outils

**Axes :** sécurité applicative, recherche en laboratoire, rétro-ingénierie, émulation d’adversaire, architecture défensive, renseignement sur les menaces, cloud, mobile et systèmes embarqués.

**Outils :** regroupés par usage (analyse réseau et inventaire autorisé, tests applicatifs, analyse binaire, télémétrie et détection, environnements de formation). Leur présence ne décrit pas une procédure d’exploitation.

## ◈ Registre des projets

| Projet | Orientation | Statut présenté sur le site |
|:--|:--|:--|
| ShadowStrike | Framework de laboratoire | Actif — à confirmer par des livrables liés |
| ZeroDay-Lab | Recherche en environnement dédié | Research |
| CTF-Mastermind | Formation et défis de compétition | En cours |
| ReconX | Automatisation d’inventaire autorisé | Bêta |
| SmartContract-Sentinel | Revue de contrats intelligents | Stable |

> **Légende — statut :** ces états proviennent du contenu du site et ne sont pas une validation indépendante. Fiches et limites : [index des projets](docs/PROJETS.md).

## ◈ Accessibilité et expérience

Le site propose un lien d’accès direct au contenu, une navigation balisée, des états de focus visibles et la prise en compte de la réduction des animations. Ces éléments sont à revérifier à chaque changement, notamment au clavier et sur mobile.

## ◈ Contribuer et signaler

- **Contribuer :** lisez le [guide de contribution](.github/CONTRIBUTING.md) avant d’ouvrir une pull request.
- **Vulnérabilité ou fuite de données :** ne créez pas de ticket public. Suivez la [politique de sécurité](docs/SECURITE.md).
- **Évolutions prévues :** consultez la [feuille de route](docs/ROADMAP.md).

## ◈ Documentation

- [Architecture du site](docs/ARCHITECTURE.md) — structure et fonctionnalités de `index.html`.
- [Guide de déploiement](docs/DEPLOIEMENT.md) — publication sur GitHub Pages.
- [Fiches projets](docs/PROJETS.md) — description, périmètres et limites.
- [Charte visuelle](docs/CHARTE_VISUELLE.md) — palette et règles de présentation.
- [Politique de sécurité](docs/SECURITE.md) — confidentialité et divulgation.
- [Feuille de route](docs/ROADMAP.md) — améliorations prévues.
- [Contribution](.github/CONTRIBUTING.md) — règles de modification.
- [Journal des versions](CHANGELOG.md) — historique des publications.
- [Structure du dépôt](docs/STRUCTURE.md) — arborescence et historique.

## ◈ Licence

Voir le fichier [LICENSE](LICENSE).

<div align="center">

**Penser comme un adversaire. Travailler avec autorisation. Livrer pour mieux défendre.**

[Ouvrir le portfolio web](https://teremuhamblin.github.io/TheMadDoG.tmdg/)

</div>
