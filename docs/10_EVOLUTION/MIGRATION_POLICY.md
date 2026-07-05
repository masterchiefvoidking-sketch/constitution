# Migration Policy

**Classification:** Recommendation  
**Status:** Active

## Statement

When replacing implementations, data formats, or infrastructure, **migration** must be planned and documented.

## Migration Requirements

1. **Source and target** documented
2. **Data mapping** defined
3. **Rollback plan** if feasible
4. **Timeline** with deprecation date
5. **Dependent systems** notified via ADR

## Migration Types

| Type | Example |
|------|---------|
| Data migration | Database engine change |
| Capability migration | Consolidating duplicate capabilities |
| Repository migration | Split or merge |
| Agent migration | Replacing one agent with another |

## Related Documents

- [Deprecation](DEPRECATION.md)
- [Replacement](REPLACEMENT.md)
