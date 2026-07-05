# LAW-002 — Repository Split

**Classification:** Law  
**Status:** Active

## Text

A repository may be split when:

1. It serves two or more distinct bounded domains
2. Lifecycle or ownership would differ between domains
3. An ADR documents the split plan including migration

## Requirements

- Both resulting repositories receive clear purpose statements
- Dependencies are updated across the ecosystem
- History may be preserved via git history split or documented lineage
- Original repository is retired or becomes one of the successors per ADR

## Related Documents

- [LAW-003 — Merge](LAW-003-MERGE.md)
- [LAW-004 — Retirement](LAW-004-RETIREMENT.md)
