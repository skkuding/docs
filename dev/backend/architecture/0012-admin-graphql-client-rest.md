---
title: 'ADR 0012: Serve the Admin API with GraphQL and the Client API with REST'
description: 'Serve the API for the admin interface with Apollo-based, code-first GraphQL, and keep the API for general users on REST.'
status: accepted
date: '2026-12-28'
owner: 'Cho Yunsang'
decision_makers:
  - 'Cho Yunsang'
supersedes: []
superseded_by: null
---

# ADR 0012: Serve the Admin API with GraphQL and the Client API with REST

We serve the API for the admin interface with Apollo-based, code-first GraphQL, and keep the API for general users on REST.

## Context

The Codedang backend consists of two NestJS apps. The `client` app, used by general users, provides a REST API. The `admin` app, used by the admin interface, provides a GraphQL API. This ADR records, after the fact, a decision adopted following a PoC and how that decision has taken shape in the current code.

### Limits of REST for the admin interface

The admin interface handles connected data such as problems, contests, assignments, and groups through a wide variety of forms. Both ways of building this with REST have limits.

- **REST split into fine-grained resources**: the backend has more endpoints to maintain, and rendering one screen takes several requests, which makes it slower. Code also tends to be driven by the model structure.
- **REST tailored to each screen**: each screen needs different fields and nested relations, so similar APIs are implemented repeatedly. If a single API returns all the data instead, the unnecessary data hurts performance.
- **Frontend and team**: the frontend has to reshape the received data for each component, and keeping requirement specifications and API documents aligned takes a lot of communication.

In short, resource-level REST leads to under-fetching, where the data for one screen is requested in several round trips, and a general-purpose API that returns everything leads to over-fetching, where the client receives data it does not use. With GraphQL, a screen states the fields and relations it needs in the query and receives them in one request. This reduces both problems, and it is why we adopted GraphQL for the admin API.

### PoC

We separated an admin app inside a NestJS monorepo, implemented User CRUD with the Apollo driver and the code-first approach, and adopted the design after confirming that it worked. We also used `prisma-nestjs-graphql`, which generates GraphQL types from Prisma models. There was a learning curve, but the generated types let us focus on business logic. We did not compare performance or code size, and we did not build a frontend PoC.

