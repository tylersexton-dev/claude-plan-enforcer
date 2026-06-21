# Example: Approved Plan (First Pass)

This shows a complete planning cycle for a moderately complex feature request that passes on the first Critic review.

---

## User Request

> Add rate limiting to all public API endpoints. We're seeing abuse on the /search and /recommendations endpoints. Limit to 100 requests per minute per IP. Use Redis for the counter.

---

## Planner Output

```
PLAN ARTIFACT
=============
Task: Add Redis-backed rate limiting to public API endpoints
Risk Level: MEDIUM
Complexity: MODERATE
Estimated Steps: 7

Scope
  Files to create:
    - src/middleware/rateLimiter.ts — rate limit middleware using Redis INCR + TTL
    - src/middleware/__tests__/rateLimiter.test.ts — unit tests for middleware
  Files to modify:
    - src/app.ts — apply rate limit middleware to public route group
    - src/routes/search.ts — verify middleware is applied (currently unprotected)
    - src/routes/recommendations.ts — verify middleware is applied
    - .env.example — add REDIS_URL and RATE_LIMIT_RPM variables
    - docker-compose.yml — add Redis service for local development
  Files to delete:
    - None
  External systems affected:
    - Redis — new dependency; requires REDIS_URL in production environment

Steps
  1. Add Redis client setup to src/lib/redis.ts — create if not exists — Reversible: YES
  2. Implement rateLimiter middleware in src/middleware/rateLimiter.ts — Reversible: YES
  3. Write unit tests for rateLimiter (mock Redis) — Reversible: YES
  4. Apply middleware to public route group in src/app.ts — Reversible: YES
  5. Add REDIS_URL, RATE_LIMIT_RPM to .env.example — Reversible: YES
  6. Add Redis service to docker-compose.yml for local dev — Reversible: YES
  7. Verify all existing tests pass (no regressions from middleware) — Reversible: N/A

Irreversible Operations
  None

Open Questions (must resolve before execution)
  1. Should rate limiting apply to authenticated users at the same limit, or should authenticated requests be exempt or have a higher limit?
  2. What should the response look like when rate limited — 429 with Retry-After header?

Assumptions
  1. Redis is not already used in this project (no existing src/lib/redis.ts found)
  2. "Public API endpoints" means unauthenticated routes — rate limiting will be applied before the auth middleware in the route group
  3. Rate limit is per IP (X-Forwarded-For header), not per user session
  4. 100 requests per minute is the hard limit with no burst allowance
```

---

## Critic Output

```
APPROVED

Notes (not blockers — watch during execution):
- Step 1 creates src/lib/redis.ts but the Scope doesn't list it as a file to create. Minor inconsistency — verify the file is created correctly during execution.
- Open Question #1 (auth user exemption) should ideally be answered before Step 4 to avoid a second middleware edit. If the answer changes the scope, replan before executing Step 4.
- Confirm REDIS_URL is set in staging before deploying — the scope notes it's needed in production but doesn't mention staging validation.
```

---

## Approval Record Written to `.claude/plan-record.md`

```markdown
## Plan Approved

Timestamp: 2024-06-15T14:32:07Z
Task: Add Redis-backed rate limiting to public API endpoints
Risk Level: MEDIUM
Critic verdict: APPROVED (with notes)
Revisions: 0

### Approved Steps
1. Add Redis client setup to src/lib/redis.ts
2. Implement rateLimiter middleware in src/middleware/rateLimiter.ts
3. Write unit tests for rateLimiter (mock Redis)
4. Apply middleware to public route group in src/app.ts
5. Add REDIS_URL, RATE_LIMIT_RPM to .env.example
6. Add Redis service to docker-compose.yml for local dev
7. Verify all existing tests pass

### Scope
Files to create: src/middleware/rateLimiter.ts, src/middleware/__tests__/rateLimiter.test.ts
Files to modify: src/app.ts, src/routes/search.ts, src/routes/recommendations.ts, .env.example, docker-compose.yml
External systems: Redis (new dependency)
```

---

## What Made This Succeed

- Planner investigated before writing (found no existing Redis setup)
- Every affected file was listed, including .env.example and docker-compose.yml
- Open questions were honest (not hidden as assumptions)
- Risk level was accurate — MEDIUM because it adds a new infrastructure dependency
- Steps were in executable order
- Critic gave useful notes without blocking on non-critical observations
