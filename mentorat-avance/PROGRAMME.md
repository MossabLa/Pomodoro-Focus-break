# Programme avancé de 30 jours (niveau 2, figé, lecture seule)

Suite directe du programme de niveau 1 (`mentorat/PROGRAMME.md` : TypeScript, SOLID,
Design Patterns, PostgreSQL, Prisma, NestJS, React, Tailwind). Mêmes technologies, niveau
supérieur : on passe de « écrire du code propre » à « concevoir, faire tenir en charge,
sécuriser, observer et faire évoluer un vrai produit ».

Départ le vendredi 18 décembre 2026, J30 le samedi 16 janvier 2027. C'est l'avancement
réel (`SUIVI.md`) qui fait foi, pas le calendrier.

Révisé le 17/12/2026 après critique : semaine 0 de mise en place, une notion principale par
jour, journées longues alignées sur le week-end algérien (vendredi-samedi), évaluations le
samedi (J9, J16, J23, J30), Outbox déplacé en semaine 3 pour éviter le doublon.

## Principes

- **Prérequis** : le programme de niveau 1. J1 commence par un diagnostic de 20 min ; une
  lacune de niveau 1 se comble en rappel ciblé, sans changer le programme.
- **Rythme visé** : 2 h du dimanche au jeudi, 4 à 5 h le vendredi et le samedi (week-end
  en Algérie), soit 80 à 90 h. Les journées longues portent les gros chantiers pratiques et
  les évaluations. Avec moins de temps, garder les jours ⭐.
- **Une notion = une journée** : chaque jour a un seul sujet principal. Les sujets
  secondaires sont signalés « en lecture » et ne font pas l'objet d'exercices.
- **Rendu minimal obligatoire** : chaque jour, au moins les 3 questions flash et le lien du
  commit (15 min). Sans rendu, pas de correction ni d'adaptation possibles.
- **Projet fil rouge** : *TaskFlow Pro*, l'évolution de TaskFlow en SaaS multi-organisations :
  domaine modélisé en DDD, isolation des données par tenant, journal d'audit, temps réel,
  traitements asynchrones fiables, observabilité et déploiement réel.
- **Répartition** : 25 % théorie, 75 % pratique. Chaque jour se termine par du code commité
  **et** une note de décision (ADR courte) quand un choix d'architecture est fait.
- **Contraintes de code** : `strict`, aucun `any`, `as` ou `!` non justifié par écrit, tests sur chaque fonctionnalité.

## Semaine 0 : diagnostic et mise en place (week-end)

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J1 ⭐ | ven. 18/12 | Diagnostic du niveau 1 (45 min) · Socle pro : monorepo pnpm, ESLint avec règles typées, frontières de modules (dependency-cruiser), docker-compose Postgres + Redis, CI de base | Dépôt TaskFlow Pro prêt, CI verte. Si le TaskFlow de niveau 1 n'existe pas, on part de ce socle |
| J2 ⭐ | sam. 19/12 | Programmation au niveau des types : `infer`, conditional types distributifs, template literal types, types récursifs, variance · branded types, `NoInfer`, `const` type parameters | Routeur typé qui déduit les paramètres de `/projects/:id`, identifiants métier brandés |

## Semaine 1 : architecture et domaine

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J3 | dim. 20/12 | Erreurs typées : `Result`, unions d'erreurs, exhaustivité avec `never`, parse-don't-validate (Effect et neverthrow en lecture) | Remplacer les `throw` d'un module par des erreurs typées |
| J4 ⭐ | lun. 21/12 | DDD tactique, partie 1 : langage ubiquitaire, value objects, entités | Value objects de TaskFlow Pro (`Email`, `TaskTitle`, `DueDate`…) |
| J5 ⭐ | mar. 22/12 | DDD tactique, partie 2 : agrégats, invariants, frontières de cohérence, événements de domaine | Agrégat `Project` (tâches, membres, règles) sans framework |
| J6 ⭐ | mer. 23/12 | Architecture hexagonale (ports et adaptateurs), monolithe modulaire, sens des dépendances | Ports du module Projets, adaptateur en mémoire |
| J7 | jeu. 24/12 | Patterns d'application : Unit of Work, Specification, Anti-Corruption Layer · décisions documentées (ADR) | Specification pour les filtres de tâches, premier ADR |
| J8 ⭐ | ven. 25/12 | Journée longue : assembler le domaine, tests de propriétés (fast-check) sur les invariants, règles de frontières vérifiées en CI | Module Projets complet et testé, CI qui refuse une dépendance interdite |
| J9 | sam. 26/12 | Revue de la semaine + **Évaluation n° 1** | Corriger ce que l'évaluation révèle |

**À retenir** : le type porte la règle métier, le domaine ne dépend de rien, chaque pattern répond à une douleur réelle et documentée.

