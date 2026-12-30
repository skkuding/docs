---
title: 'ADR 0014: Version policies and record user agreements'
description: 'Keep policy text in the frontend, and store policy versions by effective date and user agreements in the backend database.'
status: proposed
date: '2026-12-30'
owner: 'Ankhgerel Amgalantamir'
decision_makers: []
supersedes: []
superseded_by: null
---

# ADR 0014: Version policies and record user agreements

## Context

As part of removing the whitelist, Codedang opens sign-up to users outside Sungkyunkwan University and introduces terms of service and a privacy policy. The backend cannot currently tell who agreed to what:

- The sign-up page has agreement checkboxes, but the frontend does not send their values, so nothing is recorded.
- Existing users signed up before these documents existed and must be asked to agree.
- The documents will change. The draft terms require notice 7 days before a change takes effect, or 30 days for an unfavorable or important change, and the draft privacy policy promises access to earlier versions.

If we do nothing, we cannot show which text a user agreed to, or ask users to agree again when a document changes.

## Decision drivers

- Identify the version each user agreed to, its text, and the time of agreement.
- Ask existing users to agree, and ask again when a new version requires it.
- Register a new version before it takes effect.
- Keep published versions readable and unchanged.
- Make long policy text easy to format and review.
- Keep the first version small, because policies change rarely.

## Considered options

### Option A: `Policy` and `UserPolicyAgreement` tables (chosen)

Store each version as a `Policy` row and each agreement as a `UserPolicyAgreement` row that references it.

- Benefits:
  - The backend can decide which version is current and who must agree.
  - Earlier agreements are kept when a user agrees to a new version.
- Costs and risks:
  - Adds two tables and a query to find the agreements a user still needs.

The policy text can be kept in one of two places.

#### Option A.1: Text in the frontend (chosen)

Keep the text of each version as a file in the frontend. `Policy` stores only the version's metadata.

- Benefits:
  - Text is easy to format, and Git keeps its history and shows changes in review.
  - Migrations stay short, because they do not carry the text.
- Costs and risks:
  - The text file and the `Policy` row must be published together.
  - The database does not prevent someone from editing a published text file.

#### Option A.2: Text in the backend

Store the text in a `content` column on `Policy` and return it from the API.

- Benefits:
  - Links every agreement to the exact text through a foreign key.
  - Publishing a version needs only a backend deployment.
- Costs and risks:
  - Long formatted text in SQL migrations is hard to write and review.
  - The API must deliver static text that rarely changes.

### Option B: Agreement columns on `User`

Add columns such as `termsVersion` and `termsAgreedTime` to `User`.

- Benefits:
  - Needs no new table and no join.
- Costs and risks:
  - Keeps only the latest agreement, so a new agreement overwrites the earlier one.
  - Needs new columns for each document type.

## Decision

For the backend, we use **Option A.1 (`Policy` and `UserPolicyAgreement` tables, with the text in the frontend)** for **the terms of service and the privacy policy** because the backend can validate agreements while the text stays easy to write and review. We rejected Option A.2 because storing static text in the database adds work to every change, and Git already preserves the text of each version. We rejected Option B because it loses earlier agreements.

```prisma
enum PolicyType {
  TermsOfService
  Privacy
}

model Policy {
  id                  Int                   @id @default(autoincrement())
  type                PolicyType
  version             DateTime              @db.Date // effective date
  requiresReagreement Boolean               @default(true) @map("requires_reagreement")
  createTime          DateTime              @default(now()) @map("create_time")
  agreements          UserPolicyAgreement[]

  @@unique([type, version])
  @@map("policy")
}

model UserPolicyAgreement {
  user     User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId   Int      @map("user_id")
  policy   Policy   @relation(fields: [policyId], references: [id], onDelete: Restrict)
  policyId Int      @map("policy_id")
  agreedAt DateTime @default(now()) @map("agreed_at")

  @@id([userId, policyId])
  @@map("user_policy_agreement")
}
```

### Versions

- A version is the date on which the document takes effect. The API returns it as `2026-12-31`.
- The current version of each type is the latest one whose date is today or earlier in Korean time (KST).
- A user must agree to the current version if they have not agreed to any version of that type since the latest effective version with `requiresReagreement` set to `true`. Minor changes set it to `false`, so users who already agreed are not asked again.
- The frontend keeps one text file per type and version, for example `terms/2026-12-31.mdx`, and uses the type and version from the API to choose the file.
- We never edit or delete a text file or a `Policy` row that has taken effect. A correction is a new version.

### Publishing a version

