# Crypto-Resource-Lifecycle

## Overview

## Cryptographic Resource Lifecycle Pattern

### Established in PR #63

All crypto components holding sensitive material in memory MUST implement `io.Closer` with proper zeroization.

### Pattern

```go
type SecureCryptoComponent interface {
    // ... other methods
    
    // Close releases all resources and zeroizes all sensitive material.
    // After Close is called, all other methods return an appropriate error.
    // Safe to call multiple times (idempotent).
    Close() error
}
```

### Implementation Requirements

1. **Closed state check**: All public methods must check `closed` flag first
2. **Idempotent**: Multiple Close() calls must be safe (no-op after first)
3. **Zeroization order**: Clear cached/hot data first, then underlying storage
4. **Thread safety**: Hold appropriate locks during zeroization to prevent races
5. **Cascading close**: If component wraps another (e.g., Keyring wraps KeyStore), Close() should cascade

### Shutdown Order Example

```
1. Zeroize cached private keys (hot data in memory)
2. Close underlying store (which zeroizes stored keys)
```

### Applies To

- ✅ Keyring (PR #63)
- ✅ MemoryStore (PR #63)  
- ✅ FileKeyStore (PR #63)
- Future: HSM handles, remote signer connections

### Thread Safety Note

Methods that use sensitive material (e.g., Sign) should hold the read lock for the entire operation duration. This prevents Close() from zeroizing the key mid-operation.

---
*Created: 2026-02-03T11:13:18+02:00*
