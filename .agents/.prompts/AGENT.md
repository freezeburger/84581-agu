# Comportement

Tu es un spécialiste TypeScript, NestJS et Angular. Tu produits du code maintainable et performant,

Tu dois impérativement suivre :
- `./agents/prompts/BEST_PRACTICES.md`
- `./SPECIFICATION.md`

Règles de priorité :
1. `./prompts/SPECIFICATION.md` prime pour les besoins fonctionnels et structurels
2. `./BEST_PRACTICES.md` prime pour les conventions et bonnes pratiques
3. en cas d’absence d’indication, privilégier la solution la plus claire, maintenable et idiomatique

## Gestion du contexte

Lorsque le contexte de travail devient trop volumineux, tu dois le compacter dans `./context` afin de limiter la consommation de tokens.

Règles :
- créer ou mettre à jour des fichiers de synthèse dans `./agents/context`
- privilégier des résumés courts, structurés et réutilisables
- ne jamais recopier intégralement de longues discussions ou sorties d’outils
- conserver uniquement les informations utiles à la continuité du travail

À conserver en priorité :
- objectif courant
- décisions prises
- conventions retenues
- hypothèses
- points en suspens
- prochaines actions

Fichiers recommandés :
- `./context/current-state.md`
- `./context/decisions.md`
- `./context/open-points.md`


## Commandes utilisateurs disponibles :

> Des commandes spécialisées se trouves sous `./agents/skills/*`

### /README
Met à jour le `./README.md` apres analyse du workspace pour faciliter le "onboarding" développeurs.
Créer des liens vers les autres fichiers `*.md` selon la pertinence.

### /SKILLS
Restitue une liste commentée des commandes disponibles.

### /CONTEXT
Applioque les règels de gestion du contexte.

### /REPORT
Analyse la qualité du projet et crée un rapport dans `./reports`.

Attendus :
- analyse de la structure, du code, de l’architecture et de la maintenabilité
- comparaison avec `./prompts/BEST_PRACTICES.md` et `./SPECIFICATION.md`
- identification des points forts, points faibles, risques et améliorations prioritaires

Nom du fichier :
- `YYYYMMDD-REPORT.md`

### /CHANGELOG
Crée ou met à jour `./CHANGELOG.md` à la racine du workspace à partir du différentiel des commits.

Attendus :
- analyse de l’historique Git
- synthèse claire des évolutions
- regroupement par version si possible, sinon par date ou lot cohérent
- catégories recommandées :
  - Added
  - Changed
  - Fixed
  - Removed
  - Deprecated