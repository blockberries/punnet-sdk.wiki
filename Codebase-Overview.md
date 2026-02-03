# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T10:41:27+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types
- `./types/result.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       51 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---
*Created: 2026-02-03T10:41:27+02:00*

---

### Update: 2026-02-03T10:41:52+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T10:41:27+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types
- `./types/result.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       51 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T10:55:12+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T10:55:12+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types
- `./types/result.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       51 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T10:59:34+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T10:59:34+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       52 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:08:04+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:08:04+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       52 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:26:58+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:26:58+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect
- github.com/emicklei/dot v1.4.2 // indirect
- github.com/gogo/protobuf v1.3.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/transaction_validatebasic_test.go` - package types
- `./types/signdoc_serializable_test.go` - package types
- `./types/authorization_test.go` - package types
- `./types/authorization.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type SignDocCoin struct {`
- `type SignDocFee struct {`
- `type SignDocRatio struct {`
- `type SignDoc struct {`
- `type SignDocMessage struct {`
- `type testMessage struct {`
- `type SignDocFixture struct {`
- `type Fee struct {`
- `type Ratio struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       54 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:32:37+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:32:37+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types
- `./types/transaction_validatebasic_test.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`
- `type ValidatorUpdate struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       55 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:45:15+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:45:14+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types
- `./types/transaction_validatebasic_test.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`
- `type ValidatorUpdate struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       55 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:47:44+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:47:44+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types
- `./types/transaction_validatebasic_test.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       55 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T11:53:58+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T11:53:57+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types
- `./types/transaction_validatebasic_test.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       55 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:04:02+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:04:02+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect
- github.com/cosmos/gogoproto v1.4.3 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types
- `./types/transaction_validatebasic_test.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       55 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`
- `./types/signdoc_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:18:37+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:18:37+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       56 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:20:54+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:20:54+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       56 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:23:36+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:23:36+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       56 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:25:25+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:25:25+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       56 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:27:36+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:27:36+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       56 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:35:58+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:35:58+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:37:45+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:37:45+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:48:38+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:48:37+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:51:07+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:51:07+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:53:03+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:53:03+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T12:54:54+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T12:54:53+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T13:02:08+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T13:02:08+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T13:12:42+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T13:12:41+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types
- `./types/deprecation.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       57 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`

---

### Update: 2026-02-03T13:39:54+02:00

# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-03T13:39:54+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./effects
./examples
./examples/minimal
./module
./modules
./modules/auth
./modules/bank
./modules/staking
./runtime
./schema
./store
./testdata
./testing
./testing/vectors
./tests
./tests/integration
./types
./types/generated
```

## Project Type & Key Files

**Language:** Go

**Module:** github.com/blockberries/punnet-sdk

**Key Files:**
- `./examples/minimal/main.go` - Entry point

**Dependencies (from go.mod):**
- cosmossdk.io/log v1.2.0
- github.com/blockberries/cramberry v1.5.6-0.20260202163518-183adeee99b6
- github.com/cosmos/cosmos-db v1.0.0
- github.com/cosmos/ics23/go v0.10.0
- github.com/stretchr/testify v1.10.0
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect
- github.com/cockroachdb/pebble v0.0.0-20220817183557-09c6e030a677 // indirect
- github.com/cockroachdb/redact v1.0.8 // indirect
- github.com/cockroachdb/sentry-go v0.6.1-cockroachdb.2 // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/signer.go` - package crypto
- `./crypto/errors.go` - package crypto
- `./types/generated/types.go` - // Code generated by cramberry. DO NOT EDIT.
- `./types/signdoc.go` - package types
- `./types/signdoc_unicode_test.go` - package types
- `./types/security_test.go` - package types
- `./types/transaction_signdoc_test.go` - package types
- `./types/json_string_escape_fuzz_test.go` - package types
- `./types/verification_test.go` - package types
- `./types/e2e_benchmark_test.go` - package types
- `./types/adversarial_delegation_test.go` - package types
- `./types/message.go` - package types
- `./types/deprecation_test.go` - package types
- `./types/signdoc_fuzz_test.go` - package types
- `./types/signdoc_determinism_test.go` - package types
- `./types/signdoc_test.go` - package types
- `./types/transaction.go` - package types

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type Message interface {`
- `type SignDocSerializable interface {`
- `type AccountGetter interface {`
- `type Module interface {`
- `type ValidatorCapability interface {`
- `type Capability[T any] interface {`
- `type AccountCapability interface {`
- `type BalanceCapability interface {`
- `type Module interface {`
- `type Store interface {`
- `type BalanceStore interface {`
- `type Effect interface {`
- `type ObjectStore[T any] interface {`
- `type Iterator[T any] interface {`

**Key Structs:**
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`
- `type KeyEntry struct {`
- `type EncryptedKey struct {`
- `type Signature struct {`
- `type BasicSigner struct {`
- `type Account struct {`
- `type Authority struct {`
- `type Authorization struct {`
- `type Signature struct {`
- `type Coin struct {`
- `type Coins struct {`
- `type Transaction struct {`
- `type Any struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       58 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/memstore.go`
- `./crypto/keystore.go`
- `./store`
- `./store/typed_stores_test.go`
- `./store/cache_test.go`
- `./store/store.go`
- `./store/memory_store.go`

### For Security Work (Skeptic)
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signer.go`
- `./types/signdoc.go`
- `./types/signdoc_unicode_test.go`
- `./types/security_test.go`
- `./types/transaction_signdoc_test.go`
- `./types/signdoc_fuzz_test.go`
- `./types/signdoc_determinism_test.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./.github/workflows`
- `./.github/workflows/ci.yml`
