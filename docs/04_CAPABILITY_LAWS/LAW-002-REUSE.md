# LAW-002 — Reuse Rules

**Classification:** Law  
**Status:** Active

## Text

Before implementing a new capability, builders must:

1. Search for existing capabilities that satisfy the need
2. Extend an existing capability if scope is adjacent
3. Create new capability only with ADR if no suitable capability exists

## Extension vs. New Capability

| Situation | Action |
|-----------|--------|
| Same purpose, different parameters | Extend existing |
| Adjacent purpose, same domain | Extend with ADR if interface changes |
| Different domain | New capability in appropriate repository |
| Existing capability inadequate | ADR to replace or fork with migration plan |

## Related Documents

- [LAW-004 — No Duplication](LAW-004-NO_DUPLICATION.md)
