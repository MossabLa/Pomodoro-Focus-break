# Programme avancé de 30 jours (niveau 2, figé, lecture seule)

Suite directe du programme de niveau 1 (`mentorat/PROGRAMME.md` : TypeScript, SOLID,
Design Patterns, PostgreSQL, Prisma, NestJS, React, Tailwind). Mêmes technologies, niveau
supérieur : on passe de « écrire du code propre » à « concevoir, faire tenir en charge,
sécuriser, observer et faire évoluer un vrai produit ».

Départ le vendredi 18 décembre 2026, J30 le samedi 16 janvier 2027. C'est l'avancement
réel (`SUIVI.md`) qui fait foi, pas le calendrier.

## Principes

- **Prérequis** : le programme de niveau 1. J1 commence par un diagnostic de 20 min ; une
  lacune de niveau 1 se comble en rappel ciblé, sans changer le programme.
- **Rythme visé** : 2 h en semaine, 4 à 5 h le week-end (80 à 90 h). Avec moins de temps, garder les jours ⭐.
- **Projet fil rouge** : *TaskFlow Pro*, l'évolution de TaskFlow en SaaS multi-organisations :
  domaine modélisé en DDD, isolation des données par tenant, journal d'audit, temps réel,
  traitements asynchrones fiables, observabilité et déploiement réel.
- **Répartition** : 25 % théorie, 75 % pratique. Chaque jour se termine par du code commité
  **et** une note de décision (ADR courte) quand un choix d'architecture est fait.
- **Contraintes de code** : `strict`, aucun `any`, `as` ou `!` non justifié par écrit, tests sur chaque fonctionnalité.

## Semaine 1 : TypeScript avancé et architecture

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J1 ⭐ | ven. 18/12 | Diagnostic de niveau 1 · Programmation au niveau des types : `infer`, conditional types distributifs, template literal types, types récursifs, variance (`in`/`out`) | Typer un routeur de chemins (`/projects/:id`) qui déduit les paramètres |
| J2 ⭐ | sam. 19/12 | Types « nominaux » : branded types, `unique symbol`, parse-don't-validate, rendre les états impossibles irreprésentables, `const` type parameters, `NoInfer` | Identifiants et valeurs métier brandés pour TaskFlow Pro (`ProjectId`, `Email`…) |
| J3 | dim. 20/12 | Gestion d'erreurs typée : `Result` / `Either`, erreurs en unions discriminées, découverte d'Effect et neverthrow, exhaustivité avec `never` | Remplacer les `throw` d'un module par des erreurs typées |
| J4 ⭐ | lun. 21/12 | DDD tactique : entités, value objects, agrégats et invariants, événements de domaine, langage ubiquitaire | Modéliser l'agrégat `Project` (tâches, membres, règles) sans framework |
| J5 ⭐ | mar. 22/12 | Architecture hexagonale (ports et adaptateurs) et clean architecture, monolithe modulaire, frontières de modules contrôlées (dependency-cruiser) | Découper TaskFlow Pro en modules avec règles de dépendances vérifiées en CI |
| J6 | mer. 23/12 | Patterns d'application : Unit of Work, Specification, Outbox, Mediator, Anti-Corruption Layer · antipatterns d'architecture | Implémenter Specification et Unit of Work sur le domaine |
| J7 ⭐ | jeu. 24/12 | Revue de la semaine, ADR, tests d'architecture et tests de propriétés (fast-check) + **Évaluation n° 1** | Tests de propriétés sur les invariants de l'agrégat |

**À retenir** : le type doit porter la règle métier, le domaine ne dépend de rien, chaque pattern répond à une douleur réelle et documentée.

