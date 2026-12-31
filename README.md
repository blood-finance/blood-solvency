<div align="center">
  <img src="assets/hero-banner.png" alt="blood-solvency — Zero-capability Maxwell Merkle Sum Tree Proof-of-Solvency and 0-import WASM verifier in pure Blood" width="100%" />
</div>

<p align="center">
  <strong>Zero-capability (<code>caps: []</code>) Maxwell Merkle Sum Tree Proof-of-Solvency, <code>blood-ledger</code> bridge, and 40.5 KiB 0-import WebAssembly verifier in pure <a href="https://github.com/anomalyco/blood">Blood</a>.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/core-caps%3A%20%5B%5D-dc2626?style=flat-square" alt="caps: [] core" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-92.38%25-238636?style=flat-square" alt="Mutation kill rate 92.38%" /></a>
  <a href="#0-import-webassembly"><img src="https://img.shields.io/badge/WASM-40.5%20KB%20%C2%B7%200%20imports-161b22?style=flat-square" alt="40.5 KB 0-import WASM" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#0-import-webassembly">0-Import WASM</a> ·
  <a href="#security-invariants">Security Invariants</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="https://blood-finance.github.io">Live Browser Playground</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

<p align="center">
  <img src="assets/demo.gif" alt="Live terminal demo: blood-solvency 8-depositor blood-ledger proof tree, 3 live fraud catches, and 1,000-account -O3 timings" width="100%" />
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money attestations — use synthetic data only.

## Quickstart

### Use in your Blood project

Add the `caps: []` `blood_solvency` library to your `package.blood`:

```blood
deps: [
    Dep {
        name: "blood_solvency"
        source: .Git {
            url: "https://github.com/blood-finance/blood-solvency"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_solvency
```

### 1. Run the live `blood-ledger` solvency & fraud-catching demo

```sh
git clone https://github.com/blood-finance/blood-solvency && cd blood-solvency
blood pkg lock && blood build blood_solvency_cli.main --release -o ./blood-solvency
./blood-solvency demo
./blood-solvency bench
```

### 2. Embed the `caps: []` Maxwell Merkle Sum Tree in Blood

```blood
namespace demo

pub fn prove_solvency() -> bool fails { blood_solvency.Error } {
    let leaves = Vec.new<blood_solvency.LiabilityLeaf>()
    let salt_a = blood_solvency.Hash32.from_hex("0x1111111111111111111111111111111111111111111111111111111111111111")?
    let salt_b = blood_solvency.Hash32.from_hex("0x2222222222222222222222222222222222222222222222222222222222222222")?
    leaves.push(blood_solvency.LiabilityLeaf.from_account(840u32, "alice", salt_a, blood_u256.U256.from_u64(2_500_000)))
    leaves.push(blood_solvency.LiabilityLeaf.from_account(840u32, "bob", salt_b, blood_u256.U256.from_u64(1_500_000)))

    let tree = blood_solvency.MerkleSumTree.build(840u32, leaves.as_slice())?
    let cert = blood_solvency.issue_certificate(1, tree, blood_u256.U256.from_u64(4_600_000))?
    let proof = tree.prove(0)?
    blood_solvency.verify_depositor_against_certificate(proof, cert) // true (115.00% reserves)
}
```

> Star `blood-solvency` if zero-capability, cryptographically verifiable Proof-of-Solvency in Blood interests you.

## 0-Import WebAssembly

