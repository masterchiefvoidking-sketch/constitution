# Audits

**Classification:** Recommendation  
**Status:** Active

## Statement

Periodic audits verify constitutional alignment and detect drift.

## Audit Scope

- Repository lifecycle accuracy
- Capability duplication
- Orphaned dependencies
- Stale documentation
- Agent authority vs. actual permissions
- Decision record completeness

## Frequency

| Scope | Recommended Frequency |
|-------|----------------------|
| Constitution repository | Quarterly |
| Active repositories | Semi-annually |
| Infrastructure | Annually |
| Agent permissions | Quarterly |

## Output

Audit findings produce:

1. List of violations or drift
2. Remediation plan per [Repair](REPAIR.md)
3. ADRs for systemic issues

## Related Documents

- [Repair](REPAIR.md)
