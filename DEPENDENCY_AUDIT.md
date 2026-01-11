# zkMIPS Dependency Audit Report

**Date:** 2026-01-11
**Scope:** Rust workspace and Node.js/Ethereum verifier dependencies

---

## Executive Summary

This audit identified **significant technical debt** in the project's dependencies:
- **3 critical security issues** requiring immediate attention
- **12+ outdated Rust packages** with newer versions available
- **1 completely deprecated toolchain** (Buidler → Hardhat)
- **Multiple deprecated Node.js packages** needing replacement

---

## 🔴 Critical Security Issues

### 1. `memmap` crate - UNMAINTAINED (RUSTSEC-2020-0077)

**Location:** `utils/mmap-vec/Cargo.toml:19`
**Current:** `memmap = "^0.7.0"`
**Risk:** The `memmap` crate is unmaintained and has a known security advisory.

**Recommendation:** Replace with `memmap2`:
```toml
memmap2 = { version = "0.9", optional = true }
```

**References:**
- [RUSTSEC-2020-0077](https://rustsec.org/advisories/RUSTSEC-2020-0077.html)
- [memmap2 on crates.io](https://crates.io/crates/memmap2)

---

### 2. `@nomiclabs/buidler` - DEPRECATED

**Location:** `crypto/stark-verifier-ethereum/package.json`
**Current:** `@nomiclabs/buidler: ^1.3.1`
**Risk:** Buidler is deprecated and no longer receives security updates. It has been superseded by Hardhat.

**Recommendation:** Migrate to Hardhat:
```json
"devDependencies": {
  "hardhat": "^2.22.0",
  "@nomicfoundation/hardhat-ethers": "^3.0.0",
  "@nomicfoundation/hardhat-chai-matchers": "^2.0.0"
}
```

**Migration Steps:**
1. Replace `@nomiclabs/buidler` → `hardhat`
2. Replace `@nomiclabs/buidler-ethers` → `@nomicfoundation/hardhat-ethers`
3. Replace `@nomiclabs/buidler-waffle` → `@nomicfoundation/hardhat-chai-matchers`
4. Rename `buidler.config.js` → `hardhat.config.js`
5. Update config: `solc` field → `solidity` field

**References:**
- [Buidler to Hardhat Migration](https://github.com/nomiclabs/hardhat/releases/tag/hardhat-v2.0.0)
- [Hardhat Documentation](https://hardhat.org/)

---

### 3. `solc` - Very Outdated Solidity Compiler

**Location:** `crypto/stark-verifier-ethereum/package.json:10`
**Current:** `solc: ^0.6.6`
**Risk:** Solidity 0.6.x is 4+ years old and missing critical security fixes and language improvements.

**Recommendation:** Update to Solidity 0.8.x (requires contract review for breaking changes):
```json
"dependencies": {
  "solc": "^0.8.24"
}
```

**Note:** Solidity 0.8.x includes built-in overflow protection and other security improvements.

---

## 🟠 Outdated Rust Dependencies

### High Priority Updates

| Package | Current | Latest | Location | Impact |
|---------|---------|--------|----------|--------|
| `syn` | 1.0 | 2.x | `utils/macros-lib/Cargo.toml` | Major API changes for proc macros |
| `proptest` | 0.9.4/0.9.5 | 1.4.x | Multiple crates | Property testing improvements |
| `proptest-derive` | 0.1.2 | 0.5.x | Multiple crates | Compatibility with proptest 1.x |
| `rand` | 0.7.2 | 0.8.5 | Multiple crates | RNG API changes |
| `rand_xoshiro` | 0.4.0 | 0.6.0 | Multiple crates | Compatibility with rand 0.8 |
| `parity-scale-codec` | 1.3.0 | 3.6.x | Multiple crates | Substrate compatibility |
| `raw-cpuid` | 7.0.3 | 11.x | `algebra/primefield` | CPU detection improvements |

### Medium Priority Updates

| Package | Current | Latest | Location | Notes |
|---------|---------|--------|----------|-------|
| `itertools` | 0.9.0 | 0.12.x | Multiple crates | New iterator combinators |
| `criterion` | 0.3.0 | 0.5.x | Multiple crates | Benchmarking improvements |
| `rayon` | 1.0.3/1.3.0 | 1.10.x | Multiple crates | Performance improvements |
| `lazy_static` | 1.3.0 | 1.5.x | Multiple crates | Minor improvements |
| `log` | 0.4.8 | 0.4.21 | Multiple crates | Compatibility updates |
| `env_logger` | 0.7.1 | 0.11.x | Dev dependencies | Logging improvements |
| `structopt` | 0.3.5 | DEPRECATED | `crypto/stark/Cargo.toml` | Use `clap` with derive |
| `num_cpus` | 1.12.0 | 1.16.x | `algebra/primefield` | Minor updates |

### Low Priority Updates

| Package | Current | Latest | Notes |
|---------|---------|--------|-------|
| `hex` | 0.4.0 | 0.4.3 | Minor fixes |
| `tiny-keccak` | 2.0.1 | 2.0.2 | Minor fixes |
| `crunchy` | 0.2.2 | 0.2.2 | Current |
| `no-std-compat` | 0.4.0 | 0.4.1 | Minor fixes |
| `num-traits` | 0.2.10 | 0.2.19 | Minor updates |
| `tinytemplate` | 1.1.0 | 1.2.x | Minor updates |
| `bincode` | 1.2.1 | 1.3.3 (or 2.0) | Serialization updates |
| `proc-macro2` | 1.0.9 | 1.0.86 | Regular updates |
| `quote` | 1.0 | 1.0.37 | Regular updates |

---

## 🟠 Outdated Node.js Dependencies

### Critical Updates Required

| Package | Current | Latest | Status |
|---------|---------|--------|--------|
| `ethers` | ^4.0.47 | 6.x | Major version behind |
| `typescript` | ^3.8.3 | 5.x | 2 major versions behind |
| `tslint` | ^5.20.1 | N/A | **DEPRECATED** - Use ESLint |
| `prettier` | ^1.19.1 | 3.x | 2 major versions behind |
| `typechain` | ^1.0.5 | 8.x | Major version behind |

### Deprecated Packages to Replace

| Deprecated | Replacement |
|------------|-------------|
| `tslint` | `eslint` + `@typescript-eslint/eslint-plugin` |
| `tslint-eslint-rules` | ESLint rules |
| `tslint-config-prettier` | `eslint-config-prettier` |
| `@0x/tslint-config` | ESLint configuration |
| `buidler-typechain` | `@typechain/hardhat` |

---

## 🟡 Potential Bloat Analysis

### Redundant Dependencies

1. **Multiple TypeChain targets** (`crypto/stark-verifier-ethereum/package.json`):
   - `typechain-target-ethers`
   - `typechain-target-truffle`
   - `typechain-target-web3-v1`

   **Recommendation:** Keep only the target you're using (likely `ethers`). Remove unused targets.

2. **Development tool redundancy**:
   - Both `solhint` and `prettier-plugin-solidity` for Solidity formatting
   - Consider consolidating to one approach

### Unused Features

1. **`parity-scale-codec`** - Only needed if integrating with Substrate. If not used, consider removing from optional dependencies.

2. **`unsafe_ecdsa` feature** in `zkp-elliptic-curve` and `zkp-elliptic-curve-crypto` - Verify if this is used; if not, remove the feature flag.

---

## 📋 Recommended Action Plan

### Phase 1: Critical Security (Immediate)

1. ✅ Replace `memmap` with `memmap2` in `utils/mmap-vec/Cargo.toml`
2. ✅ Migrate from Buidler to Hardhat in `crypto/stark-verifier-ethereum/`
3. ✅ Evaluate Solidity version upgrade path

### Phase 2: Rust Ecosystem Updates (Short-term)

```toml
# Recommended Cargo.toml updates across workspace

# Core dependencies
rand = "0.8"
proptest = "1.4"
proptest-derive = "0.5"
criterion = "0.5"
itertools = "0.12"
rayon = "1.10"

# Proc-macro stack (for macros-lib)
syn = "2.0"
proc-macro2 = "1.0"
quote = "1.0"

# Replace structopt with clap
clap = { version = "4.5", features = ["derive"] }
```

### Phase 3: Node.js Modernization (Medium-term)

```json
{
  "devDependencies": {
    "hardhat": "^2.22.0",
    "@nomicfoundation/hardhat-ethers": "^3.0.0",
    "@nomicfoundation/hardhat-chai-matchers": "^2.0.0",
    "@typechain/hardhat": "^9.0.0",
    "ethers": "^6.11.0",
    "typescript": "^5.4.0",
    "eslint": "^8.57.0",
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "prettier": "^3.2.0"
  }
}
```

### Phase 4: Cleanup (Ongoing)

1. Remove unused TypeChain targets
2. Audit and remove unused optional features
3. Consider replacing `lazy_static` with `once_cell` (now in std as `OnceLock`)

---

## Breaking Changes to Watch

### Rust Updates

| Package | Breaking Changes |
|---------|-----------------|
| `rand` 0.7 → 0.8 | RNG trait changes, `thread_rng()` API |
| `syn` 1.0 → 2.0 | Major API changes for parsing |
| `proptest` 0.9 → 1.x | Strategy API changes |
| `parity-scale-codec` 1.x → 3.x | Encoding/decoding API changes |

### Node.js Updates

| Package | Breaking Changes |
|---------|-----------------|
| `ethers` v4 → v6 | Complete API rewrite, BigNumber → BigInt |
| `typescript` 3.x → 5.x | Stricter type checking |
| Buidler → Hardhat | Config file format, plugin naming |

---

## Verification Commands

After updates, run these commands to verify:

```bash
# Rust
cargo update
cargo build --all-features
cargo test --all-features
cargo clippy --all-features

# Node.js (in crypto/stark-verifier-ethereum/)
npm audit
npm run build
npm test
```

---

## Sources

- [memmap2 on crates.io](https://crates.io/crates/memmap2)
- [RUSTSEC-2020-0077](https://rustsec.org/advisories/RUSTSEC-2020-0077.html)
- [Buidler to Hardhat Migration](https://github.com/nomiclabs/hardhat/releases/tag/hardhat-v2.0.0)
- [Hardhat Documentation](https://hardhat.org/)
- [TSLint Deprecation Notice](https://github.com/palantir/tslint/issues/4534)
