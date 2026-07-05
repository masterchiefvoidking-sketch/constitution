# LAW-007 — Lifecycle States

**Classification:** Law  
**Status:** Active

## Text

Every repository exists in exactly one lifecycle state:

| State | Meaning |
|-------|---------|
| `proposed` | ADR drafted; repository not yet created |
| `active` | In use; maintained; constitutional alignment expected |
| `maintenance` | Functional but receiving only critical updates |
| `deprecated` | Scheduled for retirement; migration path documented |
| `retired` | Read-only or archived; no active development |
| `experimental` | Explicitly uncommitted; may be deleted without full retirement process |

## Transitions

All transitions except `proposed → active` require ADR or documented governance action.

```
proposed → active → maintenance → deprecated → retired
                 ↘ experimental ↗
```

## Related Documents

- [LAW-004 — Retirement](LAW-004-RETIREMENT.md)
- [Evolution](../10_EVOLUTION/README.md)
