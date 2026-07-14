# Act 01 — Rust Fundamentals

## Status

- Status: In progress
- Platform: TUSST
- Topic: Rust Fundamentals
- Started at: 2026-07-14
- Completed at:

## 1. Learning Objective

Understand the basic structure of a Rust application and practice fundamental concepts such as variables, primitive types, functions, expressions and immutability.

### Resumo em português

Compreender a estrutura básica de uma aplicação Rust e praticar variáveis, tipos primitivos, funções, expressões e imutabilidade.

## 2. Main Concepts

- Variables
- Immutability
- Mutability
- Primitive types
- Functions
- Expressions
- Basic ownership concepts

## 3. Exercises Completed

| Exercise | Status | Evidence |
|---|---|---|
| Create a Rust binary project | Completed | `examples/rust/act-01-hello-gridledger` |
| Execute the application | Completed | Successful `cargo run` |
| Execute the test command | Completed | Successful `cargo test` with zero tests |
| Complete the TUSST Act 01 exercises | Not started | |

## 4. Reproducible Example

File:

```text
examples/rust/act-01-hello-gridledger/src/main.rs
```

Code:

```rust
fn main() {
    let project_name = "GridLedger";
    let study_area = "Rust Fundamentals";
    let act_number: u8 = 1;

    println!("Project: {project_name}");
    println!("Study area: {study_area}");
    println!("Act: {act_number}");
}
```

## 5. Commands Used

From the repository root:

```bash
cd examples/rust/act-01-hello-gridledger
cargo clean
cargo run
cargo test
```

## 6. Expected Result

Running:

```bash
cargo run
```

should compile the project and print:

```text
Project: GridLedger
Study area: Rust Fundamentals
Act: 1
```

Running:

```bash
cargo test
```

should complete successfully.

At this stage, the project contains no unit test functions. Cargo is therefore expected to report:

```text
running 0 tests

test result: ok. 0 passed; 0 failed
```

## 7. Actual Result

The Rust project compiled successfully.

The application executed without errors.

The test command completed successfully with zero unit tests:

```text
running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

## 8. Errors Encountered

### Project created outside the intended directory

The first Rust project was created at:

```text
gridledger-stellar-study/example-name/
```

It was moved to:

```text
gridledger-stellar-study/examples/rust/act-01-hello-gridledger/
```

### Nested Git repository

The Cargo project initially contained its own `.git` directory, which prevented the parent repository from adding the files.

The nested Git directory was removed:

```bash
rm -rf examples/rust/act-01-hello-gridledger/.git
```

### Cargo executed from the wrong directory

Running `cargo run` from the repository root produced an error because no root `Cargo.toml` exists.

The command must be executed from:

```text
examples/rust/act-01-hello-gridledger/
```

### No unit tests

The generated Rust project did not contain test functions, so `cargo test` executed zero tests. This was expected.

## 9. GridLedger Applicability

These concepts are foundational for future Soroban and GridLedger development.

Potential applications include:

- representing contract identifiers;
- representing energy quantities;
- representing prices and settlement amounts;
- defining immutable configuration values;
- creating deterministic calculation functions;
- understanding types before implementing collateral and risk rules.

No production GridLedger component is being implemented in this module.

## 10. Security Considerations

Rust provides compile-time protections against several memory-safety problems, but it does not automatically prevent incorrect business logic.

Relevant considerations include:

- choosing numeric types compatible with expected ranges;
- avoiding integer overflow;
- distinguishing mutable and immutable variables;
- validating external inputs;
- defining units explicitly;
- avoiding confusion between MWh, currency values and price precision.

Future GridLedger examples should define numeric boundaries and units explicitly.

## 11. Lessons Learned

- Cargo projects must be executed from a directory containing `Cargo.toml`.
- A Rust package can be located inside a larger Git repository.
- Nested Git repositories should be avoided unless intentionally using submodules.
- A successful `cargo test` with zero tests confirms compilation, but not application behavior.
- Documentation should reflect the actual code and executed evidence.

## 12. References
## 12. References

- TUSST Act 01: To be added after completing the official lesson.
- Rust documentation: https://doc.rust-lang.org/book/
- Cargo documentation: https://doc.rust-lang.org/cargo/

## 13. Completion Checklist

- [ ] TUSST lesson completed
- [x] Rust project created
- [x] Code reproduced
- [x] Code executed locally
- [x] Cargo test executed
- [ ] Unit tests added
- [x] Errors documented
- [x] GridLedger applicability assessed
- [x] Security implications assessed
- [x] Initial lessons learned recorded