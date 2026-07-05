# Deprecation

**Classification:** Law  
**Status:** Active

## Text

Capabilities, systems, repositories, and agents must be **deprecated** before retirement when dependents exist.

## Deprecation Process

1. Announce deprecation with timeline
2. Document migration path
3. Update lifecycle state to `deprecated`
4. Notify dependents
5. Retire after migration period

## Minimum Deprecation Period

| Item | Minimum Notice |
|------|----------------|
| Public capability interface | One audit cycle |
| Internal capability | One sprint equivalent |
| Repository | ADR with migration plan |
| Agent | Documented handoff |

## Related Documents

- [Repository Laws — Retirement](../03_REPOSITORY_LAWS/LAW-004-RETIREMENT.md)
- [Replacement](REPLACEMENT.md)
