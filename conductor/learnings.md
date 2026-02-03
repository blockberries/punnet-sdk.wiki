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
