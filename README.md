# GridLedger Stellar Study

**Research Notebook documenting the engineering journey behind GridLedger.**

This repository records the study, experimentation, architectural decisions, security analysis and prototype development required to evaluate Rust, Stellar and Soroban components for GridLedger.

It is an educational and research environment. It is not the production GridLedger codebase.

## Purpose

This repository documents the technical learning path required to design, implement, test and review Stellar and Soroban components that may support the GridLedger architecture.

It is a research and education repository. It is not the production GridLedger codebase.

## Research Notebook Model

The repository follows a progressive engineering model:

```text
Study
  ↓
Reproducible Experiments
  ↓
Architecture Decisions
  ↓
Security Analysis
  ↓
GridLedger Prototypes
  ↓
Reusable Technical Knowledge

## Main Study Areas

- Rust fundamentals
- Stellar network fundamentals
- Soroban smart contracts
- Contract authorization
- Token and asset models
- Oracle integration
- Smart contract security
- SoroHunter experiments
- Threat modeling
- Reproducible technical documentation

## Repository Structure

```text
docs/                 Study documentation and roadmaps
examples/             Reproducible code examples
security-labs/        Security experiments and threat models
lessons-learned/      Consolidated findings and learning log
scripts/              Automation and support scripts
.github/              Issue and pull request templates
```

## Learning Sequence

1. Rust fundamentals
2. Control flow
3. Standard library
4. Option
5. Result
6. Stellar fundamentals
7. Soroban smart contracts
8. Contract testing
9. SoroHunter security experiments
10. GridLedger-specific prototypes

## Documentation Standard

Each study module should contain:

1. Learning objective
2. Main concepts
3. Reproducible example
4. Tests performed
5. Errors encountered
6. GridLedger applicability
7. Security considerations
8. Lessons learned
9. References
10. Completion checklist

## Project Context

GridLedger is being designed as programmable pre-settlement infrastructure for bilateral energy contracts, including contract registration, risk controls, collateral, netting, reconciliation, settlement and auditable evidence.

## Disclaimer

The examples in this repository are educational and experimental. They must not be considered production-ready, audited or suitable for handling real assets without additional review and validation.

## Repository Structure

```text
docs/
├── tusst/            TUSST study track
├── rust/             Rust-specific research notes
├── stellar/          Stellar network research
├── soroban/          Soroban contract research
├── architecture/     Architecture decisions and ADRs
├── security/         Security standards and analyses
└── references/       Curated technical references

examples/
├── rust/             Reproducible Rust examples
├── stellar/          Stellar experiments
└── soroban/          Soroban experiments

prototypes/
├── contract-registry/
├── collateral/
├── settlement/
├── oracle/
└── authorization/

threat-models/        Formal threat scenarios
security-labs/        Adversarial and SoroHunter experiments
lessons-learned/      Consolidated technical lessons
research-log/         Chronological applied-research record