## Semaine 2 : PostgreSQL et Prisma en profondeur

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J8 ⭐ | ven. 25/12 | Internes : MVCC, VACUUM, verrous (row / advisory), deadlocks, anomalies par niveau d'isolation, `SERIALIZABLE` avec retry | Reproduire un lost update et un deadlock, puis les corriger |
| J9 ⭐ | sam. 26/12 | Index avancés : couvrants (`INCLUDE`), expression, partiels, BRIN, GIN + `pg_trgm`, recherche plein texte (`tsvector`), lecture fine d'`EXPLAIN (ANALYZE, BUFFERS)` | Recherche de tâches plein texte et floue, mesurée avant/après |
| J10 ⭐ | dim. 27/12 | Multi-tenancy : schéma partagé + `tenant_id`, Row Level Security, rôles Postgres, contexte de tenant par transaction | Isolation par RLS dans TaskFlow Pro, prouvée par des tests |
| J11 ⭐ | lun. 28/12 | Migrations sans interruption (expand / contract), backfill par lots, `CREATE INDEX CONCURRENTLY`, migrations Prisma personnalisées | Renommer une colonne utilisée en production sans coupure |
| J12 | mar. 29/12 | Prisma avancé : TypedSQL, client extensions (soft delete, audit, tenant), middlewares de requête, limites de l'ORM et quand descendre en SQL | Extension Prisma qui injecte le tenant et écrit le journal d'audit |
| J13 | mer. 30/12 | Données à l'échelle : partitionnement, `pg_stat_statements`, pool de connexions et dimensionnement, réplicas en lecture, sauvegardes et PITR | Partitionner le journal d'audit par mois, tableau des requêtes lentes |
| J14 | jeu. 31/12 | Revue de la semaine (verrous, index, RLS, migrations) + **Évaluation n° 2** | Corriger tout ce que la revue révèle |

**À retenir** : comprendre ce que fait la base avant d'ajouter du code, isoler les tenants au plus près des données, ne jamais casser une migration en production.

## Semaine 3 : NestJS avancé et systèmes distribués

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J15 ⭐ | ven. 01/01 | Architecture événementielle : outbox transactionnel, relais d'événements, idempotence, livraison au-moins-une-fois, consommateurs idempotents | Outbox + relais vers BullMQ pour les événements de TaskFlow Pro |
| J16 ⭐ | sam. 02/01 | Workflows longs : sagas / process managers, retries avec backoff, dead-letter queue, jobs planifiés, `@nestjs/microservices` (transports) | Saga d'invitation d'un membre (email, expiration, compensation) |
| J17 ⭐ | dim. 03/01 | Sécurité avancée : OAuth 2.1 / OIDC, PKCE, sessions vs JWT, rotation et révocation des refresh tokens, autorisation fine (ABAC avec CASL), OWASP API Top 10 | Autorisation par politiques et détection de réutilisation de refresh token |
| J18 ⭐ | lun. 04/01 | Observabilité : OpenTelemetry (traces, métriques, logs corrélés), propagation du contexte, Prometheus + Grafana, SLO et alertes | Tracer une requête du HTTP jusqu'au job asynchrone |
| J19 | mar. 05/01 | Résilience et performance : timeouts, circuit breaker, bulkhead, rate limiting distribué (Redis), stratégies de cache et invalidation, tests de charge (k6) | Test de charge k6 et correction du premier goulot |
| J20 | mer. 06/01 | Temps réel : WebSockets (Gateway NestJS) vs SSE, adaptateur Redis pour plusieurs instances, auth des sockets, présence | Mises à jour de tâches en temps réel entre utilisateurs |
| J21 | jeu. 07/01 | Tests avancés : tests de contrat (Pact), mutation testing (Stryker), tests d'intégration avec Testcontainers à l'échelle + **Évaluation n° 3** | Contrat API front ↔ back vérifié en CI |

**À retenir** : tout ce qui part en asynchrone doit être idempotent, ce qui n'est pas observé n'est pas en production, la sécurité se teste comme le reste.

