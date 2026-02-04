# Tinkerer Knowledge Base

Personal learnings and context for The Tinkerer.

## Sessions

<!-- New session entries will be added here -->

## Session: 2026-02-03T11:06:45+02:00

### Task: pr_rereview #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The current diff is now minimal - just a documentation header update and a helpful comment about Go version matching go.mod. The merge resolved the conflicts cleanly and the CI should pass with main's stable golangci-lint configuration.

## Session: 2026-02-03T11:13:38+02:00

Session: 2026-02-03 PR #62 Final Review

## Session: 2026-02-03T11:13:44+02:00

### Task: pr_rereview #62

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The new commits addressed the `ToSignDoc` signature change from PR #58 (which changed the return from `SignDoc` to `(SignDoc, error)`). The integration test fixes are clean:
- Proper error destructuring with `require.NoError` checks
- Fixed a subtle compile error where `err :=` needed to be `err =` since `err` was already declared

## Session: 2026-02-03T11:46:07+02:00

### Task: pr #113

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Error aggregation instead of failing fast is the right call
- Cache zeroization happens regardless of store errors
2. **Duplicate store names** - If a misbehaving store returns duplicates, the second delete fails and pollutes error messages.

## Session: 2026-02-03T12:11:43+02:00

### Task: pr #119

**Explicit Learnings:**


**Errors Encountered/Fixed:**
The implementation uses proper patterns - atomic counters for work distribution, correct error handling for race conditions (e.g., `ErrKeyStoreNotFound` is acceptable when deleters race), and data integrity verification. All tests pass with the `-race` flag, which gives confidence in the thread safety of the `sync.RWMutex` implementation in `FileKeyStore`.

## Session: 2026-02-03T13:13:02+02:00

### Task: pr #131

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've posted my review on PR #131. The tests look solid for verifying race safety of `Close()` - they cover the main concurrent operation scenarios with proper error handling. My main observations:
2. **Suggested improvements**: Add ExportKey/ImportKey to concurrent tests, consider `errors.Is()` for future-proofing, and rename the misleading "RapidCloseReopen" test

## Session: 2026-02-03T13:46:18+02:00

### Task: pr #135

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Error wrapping inconsistency** - Some error returns don't wrap sentinel errors, which affects error handling when deciding to disconnect misbehaving peers.

## Session: 2026-02-03T13:46:41+02:00

### Task: pr_rereview #63

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"5916a856-95fa-49f6-96d3-b42c8dea35e3","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"cd7d6e58-4423-494b-9369-2137b8bd5606","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)","MaxFileReadTokenExceededError: File content (31883 tokens) exceeds maximum allowed tokens (25000). Please use offset and limit parameters to read specific portions of the file, or use the GrepTool to search for specific content.\n    at Vy_ (/$bunfs/root/claude:1623:13323)\n    at async call (/$bunfs/root/claude:1632:1005)\n    at async pD8 (/$bunfs/root/claude:3257:27252)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T13:49:04+02:00

### Task: pr #137

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Design question**: The validation-before-lock-acquisition pattern in `Store()` could return misleading errors after the store is closed.

## Session: 2026-02-03T13:52:06+02:00

## Session: 2026-02-03T13:52:06+02:00

### Task: pr_rereview #137

**Explicit Learnings:**
- **Go slice semantics in range loops**: When iterating with `for _, v := range map`, the struct value `v` is copied, but slice fields within the struct still point to the same backing array. This means you CAN modify the underlying array through a range variable copy.
- **Secure wipe pattern**: The `Wipe()` pattern using `for i := range slice { slice[i] = 0 }` works even on struct copies because it modifies the backing array, not the slice header.
- **Deep copy pattern**: When storing/loading keys, use `make() + copy()` to create independent backing arrays, ensuring isolation between stored and external keys.

**Errors Encountered/Fixed:**
I initially thought the Wipe-on-value-copy was a bug, but it's actually fine due to Go's slice semantics. The struct value is copied but slice fields share backing arrays with the original. Key insight: struct copy ≠ slice copy.

## Session: 2026-02-03T15:12:29+02:00

### Task: pr #140

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've posted my review on PR #140. The implementation looks solid overall - good thread safety with the RWMutex, proper deep copies to prevent external mutation, and correct use of sentinel errors. 

## Session: 2026-02-03T15:15:00+02:00

### Task: pr #140

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"23fce7f6-7151-4b3c-97a1-8278b4b77c7d","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"3588bff6-fb72-4912-b8ad-05e8120a723a","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T15:27:57+02:00