The PoC is described in [PoC: GraphQL for Admin](https://app.notion.com/p/86c52b29d4dd4094adee786a6cf8f57f), and its code remains in the [`poc-admin-graphql` branch](https://github.com/skkuding/codedang/tree/poc-admin-graphql). We then settled the GraphQL development environment in [#306](https://github.com/skkuding/codedang/issues/306) and introduced the admin app and GraphQL configuration to main in [#449](https://github.com/skkuding/codedang/pull/449).

## Decision drivers

- The admin interface must be able to select the fields and related data it needs and receive them in one request.
- Similar APIs must not be reimplemented for each screen.
- The frontend and backend must share the API contract through a typed schema instead of documents.
- Monitoring, caching, and security of the API for general users must not get worse.

## Considered options

### API style

| Option                               | Benefits                                                                                | Costs or limits                                                                       | Result                                     |
| ------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------ |
| Resource-level REST                  | Familiar, with easy HTTP caching and monitoring                                         | More endpoints, and several requests per screen                                       | Rejected                                   |
| Screen-specific REST                 | Renders a screen with one request                                                       | Duplicate implementations per screen, while a general-purpose API sends too much data | Rejected                                   |
| REST and GraphQL together in one app | Allows gradual migration                                                                | Much harder to maintain                                                               | Rejected (except for admin file downloads) |
| GraphQL for Admin, REST for Client   | Gives the admin interface a query style that fits it and leaves the public API as it is | Two API styles to operate                                                             | **Adopted**                                |

### Implementation approach

| Item                | Options reviewed                                                                             | Result                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Schema authoring    | Schema-first, code-first                                                                     | Code-first, which was more widely recommended                                         |
| Project structure   | Separate admin and Prisma packages in the pnpm workspace, or add an app to a NestJS monorepo | An app in a NestJS monorepo. We do not grow the structure before it is needed (YAGNI) |
| External admin tool | Retool                                                                                       | Excluded because it is a paid product                                                 |

## Decision

**We serve the API for the admin interface from the `admin` app with Apollo-based, code-first GraphQL, and keep the API for general users on REST in the `client` app.** The two apps share the Prisma schema and the common modules in `libs`, such as authentication, exceptions, and storage.

### Why only Admin

The admin interface has a lot of relational data and forms, so it benefits greatly from GraphQL. REST suits the API for general users better.

- **The client API was already written in REST**: managing REST and GraphQL together in one app makes maintenance much harder, so we split the app into `client` and `admin`.
- **Monitoring**: REST leaves logs per endpoint, so we can find a failing API right away. With GraphQL, every request is logged under the single `/graphql` endpoint. This difference matters for the client app, which takes user traffic.
- **Caching**: caching is important for the client app because it has many users, and HTTP caching is harder with GraphQL than with REST.
- **Security**: it is hard to defend a public GraphQL endpoint against attacks that use arbitrary queries. The admin API can check that a request comes from an administrator before it reaches a resolver.
- **Deployment**: with separate apps, we can scale out only the client app when requests concentrate there. The current base replica counts are 3 for [client-api](https://github.com/skkuding/codedang/blob/b2320df0b/infra/k8s/client-api/base/deployment.yaml) and 1 for [admin-api](https://github.com/skkuding/codedang/blob/b2320df0b/infra/k8s/admin-api/base/deployment.yaml).

### Current setup

| Area                     | Package                                                  | Version            |
| ------------------------ | -------------------------------------------------------- | ------------------ |
| Server                   | `@nestjs/graphql`, `@nestjs/apollo`                      | `^13.1.0`          |
| Server                   | `@apollo/server`                                         | `^4.12.2`          |
| Server                   | `graphql`                                                | `^16.11.0`         |
| Type generation          | `prisma-nestjs-graphql`                                  | `^21.2.0`          |
| File upload              | `graphql-upload`                                         | `^17.0.0`          |
| Frontend                 | `@apollo/client`                                         | `^3.13.9`          |
| Frontend type generation | `@graphql-codegen/cli`, `@graphql-codegen/client-preset` | `^5.0.7`, `^4.8.3` |

The admin schema currently has 53 queries and 67 mutations, and there are 16 resolver files. The client app has no `GraphQLModule` and has 13 REST controllers. As an exception, the admin app also uses REST (`/admin-api`) for file downloads of problems and submitted code.

This is the GraphQL configuration in [admin.module.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/apps/admin/src/admin.module.ts).

```ts
GraphQLModule.forRootAsync<ApolloDriverConfig>({
  driver: ApolloDriver,
  imports: [ConfigModule],
  useFactory: (configService: ConfigService) => ({
    autoSchemaFile: 'schema.gql',
    sortSchema: true,
    introspection: true,
    formatError: apolloErrorFormatter,
    playground: configService.get<string>('APP_ENV') !== 'production'
  }),
  inject: [ConfigService]
})
```

### Schema and type generation

- **Code-first schema**: the schema is built from resolver and model decorators and saved to [`apps/backend/schema.gql`](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/schema.gql) through `autoSchemaFile`. We commit this file so that schema changes show up in PR diffs.
- **GraphQL types from Prisma models**: `prisma-nestjs-graphql` generates GraphQL types and inputs from Prisma models into `apps/admin/src/@generated`. The generated files are not committed (`.gitignore`) and are created at build time.
- **Frontend type generation**: the frontend reads `../backend/schema.gql` with the GraphQL Code Generator client preset and generates types for each query. The committed schema is the API contract between the backend and the frontend. [codegen.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/frontend/codegen.ts)

This is the generator configuration in [schema.prisma](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/prisma/schema.prisma).

```prisma
generator graphql {
  provider           = "prisma-nestjs-graphql"
  output             = "../apps/admin/src/@generated"
  purgeOutput        = true
  noAtomicOperations = true
  emitSingle         = true
  reExport           = Single
}
```

### Authentication and exposure

- The Gateway sends only the `/graphql` and `/admin-api` paths to the admin server. [httproute.yaml](https://github.com/skkuding/codedang/blob/b2320df0b/infra/k8s/admin-api/base/httproute.yaml)
- The admin app applies `JwtAuthGuard` and `AdminGuard` as global guards, so by default only logged-in administrators can call GraphQL. Separate guards that use `GqlExecutionContext` check permissions on resources such as groups and contests. APIs open to users who are not administrators turn off `AdminGuard` and usually use a dedicated guard instead. For example, `updateCourse`, which edits a course, uses `GroupLeaderGuard` to check that the user leads that group. The problem and testcase APIs, some submission queries, and `createCourse` have no dedicated guard and check permissions in service code. [guard.decorator.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/libs/auth/src/guard.decorator.ts)
- Application guards, not the Gateway, check whether a request comes from an administrator.

### Errors, logging, and file upload

- **Errors**: the global `AdminExceptionFilter` converts business exceptions and Prisma errors to HTTP exceptions, and `apolloErrorFormatter` converts HTTP status codes to GraphQL error codes (`extensions.code`). [apollo-error-formatter.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/libs/exception/src/apollo-error-formatter.ts)
- **Logging**: `LoggingPlugin` logs the errors of GraphQL requests that fail. The pino log written for every request also includes the GraphQL request body. [apollo-plugin.logger.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/libs/logger/src/apollo-plugin.logger.ts)
- **File upload**: the `graphql-upload` middleware accepts multipart uploads (up to 100 MB per file and 2 files per request). [main.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/apps/admin/src/main.ts)
- **Playground and introspection**: the playground is off in production, and introspection is on in every environment.

## Consequences

- Positive: the admin interface fetches only the fields it needs in one request, and we do not have to build a separate API for each screen.
- Positive: the committed `schema.gql` and frontend type generation give both sides a typed contract without API documents.
- Positive: GraphQL types are generated from Prisma models, so we do not define the same model again by hand.
- Negative: because admin uses GraphQL and client uses REST, exception handling (`AdminExceptionFilter`, `ClientExceptionFilter`) and testing each follow two approaches.
- Negative: every request arrives at the single `/graphql` endpoint. Request logs keep the body, but there are no per-operation metrics, so slow queries and call volume are hard to see by operation.
- Negative: there is no limit on query depth or complexity, and introspection is always on, so security relies on the admin API being behind authentication. This assumption weakens as more APIs turn off `AdminGuard`.
- Negative: none of the 10 uses of `@ResolveField` has a DataLoader, so list queries can cause N+1 queries. For now, the only mitigation is in the problem resolver, where the `hasSelectedField` helper fetches testcase input and output only when they are requested.
- Negative: types generated from Prisma models are exposed as they are, so a database schema change leads directly to an API change. For example, making a field nullable requires a separate output type to keep the existing one from breaking ([ADR 0009](./0009-adopt-mandeuldang-for-problem-authoring.md)).

## Future work

- Set limits on query depth and complexity, and a policy for introspection in production.
- Record logs and metrics by operation name.
- Consider DataLoader for `@ResolveField` in list queries.
- Check in CI that `schema.gql` does not drift from the code.

## Verification

- Add new admin APIs as resolvers, except for file downloads, and confirm that the changed `schema.gql` is included in the PR.
- In review, confirm that each new resolver is under the global guards and that, where `AdminGuard` is turned off, a replacement guard or a permission check in service code is in place.
- Do not add `GraphQLModule` to the client app. Add public APIs as REST controllers.

## Links and change history

- Related code (main `b2320df0b`)
  - [admin.module.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/apps/admin/src/admin.module.ts)
  - [schema.gql](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/schema.gql)
  - [schema.prisma](https://github.com/skkuding/codedang/blob/b2320df0b/apps/backend/prisma/schema.prisma)
  - [frontend codegen.ts](https://github.com/skkuding/codedang/blob/b2320df0b/apps/frontend/codegen.ts)
- Adoption history
  - [poc-admin-graphql](https://github.com/skkuding/codedang/tree/poc-admin-graphql): PoC code for separating the admin app and generating GraphQL and Prisma types
  - [#306](https://github.com/skkuding/codedang/issues/306): issue for setting up the GraphQL development environment
  - [#449](https://github.com/skkuding/codedang/pull/449): introduction of the admin API and GraphQL configuration
- Team Notion (internal)
  - [PoC: GraphQL for Admin](https://app.notion.com/p/86c52b29d4dd4094adee786a6cf8f57f)
- External references
  - [NestJS GraphQL](https://docs.nestjs.com/graphql/quick-start): the NestJS GraphQL module and the code-first approach
  - [Apollo Server](https://www.apollographql.com/docs/apollo-server): the GraphQL server used by the admin app
  - [prisma-nestjs-graphql](https://github.com/unlight/prisma-nestjs-graphql): the generator that creates NestJS GraphQL types from Prisma models
  - [GraphQL Code Generator](https://the-guild.dev/graphql/codegen): the frontend type generation tool
- 2026-11-17 — Cho Yunsang — Proposed this ADR as an after-the-fact record based on the existing PoC record and the current code.
- 2026-12-28 — Cho Yunsang — Changed the number to 0012 and brought the figures, the permission and logging descriptions, and the code links up to date with main.
- 2026-12-28 — Cho Yunsang — Accepted this ADR; the decision is already implemented in main.
