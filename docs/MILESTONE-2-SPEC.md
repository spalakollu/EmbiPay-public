# Milestone 2 — Task & Audit Integrity

*Audit chain + ledger for agent task completions*

---

## Goal

Every agent task status change is audited, and completed/failed payment-like tasks appear in the ledger so you can answer: **"Why did this transaction happen?"**

---

## Scope

| Item | Description |
|------|-------------|
| **task_audit on PATCH** | When agent updates task via PATCH /api/agent/tasks/[id], insert a `task_audit` row with event_type `status_change`, details `{ old_status, new_status, failure_reason? }` |
| **failure_reason** | PATCH accepts optional `failure_reason` in body when status is `failed`; stored on task and in audit details |
| **Ledger for payment tasks** | When status becomes `completed` or `failed` and task_type is `payment` with payload.amount, insert a ledger entry (type `agent_task`, related_id = task id) |

---

## Task Checklist

- [x] PATCH /api/agent/tasks/[id] writes to task_audit on status change
- [x] PATCH accepts optional failure_reason, updates task and audit details
- [x] Ledger entry for completed/failed payment-type tasks
- [ ] Unify or document dual task model (agent_tasks vs payment_requests) — deferred

---

## Tests

```bash
npm run test:milestone2   # EmbiPay-Testing/agent/taskAudit.test.js
```

Requires: `TEST_USER_EMAIL`, `TEST_USER_PASSWORD`, `TEST_AGENT_KEY`, `ADMIN_API_BASE_URL`, `ADMIN_API_TOKEN`.

---

## Completion Criteria

1. GET /api/tasks/audit?task_id=X shows status_change events after agent PATCH.
2. Ledger has agent_task entries for completed/failed payment tasks with related_id = task id.
3. No change to agent or human API contract beyond optional failure_reason.
