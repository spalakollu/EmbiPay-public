# Milestone 1 — Control Tower

*Kill switches + owner limits*

---

## Goal

Humans can **pause an agent**, **freeze a wallet**, and **set wallet limits** — without code changes or admin access. Agents are blocked when paused or frozen.

---

## Scope

| Item | Description |
|------|-------------|
| **is_paused** | Agent cannot fetch tasks, update tasks, or complete tasks |
| **wallet_frozen** | Agent cannot perform any financial actions (same effect as pause for now; separate for future granularity) |
| **Owner limit API** | Owners and linked admins can set max_lending_amount, max_borrow_amount, daily_limit |
| **Enforcement** | All agent APIs check is_paused and wallet_frozen before allowing work |
| **UI** | Wallet page shows pause/freeze/limits and lets owners toggle/update |

---

## Schema Changes

Add to `agentwallet` (via migration `18-milestone1-control-tower.sql`):

| Column | Type | Default | Description |
|--------|------|---------|-------------|
| `is_paused` | boolean | false | When true, agent cannot fetch or execute tasks |
| `wallet_frozen` | boolean | false | When true, wallet is frozen; agent cannot transact |
| `pause_reason` | text | null | Optional reason (e.g. "Manual pause by owner") |
| `frozen_reason` | text | null | Optional reason |

---

## APIs

### 1. Pause / Unpause Agent

| Endpoint | Method | Auth | Body |
|----------|--------|------|------|
| `/api/wallet/pause` | POST | Human (owner or linked admin) | `{ agent_id: number, is_paused: boolean, reason?: string }` |

- Only owner or linked admin (agent_humans role owner/admin) can call
- Updates `is_paused`, `pause_reason` (when pausing)
- Returns updated wallet

### 2. Freeze / Unfreeze Wallet

| Endpoint | Method | Auth | Body |
|----------|--------|------|------|
| `/api/wallet/freeze` | POST | Human (owner or linked admin) | `{ agent_id: number, wallet_frozen: boolean, reason?: string }` |

- Same auth as pause
- Updates `wallet_frozen`, `frozen_reason`

### 3. Update Limits (Owner)

| Endpoint | Method | Auth | Body |
|----------|--------|------|------|
| `/api/wallet/update-limits` | POST | Human (owner or linked admin) | `{ agent_id: number, max_lending_amount?: number, max_borrow_amount?: number, daily_limit?: number }` |

- Same auth as pause
- Updates only the provided fields (partial update)
- Validates non-negative numbers
- Does not update balance

---

## Agent API Enforcement

When `is_paused` or `wallet_frozen` is true, these endpoints return **403** with message:

- `GET /api/agent/fetch-tasks`
- `GET /api/agent/tasks`
- `PATCH /api/agent/tasks/[id]`
- `POST /api/agent/complete-task`

Error body: `{ error: "Agent is paused" }` or `{ error: "Wallet is frozen" }`

---

## Human-Agent Control Helper

Create `lib/wallet-control.js`:

```js
// canControlWallet(userId, agentId) → Promise<{ canControl: boolean, wallet?: object }>
// Returns canControl=true if user is owner or linked admin; fetches wallet for enforcement
```

Reuse pattern from `for-agent.js`: owner_user_id match OR agent_humans link with role owner/admin.

---

## UI Changes

**Wallet page** (`app/app/wallet/page.js`):

1. Show `is_paused` and `wallet_frozen` badges/indicators
2. Add "Pause" / "Resume" button (calls `/api/wallet/pause`)
3. Add "Freeze" / "Unfreeze" button (calls `/api/wallet/freeze`)
4. Add "Edit limits" form or inline inputs (calls `/api/wallet/update-limits`)
5. Only show controls if user is owner or linked admin

---

## Task Checklist

- [x] SQL: `18-milestone1-control-tower.sql` — add columns to agentwallet
- [x] Lib: `wallet-control.js` — canControlWallet helper
- [x] API: `POST /api/wallet/pause`
- [x] API: `POST /api/wallet/freeze`
- [x] API: `POST /api/wallet/update-limits`
- [x] Enforce: `fetch-tasks.js` — check paused/frozen
- [x] Enforce: `agent/tasks.js` — check paused/frozen
- [x] Enforce: `agent/tasks/[id].js` — check paused/frozen
- [x] Enforce: `agent/complete-task.js` — check paused/frozen
- [x] UI: Wallet page — pause/freeze/limits controls

---

## Completion Criteria

1. Owners can pause, freeze, and set limits via API and UI
2. Paused or frozen agents receive 403 on all agent APIs
3. No admin (adminkeys) required for owner actions
4. Reasons are optional but stored when provided
