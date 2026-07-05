# Replacement

**Classification:** Recommendation  
**Status:** Active

## Statement

All components are replaceable. Replacement is a normal lifecycle event, not a failure.

## Replacement Process

1. Identify component to replace
2. Define successor (or confirm no successor needed)
3. Document interface compatibility
4. Migrate dependents
5. Deprecate original
6. Retire original
7. Record ADR

## Replaceability Targets

- Infrastructure (storage, messaging, identity)
- Services and capabilities
- Agents
- Tools (external dependencies)
- Workbenches

## Related Documents

- [Principles — Replaceability](../02_PRINCIPLES/REPLACEABILITY.md)
- [Agent Laws — Replacement](../06_AGENT_LAWS/LAW-008-REPLACEMENT.md)
