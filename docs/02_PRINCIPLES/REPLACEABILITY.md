# Principle — Replaceability

**Classification:** Recommendation  
**Status:** Active

## Statement

Every component must be replaceable in principle without collapsing the ecosystem.

## Guidelines

- Define interfaces before implementations
- Document dependencies explicitly
- Avoid vendor-specific coupling without ADR
- Prefer standards over proprietary formats
- Test replacement paths periodically

## Degrees of Replaceability

| Level | Meaning |
|-------|---------|
| **Trivial** | Drop-in alternative exists |
| **Planned** | Replacement path documented |
| **Difficult** | Possible but costly; ADR required |
| **Entangled** | Replacement threatens ecosystem; must be reduced |

## Related Documents

- [Infrastructure](../07_INFRASTRUCTURE/README.md)
- [Evolution](../10_EVOLUTION/README.md)
