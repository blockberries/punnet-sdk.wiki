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
