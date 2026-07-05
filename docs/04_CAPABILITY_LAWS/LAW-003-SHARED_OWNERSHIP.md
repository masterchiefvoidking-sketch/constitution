# LAW-003 — Shared Ownership

**Classification:** Law  
**Status:** Active

## Text

A capability has one **canonical owner repository**. Other repositories may **consume** capabilities but may not maintain parallel implementations without ADR.

## Shared Development

Multiple repositories may contribute to a capability only when:

1. An ADR defines contribution rules
2. The owner repository merges all changes
3. Interface stability is maintained per governance process

## Related Documents

- [Repository Laws — Ownership](../03_REPOSITORY_LAWS/LAW-006-OWNERSHIP.md)
