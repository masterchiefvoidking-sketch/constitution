# Repository Hierarchy

**Classification:** Fact  
**Status:** Active

## Description

Relationship between constitution and domain repositories.

```mermaid
graph TD
    CONST["constitution<br/>(supreme authority)"]

    CONST --> INFRA["infrastructure repos<br/>(shared foundation)"]
    CONST --> DOMAIN["domain repos<br/>(bounded purposes)"]
    CONST --> TOOLING["tooling repos<br/>(dev experience)"]

    INFRA --> DOMAIN
    DOMAIN --> CAP["capabilities within repos"]

    style CONST fill:#f9f,stroke:#333,stroke-width:2px
```

## Notes

- `constitution` has no parent; it is supreme
- Domain repositories must align with constitutional law
- Infrastructure repositories implement shared foundation
- This diagram will grow as repositories are created

## Related Documents

- [Repository Laws](../03_REPOSITORY_LAWS/README.md)
- [ADR-0001](../11_DECISIONS/ADR-0001-generation-2-foundation.md)
