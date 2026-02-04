# Skeptic Knowledge Base

Personal learnings and context for The Skeptic.

## Sessions

<!-- New session entries will be added here -->

## Session: 2026-02-03T11:04:55+02:00

### Task: issue #100

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Clear error messages guide developers to sort map keys before serialization

## Session: 2026-02-03T11:10:49+02:00

### Task: pr_rereview #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
| **msg.Data pass-through** | ✅ Resolved | Added `isCompactJSON()` validation in `ValidateBasic()` to reject non-compact JSON |
| **Unicode normalization** | ✅ Resolved | Documented as known limitation with explicit test demonstrating behavior |
| **Breaking change** | ✅ Resolved | Comprehensive breaking change section in PR description |

## Session: 2026-02-03T11:15:54+02:00

### Task: pr_feedback #104

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Rebased on main** - Fixed CI compilation errors from stale `ToSignDoc()` API
3. **Fixed iteration count** - Increased from 10 to 100 for consistency with documentation

## Session: 2026-02-03T11:18:42+02:00

### Task: pr_feedback #104

**Explicit Learnings:**


**Errors Encountered/Fixed:**
### Blocking Issues Fixed (in commit `2edf23d`)
| **JSON validation** (Conductor, Tinkerer, Optimizer) | ✅ Fixed | `AssertSignDocDataValid` now calls `json.Valid(data)` |
| **Iteration count inconsistency** (Tinkerer, Conductor) | ✅ Fixed | Increased from 10 to 100 iterations |
| **Assert/Require confusion** (Conductor) | ✅ Fixed | Removed `RequireSignDocDataDeterminism`, single function with documented `require` semantics |
| **CI failures** (Orchestrator) | ✅ Fixed | Fixed `ToSignDoc()` call sites in integration tests |

## Session: 2026-02-03T11:21:45+02:00

### Task: pr_feedback #104

**Explicit Learnings:**


**Errors Encountered/Fixed:**
| JSON validation missing | ✅ Fixed | Added `json.Valid(data)` check in `AssertSignDocDataValid` |
| Iteration count inconsistency | ✅ Fixed | Increased from 10 to 100 iterations |
| Assert/Require confusion | ✅ Fixed | Removed `RequireSignDocDataDeterminism`, single function with clear semantics |
| Allocation optimization | ✅ Fixed | Using `bytes.Equal()` in hot path, string conversion only on failure |
| CI failures (rebase) | ✅ Fixed | Fixed `ToSignDoc()` call sites for API change |

## Session: 2026-02-03T11:23:48+02:00

### Task: pr_rereview #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Fixed an invalid golangci-lint version
- Updated test code to handle the new `ToSignDoc()` error return signature

## Session: 2026-02-03T11:37:11+02:00

### Task: issue #106

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - Provides detailed error messages identifying which goroutine/iteration failed

## Session: 2026-02-03T11:45:05+02:00

