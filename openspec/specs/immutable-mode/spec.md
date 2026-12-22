# immutable-mode Specification

## Purpose

Defines the behavior of `Haro` when constructed with `immutable: true`.
Covers freezing of returned records and result arrays, mutation attempts
throwing, and the interaction with versioning snapshots.

## Requirements

### Requirement: Returned records are frozen

The system SHALL freeze records returned by `get()`, `find()`, `filter()`,
`map()`, `sort()`, `sortBy()`, `limit()`, `toArray()`, and `set()` when
`immutable` is enabled, including each element of returned arrays and the
array itself.

#### Scenario: get returns a frozen record

- **WHEN** `store.get("u1")` is called on an immutable store
- **THEN** `Object.isFrozen(store.get("u1"))` is `true`

#### Scenario: find returns a frozen array of frozen records

- **WHEN** `store.find({name: "A"})` is called on an immutable store
- **THEN** the result array and each record in it are frozen

### Requirement: Mutating a frozen record throws

The system SHALL cause assignment to a property of a returned record to
throw a `TypeError` (strict mode) when `immutable` is enabled.

#### Scenario: Mutation attempt throws

- **WHEN** code attempts `store.get("u1").age = 31` on an immutable store
- **THEN** a `TypeError` is thrown

### Requirement: Version snapshots are frozen

When versioning is enabled, the system SHALL freeze each stored version
snapshot so history cannot be mutated after the fact.

#### Scenario: Version snapshot is frozen

- **WHEN** a record is updated twice on a versioning-enabled store
- **THEN** each entry in `store.versions.get(key)` is frozen