# LAW-003 — Lifecycle

**Classification:** Law  
**Status:** Active

## Text

Agents exist in defined lifecycle states:

| State | Meaning |
|-------|---------|
| `defined` | Authority and purpose documented; not yet active |
| `active` | Operating within granted authority |
| `suspended` | Temporarily halted; authority preserved |
| `retired` | No longer active; history preserved |

## Transitions

- `defined → active` requires authority grant
- `active → suspended` may be immediate for safety
- `active → retired` requires ADR if agent had significant authority
- Reactivation from `suspended` requires explicit approval

## Related Documents

- [LAW-008 — Replacement](LAW-008-REPLACEMENT.md)
