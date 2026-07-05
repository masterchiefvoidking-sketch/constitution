# LAW-004 — Repository Retirement

**Classification:** Law  
**Status:** Active

## Text

A repository may be retired when it no longer serves its purpose and no successor is required, or when its purpose has moved to a successor repository.

## Process

1. ADR documenting retirement rationale
2. Update lifecycle state to `retired`
3. Archive or mark read-only
4. Update all cross-references
5. Document migration path if capabilities moved elsewhere
6. Record in decision history

## Prohibitions

- Silent abandonment without documentation
- Deleting repositories with unrecorded architectural decisions
- Retiring without updating dependent repositories

## Related Documents

- [LAW-007 — Lifecycle](LAW-007-LIFECYCLE.md)
- [Evolution — Deprecation](../10_EVOLUTION/DEPRECATION.md)
