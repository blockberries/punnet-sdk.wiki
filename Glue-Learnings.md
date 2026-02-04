# Glue Knowledge Base

Personal learnings and context for The Glue.

## Sessions

<!-- New session entries will be added here -->

## Session: 2026-02-03T10:52:34+02:00

### Task: pr_feedback #89

**Explicit Learnings:**


**Errors Encountered/Fixed:**
4. **Follow-up tracking** - ✅ Issue #98 created for proper error handling

## Session: 2026-02-03T11:02:46+02:00

### Task: issue #98

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've fixed the errcheck warnings for deferred `Close()` and `Flush()` calls as requested in issue #98.
- `capability/account.go`: Modified `IterateAccounts` to use a named return value with a deferred function that captures `iter.Close()` errors
- `cached_store_test.go`: Replaced all `defer store.Close()` with `t.Cleanup()` / `b.Cleanup()` with error checking; added error checking to `store.Flush(ctx)` calls

## Session: 2026-02-03T11:05:36+02:00

### Task: pr_resolve_conflict #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! I've resolved the merge conflicts on PR #62:
2. Resolved conflicts in `.github/workflows/ci.yml`:

## Session: 2026-02-03T11:08:06+02:00

### Task: issue #99

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The issue was likely created before PR #89 was merged, or as a tracking issue that got resolved when #89 went in. All acceptance criteria were already met, so I closed it as completed.

## Session: 2026-02-03T11:18:34+02:00

PR #62 ToSignDoc Compatibility Fix

## Session: 2026-02-03T11:18:43+02:00

### Task: pr_feedback #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
### Issue Fixed
The PR was failing CI due to a **code incompatibility** introduced when merging from main. PR #58 (merged into main) changed `Transaction.ToSignDoc()` to return `(*SignDoc, error)` instead of just `*SignDoc`, but the integration test file wasn't updated to match.
Fixed `tests/integration/signing_verification_test.go`:
2. **Lines 464-470**: Updated `TestNegative_WrongNonce` test to handle the error return and fixed the variable redeclaration issue (`err :=` → `err =`)

## Session: 2026-02-03T11:21:02+02:00

### Task: pr_rereview #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Issues from my previous review — all resolved:**
1. **Test failures** - The `memo` field serialization issue is fixed. The test vectors in `testdata/signing_vectors.json` were regenerated to include `"memo":""` for all entries, and the vector generator now compacts `msg.Data` before building SignDocs.
2. **Integration test compatibility** - The `tests/integration/signing_verification_test.go` was updated to handle the new `(*SignDoc, error)` return type from `ToSignDoc()`.

## Session: 2026-02-03T11:23:28+02:00

