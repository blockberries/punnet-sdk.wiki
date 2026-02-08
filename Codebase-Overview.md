# Codebase Overview

This document provides a cached overview of the codebase structure, patterns, and conventions.
Agents should reference this instead of re-exploring the codebase for every task.

**Last Updated:** 2026-02-09T01:34:30+02:00

## Directory Structure

```
.
./benchmarks
./capability
./crypto
./docs
./docs/migration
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
./scripts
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
- github.com/decred/dcrd/dcrec/secp256k1/v4 v4.4.0
- github.com/stretchr/testify v1.10.0
- github.com/zalando/go-keyring v0.2.6
- golang.org/x/crypto v0.12.0
- golang.org/x/text v0.33.0
- al.essio.dev/pkg/shellescape v1.5.1 // indirect
- github.com/DataDog/zstd v1.4.5 // indirect
- github.com/HdrHistogram/hdrhistogram-go v1.1.2 // indirect
- github.com/cespare/xxhash/v2 v2.1.2 // indirect
- github.com/cockroachdb/errors v1.8.1 // indirect
- github.com/cockroachdb/logtags v0.0.0-20190617123548-eb05cc24525f // indirect

## Source File Inventory

**.go files:**
- `./crypto/keyring_race_test.go` - package crypto
- `./crypto/memory_keystore.go` - package crypto
- `./crypto/memory_keystore_test.go` - package crypto
- `./crypto/signer_test.go` - package crypto
- `./crypto/security_vectors_test.go` - package crypto
- `./crypto/file_keystore.go` - package crypto
- `./crypto/file_keystore_test.go` - package crypto
- `./crypto/keychain_store_test.go` - package crypto
- `./crypto/algorithm.go` - // Package crypto provides cryptographic primitives for the 
- `./crypto/keyring_fuzz_test.go` - package crypto
- `./crypto/rfc6979_test.go` - package crypto
- `./crypto/keyring_test.go` - package crypto
- `./crypto/crypto_benchmark_test.go` - package crypto
- `./crypto/caching_keystore_test.go` - package crypto
- `./crypto/keys.go` - package crypto
- `./crypto/keys_test.go` - package crypto
- `./crypto/ecdsa_keys.go` - package crypto
- `./crypto/keystore_test.go` - package crypto
- `./crypto/signature_test.go` - package crypto
- `./crypto/keyring.go` - package crypto
- `./crypto/rfc6979.go` - package crypto
- `./crypto/cross_impl_test.go` - package crypto
- `./crypto/algorithm_test.go` - package crypto
- `./crypto/caching_keystore_benchmark_test.go` - package crypto
- `./crypto/memstore.go` - package crypto
- `./crypto/signature_benchmark_test.go` - package crypto
- `./crypto/caching_keystore.go` - package crypto
- `./crypto/keystore.go` - package crypto
- `./crypto/keychain_store.go` - package crypto
- `./crypto/signer.go` - package crypto

**.py files:**
- `./scripts/validate_rfc6979.py` 

## Key Interfaces & Types

- `type PublicKey interface {`
- `type PrivateKey interface {`
- `type Keyring interface {`
- `type SimpleKeyStore interface {`
- `type EncryptedKeyStore interface {`
- `type Signer interface {`
- `type SignBytesProvider interface {`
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

**Key Structs:**
- `type MemoryKeyStore struct {`
- `type mockSignDoc struct {`
- `type SecurityVectorFile struct {`
- `type SecurityVector struct {`
- `type FileKeyStore struct {`
- `type fileKeyData struct {`
- `type mockFailingStore struct {`
- `type countingKeyStore struct {`
- `type failingKeyStore struct {`
- `type ed25519PublicKey struct {`
- `type ed25519PrivateKey struct {`
- `type SerializablePublicKey struct {`
- `type serializablePublicKeyJSON struct {`
- `type secp256k1PublicKey struct {`
- `type secp256k1PrivateKey struct {`
- `type secp256r1PublicKey struct {`
- `type secp256r1PrivateKey struct {`
- `type mockKeyStore struct {`
- `type defaultKeyring struct {`
- `type MemoryStore struct {`

## Code Patterns & Conventions

**Error Handling:**
- Uses standard error wrapping

**Testing:**
- Tests in dedicated directory
- Approximately       72 test files found

**Configuration:**
- `Makefile` present

## Agent-Specific Guidance

### For Consensus Work (Theorist)

### For Networking Work (Tinkerer)

### For Storage Work (Optimizer)
- `./crypto/memory_keystore.go`
- `./crypto/memory_keystore_test.go`
- `./crypto/file_keystore.go`
- `./crypto/file_keystore_test.go`
- `./crypto/keychain_store_test.go`
- `./crypto/caching_keystore_test.go`
- `./crypto/keystore_test.go`
- `./crypto/caching_keystore_benchmark_test.go`
- `./crypto/memstore.go`
- `./crypto/caching_keystore.go`

### For Security Work (Skeptic)
- `./testdata/security_vectors.json`
- `./testdata/signing_vectors.json`
- `./crypto`
- `./crypto/signer_test.go`
- `./crypto/security_vectors_test.go`
- `./crypto/crypto_benchmark_test.go`
- `./crypto/signature_test.go`
- `./crypto/signature_benchmark_test.go`
- `./crypto/signer.go`
- `./crypto/signature.go`

### For Infrastructure Work (Glue)
- `./Makefile`
- `./.golangci.yml`
- `./scripts/cross_impl_validate.sh`
- `./.github/workflows`
- `./.github/workflows/ci.yml`