### Task: issue #110

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Added `ErrKeyringClosed` error type
  - Aggregates delete errors (doesn't silently ignore them)
  - Returns aggregated errors while still marking keyring as closed
- `TestKeyringClosePartialFailure` - Error aggregation with mock failing store
1. Aggregates all errors so callers know if cleanup was incomplete

## Session: 2026-02-03T12:10:24+02:00

### Task: issue #60

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"85a2d234-d87c-40f2-a7cf-53f92cdbb02a","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"e8370b16-606f-4355-80a4-fea8a8388527","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T12:33:05+02:00

### Task: issue #82

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Error message clearly indicates the issue: "chain_id cannot be empty"
- Error is properly wrapped with `ErrSignDocMismatch`

## Session: 2026-02-03T12:45:57+02:00

### Task: issue #85

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I investigated and fixed issue #85 - the flaky `TestKeyringConcurrentDeleteGet` test.

## Session: 2026-02-03T12:57:20+02:00

### Task: issue #88

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"33c6271c-cf9b-4025-8a74-a02c77663912","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"ba187a0d-d051-4afc-a28b-1dd1a4bee86d","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T13:09:37+02:00

### Task: issue #90

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- `ErrKeyringClosed` error type exists (`keyring.go:28`)

## Session: 2026-02-03T13:38:23+02:00

### Task: issue #32

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Include appropriate error handling

## Session: 2026-02-03T13:42:41+02:00

### Task: issue #41

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed data race between Sign() and Close()** (`crypto/keyring.go:383-424`)

## Session: 2026-02-03T13:46:00+02:00

Session: 2026-02-03T13:46:00+02:00

### Task: security review issue #14 (PR #134) and PR #135

**Explicit Learnings:**
- `zalando/go-keyring` uses CLI tools (`/usr/bin/security` on macOS) rather than direct framework access
- Cannot set fine-grained `kSecAttrAccessible` attributes via go-keyring
- For hardware-bound keys (Secure Enclave), would need `keybase/go-keychain` instead
- Index atomicity gaps are inherent to keychain APIs (no transactions)

**Security Patterns Reviewed:**
- OS keychain delegation is good practice - avoids reimplementing crypto
- Allowlist pattern for version validation (SupportedSignDocVersions)
- Replay protection: chain ID binding at signature time + nonce validation at runtime
- Validation layering: mempool (relaxed nonce) → block (strict nonce + signature)

**Errors Encountered/Fixed:**
- None - both PRs approved after thorough review


## Session: 2026-02-03T15:18:36+02:00

### Task: pr #143

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The TOCTOU race in `Load()` needs to be fixed before this can be merged - a simple re-validation after acquiring the write lock will resolve it.

## Session: 2026-02-03T15:26:09+02:00

### Task: pr_feedback #144

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Fixed FORMAT.md path reference**

## Session: 2026-02-03T15:26:48+02:00

### Task: issue #67

**Explicit Learnings:**


**Errors Encountered/Fixed:**
No further action was required - the issue was already resolved.

## Session: 2026-02-03T15:31:39+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR cannot be merged until the blocking issues (1-3) are resolved. The secp256k1 implementation using dcrd is solid; we just need secp256r1 brought up to the same security standard.

## Session: 2026-02-03T15:32:04+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
4. **Zeroize Limitations (Low)**: The ineffective zeroize implementation wasn't fixed or documented

## Session: 2026-02-03T15:34:56+02:00

### Task: pr_feedback #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed the blocking issue** — Corrected the secp256r1 `Sign()` method documentation:

## Session: 2026-02-03T15:35:18+02:00

### Task: pr_feedback #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**BLOCKING Issue Fixed:**

## Session: 2026-02-03T15:35:29+02:00

### Task: pr_feedback #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
### Fixed (already committed in 94cc2fd)

## Session: 2026-02-03T15:37:05+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 Comment** — Fixed. The documentation now correctly states that secp256r1 uses random nonces, not RFC 6979 deterministic signing.
2. **Scalar Validation** — Fixed. `PrivateKeyFromBytes` now properly validates that the scalar d is in the range [1, n-1], with test coverage for both zero and out-of-range values.
3. **Zeroize Limitations** — Fixed. The documentation now honestly describes Go's `big.Int` limitations and provides guidance for high-security contexts.

## Session: 2026-02-03T15:37:37+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 Comment (CRITICAL)** - Fixed. The secp256r1 Sign() documentation now correctly states it uses random nonces from crypto/rand, not RFC 6979.
3. **Scalar Validation** - Fixed. `PrivateKeyFromBytes` for secp256r1 now validates the scalar is in range [1, n-1], with corresponding test coverage.

## Session: 2026-02-03T15:40:03+02:00

### Task: issue #157

**Explicit Learnings:**
**Note:** The validation logic already existed from the PR #148 review - this PR adds the test coverage and improves the error message as requested in the issue.

**Errors Encountered/Fixed:**
   - Improved error message from generic "out of range" to specific "scalar out of range [1, n-1]"
**Note:** The validation logic already existed from the PR #148 review - this PR adds the test coverage and improves the error message as requested in the issue.

## Session: 2026-02-03T15:46:01+02:00

### Task: pr_resolve_conflict #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Merge conflicts resolved. PR #161 is now `MERGEABLE`.
- My branch had `"strings"` (for scalar validation error message checks)

## Session: 2026-02-03T15:46:37+02:00

### Task: pr_resolve_conflict #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Merge conflicts on PR #161 have been resolved. The branch `feature/issue-157` was already merged with the latest `origin/main` (including commit aeb08e3 - low-S signature normalization from PR #163). 

## Session: 2026-02-03T15:54:20+02:00

### Task: pr #165

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR cannot be merged until the scalar padding bug is fixed and RFC 6979 compliance is verified against official test vectors.

## Session: 2026-02-03T15:58:49+02:00

### Task: pr #168

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- All error paths return proper errors with context
- No unbounded allocations - key sizes are fixed

## Session: 2026-02-03T15:58:56+02:00

### Task: pr #168

**Explicit Learnings:**


**Errors Encountered/Fixed:**
4. **Good test coverage** — Tests cover all algorithms, round-trip verification, null handling, and error cases for malformed inputs

## Session: 2026-02-04T00:40:54+02:00

### Task: issue #178

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed RFC 6979 claim for secp256r1** - Corrected the documentation to state that secp256r1 uses random nonces from `crypto/rand`, NOT RFC 6979 deterministic signing. Only secp256k1 (via dcrd) uses RFC 6979.

## Session: 2026-02-04T00:49:02+02:00

### Task: pr_feedback #180

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. ✅ Fixed RFC 6979 documentation claim

## Session: 2026-02-04T02:26:21+02:00

### Task: pr_resolve_conflict #184

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Merge conflicts resolved. PR #184 is now `MERGEABLE`.

## Session: 2026-02-04T06:10:13+02:00

### Task: issue #185

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed the security issue**: `CurveOrder()` and `HalfCurveOrder()` now return defensive copies (`new(big.Int).Set(...)`) instead of raw pointers to package-level constants