### Task: pr #104

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Integration test fix**: Correctly updated `signing_verification_test.go` to handle the error return from `ToSignDoc()` (matching the API change from PR #58)

## Session: 2026-02-03T11:25:41+02:00

### Task: pr #63

**Explicit Learnings:**


**Errors Encountered/Fixed:**
5. **Minor Nit**: `FileKeyStore.Close()` doesn't add a `closed` flag like the keyring does, so subsequent operations fail with decryption errors rather than a clear "closed" error. Not blocking - just noted for potential future improvement.

## Session: 2026-02-03T11:35:51+02:00

### Task: pr #108

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR is solid from an infrastructure perspective, just needs the merge conflict resolved.

## Session: 2026-02-03T11:46:40+02:00

### Task: pr #113

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**PR #113: feat(crypto): add Keyring.Close() with error aggregation**
The implementation properly handles thread safety during shutdown (holds mutex throughout `Close()`), and the test coverage is comprehensive including edge cases like partial failure error aggregation and cache zeroization verification.

## Session: 2026-02-03T11:55:31+02:00

### Task: pr_rereview #63

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Comprehensive test coverage** - The new `TestKeyringSignCloseRace` test specifically validates that concurrent signing and closing either succeeds with valid signatures or returns proper errors - no corrupted signatures from keys being zeroized mid-signing

## Session: 2026-02-03T12:02:03+02:00

### Task: pr #117

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Error path testing** via the `failingSignDocMessage` helper
No CI changes needed - these tests will run in our existing pipeline. I noticed the PR includes updates to the `ToSignDoc` signature (now returns error), and all tests are properly written for this new API. I'll monitor the CI checks as they complete.

## Session: 2026-02-03T12:17:22+02:00

### Task: pr #121

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Good test hygiene** - error handling, determinism check, descriptive failure messages

## Session: 2026-02-03T12:48:57+02:00

## Session: 2026-02-03T12:48:57+02:00

### Task: pr_review #127

**PR Summary:** Fix data race in MemoryStore.Get() during concurrent delete

**Key Observations:**
- Classic race condition: releasing read lock before Clone() completed allowed Delete's Zeroize() to race with Clone's copy operation
- Fix uses defer pattern to hold RLock through entire operation
- Minimal change (5 lines), no cross-platform concerns
- Good comment explaining why lock must be held during Clone()

**Errors Encountered/Fixed:**
None - clean review and approval

## Session: 2026-02-03T12:52:29+02:00

### Task: pr #128

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The implementation is solid - proper lock discipline, good memory hygiene with password zeroization, and the `ErrKeyStoreClosed` error is appropriately defined at the package level for future reuse.

## Session: 2026-02-03T13:39:00+02:00

### Task: pr #133

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Proper benchmark hygiene** - uses `ReportAllocs()`, `ResetTimer()`, and error handling correctly

## Session: 2026-02-03T13:45:17+02:00

### Task: pr #135

**Explicit Learnings:**


**Errors Encountered/Fixed:**
5. **Clean integration** - Properly references existing types like `SupportedSignDocVersions` and follows established error naming conventions

## Session: 2026-02-03T13:47:54+02:00

### Task: pr #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Missing `ErrKeyStoreClosed` error** - The code uses this error throughout but it's not defined in `crypto/errors.go`. This will cause a compile failure.

## Session: 2026-02-03T13:52:08+02:00

### Task: pr_rereview #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've approved PR #137. Both build blockers from my previous review have been resolved:
1. **`ErrKeyStoreClosed`** - Now exists in `crypto/errors.go` on main (likely added by PR #128 which I reviewed earlier)

## Session: 2026-02-03T13:52:14+02:00

### Task: pr_rereview #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **`ErrKeyStoreClosed` error** — Now defined in `crypto/errors.go`

## Session: 2026-02-03T15:13:30+02:00

### Task: issue #79

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! I've fixed the golangci-lint errors revealed by the Go 1.25 upgrade:

## Session: 2026-02-03T15:16:05+02:00

### Task: pr #140

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Dependencies in order** - All required error types (`ErrDuplicateSignature`, `ErrInvalidPublicKey`, `ErrInvalidSignature`) already exist in `types/errors.go`

## Session: 2026-02-03T15:17:38+02:00

### Task: pr_resolve_conflict #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! I've resolved the merge conflicts on PR #142:

## Session: 2026-02-03T15:17:55+02:00

### Task: pr_resolve_conflict #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! I've resolved the merge conflicts on PR #142. Turns out the merge was clean - there weren't actually conflicting changes, just new files added to main (multisign.go and multisign_test.go) that needed to be incorporated into the feature branch. The branch is now up to date with main and pushed. CI should pick up the changes and run the checks.

## Session: 2026-02-03T15:18:04+02:00

### Task: pr_resolve_conflict #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! The merge conflicts on PR #142 have been resolved.

## Session: 2026-02-03T15:22:06+02:00

### Task: pr #144

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Builds cleanly** - No compile errors

## Session: 2026-02-03T15:27:56+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've left a comment asking about the go-keyring change and flagged the merge conflict as a blocker. Once those are resolved and CI passes, the PR is ready from an infrastructure perspective.

## Session: 2026-02-03T15:28:04+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
4. **⚠️ Minor issue** - The comment about secp256r1 using RFC 6979 is misleading - Go's `ecdsa.Sign` uses randomized nonces, not deterministic RFC 6979. The code is correct but the comment should be fixed.

## Session: 2026-02-03T15:30:25+02:00

### Task: pr_rereview #148

**Explicit Learnings:**
**Note:** The Theorist and Skeptic have requested code-level changes (RFC 6979 comment fix, dead code removal, etc.) that are outside my infrastructure domain. Once those are addressed, no additional infra review will be needed from me.

**Errors Encountered/Fixed:**
- The merge conflict has been resolved by The Optimizer

## Session: 2026-02-03T15:30:37+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've approved PR #148. The main blocker (merge conflict) has been resolved. I noted the RFC 6979 comment inaccuracy as a non-blocking follow-up item since the code itself is correct — it's just the documentation that's misleading.

## Session: 2026-02-03T15:34:35+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"89270dd1-9e57-4991-9731-441771f508d8","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"63a7818f-2d27-4715-a2c5-fe728c0d980e","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T15:40:35+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 comment fixed** - The secp256r1 `Sign` method now correctly documents that it uses `rand.Reader` (non-deterministic), contrasting with secp256k1's deterministic RFC 6979 signatures

## Session: 2026-02-03T15:44:37+02:00

### Task: pr #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The PR improves the error message for scalar validation and adds comprehensive test coverage for edge cases (zero scalar, curve order, n+1, n-1, minimum value 1, and all-bits-set). It's a focused change that does exactly what it says on the tin.

## Session: 2026-02-03T15:47:02+02:00

### Task: pr_rereview #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Done! I've approved PR #161. The new commits added comprehensive scalar range validation tests for secp256r1 private keys, covering all the important boundary cases. The code compiles cleanly, all relevant tests pass, and no CI changes are needed. The improvements to the comments and error messages are a nice touch for maintainability.

## Session: 2026-02-03T15:47:25+02:00

### Task: pr_rereview #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Improved error message** - Now clearly states `"scalar out of range [1, n-1]"` instead of the generic `"out of range"`

## Session: 2026-02-03T15:55:32+02:00

### Task: pr #167

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Builds cleanly** - No compile errors

## Session: 2026-02-03T18:56:17+02:00

### Task: pr #169

**Explicit Learnings:**
**Note:** The keychain store flaky tests that fail locally are a pre-existing issue unrelated to this PR.

**Errors Encountered/Fixed:**
- All 9 new tests pass (algorithms, error handling, determinism, thread safety, JSON serialization)

## Session: 2026-02-03T19:04:44+02:00

### Task: pr #171

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Good script quality** - Proper error handling, exit codes, and cross-platform Python detection

## Session: 2026-02-03T19:13:29+02:00

### Task: pr #172

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"fc98e8f8-a2ab-4453-bf83-210548a2f65d","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"cd5b1c77-72f6-4d31-ae18-39bb1ef452b3","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T20:04:21+02:00

### Task: issue #22

**Explicit Learnings:**


**Errors Encountered/Fixed:**
7. **Troubleshooting section** for common errors

## Session: 2026-02-03T20:11:48+02:00

### Task: issue #76

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - `Transaction.ToSignDoc()` API change (#58) - now returns `(*SignDoc, error)` instead of `*SignDoc`
3. **Fixed**: Data race fixes, errcheck handling, golangci-lint fixes

## Session: 2026-02-04T02:22:24+02:00

### Task: pr #184

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Review posted. The PR looks good from a build/CI perspective - it's a test-only change with solid reasoning. The only blocker is the merge conflict that needs resolution before CI can run. Once that's fixed, I'll re-review and approve.

## Session: 2026-02-04T06:17:31+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- ⚠️ **Blocker noted**: The PR has merge conflicts (likely in CHANGELOG.md) that need to be resolved before CI can run

## Session: 2026-02-04T07:18:49+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've approved PR #186. The previous blocker (merge conflict) has been resolved. The branch is now mergeable and CI is running. I'll keep an eye on the CI run — once all checks pass, the PR is ready to merge.
