# `blood-solvency` — Agent & Contributor Guide

Pure `caps: []` Maxwell Merkle Sum Tree Proof-of-Solvency prover/verifier, `blood-ledger` bridge, and 40.5 KiB 0-import WASM fraud catcher (`v0.1.0`, verified on Blood `0.0.28`).

## 1. Fast Orientation
```sh
blood map .                          # Public API map
blood show blood_solvency.SumTree    # Tree & proof types
```

## 2. File Map
- `types.blood` — `LiabilityLeaf`, `InclusionProof`, `SolvencyCertificate`, and typed `Error` variants.
- `tree.blood` — Domain-separated SHA-256 Maxwell Merkle Sum Tree builder and constant-path inclusion verifier.
- `certificate.blood` — Solvency root commitment vs reserve attestation checks.
- `ledger_bridge.blood` — Deterministic extraction of user liabilities from `blood_ledger.Ledger`.
- `wire.blood` — Canonical binary serialization/deserialization for proofs and certificates.
- `solvency_tests.blood`, `bench_tests.blood` — Soundness, tampering, fuzz, and benchmark suites.
- `cli/`, `wasm/` — Separate workspace crates for the CLI demo and 0-import WASM verifier.

## 3. Hard Invariants
- **Strict `caps: []` & zero floats:** Root package declares `caps: []` with zero host-service `needs {}`.
- **Cryptographic soundness:** Any 1-unit liability shave, negative/overflowing sum, leaf reordering, or tampered sibling hash MUST fail verification deterministically.
- **0-import WASM:** Keep `wasm/` at `0` WebAssembly imports.
- **Keep `bench_*` in `bench_tests.blood`** and `blood lint` at `0` findings (`{"lexicon": true}`).

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
