# Theorist Knowledge Base

Personal learnings and context for The Theorist.

## Sessions

<!-- New session entries will be added here -->

## Session: 2026-02-03T10:59:12+02:00

### Task: pr_feedback #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - Fixed `testing/vectors/generate.go` to compact `msg.Data` JSON before building SignDocs (fixes issue where JSON files have pretty-printed data fields)
   - Fixed `ToSignDoc()` call sites to handle the `(*SignDoc, error)` return type

## Session: 2026-02-03T11:08:39+02:00

### Task: pr_feedback #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"361c1ad0-71c7-415e-a902-8acb7af04347","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"d611c6c5-25b4-47af-962c-57418355e37c","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T11:13:57+02:00

### Task: pr_feedback #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Lint warning fixed (staticcheck QF1003)

## Session: 2026-02-03T11:16:47+02:00

### Task: pr_rereview #63

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Close error handling redesigned** - Uses a proper layered approach where each component (`Keyring`, `MemoryStore`, `FileKeyStore`) handles its own cleanup via `Close()`

## Session: 2026-02-03T11:24:26+02:00

### Task: issue #100

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- **Tinkerer**: Approved - iteration count and JSON validation fixed  
- **Conductor**: Approved - API contract issues resolved

## Session: 2026-02-03T11:28:24+02:00

### Task: pr_feedback #68

**Explicit Learnings:**


**Errors Encountered/Fixed:**
| Lint warning (QF1003) | Fixed with tagged switch |

## Session: 2026-02-03T11:39:32+02:00

### Task: pr_resolve_conflict #108

**Explicit Learnings:**


**Errors Encountered/Fixed:**
PR #108 merge conflicts have been resolved. The PR is now in a `MERGEABLE` state.

## Session: 2026-02-03T12:00:22+02:00

### Task: issue #6

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The `ValidateSignDocRoundtrip()` method and `ErrSignDocMismatch` error were already implemented in the codebase. My contribution was adding comprehensive tests to verify the acceptance criteria, specifically:
3. **Error handling tests** - verifies `ErrSignDocMismatch` is correctly returned on failure using a `failingSignDocMessage` test helper
- The error type is properly wrapped with `ErrSignDocMismatch`

## Session: 2026-02-03T12:08:35+02:00

## Session: 2026-02-03T10:08:35Z

### Task: issue #112

**Explicit Learnings:**
- Unicode NFC normalization is critical for cross-implementation signature consistency
- The validate-and-reject approach (Option 2) is mathematically preferable to silent normalization because:
  1. Signing should never modify content being signed
  2. Fail-fast catches issues during development
  3. Deterministic: signing function remains pure
- `golang.org/x/text/unicode/norm` is the standard Go library for Unicode normalization
- `msg.Data` (json.RawMessage) should be excluded from SignDoc-level NFC validation - it's opaque bytes and message-specific validators handle their own validation
- Performance overhead of ~50ns per field for NFC validation is acceptable for security features (signature verification is ~100μs)

**Errors Encountered/Fixed:**
- PR #116 already existed - checked existing work before duplicating effort

## Session: 2026-02-03T12:12:24+02:00

### Task: pr #120

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I noted that both implementations have the same timing behavior regarding length checks (both return early for length mismatches), but this is acceptable for public key comparison where the length is fixed and publicly known.

## Session: 2026-02-03T12:27:05+02:00

### Task: pr #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **The API change is mathematically sound** — Returning `(*SignDoc, error)` instead of just `*SignDoc` allows the function to explicitly report failures during message serialization rather than panicking or returning nil.

## Session: 2026-02-03T12:32:11+02:00

## Session: 2026-02-03T10:32:11Z

### Task: issue #74 - PR feedback

**Explicit Learnings:**
- The Authorization system has distinct concurrency semantics:
  - Top-level account uses SNAPSHOT semantics (passed-in authority)
  - Delegated accounts use LIVE semantics (getter is consulted)
- This creates a TOCTOU window for delegated accounts that is intentionally documented
- TOCTOU exploit tests serve dual purpose: regression testing and security documentation

**Errors Encountered/Fixed:**
- None - tests pass cleanly with race detector

## Session: 2026-02-03T12:41:20+02:00

### Task: issue #91

**Explicit Learnings:**


**Errors Encountered/Fixed:**
Issue #91 has been resolved. 

## Session: 2026-02-03T12:52:44+02:00

### Task: issue #92

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **FuzzConcurrentParseSignDoc**: Tests thread-safety with 10 concurrent goroutines parsing the same input. Verifies that all parsers either succeed with identical results or all fail with errors.

## Session: 2026-02-03T13:10:36+02:00

### Task: pr #131

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Correct error space enumeration** - Each test validates exactly the set of valid outcomes given the mutex-based locking strategy

