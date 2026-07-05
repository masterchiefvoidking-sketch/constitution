# Decision Records

**Classification:** Law  
**Status:** Active  
**Scope:** Architecture Decision Records (ADRs), decision history, and lessons learned

## Purpose

Every consequential architectural decision is recorded permanently. Decision records are the ecosystem's memory.

## Documents

| Document | Description |
|----------|-------------|
| [ADR Template](ADR_TEMPLATE.md) | Standard format for all ADRs |
| [ADR-0001](ADR-0001-generation-2-foundation.md) | Generation 2 Foundation decision |

## Rules

1. ADRs are **append-only** — status changes, not deletions
2. Superseded ADRs link to their successor
3. ADR numbers are sequential and permanent
4. All T1–T3 governance decisions require ADRs

## ADR Status Values

| Status | Meaning |
|--------|---------|
| `proposed` | Under consideration |
| `accepted` | Decision is active |
| `deprecated` | No longer relevant but preserved |
| `superseded` | Replaced by newer ADR |

## Related Documents

- [Governance — Decision Process](../09_GOVERNANCE/DECISION_PROCESS.md)
- [Principles — Evidence](../02_PRINCIPLES/EVIDENCE.md)
