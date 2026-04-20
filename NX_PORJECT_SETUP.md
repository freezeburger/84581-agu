# PROJECT SETUP : NX Flow

Guide rapide de mise en place d’un workspace **Nx** pour un projet **Angular + NestJS**, avec une librairie partagée.

---

## Objectif

Mettre en place un monorepo Nx contenant :

- une application frontend Angular
- une application backend NestJS
- une librairie partagée
- un outillage standard pour le développement quotidien

---

## Prérequis

- Node.js installé
- npm disponible
- VS Code recommandé
- extension **Nx Console** conseillée pour faciliter la génération et l’exploration du workspace

> Remarque : l’installation globale de `nx` est facultative. L’usage de `npx nx ...` reste parfaitement valable. :contentReference[oaicite:1]{index=1}

---

## 1. Ajouter les skills utiles

### Claude Code skill pack

```bash
npx skills add Kadajett/agent-nestjs-skills -a claude-code
````

### Angular skills

```bash
npx skills add https://github.com/angular/skills
```

---

## 2. Installer Nx

### Option A — installation globale

```bash
npm add --global nx
nx --version
```

### Option B — sans installation globale

```bash
npx nx --version
```

> L’installation globale permet d’appeler `nx` directement partout, mais elle n’est pas obligatoire. ([Nx][1])

---

## 3. Créer un nouveau workspace Nx

```bash
npx create-nx-workspace@latest
```

Cette commande initialise un nouveau workspace Nx. Les docs Nx proposent aussi des presets spécialisés lors de la création d’un workspace. ([Nx][2])

---

## 4. Ajouter les plugins nécessaires

### Recommandé

```bash
nx add @nx/angular
nx add @nx/nest
nx add @nx/js
```

### Alternative possible

```bash
npm i -D @nx/angular @nx/nest @nx/js
```

> `nx add` est préférable car Nx recommande de garder les versions des plugins synchronisées avec la version de `nx` pour éviter des erreurs difficiles à diagnostiquer. ([Nx][3])

---

## 5. Générer les projets principaux

### Application Angular

```bash
nx g @nx/angular:app apps/front-app
```

### Application NestJS

```bash
nx g @nx/nest:app apps/server-app
```

### Librairie partagée

```bash
nx g @nx/js:lib libs/shared-lib
```

Cette structure permet de séparer clairement :

* le frontend
* le backend
* le code commun partagé entre plusieurs projets

Les générateurs Nx pour Angular, Nest et JS/TypeScript sont prévus pour ce type d’organisation. ([Nx][3])

---

## 6. Supprimer un projet si nécessaire

```bash
# ancienne piste possible selon plugins / versions :
# nx g @nx/workspace:remove PROJECT
```

> À valider selon la version exacte de Nx et les plugins installés dans le workspace, car cette partie varie plus facilement d’une version à l’autre. Les commandes de génération et d’ajout de plugin sont mieux stabilisées dans la documentation officielle. ([Nx][4])

---

## 7. Intégration VS Code

Installer **Nx Console** dans VS Code pour :

* générer des apps et libs sans mémoriser toutes les options CLI
* visualiser les générateurs disponibles
* explorer plus facilement le workspace Nx

Nx Console est l’intégration officielle Nx pour VS Code. ([Nx][5])

---

# Commandes usuelles après la mise en œuvre

## Informations générales

### Vérifier la version de Nx

```bash
nx --version
```

### Lister les projets du workspace

```bash
nx show projects
```

### Inspecter un projet

```bash
nx show project front-app
```

Les docs Angular Nx citent notamment `nx show project <your-app-name>` pour vérifier qu’un plugin/projet est bien actif dans le workspace. ([Nx][3])

---

## Génération de code

### Générer un composant Angular

```bash
nx g @nx/angular:component features/home --project=front-app
```

### Générer un service Angular

```bash
nx g @nx/angular:service core/api --project=front-app
```

### Générer un module NestJS

```bash
nx g @nx/nest:module users --project=server-app
```

### Générer un controller NestJS

```bash
nx g @nx/nest:controller users --project=server-app
```

### Générer un service NestJS

```bash
nx g @nx/nest:service users --project=server-app
```

### Générer une librairie Nest dédiée

```bash
nx g @nx/nest:lib libs/server/users
```

Les plugins Angular et Nest pour Nx exposent des générateurs dédiés pour créer et gérer applications et bibliothèques dans le workspace. ([Nx][3])

---

## Exécution des projets

### Lancer le frontend Angular

```bash
nx serve front-app
```

### Lancer le backend NestJS

```bash
nx serve server-app
```

### Build du frontend

```bash
nx build front-app
```

### Build du backend

```bash
nx build server-app
```

---

## Tests et qualité

### Lancer les tests d’un projet

```bash
nx test front-app
nx test server-app
```

### Linter un projet

```bash
nx lint front-app
nx lint server-app
```

### Vérifier le typage

```bash
nx typecheck front-app
nx typecheck server-app
```

---

## Travail ciblé ou global

### Exécuter une cible sur plusieurs projets

```bash
nx run-many -t build
nx run-many -t test
nx run-many -t lint
```

### Exécuter une commande sur les projets affectés

```bash
nx affected -t build
nx affected -t test
nx affected -t lint
```

Nx met fortement l’accent sur l’optimisation des builds, du CI et de l’exécution ciblée des tâches dans les workspaces. ([Nx][6])

---

## Maintenance du workspace

### Synchroniser / mettre à jour les dépendances Nx

```bash
nx migrate latest
npm install
nx migrate --run-migrations
```

### Réinitialiser le cache local Nx

```bash
nx reset
```

---

## Structure recommandée

```txt
apps/
  front-app/
  server-app/

libs/
  shared-lib/
```

Exemple d’évolution possible :

```txt
apps/
  front-app/
  server-app/

libs/
  shared/
    dto/
    utils/
    types/
  front/
    ui/
    feature-users/
    data-access/
  server/
    core/
    users/
    auth/
```

Cette structuration reste cohérente avec un usage monorepo Angular + NestJS où l’on souhaite isoler le code partagé et organiser progressivement le découpage par domaine.

---

## Conseils pratiques

* privilégier `nx add` plutôt que l’installation manuelle des plugins
* garder les versions Nx alignées
* commencer simple : `front-app`, `server-app`, `shared-lib`
* extraire vers des librairies seulement quand un vrai besoin de partage apparaît
* utiliser Nx Console pour accélérer la prise en main
* réserver `libs/shared-*` aux éléments réellement transverses

---

## Résumé minimal

```bash
npx create-nx-workspace@latest

cd <workspace>

nx add @nx/angular
nx add @nx/nest
nx add @nx/js

nx g @nx/angular:app apps/front-app
nx g @nx/nest:app apps/server-app
nx g @nx/js:lib libs/shared-lib

nx serve front-app
nx serve server-app
```


[1]: https://nx.dev/docs/getting-started/installation?utm_source=chatgpt.com "Installation"
[2]: https://nx.dev/docs/getting-started/start-new-project?utm_source=chatgpt.com "Start a New Project"
[3]: https://nx.dev/docs/technologies/angular/introduction?utm_source=chatgpt.com "Angular Plugin for Nx"
[4]: https://nx.dev/docs/plugin-registry?utm_source=chatgpt.com "Nx Plugin Registry"
[5]: https://nx.dev/docs/getting-started/editor-setup?utm_source=chatgpt.com "Editor Integration"
[6]: https://nx.dev/?utm_source=chatgpt.com "Nx — Smart Monorepos · Fast Builds"
