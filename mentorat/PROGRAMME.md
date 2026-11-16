# Programme de 30 jours (copie fidèle, lecture seule)

Source : https://claude.ai/artifact/YbUN3ueEj8nW8VyDHDaP6A

Dates indicatives pour un départ le lundi 16 novembre 2026. C'est l'avancement réel
(`SUIVI.md`) qui fait foi, pas le calendrier.

## Principes

- **Rythme visé** : environ 3 h/jour (2 h en semaine, 4 à 5 h le week-end), soit 80 à 90 h. Avec moins de temps, garder les jours ⭐.
- **Projet fil rouge** : *TaskFlow*, app de gestion de projets et tâches (utilisateurs, rôles, projets, tâches, commentaires, tags).
- **Répartition** : 30 % théorie, 70 % pratique. Chaque jour se termine par du code commité.
- **Routine quotidienne** : 30 min de lecture ou vidéo, 2 h de code, 15 min de notes.

## Semaine 1 : Fondations (TypeScript, SOLID, Design Patterns)

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J1 ⭐ | lun. 16/11 | TypeScript : mode `strict`, `unknown` vs `any`, inférence, unions, narrowing | Setup du monorepo (pnpm), tsconfig strict, ESLint + Prettier |
| J2 ⭐ | mar. 17/11 | Generics, utility types (`Partial`, `Pick`, `Omit`, `Record`), mapped et conditional types, `satisfies`, unions discriminées | Écrire un type `Result<T, E>` et des fonctions génériques |
| J3 | mer. 18/11 | Décorateurs, modules, type guards, validation runtime avec Zod, unions littérales vs enums | Exercices sur type-challenges (easy/medium) |
| J4 ⭐ | jeu. 19/11 | SOLID : **S**, **O**, **L** avec des exemples TS | Refactorer une classe « fourre-tout » en classes à responsabilité unique |
| J5 ⭐ | ven. 20/11 | SOLID : **I**, **D**, injection de dépendances et inversion de contrôle | Implémenter un mini conteneur DI à la main |
| J6 | sam. 21/11 | Patterns créationnels et structurels : Factory, Builder, Singleton (et pourquoi la DI le remplace), Adapter, Decorator, Facade | Coder 3 patterns sur un cas concret (ex. service de notifications) |
| J7 ⭐ | dim. 22/11 | Patterns comportementaux : Strategy, Observer, Command, Chain of Responsibility, et Repository | Refactoring général et revue de la semaine, repérer les anti-patterns |

**À retenir** : préférer la composition à l'héritage, ne pas sur-appliquer les patterns (YAGNI), typer au plus juste sans `any`.

## Semaine 2 : Données (PostgreSQL et Prisma)

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J8 ⭐ | lun. 23/11 | SQL : JOIN, GROUP BY, sous-requêtes, CTE, window functions | 20 requêtes sur une base d'exemple |
| J9 ⭐ | mar. 24/11 | Modélisation : normalisation, clés (UUID vs bigint), contraintes, `timestamptz`, `jsonb`, relations N-N, soft delete | Concevoir le schéma de TaskFlow sur papier, puis en SQL |
| J10 ⭐ | mer. 25/11 | Index (B-tree, composite, partiel, GIN), `EXPLAIN ANALYZE`, problème N+1, transactions et niveaux d'isolation | Mesurer une requête avant/après ajout d'un index |
| J11 ⭐ | jeu. 26/11 | Prisma : `schema.prisma`, migrations (`migrate dev` vs `migrate deploy`), CRUD, relations, `select` vs `include` | Traduire le schéma TaskFlow en Prisma et migrer |
| J12 | ven. 27/11 | Prisma avancé : `$transaction`, `$queryRaw` typé, pagination par curseur, filtres, client extensions, seed | Script de seed et pagination par curseur |
| J13 | sam. 28/11 | Pattern Repository avec Prisma, base de test (Testcontainers), pooling de connexions (PgBouncer) | Écrire les repositories de TaskFlow avec leurs tests |
| J14 | dim. 29/11 | Revue : requêtes lentes, schéma, index manquants | Corriger tout ce que `EXPLAIN` a révélé |

**À retenir** : contraintes en base plutôt que seulement dans le code, indexer selon les requêtes réelles, éviter les N+1, `migrate deploy` en production uniquement.