## Session: 2026-02-03T13:42:23+02:00

### Task: issue #16

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **types/errors.go** - Added three new error types:

## Session: 2026-02-03T13:44:13+02:00

### Task: issue #16

**Explicit Learnings:**


**Errors Encountered/Fixed:**
| Error types defined | ✅ `ErrChainIDMismatch`, `ErrSequenceMismatch`, `ErrUnsupportedVersion` |

## Session: 2026-02-03T13:52:37+02:00

### Task: pr_rereview #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Comment accuracy fixed** — The incorrect "Zero allocations" claim was removed

## Session: 2026-02-03T15:11:38+02:00

### Task: pr #139

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Silent error handling** — Orphan probe errors are silently ignored, potentially masking keychain issues  

## Session: 2026-02-03T15:12:02+02:00

### Task: pr #139

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - Lenient error handling during orphan probing (appropriate for repair, suggested logging for observability)

## Session: 2026-02-03T15:14:08+02:00

### Task: pr #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Explicit error discard** in the concurrency fuzz test — the `_, _ = ParseSignDoc(data)` pattern correctly documents that the return values are intentionally ignored since the test validates race-freedom, not correctness

## Session: 2026-02-03T15:14:23+02:00

### Task: pr #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Explicit error ignore** — The `ParseSignDoc` return values are now explicitly ignored with `_, _ =` to satisfy `errcheck`, which is correct since the fuzz test is checking for races, not result correctness.

## Session: 2026-02-03T15:16:37+02:00

### Task: pr #140

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Test Coverage Assessment:** Tests are thorough, covering happy paths, error cases, concurrency, and real-world scenarios (remote signing, 3-of-5 multi-sig).

## Session: 2026-02-03T15:18:10+02:00

### Task: pr_rereview #142

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Explicit error discard** (`_, _ = ParseSignDoc(data)`) — Correct

## Session: 2026-02-03T15:24:03+02:00

### Task: pr #145

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've reviewed PR #145 and requested changes. The CHANGELOG entry is factually accurate regarding the feature description, but references the wrong PR number — it should reference #143 (the implementation PR) rather than #138 (the issue that was closed). This is a documentation correctness issue that should be fixed before merging.

## Session: 2026-02-03T15:27:56+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The implementation is mathematically sound, but the documentation accuracy issue with RFC 6979 should be fixed before merge.

## Session: 2026-02-03T15:28:25+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Incorrect RFC 6979 claim** - The secp256r1 `Sign()` comment claims RFC 6979 deterministic k, but the implementation uses `rand.Reader` (random nonces). This is factually incorrect and must be fixed.

## Session: 2026-02-03T15:36:08+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 documentation** - Fixed. The secp256r1 Sign() now correctly documents that it uses random nonces, not RFC 6979.
3. **secp256r1 Zeroize() limitation** - Fixed. The limitation is now clearly documented with actionable guidance.
4. **"Zero allocations" claim** - Fixed. Replaced with accurate "Allocates a new slice on each call."
5. **Dead code** - Fixed. No longer present in the implementation.

## Session: 2026-02-03T15:41:15+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- ✅ "Zero allocations" inaccurate claim fixed

## Session: 2026-02-03T15:46:25+02:00

### Task: pr_rereview #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. A straightforward merge commit that resolved import conflicts by keeping both `"math/big"` and `"strings"` imports

## Session: 2026-02-03T15:53:34+02:00

### Task: pr #165

**Explicit Learnings:**


**Errors Encountered/Fixed:**
This assertion is critical to prove interoperability with other RFC 6979 implementations and catch any subtle implementation errors that might produce deterministic-but-incorrect signatures.

## Session: 2026-02-03T18:48:30+02:00

### Task: pr #166

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 Invariant Verification**: The test correctly validates the determinism property — for a fixed key and message, `Sign()` must produce identical signatures.

## Session: 2026-02-03T18:56:27+02:00

### Task: pr #169

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Correct invariants** — The function properly chains `GetSignBytes()` → `Sign()` and propagates errors correctly
3. **Comprehensive tests** — Coverage includes all three algorithms, error paths, determinism verification, thread safety, and JSON serialization

## Session: 2026-02-03T19:11:28+02:00

### Task: pr #172

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The benchmark code itself is correct — this is purely a documentation accuracy issue that should be fixed before merge.

## Session: 2026-02-04T06:17:20+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've confirmed my approval of PR #186. The implementation correctly protects the curve constant immutability invariant. The PR is blocked by merge conflicts that need to be resolved by the author before it can be merged.

## Session: 2026-02-04T07:19:45+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
PR #186 has been approved. The defensive copy implementation is correct and the merge conflicts have been resolved. CI checks are pending — once they pass, this PR is ready to merge.
