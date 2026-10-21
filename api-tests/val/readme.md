# PSA Test Split (Reduced Mode)

## Overview
The file  
`middleware/tfm/psa-arch-tests/api-tests/val/test_entry_list.inc`  
has been updated to split PSA tests into smaller groups to reduce memory and resource usage.

Tests are divided into:
- Crypto Part 1 (default)
- Crypto Part 2 (optional)
- Crypto Part 3 (optional)
- Storage tests (optional)

By default, only a subset of tests runs in reduced mode. 

---

## How to Run Tests

Build and run **tfm_psatest_ns multiple times**, enabling one group at a time.

Without `REDUCED_PSA_TESTS` the complete suite runs and the `ENABLE_*` flags
below have no effect. All groups below require `REDUCED_PSA_TESTS` to be defined.

### 1. Default Run (Crypto Part 1)
Enable: REDUCED_PSA_TESTS  
    Runs: `c001 – c023`

---

### 2. Crypto Part 2
Enable: ENABLE_CRYPTO_PART2
    Runs: `c024 – c050`  

---

### 3. Crypto Part 3
Enable: ENABLE_CRYPTO_PART3
    Runs: `c051 – c063` and `c066`  

Note: `c064`, `c065`, `c067` and `c068` are marked `skip` in
`dev_apis/crypto/testsuite.db`, so they are intentionally not part of this group.

---

### 4. Storage Tests
Enable: ENABLE_STORAGE_TESTS
    Runs: `s001 – s010` (ITS / PS common tests) and, when `PROTECTED_STORAGE`
    is enabled, `s011 – s017` (PS-only tests)

---

## Important Notes
- Run each configuration separately  
- Do not enable multiple groups together  
- Ensures stable execution on constrained platforms
