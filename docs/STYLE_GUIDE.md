# Document Style Guide

**Classification:** Recommendation  
**Applies to:** All documents in the `constitution` repository

## Purpose

Ensure every document in the constitutional knowledge base is clear, consistent, traceable, and correctly classified.

## Document Header

Every document must begin with metadata:

```markdown
# Document Title

**Classification:** Fact | Law | Recommendation | Proposal | Idea
**Status:** Active | Draft | Deprecated | Superseded
**Scope:** What this document governs or describes
```

Optional fields:

```markdown
**Supersedes:** path/to/old-document.md
**Related ADR:** docs/11_DECISIONS/ADR-NNNN-title.md
**Last reviewed:** YYYY-MM-DD
```

## Classification Rules

| Classification | Use When | Binding? |
|----------------|----------|----------|
| **Fact** | Describing current state that can be verified | No, but must be accurate |
| **Law** | Establishing a rule the ecosystem must follow | Yes |
| **Recommendation** | Strong guidance with acceptable deviation | No, deviation needs rationale |
| **Proposal** | Under active consideration | No |
| **Idea** | Exploratory, uncommitted | No |

**Rule:** If unsure between Law and Recommendation, default to Recommendation until ratified via ADR.

## Writing Principles

### Clarity Over Cleverness

- Use plain language
- Define terms on first use or link to glossary
- One purpose per document
- Short paragraphs; prefer lists for enumerations

### Reference, Don't Duplicate

- Link to [Glossary](12_GLOSSARY/GLOSSARY.md) for definitions
- Link to laws rather than restating them
- If you must summarize, quote briefly and link to source

### Distinguish Truth from Aspiration

- Vision and future content use conditional language ("should," "aims to")
- Laws use imperative language ("must," "shall," "may not")
- Facts use declarative language ("is," "contains," "currently")

## Structure

### Standard Sections

1. **Purpose** — Why this document exists (2–3 sentences)
2. **Body** — Organized content with `##` headings
3. **Related Documents** — Cross-references at the end

### Heading Hierarchy

- `#` — Document title (once)
- `##` — Major sections
- `###` — Subsections
- `####` — Rare; avoid deep nesting

## Cross-References

Use relative paths from repository root:

```markdown
See [Repository Laws](../03_REPOSITORY_LAWS/README.md).
See [Agent definition](../12_GLOSSARY/GLOSSARY.md#agent).
```

## Diagrams

- Simple diagrams: inline Mermaid in the document
- Complex or reused diagrams: `docs/13_DIAGRAMS/`
- Prefer Mermaid for maintainability
- Include alt-text description for accessibility

## Tables

Use tables for:

- Comparisons
- Classification matrices
- Quick-reference mappings

Do not use tables for prose that should be paragraphs.

## Naming Conventions

| Item | Convention | Example |
|------|------------|---------|
| Directories | `NN_NAME/` numbered prefix | `03_REPOSITORY_LAWS/` |
| Section README | `README.md` | `docs/08_TAXONOMY/README.md` |
| ADRs | `ADR-NNNN-short-title.md` | `ADR-0001-generation-2-foundation.md` |
| Laws | `LAW-NNN-short-title.md` or inline in README | |
| Templates | `TEMPLATE-name.md` in `15_APPENDIX/templates/` | |

## Voice and Tone

- Third person for laws ("A repository must...")
- Second person acceptable for guides ("You should...")
- Active voice preferred
- No marketing language
- No unnecessary hedging in laws

## Prohibited Content

- Runtime code (except Mermaid diagram syntax)
- Secrets or credentials
- Time-sensitive content without dates
- Unclassified binding rules
- Duplicate glossary entries

## Review Criteria

Before submitting, verify:

1. Header metadata is complete
2. Classification is honest and consistent
3. Purpose is stated clearly
4. Related documents are linked
5. No glossary duplication
6. Language matches classification level

## Related Documents

- [Contributing Guide](../CONTRIBUTING.md)
- [Repository Constitution](../REPOSITORY_CONSTITUTION.md)
- [Glossary](12_GLOSSARY/GLOSSARY.md)
