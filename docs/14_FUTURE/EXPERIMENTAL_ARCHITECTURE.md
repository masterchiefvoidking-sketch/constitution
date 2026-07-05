# Experimental Architecture

**Classification:** Proposal  
**Status:** Active

## Purpose

Document unproven architectural patterns for evaluation. **Not adopted.**

## Proposal: Constitutional Linting

Automated checks that verify repositories against constitutional rules:

- README contains purpose and steward
- No duplicate capability names
- Lifecycle state is declared
- ADR exists for law-classified changes

**Status:** Under consideration. Would live in a tooling repository, not here.

## Proposal: Agent Parliament

Multiple specialized agents review changes before merge:

- Code agent (implementation)
- Review agent (quality)
- Constitutional agent (alignment)

**Status:** Exploratory. Authority model needs ADR if adopted.

## Proposal: Repository Registry

Central inventory of all ecosystem repositories with metadata:

- Purpose, steward, lifecycle, dependencies
- Generated from repository READMEs or maintained manually

**Status:** Needed for Generation 3; format TBD.

## Related Documents

- [Research Index](RESEARCH_INDEX.md)
- [Governance — Certification](../09_GOVERNANCE/CERTIFICATION.md)
