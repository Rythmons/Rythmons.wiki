# Stack Technique & Architecture

- **Pour la navigation complète de la documentation, consultez [Documentation - Rythmons (DOCS_NAVIGATION.md)](DOCS_NAVIGATION.md)**

---

## 1. Monorepo & Orchestration

- **Turborepo** : monorepo unifié pour le web, le mobile et l'API, cache de build, pipelines CI/CD partagés.

## 2. Web Frontend

- **Next.js** (App Router + API Routes) : framework React pour SSR/SSG/hybrid, routage déclaratif et API intégrées.

## 3. Native Frontend

- **React Native + NativeWind** (Expo) : UI Tailwind-like pour mobile, partage de composants et 100 % TypeScript.

## 4. Backend & API

- **Next.js API Routes** exposées en **tRPC** : APIs end-to-end typées, pas de code de sérialisation manuel.

## 5. Runtime

- **Node.js** : runtime JavaScript stable et performant.

## 6. Base de données & ORM

- **PostgreSQL** (Neon Postgres serverless) : base SQL relationnelle, hébergée serverless.
- **Prisma** : ORM TypeScript-first, génération automatique de types, migrations gérées via shadow-DB / `db push` en prototypage.

## 7. Authentification

- **Better Auth** : solution légère pour Next.js, sécurisation des routes et gestion des utilisateurs.

## 8. Package Manager

- **pnpm** : installation rapide et économie d'espace disque.

## 9. Add-ons & Outils de Dev

- **PWA** : configuration de base pour Progressive Web App.
- **Biome** : linting et formatting (alternative à Prettier/ESLint).
- **Husky + lint-staged** : hooks Git pour garantir la qualité du code.

---

## Commande d'Initialisation

Exécutez pour générer la structure complète du projet :

```bash
pnpm create better-t-stack@latest Rythmons --yes --frontend next native-nativewind --backend next --runtime node --database postgres --orm prisma --db-setup neon --package-manager pnpm --addons biome husky pwa turborepo
```