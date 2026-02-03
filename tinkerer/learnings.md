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
