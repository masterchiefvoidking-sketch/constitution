# LAW-004 — No Duplication Policy

**Classification:** Law  
**Status:** Active

## Text

Duplicate capabilities are prohibited unless an ADR documents:

1. Why the existing capability is inadequate
2. Migration plan from old to new
3. Timeline for retiring the duplicate
4. Impact on dependent repositories and systems

## Detection

Duplication includes:

- Same purpose, different repository
- Copy-paste implementations with different names
- Wrapper capabilities that add no meaningful value

## Remediation

When duplication is discovered:

1. Record ADR if justified; otherwise
2. Consolidate to canonical owner
3. Deprecate duplicate
4. Update dependents

## Related Documents

- [Principles — Minimalism](../02_PRINCIPLES/MINIMALISM.md)
- [Evolution — Deprecation](../10_EVOLUTION/DEPRECATION.md)
