# GridLedger Stellar Study Roadmap

## Phase 1 — Rust Foundations

Objective: build the minimum Rust knowledge required to understand and review Soroban contracts.

Modules:

- Act 01 — Rust Fundamentals
- Act 02 — Control Flow
- Act 03 — Standard Library
- Act 04 — Option
- Act 05 — Result

Exit criteria:

- Rust examples compile;
- basic tests pass;
- errors are documented;
- GridLedger applicability is explained.

## Phase 2 — Stellar Foundations

Objective: understand accounts, assets, transactions, signatures, ledgers and network interaction.

Modules:

- Act 06 — Stellar 101
- account creation;
- testnet funding;
- asset issuance;
- trustlines;
- transfers;
- transaction evidence.

Exit criteria:

- a testnet account is created;
- an asset is issued;
- a transaction is reproduced;
- evidence is documented.

## Phase 3 — Soroban Contracts

Objective: build and deploy a minimal Soroban smart contract.

Modules:

- Act 07 — Soroban Contracts
- contract storage;
- authorization;
- events;
- testing;
- deployment.

Exit criteria:

- local contract builds;
- unit tests pass;
- WASM is generated;
- contract is deployed to testnet;
- contract ID and transaction evidence are documented.

## Phase 4 — Security Baseline

Objective: establish the minimum security testing process.

Modules:

- threat model;
- authorization tests;
- initialization tests;
- upgrade tests;
- token validation;
- oracle manipulation scenarios;
- SoroHunter benchmark;
- SoroHunter contract probe.

## Phase 5 — GridLedger Experiments

Objective: prototype isolated GridLedger components without production commitments.

Potential experiments:

- contract registry;
- bilateral agreement reference;
- collateral lock;
- settlement instruction;
- event-based audit evidence;
- oracle input validation.