The `wasm/` workspace package compiles the exact same `caps: []` prover/verifier into a **40.5 KiB (`41,435` bytes)** standalone WebAssembly binary with **zero host imports** (`WebAssembly.Module.imports(mod) === []`) — powering the live interactive Fraud Catcher at **[blood-finance.github.io](https://blood-finance.github.io)**:

```sh
BLOOD_WASM_LD=/path/to/wasm-ld \
  blood build blood_solvency_wasm --target wasm32-unknown-unknown --emit cdylib --opt z --lto full -o blood-solvency.wasm
```

- `solvency_run_scenario(...)` builds a domain-separated Maxwell Merkle Sum Tree from arbitrary depositor balances, executes honest or tampered proofs (`0 = honest`, `1 = shave 1 unit`, `2 = swap sibling`, `3 = drop reserves`, `4 = U256 overflow`), and returns deterministic UTF-8 JSON directly from WASM linear memory.
- `solvency_verify_wire(proof_wire, cert_wire)` verifies binary wire frames (`"BSP\x01"` / `"BSC\x01"`). *(Note: `SolvencyCertificate` carries an unkeyed Keccak-256 `cert_digest`; callers verifying untrusted certificates must pin `cert_digest` externally or verify an external signature over `cert_digest`.)*

## Security Invariants

- **Domain separation across every hash (`Keccak-256`):** Distinct tags (`0x00` leaf, `0x01` internal, `0x02` string account, `0x03` certificate, `0x04` empty pad, `0x05` split salt, `0x06` ledger salt, `0x07` ledger `U128` account) all bind `asset_id` (`u32` BE) to block leaf/internal second-preimage and cross-asset replay attacks.
- **Odd-level empty-pad soundness:** Odd widths pad with canonical zero-sum `hash_empty_pad(asset_id, level)` (never duplicating real leaves). `verify_inclusion_proof_checked` tracks `level_width` at every level — rejecting phantom balances in empty-pad slots, non-pad hashes in pad slots, and `leaf_count` spoofing.
- **Overflow-impossible unsigned `U256` sums:** Every build and verification step uses `blood_u256.checked_add` (`Error.BalanceOverflow`), eliminating negative-liability hiding; `reserve_ratio_bps` uses exact 512-bit integer arithmetic (`widening_mul` + `u512_div_rem_u256`), zero floats.
- **Strict `blood-ledger` bridge:** Rejects accounts with non-zero `credits_pending` / `debits_pending` (`Error.PendingBalancesPresent`), explicitly excludes debit-normal omnibus accounts (`ACCOUNT_FLAG_CREDITS_MUST_NOT_EXCEED_DEBITS`), rejects overdrawn depositor accounts, and sorts accounts deterministically by `Account.id`.
- **Fail-closed wire codecs:** Strict header invariants (`asset_id != 0`, `1 <= leaf_count <= 65536`, `leaf_index < leaf_count`, `step_count == expected_tree_depth(leaf_count)`, strict `0`/`1` direction bytes, trailing-byte rejection).

## Verification & Performance Scorecard

Verified on Apple M4 Max (`macos-arm64`, Blood `0.0.28 #43475fb3`):

| Axis | Verified Status (`Blood 0.0.28 #43475fb3`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | Root `blood_solvency` & `wasm/`: **`caps: []`** (live GitHub `blood-u256@v0.1.0` + `blood-ledger@v0.1.0`, both `caps: []`) · `cli/`: `caps: [.Stdio, .Env]` (zero `.Net`, zero `.Fs`) |
| **Checks & Sanitizers** | `blood check --all-errors` · **`0` lint findings** (`{"lexicon": true}`) · **26/26** across VM, `-O3` native, `--guard=underflow`, and `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (`316` random-tree tamper cases + `793` wire-codec cases = **1,109** cases, `1,188` edges) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **92.38%** (**194 / 210** viable killed, **0 timeouts**) |
| **Native `-O3` Speed** | `build_tree_1000`: **322.1 µs** (`322 ns/leaf`) · `prove_1000`: **37.8 µs** (`37.8 ns/proof`) · `verify_1000`: **1.99 ms** (`1.99 µs/proof`) |
| **Binary & WASM Size** | Native CLI: **262.3 KiB** · 0-import WASM (`--opt z --lto full`): **40.5 KiB** (`41,435` bytes, `imports = []`) |

```sh
blood check --all-errors
blood lint
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