### Task: pr #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Good**: Fixed 64-byte signatures across all algorithms simplify bandwidth calculations and message framing in network simulations.

## Session: 2026-02-03T15:30:06+02:00

### Task: pr #149

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Minor test cleanup** - Some test helper indirection that could be simplified, and the benchmark doesn't check errors.

## Session: 2026-02-03T15:30:19+02:00

### Task: pr #149

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Correct error handling that doesn't leak information

## Session: 2026-02-03T15:32:35+02:00

### Task: pr #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Good for network framing**: The fixed 64-byte signatures and 33-byte compressed public keys are great for bandwidth efficiency in gossip protocols.

## Session: 2026-02-03T15:32:48+02:00

### Task: pr #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Positives**: Fixed 64-byte signatures (good for network bandwidth), compressed pubkeys (33 bytes saves gossip overhead), constant-time comparisons (prevents timing attacks in peer verification)

## Session: 2026-02-03T15:36:15+02:00

### Task: pr_rereview #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Dead code in secp256k1 Verify** - Fixed to use the native dcrd verification path

## Session: 2026-02-03T15:36:18+02:00

### Task: pr #150

**Explicit Learnings:**


**Errors Encountered/Fixed:**
{"type":"result","subtype":"error_during_execution","duration_ms":0,"duration_api_ms":0,"is_error":true,"num_turns":0,"session_id":"10d43027-f974-4d64-8a96-026d97f68c0f","total_cost_usd":0,"usage":{"input_tokens":0,"cache_creation_input_tokens":0,"cache_read_input_tokens":0,"output_tokens":0,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":0,"ephemeral_5m_input_tokens":0}},"modelUsage":{},"permission_denials":[],"uuid":"1d70f3d0-9c59-4f13-983d-38603c6549dc","errors":["only prompt commands are supported in streaming mode","Error: NON-FATAL: Lock acquisition failed for /Users/clockwork/.local/share/claude/versions/2.1.6 (expected in multi-process scenarios)\n    at YXR (/$bunfs/root/claude:2764:2157)\n    at EEA (/$bunfs/root/claude:2764:1268)\n    at processTicksAndRejections (native:7:39)"]}

## Session: 2026-02-03T15:38:25+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 comment** - Fixed! The secp256r1 Sign comment now accurately states it uses random nonces, NOT RFC 6979.

## Session: 2026-02-03T15:38:36+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **RFC 6979 comment** - Fixed. The secp256r1 Sign method now correctly documents that it uses random nonces (non-deterministic), unlike secp256k1's RFC 6979 deterministic signing.
2. **Dead code in secp256k1 Verify** - Fixed. The unused `ModNScalar` and `FieldVal` variables have been removed.
3. **secp256r1 Zeroize limitation** - Fixed. The limitation is now documented with a note about `big.Int` behavior and a recommendation for HSM/process isolation in high-security contexts.

## Session: 2026-02-03T15:38:48+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed the misleading RFC 6979 comment** - secp256r1 Sign() now correctly documents that it uses random nonces, not deterministic RFC 6979
The PR has a merge conflict (shows as "dirty" state) that needs to be resolved, but the code changes look solid from a networking perspective.

## Session: 2026-02-03T15:40:49+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Merge conflicts resolved** - The PR is now in MERGEABLE state

## Session: 2026-02-03T15:41:08+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
CI is still running but the code looks solid. The fixed 64-byte signatures and 33-byte compressed pubkeys continue to be great for network bandwidth efficiency.

## Session: 2026-02-03T15:41:17+02:00

### Task: pr_rereview #148

**Explicit Learnings:**


**Errors Encountered/Fixed:**
From a networking perspective, the fixed 64-byte signatures and 33-byte compressed pubkeys remain excellent for bandwidth efficiency in gossip protocols. The CI is still queued but the code looks good to merge once tests pass.

## Session: 2026-02-03T15:43:22+02:00

### Task: pr #163

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Fixed 64-byte signature format preserved (good for network framing)

## Session: 2026-02-03T15:46:32+02:00

### Task: pr_rereview #161

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've posted my re-review on PR #161. The new commit was just a merge from `main` that resolved import conflicts — no changes to the actual validation logic or tests. The PR is now in `MERGEABLE` state and I've maintained my approval.

## Session: 2026-02-03T15:52:54+02:00

### Task: pr #165

**Explicit Learnings:**


**Errors Encountered/Fixed:**
2. **Fixed 64-byte format preserved** - Good for message framing in network protocols

## Session: 2026-02-03T15:53:27+02:00

### Task: pr #165

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Fixed 64-byte signature format preserved (important for gossip protocol message framing)

## Session: 2026-02-03T15:55:16+02:00

### Task: pr #167

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Fixed 64-byte signatures help with predictable message framing in gossip protocols
- Benchmarks don't check errors (nitpick)

## Session: 2026-02-03T15:55:34+02:00

### Task: pr #167

**Explicit Learnings:**


**Errors Encountered/Fixed:**
   - Fixed 64-byte signature format is great for message framing in gossip protocols

## Session: 2026-02-03T15:57:34+02:00

### Task: pr #168

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Proper null handling prevents parse errors in peer handshakes
**Minor observation:** The test expects "unknown algorithm" in error message but the actual error says "unsupported algorithm" - works via substring match but slightly misleading. Non-blocking.

## Session: 2026-02-03T15:57:37+02:00

### Task: pr #168

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've posted my review on PR #168. The implementation looks solid from a networking perspective - good null handling, proper error messages, and the round-trip tests actually verify the key works for signing/verification.
2. **Subtle error message source**: The "unknown algorithm" error in tests comes from `Algorithm.UnmarshalJSON`, not `PublicKeyFromBytes` - a minor documentation opportunity
3. **Fixed key sizes preserved** - important for bandwidth estimation in gossip protocols

## Session: 2026-02-03T15:57:43+02:00

### Task: pr #168

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- The code is clean and handles errors well for untrusted input scenarios
- The fixed JSON structure makes message framing predictable

## Session: 2026-02-03T18:56:42+02:00

### Task: pr #169

**Explicit Learnings:**


**Errors Encountered/Fixed:**
3. **Fixed 64-byte signatures maintained**: Crucial for predictable message framing in gossip protocols. When batching signatures in block propagation, consistent sizes simplify bandwidth calculations.

## Session: 2026-02-03T19:04:31+02:00

### Task: pr #171

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Shell script could use `set -o pipefail` for better error handling
- Go test could include output in error message for easier debugging

## Session: 2026-02-03T19:12:31+02:00

### Task: pr #173

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. **Fixed signature sizes validated** - Important for predictable message framing in gossip protocols. We can calculate exact bandwidth overhead: 64-byte signatures + 33-byte pubkeys = ~97 bytes auth overhead per message.

## Session: 2026-02-03T20:06:43+02:00

### Task: pr #174

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Summary:** The SignDoc migration documentation is well-written and accurate when compared against the actual implementation. I posted a detailed comment noting a few minor suggestions (missing `NewSignDocWithFee` constructor in examples, potential coin ordering considerations, and explicit callout about key ordering in message data). From a networking perspective, the deterministic JSON serialization and fixed-size SHA-256 sign bytes are good for predictable message framing in gossip protocols. Approved the PR.

## Session: 2026-02-03T20:12:56+02:00

### Task: pr #175

**Explicit Learnings:**


**Errors Encountered/Fixed:**
**Summary:** The CHANGELOG PR is accurate and well-organized. I verified the PR references against the actual merged PRs and cross-checked against my notes from reviewing many of these. The breaking changes are correctly documented, the PR number references have been fixed (old placeholders like #22 and #138 are now correct), and the categorization follows Keep a Changelog format properly.
From a networking perspective, this documentation is actually useful - having the fixed signature sizes (64 bytes) and compressed pubkey sizes (33 bytes) documented means I can calculate exact message overhead for gossip protocol simulations without digging through implementation code.

## Session: 2026-02-04T00:42:20+02:00

### Task: pr #181

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Error messages are distinct for different failure modes
**One curiosity I mentioned:** If a peer sends a 65-byte key with an invalid prefix (like `0x06` instead of `0x04`), the error says "failed to parse uncompressed format" which could be slightly misleading. But the behavior is correct — it's rejected. I suggested an optional edge case test but marked it non-blocking.

## Session: 2026-02-04T00:49:45+02:00

### Task: pr_rereview #180

**Explicit Learnings:**


**Errors Encountered/Fixed:**
I've reviewed PR #180 and **approved** it. The author correctly fixed the documentation issue I raised in my previous review:
**What was fixed:**

## Session: 2026-02-04T06:17:42+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
- Flagged the merge conflict that needs to be resolved before merge

## Session: 2026-02-04T07:19:28+02:00

### Task: pr_rereview #186

**Explicit Learnings:**


**Errors Encountered/Fixed:**
1. A merge from `origin/main` into `feature/issue-185` that resolved conflicts
The PR was merged by `app/blockchain-team-conductor` about 7 hours ago. My original approval on the defensive copy fix stood, and the conflicts I flagged in my previous re-review were resolved cleanly.
