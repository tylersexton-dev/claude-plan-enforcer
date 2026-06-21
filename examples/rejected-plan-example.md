# Example: Rejected Plan (One Revision Cycle)

This shows a plan that the Critic rejects on the first pass, the Planner revises, and the Critic approves on revision.

---

## User Request

> Rename the `username` column in the `users` table to `handle`. We've decided `handle` is the right term going forward.

---

## Planner Output (First Pass)

```
PLAN ARTIFACT
=============
Task: Rename users.username to users.handle
Risk Level: LOW
Complexity: SIMPLE
Estimated Steps: 3

Scope
  Files to create:
    - migrations/20240615_rename_username_to_handle.sql
  Files to modify:
    - src/models/user.ts — update field name
    - src/api/users.ts — update references
  Files to delete:
    - None
  External systems affected:
    - None

Steps
  1. Write migration: ALTER TABLE users RENAME COLUMN username TO handle — Reversible: YES
  2. Update User model: rename username → handle in src/models/user.ts — Reversible: YES
  3. Update API responses: rename field in src/api/users.ts — Reversible: YES

Irreversible Operations
  None

Open Questions
  None

Assumptions
  1. username is only used in src/models/user.ts and src/api/users.ts
```

---

## Critic Output (First Review)

```
REJECTED

Objections (must be addressed before this plan can be approved):

1. RISK LEVEL INCORRECT
   Renaming a column used by production code is MEDIUM risk, not LOW. The migration
   requires coordination with code changes across multiple deploys, and the current
   plan deploys them simultaneously — which creates a window where either the old
   or new code is live but the schema doesn't match.
   Fix: Upgrade risk level to MEDIUM and use an expand/migrate/contract pattern.

2. MISSING PHASED MIGRATION STRATEGY
   The plan renames the column in one step. This is only safe if the rename and
   all code changes deploy atomically — which is not possible in a rolling deploy
   or if any consumers use the old column name.
   Fix: Phase the migration:
     Phase 1: Add `handle` column, dual-write to both username and handle
     Phase 2: Switch reads to handle, writes still go to both
     Phase 3: Remove username column after verifying handle is stable

3. INCOMPLETE SCOPE — ASSUMPTION NOT VERIFIED
   The plan assumes username is only in src/models/user.ts and src/api/users.ts.
   This must be verified, not assumed. A grep for `username` across the codebase
   is required before scoping the plan.
   Fix: Run grep and list every file that references username in a query,
   model, response serializer, or API contract.

4. MISSING: API RESPONSE CONTRACT CHANGE
   Renaming username → handle in API responses is a BREAKING CHANGE for any
   client consuming the API. This is not called out in the plan.
   Fix: List which API responses change shape, whether there are external clients
   (mobile apps, third-party integrations), and whether a versioning or
   deprecation period is needed.

Fine as-is (do not change in revision):
- Migration file naming convention is correct
- Step sequencing within each phase is otherwise correct
```

---

## Planner Output (Revised)

```
PLAN ARTIFACT
=============
Task: Rename users.username to users.handle (phased, zero-downtime)
Risk Level: MEDIUM
Complexity: MODERATE
Estimated Steps: 9

Scope
  Files to create:
    - migrations/20240615_phase1_add_handle_column.sql
    - migrations/20240622_phase3_drop_username_column.sql
  Files to modify:
    - src/models/user.ts — dual-write in phase 1; read handle in phase 2; remove username in phase 3
    - src/api/users.ts — update serializer (4 response objects reference username)
    - src/services/auth.ts — uses username in login lookup (found via grep)
    - src/services/search.ts — uses username in search query (found via grep)
    - src/api/v1/users.ts — OLD v1 endpoint still returns username field; must keep for backward compat
  Files to delete:
    - None
  External systems affected:
    - Mobile app (iOS/Android): consumes username field in /api/v1/users — coordinate with mobile team before Phase 3
    - None other

Steps
  PHASE 1 (Deploy 1)
  1. Write migration: ALTER TABLE users ADD COLUMN handle VARCHAR(255) — Reversible: YES
  2. Backfill: UPDATE users SET handle = username WHERE handle IS NULL — Reversible: YES (drop column)
  3. Add UNIQUE constraint to handle — Reversible: YES
  4. Code: Update User model to dual-write (write to both username and handle) — Reversible: YES
  5. Code: Keep all reads on username for now — Reversible: YES

  PHASE 2 (Deploy 2, after Phase 1 is stable 1+ day)
  6. Code: Switch all reads to handle; maintain dual-writes — Reversible: YES

  PHASE 3 (Deploy 3, after mobile app ships with handle support)
  7. Code: Remove dual-write; write only to handle — Reversible: YES
  8. Write migration: ALTER TABLE users DROP COLUMN username — Reversible: NO (data loss if username had unique values not in handle, but backfill in Phase 1 guarantees they match)
  9. Remove v1 username field (coordinate with mobile team) — Reversible: NO (breaks mobile clients on old versions)

Irreversible Operations
  Step 8: DROP COLUMN username — data cannot be recovered without a backup. Mitigated by: (a) Phase 1 backfill ensures handle contains all username values, (b) take snapshot before this migration, (c) only run after Phase 2 has been stable for at least 1 week.
  Step 9: Removing username from v1 API response breaks mobile app versions that haven't updated. Mitigated by: coordinate with mobile team to ensure all versions in distribution support handle before Phase 3 is deployed.

Open Questions (must resolve before execution)
  1. What is the current mobile app distribution — are there users on versions that only know username? (Determines timing for Phase 3.)

Assumptions
  1. username grep is complete — verified 6 files reference the column (listed in scope)
  2. v1 API response must retain username field until mobile team confirms safe to remove
  3. Phase 1 and Phase 2 are deployed in separate release cycles (not same deploy)
```

---

## Critic Output (Second Review)

```
APPROVED

Notes:
- The coordination dependency on the mobile team for Phase 3 is correctly flagged as an Open Question. Confirm the answer before scheduling Phase 3.
- Phase 1 and 2 can safely happen in the same week. Phase 3 should not be scheduled until mobile team gives clearance.
- The grep scope (6 files) is plausible for a codebase of this size — no concerns.
```

---

## What Made the Revision Succeed

- Every objection was addressed specifically (not "I fixed it")
- Risk level was corrected to MEDIUM with an explanation
- The grep was actually run — scope expanded from 2 files to 6
- The breaking API change was called out with a mitigation
- The irreversible operations were flagged honestly with mitigations
- The mobile dependency became an Open Question (not hidden as an assumption)