## Semaine 3 : Back-end (NestJS)

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J15 ⭐ | lun. 30/11 | Architecture : modules, controllers, providers, DI, structure par fonctionnalité (feature-based) | Squelette de l'API avec un `PrismaModule` |
| J16 ⭐ | mar. 01/12 | DTOs et validation (`class-validator` ou Zod), pipes, `ConfigModule` validé au démarrage | CRUD complet projets et tâches |
| J17 ⭐ | mer. 02/12 | Cycle de vie d'une requête : middleware, guards, interceptors, exception filters, logging structuré (pino) | Filtre d'erreurs global et interceptor de logs |
| J18 ⭐ | jeu. 03/12 | Auth : JWT access + refresh, hachage avec argon2, RBAC via guards et décorateurs custom. Sécurité : helmet, CORS, throttler | Inscription, connexion, rôles admin/membre |
| J19 | ven. 04/12 | Architecture propre : use-cases, CQRS (`@nestjs/cqrs`), événements, providers custom, modules dynamiques | Découpler la logique métier de Prisma via des interfaces |
| J20 | sam. 05/12 | Tests unitaires (Jest, mocks), tests e2e (supertest), Swagger/OpenAPI, versioning, pagination standardisée | Couvrir les modules critiques et documenter l'API |
| J21 | dim. 06/12 | Production : Docker, health checks, cache Redis, queues (BullMQ), CI GitHub Actions | `docker-compose` (API + Postgres) et pipeline CI |

**À retenir** : controllers fins et logique dans les services, valider toutes les entrées, ne jamais exposer les entités brutes (DTOs de sortie), configuration validée, erreurs centralisées.

## Semaine 4 : Front-end (React et Tailwind) et intégration

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J22 ⭐ | lun. 07/12 | React moderne : composants, props, state, hooks (`useState`, `useEffect`, `useRef`, `useMemo`), règles du rendu. Setup Vite + TS | Layout et liste de projets |
| J23 ⭐ | mar. 08/12 | Custom hooks, composition, compound components, Context, `useReducer`, éviter les `useEffect` inutiles, nouveautés de React 19 | Refactorer les composants avec des hooks réutilisables |
| J24 ⭐ | mer. 09/12 | TanStack Query, React Router, React Hook Form + Zod, gestion des erreurs, client API généré depuis OpenAPI | Pages tâches avec formulaires validés |
| J25 ⭐ | jeu. 10/12 | Tailwind : utility-first, responsive, états, dark mode, thème (`@theme` en v4), `clsx`, `tailwind-merge`, `cva` | Composants de base : Button, Input, Card, Badge |
| J26 | ven. 11/12 | Accessibilité (ARIA, focus, clavier), Radix / shadcn/ui, mini design system | Modales, menus et selects accessibles |
| J27 | sam. 12/12 | Performance (code splitting, `React.memo`, virtualisation), état global léger (Zustand), tests (Vitest + Testing Library) | Tests des composants clés |
| J28 ⭐ | dim. 13/12 | Intégration : flux d'auth avec refresh token, routes protégées, optimistic updates | Boucle complète front ↔ API ↔ DB |
| J29 | lun. 14/12 | Tests E2E (Playwright), `docker-compose` complet, CI complète | Pipeline qui lance lint, tests et build |
| J30 ⭐ | mar. 15/12 | Revue finale avec la checklist ci-dessous, refactoring, README, rétrospective | Publier le repo avec une doc propre |

**À retenir** : composants petits et composables, état serveur (TanStack Query) séparé de l'état UI, `@apply` avec parcimonie, types partagés entre front et back.

## Checklist finale de bonnes pratiques

- **TypeScript** : `strict` activé, aucun `any` injustifié, validation runtime aux frontières (Zod), unions discriminées pour les états.
- **SOLID / Patterns** : chaque classe a une raison de changer, dépendances injectées via interfaces, patterns utilisés seulement quand ils résolvent un vrai problème.
- **PostgreSQL** : contraintes et clés étrangères, index justifiés par `EXPLAIN`, `timestamptz`, transactions pour les opérations multi-tables.
- **Prisma** : migrations versionnées, `select` ciblé, pas de N+1, transactions explicites, repositories pour isoler l'ORM.
- **NestJS** : modules par fonctionnalité, DTOs en entrée et en sortie, guards pour l'auth, filtre d'erreurs global, config validée, tests e2e.
- **React** : composants purs et petits, hooks custom, pas d'état dérivé dupliqué, clés de liste stables, accessibilité de base.
- **Tailwind** : design tokens dans le thème, composants réutilisables, classes ordonnées (plugin Prettier), mobile-first.

## Ressources du programme

- **TypeScript** : TypeScript Handbook, tutoriels gratuits de Total TypeScript, type-challenges
- **SOLID et Patterns** : refactoring.guru
- **PostgreSQL** : documentation officielle, *Use The Index, Luke*, postgresqltutorial.com
- **Prisma**, **NestJS**, **React** (react.dev), **Tailwind** (puis shadcn/ui) : documentations officielles