## Semaine 2 : PostgreSQL et Prisma en profondeur

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J10 ⭐ | dim. 27/12 | MVCC et isolation : snapshots, anomalies par niveau (lost update, write skew), `SERIALIZABLE` avec retry | Reproduire un lost update, le corriger de deux façons |
| J11 ⭐ | lun. 28/12 | Verrous : `FOR UPDATE`, `SKIP LOCKED`, advisory locks, deadlocks et ordre d'acquisition (VACUUM en lecture) | Reproduire puis éliminer un deadlock, file de travail avec `SKIP LOCKED` |
| J12 ⭐ | mar. 29/12 | Index avancés : couvrants (`INCLUDE`), expression, partiels, BRIN · `EXPLAIN (ANALYZE, BUFFERS)` lu en détail | Mesurer 3 requêtes de TaskFlow Pro avant/après |
| J13 | mer. 30/12 | Recherche : plein texte (`tsvector`, classement), recherche floue (`pg_trgm`), index GIN | Recherche de tâches plein texte et tolérante aux fautes |
| J14 ⭐ | jeu. 31/12 | Multi-tenancy : `tenant_id` partagé, Row Level Security, rôles Postgres, contexte de tenant par transaction | Isolation par RLS, prouvée par des tests qui tentent de la contourner |
| J15 ⭐ | ven. 01/01 | Journée longue : Prisma avancé (TypedSQL, client extensions tenant et audit) + migrations sans interruption (expand / contract, backfill par lots, `CREATE INDEX CONCURRENTLY`) | Extension qui injecte le tenant, renommage de colonne sans coupure |
| J16 | sam. 02/01 | Revue de la semaine + **Évaluation n° 2** · en lecture : `pg_stat_statements`, partitionnement, réplicas, PITR | Corriger ce que l'évaluation révèle |

**À retenir** : comprendre ce que fait la base avant d'ajouter du code, isoler les tenants au plus près des données, ne jamais casser une migration en production.

## Semaine 3 : NestJS avancé et systèmes distribués

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J17 ⭐ | dim. 03/01 | Outbox transactionnel : écrire l'événement dans la même transaction, relais avec `SKIP LOCKED`, livraison au-moins-une-fois, consommateurs idempotents | Outbox + relais pour les événements de TaskFlow Pro |
| J18 ⭐ | lun. 04/01 | Workflows asynchrones : BullMQ (retries, backoff, dead-letter, jobs planifiés), sagas et compensation | Saga d'invitation d'un membre (email, expiration, annulation) |
| J19 ⭐ | mar. 05/01 | Authentification avancée : OAuth 2.1 / OIDC, PKCE, sessions vs JWT, rotation des refresh tokens et détection de réutilisation | Rotation avec détection de vol de refresh token |
| J20 | mer. 06/01 | Autorisation fine : RBAC vs ABAC, politiques avec CASL, autorisation au niveau des champs · OWASP API Security Top 10 | Politiques CASL pour projets et tâches, tests d'accès refusé |
| J21 ⭐ | jeu. 07/01 | Observabilité : OpenTelemetry (traces, métriques, logs corrélés), propagation du contexte jusqu'aux jobs, Prometheus + Grafana, SLO | Tracer une requête du HTTP jusqu'au job asynchrone |
| J22 | ven. 08/01 | Journée longue : résilience (timeouts, retries, circuit breaker), rate limiting distribué (Redis), cache et invalidation, test de charge k6 | Test de charge, puis correction du premier goulot mesuré |
| J23 | sam. 09/01 | Revue de la semaine + **Évaluation n° 3** | Corriger ce que l'évaluation révèle |

**À retenir** : tout ce qui part en asynchrone doit être idempotent, ce qui n'est pas observé n'est pas en production, la sécurité se teste comme le reste.

## Semaine 4 : temps réel, React et Tailwind avancés, mise en production

| Jour | Date | Sujet | Pratique |
| --- | --- | --- | --- |
| J24 ⭐ | dim. 10/01 | Temps réel de bout en bout : Gateway WebSocket NestJS (auth, adaptateur Redis), SSE en comparaison, synchronisation du cache TanStack Query | Tâches mises à jour en direct chez tous les membres d'un projet |
| J25 ⭐ | lun. 11/01 | Internes de React : réconciliation, rendu concurrent, `useTransition`, `useDeferredValue`, Suspense, React Compiler | Liste de 10 000 tâches fluide pendant la saisie d'un filtre |
| J26 ⭐ | mar. 12/01 | React 19 : Actions, `useActionState`, `useOptimistic`, `use()` · Server Components et streaming SSR (principes) | Formulaires de TaskFlow Pro en Actions avec états optimistes |
| J27 ⭐ | mer. 13/01 | Design system avec Tailwind v4 : tokens à plusieurs niveaux, thèmes, container queries, package UI partagé, Storybook | Package `@taskflow/ui` documenté dans Storybook |
| J28 | jeu. 14/01 | Qualité : MSW, tests d'accessibilité (axe), tests visuels de régression, tests de contrat front ↔ back (Pact) | Contrat API vérifié en CI, suite d'accessibilité |
| J29 ⭐ | ven. 15/01 | Journée longue, mise en production : Core Web Vitals et budget de performance, CSP et sécurité du front, Sentry, Docker multi-étapes, déploiement réel, migrations en production, rollback | TaskFlow Pro en ligne, rollback testé, budget de performance en CI |
| J30 ⭐ | sam. 16/01 | **Évaluation n° 4** + revue finale avec la checklist, dossier d'architecture (ADR, schémas C4), rétrospective, **bilan final** | Publier le repo et le document d'architecture |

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
