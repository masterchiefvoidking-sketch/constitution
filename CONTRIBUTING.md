# Contributing Guide

**Classification:** Recommendation  
**Applies to:** All changes to the `constitution` repository

## Philosophy

This repository changes slowly. Truth is more important than speed. Every contribution should make the ecosystem easier to understand, not harder.

## Before You Contribute

1. Read the [Repository Constitution](REPOSITORY_CONSTITUTION.md)
2. Read the [Document Style Guide](docs/STYLE_GUIDE.md)
3. Identify the correct section for your change
4. Check the [Glossary](docs/12_GLOSSARY/GLOSSARY.md) for existing definitions
5. Search for related documents to avoid duplication

## Types of Contributions

### Factual Corrections

When reality has changed and documentation is wrong:

- Update the affected document
- Mark the change as **Fact** correction in the commit message
- No ADR required unless the correction changes a Law

### New Guidance

When adding recommendations or clarifications:

- Place in the appropriate section
- Classify as **Recommendation**
- Cross-reference related laws and definitions
- Pull request with clear description

### New Laws

When proposing binding rules:

- Draft an ADR first
- Identify all affected documents
- Label pull request with `amendment`
- Follow the amendment process in [Governance](docs/09_GOVERNANCE/README.md)

### Ideas and Research

When exploring unproven concepts:

- Place in `docs/14_FUTURE/` only
- Classify as **Idea** or **Proposal**
- Never place experimental content in law sections

## Pull Request Process

1. **Branch** — Create from `main` using `cursor/<descriptive-name>-30ad` or personal branch
2. **Write** — Follow the style guide; include classification headers
3. **Link** — Reference related documents using relative paths
4. **Review** — Self-review against the checklist below
5. **Submit** — Open PR with classification, section, and summary
6. **Merge** — Squash or merge per repository convention

## Self-Review Checklist

- [ ] Document has a clear purpose stated at the top
- [ ] Classification (Fact / Law / Recommendation / Proposal / Idea) is declared
- [ ] Related documents are cross-referenced
- [ ] No duplication of glossary definitions (link instead)
- [ ] No runtime code, APIs, or application artifacts
- [ ] Diagrams use Mermaid or ASCII in `13_DIAGRAMS/` when complex
- [ ] ADR created if changing or establishing a Law
- [ ] Future/experimental content is in `14_FUTURE/`, not law sections

## Commit Messages

Use conventional prefixes:

```
docs(vision): add personal-first philosophy statement
law(repo): amend naming convention for capabilities
fact(infra): update storage layer classification
adr(0012): adopt event-driven workflow standard
fix(glossary): correct agent definition cross-reference
```

## What Not to Contribute

- Runtime code in any language
- Generated artifacts or build outputs
- Secrets, credentials, or personal identifiable information
- Duplicate definitions (add to glossary, link elsewhere)
- Binding laws without ADR
- Content that belongs in application repositories

## Getting Help

- Unsure where content belongs? See [Taxonomy](docs/08_TAXONOMY/README.md)
- Unsure if something is a Law? See [Governance](docs/09_GOVERNANCE/README.md)
- Unsure how to write? See [Style Guide](docs/STYLE_GUIDE.md)

## Related Documents

- [Repository Constitution](REPOSITORY_CONSTITUTION.md)
- [Document Style Guide](docs/STYLE_GUIDE.md)
- [ADR Template](docs/11_DECISIONS/ADR_TEMPLATE.md)
- [Governance](docs/09_GOVERNANCE/README.md)
