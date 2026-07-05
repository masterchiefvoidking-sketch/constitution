# Concept Relationships

**Classification:** Fact  
**Status:** Active

## Description

Entity-relationship map of major taxonomy concepts.

```mermaid
erDiagram
    REPOSITORY ||--o{ CAPABILITY : contains
    REPOSITORY ||--o| STEWARD : has
    SYSTEM ||--o{ CAPABILITY : composes
    SYSTEM ||--o{ SERVICE : deploys
    SYSTEM ||--o| WORKBENCH : may-include
    PROJECT ||--o{ TASK : contains
    PROJECT ||--o{ ARTIFACT : produces
    WORKFLOW ||--o{ TASK : sequences
    AGENT ||--o{ TASK : executes
    ORGANIZATION ||--o{ AGENT : includes
    MACHINE ||--o{ SERVICE : hosts
    CAPABILITY ||--o| SERVICE : deployed-as

    REPOSITORY {
        string purpose
        string lifecycle_state
    }
    CAPABILITY {
        string interface
        string owner_repo
    }
    SYSTEM {
        string outcome
        string boundaries
    }
    AGENT {
        string identity
        string authority
    }
```

## Related Documents

- [Taxonomy](../08_TAXONOMY/README.md)
- [Glossary](../12_GLOSSARY/GLOSSARY.md)
