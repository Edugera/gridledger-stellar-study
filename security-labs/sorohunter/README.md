# SoroHunter Security Lab

## Objective

Evaluate SoroHunter as an adversarial-testing tool for experimental Soroban contracts developed in this repository.

## Use Policy

SoroHunter is treated as a research tool and does not replace:

- unit testing;
- integration testing;
- threat modeling;
- code review;
- independent audit.

## Planned Workflow

1. Install SoroHunter in a separate local directory
2. Run its benchmark suite
3. Document tool versions
4. Build a local GridLedger-related WASM
5. Execute a local probe
6. Record findings
7. Reproduce relevant findings manually
8. Document remediation

## Evidence Structure

```text
security-labs/sorohunter/
├── README.md
├── environment.md
├── benchmark-results.md
├── reports/
└── scripts/