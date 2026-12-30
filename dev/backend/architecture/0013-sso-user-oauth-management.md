---
title: "ADR 0013: UserOAuth management for SSO"
description: "Introduce and extend the UserOAuth model to manage external OAuth account links and token lifecycles for SSO, deleting records on disconnect (Option A)."
status: proposed
date: "2026-12-30"
owner: Ankhgerel Amgalantamir
decision_makers:
  - 'Ankhgerel Amgalantamir'
supersedes: []
superseded_by: null
---

# ADR 0013: UserOAuth management for SSO

## Context

As part of removing the whitelist and building an SSO / external OAuth integration system, the backend needs a schema that links Codedang `User` accounts to external OAuth providers (e.g., GitHub, Kakao) and safely manages their token lifecycle (`accessToken`, `refreshToken`, `idToken`, `scope`, and expiration times).

We need an extensible `UserOAuth` model that supports future external API integrations, automatic token refresh, and SSO without requiring a `User` data migration.

In addition, keeping a `revokedTime` record under the existing `@@unique([userId, provider])` constraint would prevent a user from linking a different account from the same provider after disconnecting.

## Decision drivers

- Avoid coupling with and migrating data from the existing `User` table
- Store and manage OAuth tokens (`accessToken`, `refreshToken`, `idToken`, `tokenType`, `scope`, expiration times) in a standard structure
- Support disconnecting and re-linking accounts without conflicting with `@@unique([userId, provider])`
- Account for providers that may not return a `refreshToken` or token expiration timestamp
- Keep the schema minimal while leaving room to add an audit/history table later if needed

## Considered options

### Option A: Track only active links in `UserOAuth` and delete on disconnect (chosen)

- Omit `revokedTime` and `connectedTime`, using `createTime` as the connection timestamp.
- On disconnect, call the provider's token revocation API and delete the `UserOAuth` row from the database.
- Benefits:
  - Keeps `@@unique([userId, provider])` while allowing users to link another account from the same provider immediately after disconnecting.
  - Simpler schema and queries with no redundant or unnecessary nullable columns.
  - Aligns conceptually with Better Auth's `Account` model for core token fields.
- Costs and risks:
  - Connection/disconnection history is not retained in the database. A separate history table will be required if audit logging is needed later.

### Option B: Track active links in `UserOAuth` and store history in `UserOAuthHistory`

- Benefits:
  - Preserves long-term link/unlink history for audit logging.
- Costs and risks:
  - Adds an extra table and write path before there is a concrete requirement for historical tracking.

### Option C: Keep disconnected rows in `UserOAuth` with `revokedTime`

- Benefits:
  - Records the revocation timestamp in a single table.
- Costs and risks:
  - Violates re-linking behavior under `@@unique([userId, provider])`, preventing users from connecting a different account from the same provider.

## Decision

For the backend, we use **Option A (track only active links in `UserOAuth` and delete on disconnect)** for **SSO / external OAuth account linking and token management** because it satisfies the re-linking requirement under `@@unique([userId, provider])` with the smallest, cleanest schema change and no `User` data migration.

```prisma
model UserOAuth {
  id     String // social ID (OAuth 서비스로부터 제공받는 id)
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId Int    @map("user_id")

  provider                Provider
  accessToken             String?   @map("access_token")
  refreshToken            String?   @map("refresh_token")
  idToken                 String?   @map("id_token")
  tokenType               String?   @map("token_type")
  scope                   String?
  accessTokenExpiresTime  DateTime? @map("access_token_expires_time")
  refreshTokenExpiresTime DateTime? @map("refresh_token_expires_time")

  createTime DateTime @default(now()) @map("create_time")
  updateTime DateTime @updatedAt @map("update_time")

  @@id([id, provider])
  @@unique([userId, provider])
  @@map("user_oauth")
}
```

- Keep `id`, `provider`, `userId`, `@@id([id, provider])`, and `@@unique([userId, provider])`.
- Make all token fields nullable to handle provider differences, using the codebase's `*Time` naming convention.
- Option C was rejected because it blocks re-linking; Option B is deferred until audit history is required.

## Consequences

- Positive:
  - Adds OAuth token lifecycle fields without migrating existing `User` data.
  - Allows re-linking a different account from the same provider after disconnection.
  - Avoids duplication between `connectedTime` and `createTime`.
- Negative:
  - Does not retain historical link/unlink records.
  - Token encryption, refresh token rotation, and concurrent refresh locking must be implemented in a separate `OAuthTokenService`.
- Follow-up:
  - Implement application-level encryption for stored tokens.
  - Implement `OAuthTokenService` (`getAccessToken`, `refreshAccessToken`, `revokeToken`).
  - Revisit `UserOAuthHistory` if audit logs are needed, and `@@unique([userId, provider])` if multiple accounts per provider are required.

## Verification

- Confirm `apps/backend/prisma/schema.prisma` and the migration SQL omit `connected_time` and `revoked_time` and define the token columns as nullable.
- When implementing disconnect flows, add tests verifying that provider token revocation is called, the `UserOAuth` row is deleted, and another account from the same provider can be linked afterward.

## Links and change history

- Related PR: https://github.com/skkuding/codedang/pull/4031
- Reference: https://better-auth.com/docs/concepts/database
- Reference: https://better-auth.com/docs/concepts/oauth
- Reference: https://www.rfc-editor.org/rfc/rfc9700.html
- 2026-12-30 — Ankhgerel Amgalantamir — Proposed this ADR.
