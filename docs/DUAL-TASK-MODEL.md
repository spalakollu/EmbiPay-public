# Dual Task Model — agent_tasks vs payment_requests

*Status: Unified under agent_tasks (Feb 2026)*

---

## Unified Model

**agent_tasks** is now the single source of truth. All task flows use it:

| API | Table | Purpose |
|-----|-------|---------|
| `POST /api/tasks/create` | agent_tasks | Human creates task |
| `GET /api/tasks/for-agent` | agent_tasks (via get_agent_pending_tasks_v2) | Wallet page: pending tasks |
| `POST /api/tasks/complete-by-session` | agent_tasks | Wallet page: mark processed/failed |
| `GET /api/agent/fetch-tasks` | agent_tasks (via get_agent_pending_tasks_v2) | Agent fetches pending tasks |
| `GET /api/agent/tasks` | agent_tasks | Agent fetches tasks (broader statuses) |
| `PATCH /api/agent/tasks/[id]` | agent_tasks | Agent updates status |

---

## payment_requests — Deprecated

The `payment_requests` table and `get_agent_pending_tasks` RPC are **deprecated**. New flows use `agent_tasks`.

- **Migration:** Run `EmbiPay-sql/20-task-model-unify.sql` to create `get_agent_pending_tasks_v2`.
- **Optional:** Uncomment the migration block in that file to copy existing payment_requests → agent_tasks.

---

## Response Shape (for-agent, fetch-tasks)

For backward compatibility with the wallet page, for-agent and fetch-tasks return:
`{ id, agent_id, user_id, amount, recipient, due_date, status, created_at, human_email }` — extracted from agent_tasks (task_type=payment, payload).