## Semaine 4 : React et Tailwind avancés, mise en production

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J22 ⭐ | ven. 08/01 | Internes de React : réconciliation, fiber, rendu concurrent, `useTransition`, `useDeferredValue`, Suspense, React Compiler | Liste de 10 000 tâches fluide pendant la saisie d'un filtre |
| J23 ⭐ | sam. 09/01 | React 19 en profondeur : Actions, `useActionState`, `useOptimistic`, `use()`, Server Components et streaming SSR (principes, démo avec un framework) | Formulaires TaskFlow Pro en Actions avec états optimistes |
| J24 ⭐ | dim. 10/01 | Architecture front : feature-sliced design, frontières de modules, état serveur avancé (TanStack Query : prefetch, invalidation fine, synchro temps réel du cache) | Cache TanStack Query alimenté par les événements WebSocket de J20 |
| J25 ⭐ | lun. 11/01 | Design system de niveau pro avec Tailwind v4 : tokens à plusieurs niveaux, thèmes multiples, container queries, animations, package UI partagé dans le monorepo, Storybook | Package `@taskflow/ui` documenté dans Storybook |
| J26 | mar. 12/01 | Qualité du front : tests visuels de régression, accessibilité automatisée (axe), tests de composants interactifs, MSW pour les mocks réseau | Suite de tests visuels et d'accessibilité en CI |
| J27 | mer. 13/01 | Performance web : Core Web Vitals, profiler React, analyse de bundle, préchargement, images, budget de performance en CI | Budget de performance qui fait échouer la CI s'il est dépassé |
| J28 ⭐ | jeu. 14/01 | Sécurité front et production : CSP, XSS, stockage des tokens, suivi d'erreurs (Sentry), feature flags + **Évaluation n° 4** | Feature flag pour une fonctionnalité en cours, CSP stricte |
| J29 | ven. 15/01 | Déploiement réel : images Docker multi-étapes optimisées, déploiement sur un hébergeur, migrations en production, rollback, gestion des secrets | TaskFlow Pro en ligne avec un rollback testé |
| J30 ⭐ | sam. 16/01 | Revue finale avec la checklist, dossier d'architecture (ADR, schémas C4), rétrospective + **bilan final** | Publier le repo et un document d'architecture |

**À retenir** : mesurer avant d'optimiser, l'état serveur n'est pas de l'état UI, un design system se versionne et se teste, une mise en production se répète et se défait.

## Checklist finale (niveau avancé)

- **TypeScript** : règles métier portées par les types (brands, unions), erreurs typées, aucune assertion non justifiée.
- **Architecture** : domaine indépendant des frameworks, frontières de modules vérifiées automatiquement, ADR pour chaque choix structurant.
- **PostgreSQL** : isolation des tenants par RLS, index prouvés par `EXPLAIN (ANALYZE, BUFFERS)`, migrations expand / contract, sauvegardes testées.
- **Prisma** : extensions pour les préoccupations transverses, SQL typé là où l'ORM ne suffit pas.
- **NestJS** : événements via outbox, consommateurs idempotents, autorisation par politiques, traces de bout en bout, tests de contrat.
- **React** : rendu concurrent maîtrisé, état serveur synchronisé en temps réel, budget de performance respecté.
- **Tailwind** : design system versionné, tokens, Storybook, tests visuels et d'accessibilité.
- **Production** : déploiement reproductible, rollback testé, alertes basées sur des SLO.

## Ressources du programme

- **TypeScript** : Total TypeScript (Advanced Patterns, Type Transformations), type-challenges (hard), documentation d'Effect
- **Architecture** : *Domain-Driven Design Distilled* (Vernon), *Learning Domain-Driven Design* (Khononov), refactoring.guru
- **PostgreSQL** : documentation officielle (MVCC, RLS, index), *Use The Index, Luke*, *The Art of PostgreSQL*
- **Systèmes distribués** : *Designing Data-Intensive Applications* (Kleppmann), microservices.io (Chris Richardson)
- **NestJS, Prisma, OpenTelemetry, React (react.dev), Tailwind, Storybook** : documentations officielles
