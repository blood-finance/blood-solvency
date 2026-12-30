# Contributing to `blood-solvency`

`blood-solvency` is a pure-Blood, deterministic, zero-capability (`caps: []`), zero-float Maxwell Merkle Sum Tree Proof-of-Solvency library with `blood-ledger` integration, a native CLI (`cli/`), and a 0-import WebAssembly verifier/prover (`wasm/`).

## Non-Negotiable Invariants

- **Strict capability isolation:** Root `blood_solvency`, `wasm/`, and all dependencies (`blood_u256`, `blood_ledger`) remain strictly `caps: []` with zero host-service `needs { ... }` clauses and zero IEEE-754 floating-point operations. The CLI (`cli/`) declares only `caps: [.Stdio, .Env]` (zero `.Net`, zero `.Fs`).
- **Domain separation & anti-malleability:** Leaf hashes (`0x00`), internal nodes (`0x01`), account commitments (`0x02`), solvency certificates (`0x03`), empty odd-level padding nodes (`0x04`), split-account salt derivations (`0x05`), and ledger salt derivations (`0x06`) are strictly domain-separated and bound to `asset_id`. Odd levels pad with canonical zero-sum empty-pad nodes rather than duplicating the rightmost leaf.
- **Overflow-free 256-bit conservation:** Every internal node sum and verification step uses `blood_u256.checked_add`, rejecting wrap-around or negative-liability overflow with `Error.BalanceOverflow`. Reserve ratios use exact 512-bit widening integer division (`10_000` bps scale) with zero floats.
- **Privacy by construction:** Raw account identifiers are never stored in leaves or inclusion proofs; proofs carry only `account_hash = keccak256(0x02 || asset_id_be4 || account_id)` and per-leaf blinding salts.

## Local Verification

```sh
blood pkg lock
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

Keep `@bench` / `bench_*` functions in `bench_tests.blood` (do not create a top-level `bench.blood`). Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
