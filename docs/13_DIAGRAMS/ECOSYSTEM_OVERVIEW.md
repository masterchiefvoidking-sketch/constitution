# Ecosystem Overview

**Classification:** Fact  
**Status:** Active

## Description

High-level map of the personal digital civilization showing the relationship between constitution, infrastructure, repositories, and actors.

```mermaid
graph TB
    subgraph Sovereign["Sovereign Individual"]
        SOV[Ultimate Authority]
    end

    subgraph Constitution["Constitution Repository"]
        VISION[Vision]
        LAWS[Laws & Principles]
        TAX[Taxonomy & Glossary]
        GOV[Governance & ADRs]
    end

    subgraph Infrastructure["Shared Infrastructure"]
        ID[Identity]
        STOR[Storage]
        NET[Networking]
        EVT[Events]
        SCH[Scheduling]
    end

    subgraph Repositories["Repositories"]
        REPO1[Repository A]
        REPO2[Repository B]
        REPO3[Repository N]
    end

    subgraph Actors["Actors"]
        HUMAN[Human Agents]
        SOFT[Software Agents]
    end

    SOV --> Constitution
    Constitution --> Repositories
    Constitution --> Infrastructure
    Infrastructure --> Repositories
    Repositories --> Actors
    Actors --> Infrastructure
    SOV --> Actors
```

## Related Documents

- [Layer Model](LAYER_MODEL.md)
- [Vision](../00_VISION/README.md)
