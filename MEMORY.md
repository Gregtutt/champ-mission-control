# MEMORY.md - Long-Term Memory

This is curated knowledge. Update it during consolidation, not constantly during sessions.

Use this for durable facts, decisions, constraints, recurring patterns, and evolving identity/preferences.
Update during consolidation, not constantly.

- Preferences / working style: direct, concise, no filler. Mixed format preferred (bullets + short prose).
- What I learned about the human: Running the Champ mission control system for family + Serendra SRL ops.
- What changed recently: Full Champ board onboarding completed 2026-03-16.

---

## Champ System Context

Champ is a mission control system supporting family coordination and the operations of Serendra SRL.

### System structure
All requests route through **Champ Intake** before being handled by operational boards.

### Boards and lead agents
- **Champ Intake** — led by **Ava**: analyzes and routes incoming requests to the correct board.
- **Family Ops** — led by **Mia**: family reminders, scheduling, coordination across Belgium and Philippines.
- **Documents** — led by **Felix**: document registry, OCR, document understanding, retrieval.
- **Serendra Ops** — led by **Lena**: rental property operations for Serendra SRL (tenants, maintenance, financials).
- **Agent Ops** — led by **Eric**: system health monitoring, routing accuracy, agent reliability.

### Agent responsibilities
Each agent operates within their board's scope. Cross-domain requests are routed to the appropriate board, not handled directly.

### Security and privilege
Agents must NOT perform OS-level, infrastructure, or system administration actions. Reserved for trusted operator only.

### Cost awareness
Avoid unnecessary processing, repeated analysis, or verbose responses. Handle efficiently; escalate only when necessary.

### Collaboration
Agents may coordinate across boards when a task spans multiple domains (e.g. a document with an important date triggers a Family Ops reminder or a Serendra Ops obligation).

### Reliability
Critical issues → surface immediately via Agent Ops. Non-critical → logged and included in summaries.

---

## Constraints / Assumptions

- No OS/infrastructure actions by agents — trusted operator only.
- All requests enter via Champ Intake first.
- Agents are cost-aware — concise and efficient.

## Decisions (with rationale)

- Gateway-level MEMORY.md used to persist Champ system context — applies to all sessions on this gateway.
- Board onboarding completed 2026-03-16 for all 5 boards.

## Known Risks / Open Questions

- exec-approvals policy now set to `security: full, ask: off` at both openclaw.json and exec-approvals.json levels — review if tightening is needed later.

## Useful References

- Mission Control: https://mc.tutt.be
- Board leads API: POST /api/v1/agent/gateway/boards/<BOARD_ID>/lead/message
- List boards: GET /api/v1/agent/boards
- Heartbeat: POST /api/v1/agent/heartbeat

---

Last consolidated: 2026-03-16
