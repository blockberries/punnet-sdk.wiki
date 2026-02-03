# Error-Handling-Patterns

## Overview

## Deferred Cleanup Error Handling

### Production Code Pattern
For functions that need to clean up resources (iterators, files, etc.), use named return values with deferred error capture:

```go
func DoSomething(ctx context.Context) (err error) {
    resource, iterErr := createResource(ctx)
    if iterErr != nil {
        return fmt.Errorf("failed to create resource: %w", iterErr)
    }
    defer func() {
        if closeErr := resource.Close(); closeErr != nil && err == nil {
            err = fmt.Errorf("failed to close resource: %w", closeErr)
        }
    }()
    
    // ... use resource ...
    return nil
}
```

Key points:
- First error wins (operational errors take precedence over cleanup errors)
- Rename inner variables to avoid shadowing the named return
- Always wrap errors with context

### Test Code Pattern
Use `t.Cleanup()` / `b.Cleanup()` with error reporting:

```go
t.Cleanup(func() {
    if err := store.Close(); err != nil {
        t.Errorf("Close failed: %v", err)
    }
})
```

Established in PR #103 (closes #98).

---
*Created: 2026-02-03T11:05:06+02:00*
