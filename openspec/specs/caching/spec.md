# caching Specification

## Purpose

Defines the LRU query cache of `Haro` when constructed with `cache: true`.
Covers which queries are cached (`search()` and `where()`), cache key
generation (SHA-256 of the arguments), automatic invalidation on mutations,
and the cache management methods.

## Requirements

### Requirement: search and where results are cached

The system SHALL cache the results of `search()` and `where()` keyed by a
SHA-256 hash of their arguments (prefixed `search_` / `where_`), and return
the cached result on a repeat call without recomputing.

#### Scenario: Repeat query hits the cache

- **WHEN** `store.where({name: "A"})` is called twice on a cached store with no mutations between calls
- **THEN** the second call reports a cache hit (`getCacheStats().hits` is `1`)

### Requirement: Mutations invalidate the cache

The system SHALL clear the entire cache on any mutation (`set`, `delete`,
`clear`, `override`, `reindex`, batch completion) so stale results are never
returned.

#### Scenario: set clears the cache

- **WHEN** a cached store has a populated query cache and `store.set()` is called
- **THEN** `store.getCacheSize()` is `0`

### Requirement: Cache management methods

The system SHALL provide `clearCache()` (empties the cache and returns the
instance), `getCacheSize()` (entry count, `0` when caching is disabled), and
`getCacheStats()` (hit/miss/set/delete/eviction stats, `null` when caching is
disabled).

#### Scenario: clearCache empties the cache

- **WHEN** `store.clearCache()` is called on a cached store with entries
- **THEN** `store.getCacheSize()` is `0`

#### Scenario: Disabled cache reports zero and null

- **WHEN** `getCacheSize()` and `getCacheStats()` are called on a store without caching
- **THEN** the results are `0` and `null` respectively

### Requirement: Cached results respect immutability

The system SHALL return cached results frozen when `immutable` is enabled,
and deep-cloned otherwise, so callers cannot mutate cached state.

#### Scenario: Cached result is frozen in immutable mode

- **WHEN** an immutable cached store repeats a `where()` query
- **THEN** the returned array is frozen