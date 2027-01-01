# Projets reliés — v1.5

![Orbite défensive reliant WebERA, BLUETeam et REDTeam](../assets/brand/hero-orbit.svg)

Trois dépôts, trois rôles complémentaires, un même cadre : **autorisation explicite, défense, preuve**. Le portfolio ne fusionne pas les périmètres ; il rend la boucle lisible.

```mermaid
flowchart LR
    W[WebERA<br>analyse web défensive] -->|surface et durcissement| B[BLUETeam<br>détection et réponse]
    B -->|contrôles à éprouver| R[REDTeam<br>émulation sous mandat]
    R -->|constats validés| W
    R -->|remédiation et retest| B
    P[TheMadDoG.tmdg<br>portfolio et preuve] -.-> W
    P -.-> B
    P -.-> R
```

## WebERA — analyse web défensive

![Icône WebERA](../assets/icons/webera.svg)

- **Rôle :** évaluer et durcir des applications web dans un cadre autorisé.
- **Entrées :** périmètre écrit, actifs déclarés, règles d’engagement.
- **Sorties :** constats priorisés par le risque, preuves minimales, remédiations.
- **Lien :** https://github.com/teremuhamblin/WebERA

## BLUETeam — détection et réponse

![Icône BLUETeam](../assets/icons/blueteam.svg)

- **Rôle :** détecter, analyser, contenir et répondre aux incidents.
- **Entrées :** journaux utiles, alertes, contexte métier, playbooks.
- **Sorties :** triage, containment, éradication, retour d’expérience, contrôles améliorés.
- **Lien :** https://github.com/teremuhamblin/BLUETeam

## REDTeam — émulation strictement autorisée

![Icône REDTeam](../assets/icons/redteam.svg)

- **Rôle :** éprouver les défenses uniquement sous mandat écrit et supervision.
- **Garde-fous :** périmètre borné, fenêtre d’exercice, critères d’arrêt, contacts d’urgence.
- **Sorties :** chronologie, impact démontré sans dommage, recommandations, retest.
- **Lien :** https://github.com/teremuhamblin/REDTeam

## Règles communes

1. Aucune action sans mandat explicite ; le doute arrête l’exercice.
2. Données minimales, jamais de secret ni de donnée personnelle publiée.
3. Faits, hypothèses et limites séparés dans chaque restitution.
4. Fermeture seulement après remédiation vérifiée ou risque accepté par écrit.

Voir [SECURITE.md](SECURITE.md) et la [politique de sécurité](../SECURITY.md).
