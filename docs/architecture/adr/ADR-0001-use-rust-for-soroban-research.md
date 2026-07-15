# ADR-0001 — Use Rust for Soroban Research

## Status

Accepted for research.

## Context

GridLedger is evaluating Stellar and Soroban for programmable contract, authorization, settlement and audit functions.

Soroban smart contracts are developed using Rust-based tooling.

## Decision

The GridLedger Stellar Study will use Rust as the primary language for Soroban-related research, examples and prototypes.

## Rationale

Rust provides:

- compatibility with Soroban development;
- explicit type handling;
- strong compile-time checks;
- structured error handling;
- a mature testing workflow through Cargo.

## Consequences

### Positive

- Direct alignment with Soroban
- Reproducible local testing
- Improved understanding of contract behavior
- Stronger type and error discipline

### Negative

- Higher initial learning curve
- Additional complexity for non-technical contributors
- Rust safety does not guarantee correct business logic

## Alternatives Considered

- JavaScript-only research
- Solidity/EVM-first implementation
- documentation without executable examples

## GridLedger Impact

This decision affects research and prototype development only. It does not yet establish the final production architecture.

## References

- Rust documentation
- Stellar developer documentation
- TUSST learning track