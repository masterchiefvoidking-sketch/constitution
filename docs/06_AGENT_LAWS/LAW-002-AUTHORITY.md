# LAW-002 — Authority

**Classification:** Law  
**Status:** Active

## Text

Agents may act only within explicitly granted authority. Authority is **granted**, not assumed.

## Authority Levels

| Level | Scope |
|-------|-------|
| **Read** | Observe state; no mutations |
| **Write** | Modify within defined domain |
| **Execute** | Run operations and workflows |
| **Admin** | Change configuration, grant sub-authority |
| **Sovereign** | Reserved for the individual owner |

## Rules

1. Authority must be documented before agent activation
2. Escalation requires explicit grant, not implicit permission
3. Authority may be time-bounded or scope-bounded
4. Exceeding authority is a governance violation

## Related Documents

- [LAW-004 — Permissions](LAW-004-PERMISSIONS.md)
