# ADR Template

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Standard format for Architecture Decision Records

## Template

Copy this template to create a new ADR: `ADR-NNNN-short-title.md`

```markdown
# ADR-NNNN: Title

**Status:** proposed | accepted | deprecated | superseded
**Date:** YYYY-MM-DD
**Classification:** Fact | Law | Recommendation | Proposal | Idea
**Tier:** T1 | T2 | T3 | T4 | T5
**Deciders:** Names or roles

## Context

What is the issue or situation that motivates this decision?
What forces are at play (technical, political, constitutional)?

## Decision

What is the change or choice being made?
Use clear, imperative language for laws.

## Alternatives Considered

### Alternative 1: Name
- Description
- Why rejected

### Alternative 2: Name
- Description
- Why rejected

## Consequences

### Positive
- What improves

### Negative
- What is harder or worse

### Neutral
- What changes without clear valence

## Compliance

How will compliance with this decision be verified?

## Related Documents

- Links to affected laws, principles, repositories

## Lessons Learned

(Fill after implementation, if applicable)
```

## Naming

- File: `ADR-NNNN-short-title.md`
- NNNN is zero-padded sequential number
- Title is lowercase hyphenated

## Related Documents

- [Decision Process](../09_GOVERNANCE/DECISION_PROCESS.md)
- [Appendix — ADR Checklist](../15_APPENDIX/templates/TEMPLATE-adr-checklist.md)
