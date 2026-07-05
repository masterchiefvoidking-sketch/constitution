# Repository Constitution

**Classification:** Law  
**Scope:** This repository (`constitution`)  
**Generation:** 2  
**Status:** Active

## Article I — Purpose

This repository is the permanent constitutional foundation of a personal digital ecosystem. It exists solely to preserve truth, consistency, and long-term architectural integrity. It contains no runtime code, no applications, and no executable artifacts.

## Article II — Authority

This repository is the **supreme authority** for:

- Architectural definitions and taxonomy
- Repository creation and lifecycle rules
- Capability organization and reuse policy
- Agent authority and responsibility boundaries
- Infrastructure classification and naming
- Governance process and decision recording

No other repository may contradict a **Law** defined here without an explicit amendment recorded in this repository.

## Article III — Immutability Gradient

Not all content carries equal weight:

| Tier | Change Process | Examples |
|------|----------------|----------|
| **Constitutional Law** | Amendment with ADR, review period, version bump | Articles in `01_CONSTITUTION/` |
| **Statutory Law** | ADR with rationale | Laws in `03_` through `06_` |
| **Regulation** | Decision record or direct commit with justification | Infrastructure specs, taxonomy updates |
| **Guidance** | Standard contribution process | Principles, recommendations |
| **Archive** | Append-only; corrections only for factual errors | Decision records, glossary history |

## Article IV — Rights

Every contributor to this ecosystem has the right to:

1. **Understand** — Access clear, canonical definitions of all concepts
2. **Predict** — Rely on laws not changing without notice and documented process
3. **Challenge** — Propose amendments through the governance process
4. **Trace** — Follow references from any document to its authority and related decisions
5. **Replace** — Build alternatives that comply with constitutional law

## Article V — Responsibilities

Every contributor has the responsibility to:

1. **Reference, not duplicate** — Link to canonical definitions rather than restating them
2. **Classify honestly** — Mark content as Fact, Law, Recommendation, Proposal, or Idea
3. **Record decisions** — Use ADRs for architectural choices with lasting impact
4. **Preserve truth** — Update facts when reality changes; never silently rewrite history
5. **Respect boundaries** — Do not add runtime code, applications, or services to this repository

## Article VI — Boundaries

This repository **must not** contain:

- Runtime code (any language)
- Application frameworks or SDKs
- APIs, databases, or service definitions
- UI components or design system implementations
- AI models, prompts as products, or agent runtimes
- Configuration for live infrastructure

This repository **may** contain:

- Markdown documentation
- Diagrams (Mermaid, ASCII, SVG)
- Templates and checklists
- Decision records and governance artifacts
- Reference examples (clearly marked as non-binding)

## Article VII — Structure

The directory structure defined in the root `README.md` is constitutional. New top-level sections require an ADR. Renaming or removing sections requires an ADR and migration plan.

## Article VIII — Versioning

- **Generation** — Major epoch of the ecosystem (currently Generation 2)
- **Amendment** — Any change to content classified as Law
- **Revision** — Any change to Fact, Recommendation, or Guidance
- **Release** — Tagged snapshot of constitutional state (semantic: `gen2.Y.Z`)

## Article IX — Amendment Process

To amend constitutional law:

1. Draft an ADR using [ADR Template](docs/11_DECISIONS/ADR_TEMPLATE.md)
2. Identify all affected documents and cross-references
3. Propose changes via pull request with `amendment` label
4. Allow review period (no expedited amendments to constitutional law)
5. Merge with updated version references
6. Record the decision in `docs/11_DECISIONS/`

## Article X — Supremacy

In case of conflict between documents in this repository:

1. `01_CONSTITUTION/` supersedes all other sections
2. Laws supersede Recommendations
3. `12_GLOSSARY/` definitions supersede informal usage
4. Newer ADRs supersede older ADRs on the same topic
5. `14_FUTURE/` content has no binding authority

## Related Documents

- [Contributing Guide](CONTRIBUTING.md)
- [Document Style Guide](docs/STYLE_GUIDE.md)
- [Governance](docs/09_GOVERNANCE/README.md)
- [Evolution](docs/10_EVOLUTION/README.md)
