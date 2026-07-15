# TM-001 — Unauthorized Contract Update

## Status

Draft.

## Asset

Integrity of a registered bilateral energy-contract reference.

## Threat

An unauthorized actor modifies contract terms or status.

## Preconditions

- insufficient authorization checks;
- exposed update function;
- incorrect administrator configuration.

## Impact

- inconsistent contract records;
- incorrect settlement instructions;
- invalid audit evidence;
- operational or financial disputes.

## Required Controls

- explicit authorization;
- immutable critical identifiers;
- validated state transitions;
- event emission;
- audit evidence.

## Planned Test

Attempt to modify a contract using an unauthorized identity.

## Evidence

Not yet available.

## Remediation

To be defined after prototype implementation.