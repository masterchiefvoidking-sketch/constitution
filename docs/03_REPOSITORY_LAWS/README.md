# Repository Laws

**Classification:** Law  
**Status:** Active  
**Scope:** Repository creation, lifecycle, naming, and ownership

## Purpose

Repositories are the bounded domains of the ecosystem. These laws govern when they are created, how they are named, how they live, and how they end.

## Laws

| Law | Title |
|-----|-------|
| [LAW-001](LAW-001-CREATION.md) | Repository Creation |
| [LAW-002](LAW-002-SPLIT.md) | Repository Split |
| [LAW-003](LAW-003-MERGE.md) | Repository Merge |
| [LAW-004](LAW-004-RETIREMENT.md) | Repository Retirement |
| [LAW-005](LAW-005-NAMING.md) | Naming Conventions |
| [LAW-006](LAW-006-OWNERSHIP.md) | Ownership and Stewardship |
| [LAW-007](LAW-007-LIFECYCLE.md) | Lifecycle States |

## Summary

### When to Create a Repository

A new repository is created when:

- A distinct bounded domain emerges with its own lifecycle
- Capabilities would be unclear if merged with an existing repo
- Ownership and responsibility would be ambiguous in a shared repo
- An ADR documents the creation rationale

### When Not to Create a Repository

- The content is constitutional (belongs here)
- The scope is a single feature of an existing domain
- The purpose is experimental (use `14_FUTURE/` or a clearly marked experimental repo)

## Related Documents

- [Capability Laws](../04_CAPABILITY_LAWS/README.md)
- [Taxonomy — Repository](../08_TAXONOMY/REPOSITORY.md)
- [Appendix — Repository Checklist](../15_APPENDIX/templates/TEMPLATE-repository-checklist.md)