We add the text file and a Prisma migration that inserts the `Policy` row in the same pull request, and deploy both before the effective date. `prisma migrate deploy` already runs when the backend container starts. We do not build an admin page until policies change often enough to need one.

#### Migration guide

1. Add the full text of the new version to the frontend, for example as `terms/2026-12-31.mdx`.

2. In `apps/backend`, create an empty migration.

   ```bash
   pnpm exec prisma migrate dev --create-only --name add_terms_2026_12_31
   ```

3. Add the new version to the generated `migration.sql`.

   ```sql
   -- Terms of service, effective 2026-12-31 (KST)
   INSERT INTO "policy" ("type", "version", "requires_reagreement")
   VALUES ('TermsOfService', '2026-12-31', true);
   ```

   Use `'Privacy'` for the privacy policy. Set `requires_reagreement` to `false` only for a minor change that does not need a new agreement.

4. Apply the migration locally with `pnpm exec prisma migrate dev`, and check the new row.

   ```sql
   SELECT "id", "type", "version", "requires_reagreement"
   FROM "policy"
   ORDER BY "type", "version" DESC;
   ```

5. Open one pull request with both changes, and deploy it early enough to cover the notice period.

Before the effective date, fix the text by editing its file, and fix the `Policy` row in another migration. Do not edit a migration that has already been applied. After the effective date, publish a new version instead.

### API

| Endpoint                             | Behavior                                                                                                    | Login        |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- | ------------ |
| `GET /policy`                        | Returns the `id`, `type`, and `version` of each current policy                                              | Not required |
| `GET /user/policy-agreement/pending` | Returns the current versions the user must agree to, or `[]`                                                | Required     |
| `POST /user/policy-agreement`        | Records agreement to `policyIds`; returns 422 if any is not a current version                               | Required     |
| `POST /user/sign-up`                 | Also takes `agreedPolicyIds` and `isOver14`; returns 422 if an agreement or the age confirmation is missing | Not required |

Sign-up creates the user, the profile, and the agreements in one transaction.

The frontend builds the page of earlier versions from its text files and must not show a future version as current.

### Blocking access

Users who have not agreed, and people under 14, cannot use the service. The frontend blocks users who have not agreed with a modal, based on the `pending` response. The backend validates sign-up and records agreements, but does not reject other API requests from users who have not agreed. A global guard could interrupt contest and assignment submissions when a new version takes effect. We accept that a user who calls the API directly can bypass the modal; the missing agreement remains visible in the database.

### Account deletion

Deleting an account deletes all of its agreement records through `onDelete: Cascade`. `Policy` rows remain.

## Consequences

- Positive:
  - Each agreement identifies a version and the time of agreement, and Git preserves the text of that version.
  - New versions and repeat agreements need no schema or code change.
  - A version can be registered during its notice period and takes effect on its date.
- Negative:
  - Publishing a policy needs both a frontend and a backend deployment. If only one is deployed, the modal has no text to show or users are not asked to agree.
  - Only review prevents changes to a published text file.
  - Each document type can have only one version per day.
  - After an account is deleted, we can no longer show that its user had agreed.
  - The age check relies on the user's own confirmation, because we do not collect a date of birth.
- Follow-up:
  - Finalize the policy text and the first effective date.
  - Release the sign-up change together with the frontend, because the new required fields break older sign-up requests.
  - Choose effective dates that do not fall during contests or exams, because the modal appears from midnight KST.
  - Confirm the consent wording and the deletion of agreement records in a legal review.

## Verification

- Sign-up without every current agreement or the age confirmation returns 422 and creates no user.
- `pending` returns the documents before an existing user agrees and `[]` afterward.
- A future version does not appear in `pending` until midnight KST on its effective date.
- A new version with `requiresReagreement: false` does not appear in `pending` for users who already agreed.
- Sending the same agreement twice keeps the first `agreedAt`.
- Deleting a user deletes their agreements and keeps the `Policy` rows.
- In review, confirm that each new `Policy` row has a matching text file in the same pull request, and that no published text file or effective `Policy` row is changed or deleted.

## Links and change history

- Team Notion (internal)
  - [TAS-3357: policy versioning](https://app.notion.com/p/446ef9cff545801e9d07ff509b9a36b4)
  - [TAS-3342: agreement modal and policy drafts](https://app.notion.com/p/43eef9cff54580bcaea9c3892a4f1b96)
- Related PR: [#4029](https://github.com/skkuding/codedang/pull/4029), which removes the whitelist
- 2026-12-30 — Ankhgerel Amgalantamir — Proposed this ADR.
