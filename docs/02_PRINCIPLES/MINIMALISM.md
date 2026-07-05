# Principle — Minimalism

**Classification:** Recommendation  
**Status:** Active

## Statement

Do less, but completely. Every repository, capability, and system must justify its existence.

## Guidelines

- One repository, one primary purpose
- One capability, one owner, one canonical implementation
- Prefer deletion over deprecation when unused
- Complexity requires ADR justification
- Documentation is part of the deliverable, not an afterthought

## Anti-Patterns

- Building "just in case" infrastructure
- Duplicating capability because import is inconvenient
- Adding configuration for hypothetical futures
- Expanding scope to avoid a repository split conversation

## Related Documents

- [Repository Laws](../03_REPOSITORY_LAWS/README.md)
- [Capability Laws](../04_CAPABILITY_LAWS/README.md)
