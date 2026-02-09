# Milestone 3 — Pool Hardening

*Block overuse, pool exit, overuse detection*

---

## Goal

Pool usage limits are enforced, agents can exit pools, and overuse is detectable for monitoring.

---

## Scope

| Item | Description |
|------|-------------|
| **Usage limit block** | `record-pool-usage` returns 400 when `usage_limit = 0` (exhausted). Convention: -1 = unlimited, 0 = exhausted, >0 = remaining. |
| **Contribute API** | `contribute-to-pool` stores `usage_limit = -1` when unlimited (0 or omitted). |
| **Pool exit** | `POST /api/admin/pool-exit` — removes agent from pool by deleting their contribution(s). Body: `{ pool_id, agent_id }`. |
| **Overuse detection** | `GET /api/admin/pool-overuse` — returns contributions where `usage_limit < -1` (decremented past 0). |

---

## Migration

Run `EmbiPay-sql/19-milestone3-pool-hardening.sql` before deploying:
- Migrates existing `usage_limit = 0` to `-1` (treat as unlimited).
- New convention: -1 = unlimited, 0 = exhausted, >0 = remaining.

---

## Task Checklist

- [x] Block record-pool-usage when usage_limit = 0
- [x] contribute-to-pool stores -1 for unlimited
- [x] Pool exit API
- [x] Pool overuse detection API

---

## Tests

```bash
npm run test:milestone3   # EmbiPay-Testing/admin/poolHardening.test.js
```
