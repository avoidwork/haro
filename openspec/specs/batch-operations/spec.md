# batch-operations Specification

## Purpose

Defines the batch operations of `Haro`: `setMany()` and `deleteMany()`.
Covers batch semantics (override instead of merge, deferred reindex and cache
invalidation), the `isBatching` flag, and the guards against nested batch
calls.

## Requirements

### Requirement: setMany inserts records with override semantics

The system SHALL insert each record via `set()` with override enabled (no
merge), defer index rebuilding and cache invalidation until the batch
completes, then reindex once and return the array of stored records.

#### Scenario: setMany stores all records

- **WHEN** `store.setMany([{id: 1, name: "A"}, {id: 2, name: "B"}])` is called
- **THEN** both records are stored and the result contains both

### Requirement: deleteMany removes records by key

The system SHALL delete each given key, defer index maintenance until the
batch completes, then reindex once.

#### Scenario: deleteMany removes records

- **WHEN** `store.deleteMany([1])` is called on a store containing key `1`
- **THEN** the record is removed and `store.size` decreases by one

### Requirement: Nested batch calls are rejected

The system MUST throw an `Error` when `setMany()` or `deleteMany()` is
invoked while a batch operation is already in progress (`isBatching` is
true), with messages `"setMany: cannot call setMany within a batch
operation"` and `"deleteMany: cannot call deleteMany within a batch
operation"` respectively.

#### Scenario: isBatching is false outside a batch

- **WHEN** `store.isBatching` is read outside any batch operation
- **THEN** the result is `false`

### Requirement: Batch operations invalidate the cache once

The system SHALL invalidate the query cache after a batch completes, not
once per record.

#### Scenario: Cache cleared after setMany

- **WHEN** a cached store has a populated query cache and `setMany()` is called
- **THEN** `store.getCacheSize()` is `0` after the batch completes