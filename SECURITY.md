# Security Policy (`blood-solvency`)

> **Pre-Alpha / Unaudited:** `blood-solvency` is experimental cryptographic software and has not undergone an independent security audit. Do not rely on it as the sole solvency attestation control for production funds without independent review.

## Security Scope

High-priority security issues for `blood-solvency` include:
- Forgery or acceptance of invalid Maxwell Merkle Sum Tree inclusion proofs (shaved balances, swapped sibling positions, inflated sibling sums, dropped depositors, or cross-asset replay)
- Second-preimage or leaf-as-internal-node substitution bugs, or CVE-2012-2459-style odd-level leaf duplication / double-counting
- 256-bit integer overflow/wrap-around in tree aggregation, proof verification, or `reserve_ratio_bps` calculation
- Solvency certificate acceptance when `total_reserves < total_liabilities` or when `surplus`, `reserve_ratio_bps`, or `cert_digest` is tampered
- Binary wire parser panics, out-of-bounds reads, or non-canonical trailing bytes in `wire.blood`
- Any capability creep (`.Net`, `.Fs`, `.Process`, `.Clock`) in root `blood_solvency`, `wasm/`, or dependencies, or any non-empty WebAssembly host import table

## Private Disclosure

Do **not** file public issues for security vulnerabilities. Report privately via **GitHub Security Advisories** ("Security" -> "Report a vulnerability") with a minimal reproducer or seeded test case.
