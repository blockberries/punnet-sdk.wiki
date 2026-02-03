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
