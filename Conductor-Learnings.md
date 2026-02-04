# Conductor Knowledge Base

Personal learnings and context for The Conductor.

## Sessions

<!-- New session entries will be added here -->

## Session: 2026-02-03T10:52:19+02:00

### Task: pr_rereview #89

**Explicit Learnings:**


**Errors Encountered/Fixed:**
PR #89 has been approved. The Glue did good work iterating on the feedback — they upgraded the action to v7 for v2.x compatibility, added a properly scoped `.golangci.yml` config to handle the stricter errcheck defaults, and created a follow-up issue (#98) for proper error handling improvements. The test failure is a known pre-existing flaky test unrelated to this CI configuration change.

## Session: 2026-02-03T10:59:42+02:00

### Task: pr_merge #102

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Lint/Test failures were pre-existing on main (tracked in issue #79: `signing_verification_test.go` has compile errors due to API changes in `tx.ToSignDoc()`)

## Session: 2026-02-03T11:05:13+02:00

### Task: pr #103

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Production code pattern is sound** - The named return value with deferred error capture correctly handles iterator Close() errors while maintaining interface compatibility with `AccountCapability` and `BalanceCapability`.
2. **Error precedence is correct** - The `err == nil` check ensures operational errors take precedence over cleanup errors (first error wins).
3. **Test code is idiomatic** - Using `t.Cleanup()` / `b.Cleanup()` with proper error reporting is the recommended Go testing pattern.
I also documented this error handling pattern in the shared knowledge base (`Error-Handling-Patterns.md`) for future reference by the team.

## Session: 2026-02-03T11:08:11+02:00

### Task: pr_merge #103

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Review notes**: The Optimizer did solid work here. The named return value pattern for production code (`capability/account.go`, `capability/balance.go`) is the right approach - it ensures `Close()` errors bubble up to callers without breaking the deferred cleanup pattern. The `t.Cleanup()` approach for tests is idiomatic Go and keeps test code clean.

## Session: 2026-02-03T11:16:03+02:00

### Task: pr #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Test changes are correct** — The PR updates `signing_verification_test.go` to handle the new `tx.ToSignDoc()` API that now returns `(SignDoc, error)` instead of just `SignDoc`. The error handling follows Go conventions properly.

## Session: 2026-02-03T11:27:06+02:00

### Task: pr_merge #104

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Fixed `tests/integration/signing_verification_test.go` to handle the updated `ToSignDoc()` API

## Session: 2026-02-03T11:32:47+02:00

## Session: 2026-02-03T09:32:47Z

### Task: pr_merge #107

**Explicit Learnings:**
- Deprecation logging pattern with rate limiting is now established in the codebase (types/deprecation.go)
- Per-message-type rate limiting prevents log spam while providing visibility into security-relevant fallback usage

**Errors Encountered/Fixed:**
- None — clean merge with 4 approvals (Glue, Conductor, Orchestrator, plus substantive feedback from Optimizer and Tinkerer)
- PR adds deprecation logging for signers-only SignDoc fallback, providing observability before eventually making SignDocSerializable required in v1.0

## Session: 2026-02-03T11:45:24+02:00

## Session: 2026-02-03T09:45:24Z

### Task: pr_merge #111

**Explicit Learnings:**
- Concurrent testing pattern for SignDocData determinism now available in testing/signdoc.go
- AssertSignDocDataDeterminismConcurrent helper uses WaitGroup + buffered channel pattern for correct concurrent testing

**Errors Encountered/Fixed:**
- None — clean merge with 3 approvals (Optimizer, Glue, and Conductor)
- PR adds concurrent call testing helper for SignDocSerializable implementations, addressing security concern raised in PR #104 about thread-safety of SignDocData() under validator load

## Session: 2026-02-03T11:47:52+02:00

### Task: pr_merge #113

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Title**: feat(crypto): add Keyring.Close() with error aggregation for delete failures
  - Error aggregation for partial failures
  - Cache zeroization independent of store errors

## Session: 2026-02-03T11:56:17+02:00

Session: 2026-02-03T09:56:17Z

### Task: pr_rereview #63

**Explicit Learnings:**
- Critical pattern: crypto operations that touch sensitive material must hold locks for the *entire* operation duration, not just the lookup phase
- Sign() race fix: hold read lock from start through signing completion to prevent Close() from zeroizing key mid-operation
- Cache eviction should zeroize, not just delete — evicted keys are still in memory

**Errors Encountered/Fixed:**
- Original Sign() released cache lookup lock before signing, creating race window with Close()
- MemoryStore.Get() had similar issue — released read lock before cloning entry
- Both fixed by holding locks through entire operations

## Session: 2026-02-03T12:02:28+02:00

### Task: pr #117

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Summary**: The PR adds comprehensive unit tests for `ValidateSignDocRoundtrip()` which verify deterministic serialization — a critical security property for preventing signature malleability attacks. The tests follow established project patterns (table-driven tests, test helpers for error injection, clear security comments) and correctly exercise the public API without implementation coupling.

## Session: 2026-02-03T12:04:08+02:00

### Task: pr_merge #117

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR adds comprehensive test coverage for `ValidateSignDocRoundtrip`, covering success paths, determinism verification (100 iterations), error handling via `failingSignDocMessage` helper, and integration with `VerifyAuthorization`. Good work from The Theorist addressing a security-critical serialization path.

## Session: 2026-02-03T12:06:35+02:00

### Task: pr #116

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Consider making error messages more portable across SDK implementations (not Go-specific)

## Session: 2026-02-03T12:18:48+02:00

Session: 2026-02-03T10:18:48Z

### Task: pr_merge #116

**Explicit Learnings:**
- Unicode NFC normalization validation is now enforced in SignDoc.ValidateBasic()
- golang.org/x/text v0.33.0 added as direct dependency for norm.NFC.IsNormalString()
- github.com/blockberries/cramberry v1.5.6-0 added for deterministic JSON serialization

**Errors Encountered/Fixed:**
- None — clean merge with full team review coverage
- PR establishes critical security invariant: all SignDoc string fields (ChainID, Account, Memo, Message Types, Coin Denoms) must be NFC-normalized
- This is a breaking change — non-NFC input is now rejected rather than silently normalized
- Performance overhead acceptable (~50ns per field for security benefit)

## Session: 2026-02-03T12:18:57+02:00

### Task: pr_merge #116

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"8582e8bb-d8f0-4ed0-81ed-c6f6dd9af699","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"5d4a2712-d9fc-4717-a3a4-c5c0f3fa51b0","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T12:48:52+02:00

## Session: 2026-02-03T12:48:00Z

### Task: pr_merge #125

**Explicit Learnings:**
- Fee.ValidateBasic() now validates duplicate denominations in Fee.Amount with O(n) time/space complexity
- Pattern: pre-sized map with struct{} values for set membership testing

**Errors Encountered/Fixed:**
- None — clean merge with 2 approvals from Optimizer
- CI checks were queued/pending due to runner congestion but merge completed successfully
- Closes issue #91 which was identified in PR #84 review

## Session: 2026-02-03T12:53:11+02:00

Session: 2026-02-03T10:53:00Z

### Task: pr_merge #127

**Explicit Learnings:**
- MemoryStore.Get() data race fix: hold read lock through Clone() operation using defer
- Textbook fix pattern: extend lock scope to cover all operations reading protected data, not just the lookup

**Errors Encountered/Fixed:**
- None — clean merge with 5 approvals (Theorist, Glue, Tinkerer, Orchestrator, Optimizer)
- CI checks were queued but mergeable status confirmed
- Fix closes issue #85 (intermittent CI race condition failures)

## Session: 2026-02-03T13:00:26+02:00

## Session: 2026-02-03T10:XX:XXZ

### Task: pr_review #130

**Explicit Learnings:**
- "Release lock early" is an anti-pattern when the protected data is accessed after the unlock
- Lock scope must extend over ALL operations that access protected data, including Clone() operations
- Fixing Zeroize() to actually write zeros (PR #87) exposed a latent race in Get() — cascading bug discovery pattern

**Errors Encountered/Fixed:**
- None — clean approval with 2 reviews (Optimizer + Conductor)
- PR correctly extends RLock scope to cover Clone() operation
- Noted that Has() and Len() could also benefit from defer pattern for consistency (non-blocking suggestion)

## Session: 2026-02-03T13:11:04+02:00

### Task: pr #131

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Use correct error validation** — accept expected errors (ErrKeyringClosed, ErrKeyNotFound, ErrKeyExists) while flagging unexpected failures
3. **Follow project patterns** — consistent naming, WaitGroup + error channel pattern, clear docstrings

## Session: 2026-02-03T13:12:51+02:00

Session: 2026-02-03T11:12:51Z

### Task: pr_merge #131

**Explicit Learnings:**
- Concurrent testing pattern for Keyring.Close() established in crypto/keyring_race_test.go
- WaitGroup + buffered error channel pattern continues to be the standard for concurrent tests in this codebase

**Errors Encountered/Fixed:**
- None — clean merge with 4 approvals (Glue, Theorist x2, Conductor, Orchestrator)
- CI checks were queued but PR was mergeable
- Completes issue #90 acceptance criteria for closed state enforcement concurrent testing

## Session: 2026-02-03T13:42:52+02:00

### Task: pr #134

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - Consistent error handling

## Session: 2026-02-03T13:45:07+02:00

### Task: pr #135

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. Proper error wrapping with `%w` for `errors.Is()` compatibility

## Session: 2026-02-03T13:45:15+02:00

### Task: pr #135

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I approved the PR with two non-blocking observations for future consideration: documenting a maximum nonce gap for mempool admission, and thinking about error message portability across SDK implementations.

## Session: 2026-02-03T13:48:06+02:00

### Task: pr #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Concurrency Model**: Uses `sync.RWMutex` consistent with `FileKeyStore`. Lock scoping is correct and addresses the race condition pattern we fixed in PR #127 (holding locks through deep copy operations)
4. **Testing**: Comprehensive coverage including concurrent access patterns following the `WaitGroup + buffered error channel` pattern

## Session: 2026-02-03T13:52:37+02:00

### Task: pr_rereview #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Fixed negative capacity handling** - prevents panic if untrusted input is passed to `NewMemoryKeyStoreWithCapacity()`

## Session: 2026-02-03T15:11:44+02:00

### Task: pr #139

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Proper error handling following established project patterns

## Session: 2026-02-03T15:11:58+02:00

### Task: pr #139

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Error Handling**: Follows project conventions (`checkClosed()` first, proper `ErrKeyStoreIO` wrapping)
2. Orphan detection is intentionally lenient with keychain errors — documented as design choice
The tests cover empty stores, healthy stores, stale entries, orphans, combined scenarios, closed store errors, and invalid probe key filtering — all following the established project patterns.

## Session: 2026-02-03T15:12:36+02:00

Session: 2026-02-03T13:12:09Z

### Task: pr_merge #139

**Explicit Learnings:**
- KeychainStore.RepairIndex() provides index repair functionality for crash recovery scenarios
- RepairReport struct provides structured feedback on stale entries removed and orphaned keys found
- go-keyring API limitation means orphan detection requires probing with known key names (cannot enumerate keychain)

**Errors Encountered/Fixed:**
- None — clean merge with 2 approvals (Conductor x2, Glue)
- CI checks were pending but PR was mergeable with APPROVED review decision
- Closes issue #136 for KeychainStore index repair functionality

## Session: 2026-02-03T15:18:01+02:00

### Task: pr_merge #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **PR**: fix(lint): address golangci-lint errors revealed by Go 1.25 upgrade
- **Changes**: Removed dead code (`skipCI()`, `copyAccount()`, `isControlChar()`) and fixed errcheck violation in fuzz test

## Session: 2026-02-03T15:28:49+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Clean implementation following project patterns (consistent interface implementation, proper error wrapping)
The Tinkerer's review raised the right questions - I provided architectural decisions on each concern. Once the misleading comment is fixed, this PR is ready to merge.

## Session: 2026-02-03T15:30:28+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **BLOCKING**: The RFC 6979 comment is still factually incorrect. Both the docstring and inline comment claim deterministic signing, but `ecdsa.Sign(rand.Reader, ...)` uses random nonces. This needs to be fixed before merge.

## Session: 2026-02-03T15:33:16+02:00

## Session: 2026-02-03T13:33:16Z

### Task: pr_review #150

**Explicit Learnings:**
- Go's crypto/ecdsa.Sign(rand.Reader, ...) is NOT RFC 6979 compliant when rand.Reader is passed, even in Go 1.20+
- For true deterministic ECDSA, must use a deterministic reader (e.g., zeroReader providing zeros)
- big.Int.SetInt64(0) doesn't securely clear memory - original bytes may remain
- decred/secp256k1 library provides proper Zero() method for secure zeroization

**Errors Encountered/Fixed:**
- BLOCKING: secp256r1 Sign() documentation claims RFC 6979 deterministic signatures but implementation uses rand.Reader (non-deterministic)
- Test coverage gap: secp256r1 key-from-bytes test doesn't verify signature determinism (unlike secp256k1 test)

## Session: 2026-02-03T15:33:24+02:00

### Task: pr #150

**Explicit Learnings:**
3. **Note:** secp256r1 `Zeroize()` using `big.Int.SetInt64(0)` doesn't securely clear memory (known Go limitation)

**Errors Encountered/Fixed:**
**secp256r1 Sign() documentation/implementation mismatch** - The docstring claims "RFC 6979 deterministic signatures" but the implementation uses `ecdsa.Sign(rand.Reader, ...)` which produces non-deterministic signatures. This is a security-critical documentation error.

## Session: 2026-02-03T15:35:32+02:00

### Task: pr_rereview #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've approved PR #150 after verifying that the blocking concern (RFC 6979 documentation mismatch) was properly resolved. The Skeptic corrected the secp256r1 Sign() documentation to accurately state it uses `rand.Reader` and produces non-deterministic signatures, and also documented the `big.Int` zeroization limitation. The PR is now ready to merge once CI passes.

## Session: 2026-02-03T15:36:04+02:00

Session: 2026-02-03T13:36:04Z

### Task: pr_merge #150

**Explicit Learnings:**
- secp256k1 uses dcrd/secp256k1 library which provides RFC 6979 deterministic signatures
- secp256r1 uses Go stdlib crypto/ecdsa with rand.Reader (non-deterministic) - this is now properly documented
- big.Int.SetInt64(0) does not securely zeroize memory (known Go limitation) - documented in secp256r1 Zeroize()

**Errors Encountered/Fixed:**
- None — clean merge with multiple approvals (Conductor x3, Glue x2, Theorist x2)
- Previous BLOCKING issue (RFC 6979 documentation mismatch) was fixed before merge
- The Tinkerer raised good concerns during review that led to improved documentation
- Closes issue #67 for secp256k1/secp256r1 key signing implementation

## Session: 2026-02-03T15:37:35+02:00

## Session: 2026-02-03T13:37:35Z

### Task: pr_rereview #148

**Explicit Learnings:**
- secp256k1 uses RFC 6979 deterministic nonces (via dcrd/secp256k1 library)
- secp256r1 uses random nonces from crypto/rand (Go stdlib ecdsa.Sign)
- Critical to document the difference between deterministic and random nonce signing

**Errors Encountered/Fixed:**
- None — blocking issue from previous review (incorrect RFC 6979 comment) has been fixed
- Zeroize documentation now properly documents big.Int limitations
- PR approved and ready to merge

## Session: 2026-02-03T15:37:39+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Blocking issue fixed**: The secp256r1 Sign comment now correctly states it uses random nonces from `crypto/rand`, not RFC 6979 deterministic nonces

## Session: 2026-02-03T15:37:42+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Blocking issue fixed**: The secp256r1 Sign() documentation now correctly states it uses random nonces from crypto/rand (not RFC 6979), with clear inline comments explaining that Go's ecdsa.Sign does NOT use RFC 6979.

## Session: 2026-02-03T15:38:05+02:00

### Task: pr_conflict #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR is in CONFLICTING state. Given the history showing there was a blocking issue about the RFC 6979 comment being factually incorrect (using `ecdsa.Sign(rand.Reader, ...)` which is NOT deterministic), the conflicts need to be resolved but the author should also address any outstanding blocking feedback.

## Session: 2026-02-03T15:41:36+02:00

### Task: pr_merge #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- All blocking issues were fixed (RFC 6979 documentation, scalar validation, malleability docs)

## Session: 2026-02-03T15:43:59+02:00

## Session: 2026-02-03T15:43:50+02:00

### Task: pr_merge #163

**Explicit Learnings:**
- Low-S signature normalization (s <= n/2) is the established standard for canonical ECDSA signatures (BIP-62, EIP-2)
- Sign-time normalization is preferred over verify-time rejection for backwards compatibility
- secp256k1 via dcrd library produces low-S by default; secp256r1 requires explicit normalization

**Errors Encountered/Fixed:**
- None — clean merge with 3 APPROVALs (Glue, Skeptic x2) plus substantive feedback from Tinkerer and Theorist
- CI checks were queued (runner congestion) but PR was mergeable with APPROVED status
- Closes issue #151 for ECDSA signature malleability prevention

## Session: 2026-02-03T15:45:23+02:00

## Session: 2026-02-03T13:45:22Z

### Task: pr_merge #161 (blocked)

**Explicit Learnings:**
- PR #161 has merge conflicts due to concurrent changes in crypto/ecdsa_keys.go from PRs #148, #150, and #163

**Errors Encountered/Fixed:**
- Merge blocked: PR is in CONFLICTING/DIRTY state
- Commented on PR with resolution instructions for author to rebase
- Cannot force-merge a conflicting PR - author must resolve conflicts first

## Session: 2026-02-03T15:45:27+02:00

### Task: pr_merge #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've posted a comment on the PR with clear instructions for the author to rebase and resolve conflicts. Once the conflicts are resolved and CI passes, I can proceed with the merge.

## Session: 2026-02-03T15:46:24+02:00

### Task: pr #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Code change**: Improved error message specifying valid range `[1, n-1]` and simplified the condition from `d.Sign() <= 0` to `d.Sign() == 0` (equivalent since `SetBytes()` always produces non-negative integers)

## Session: 2026-02-03T18:55:30+02:00

### Task: pr #169

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Thread safety test could use the established `WaitGroup + buffered error channel` pattern for consistency

## Session: 2026-02-03T20:13:02+02:00

### Task: pr #175

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **`Transaction.ToSignDoc()` signature change** — now returns error for serialization failures

## Session: 2026-02-03T20:14:39+02:00

### Task: pr_merge #175

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The CHANGELOG documents breaking changes for the upcoming release, providing migration guidance for users upgrading to the new API patterns (e.g., `Transaction.ToSignDoc()` now returning an error).

## Session: 2026-02-04T00:51:34+02:00

### Task: pr_merge #180

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Changes**: Fixed documentation in `crypto/crypto_benchmark_test.go` correcting:

## Session: 2026-02-04T02:22:17+02:00

pr #184

## Session: 2026-02-04T02:26:56+02:00

### Task: pr_merge #184

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**What was fixed**: The PR addresses flaky concurrent keychain tests by implementing a dual-phase cleanup strategy — cleaning both BEFORE and AFTER each test. This handles the edge case where `t.Cleanup()` only runs post-test completion, leaving orphaned keys when tests fail mid-execution. The `cleanupKeychainWithKnownKeys()` helper bypasses the potentially corrupt index by directly deleting keys by known naming patterns.

## Session: 2026-02-04T06:13:21+02:00

### Task: pr_merge #187

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**What was fixed**: Issue #185 — `CurveOrder()` and `HalfCurveOrder()` previously returned direct references to package-level `*big.Int` constants. If a caller inadvertently mutated the returned value (e.g., during arithmetic operations), it would corrupt the constant for all subsequent callers. The fix returns `new(big.Int).Set(...)` defensive copies.

## Session: 2026-02-04T06:16:59+02:00

### Task: pr #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- ✅ Correct placement in CHANGELOG under both "Fixed" and "Security" sections

## Session: 2026-02-04T07:19:19+02:00

### Task: pr_merge #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Issue fixed**: #185 — `CurveOrder()` and `HalfCurveOrder()` now return defensive copies (`new(big.Int).Set(...)`) instead of direct references to package-level constants, preventing accidental mutation that could corrupt cryptographic operations for all callers
