# store-utilities Specification

## Purpose

Defines the utility surface of `Haro`: the `haro()` factory function,
read-only configuration properties (`size`, `registry`, `id`, `key`, `index`,
`delimiter`, `immutable`, `versioning`, `warnOnFullScan`), iteration
(`entries()`, `keys()`, `values()`, `forEach()`), and import/export
(`dump()`, `override()`, `toArray()`).

## Requirements

### Requirement: haro factory creates and optionally seeds a store

The system SHALL create a `Haro` instance from the given config via the
`haro()` factory, and when the first argument is an array, insert all records
with `setMany()`.

#### Scenario: Factory seeds data

- **WHEN** `haro([{id: 1, name: "A"}], {index: ["name"]})` is called
- **THEN** the store contains the record and `find({name: "A"})` returns it

#### Scenario: Factory without data

- **WHEN** `haro()` is called
- **THEN** an empty store is returned (`size` is `0`)

### Requirement: Configuration properties are read-only getters

The system SHALL expose `size`, `registry`, `id`, `key`, `index`,
`delimiter`, `immutable`, `versioning`, and `warnOnFullScan` as enumerable
getter properties reflecting the store's state. `index` MUST return a copy,
so mutating it does not affect the store.

#### Scenario: Properties reflect configuration

- **WHEN** a store is created with `{id: "myid", key: "id", delimiter: "|"}`
- **THEN** `store.id` is `"myid"`, `store.key` is `"id"`, and `store.delimiter` is `"|"`

#### Scenario: size and registry reflect data

- **WHEN** a record is added to a store
- **THEN** `store.size` is `1` and `store.registry` includes the key

### Requirement: Iteration methods expose the data

The system SHALL provide `entries()`, `keys()`, and `values()` iterators over
the stored records, and `forEach(fn, ctx)` which invokes `fn` per record with
an optional `this` context, returning the instance.

#### Scenario: forEach visits all records

- **WHEN** `store.forEach(fn)` is called on a store with 3 records
- **THEN** `fn` is invoked 3 times and the store instance is returned

### Requirement: dump exports records or indexes

The system SHALL export all `[key, record]` pairs for `dump("records")`
(the default) and the index structure for `dump("indexes")`.

#### Scenario: dump records

- **WHEN** `store.dump()` is called on a store with one record under key `1`
- **THEN** the result is `[[1, {id: 1, name: "A"}]]`

### Requirement: override replaces store data or indexes

The system SHALL replace the store's records (reindexing afterward) for
`override(data, "records")` and the index structure for
`override(data, "indexes")`. It MUST throw an `Error` with message
`"Invalid type"` for any other type argument.

#### Scenario: override records replaces data

- **WHEN** `store.override([["z", {id: "z", name: "Z"}]], "records")` is called
- **THEN** the store contains only key `"z"`

#### Scenario: Invalid override type throws

- **WHEN** `store.override([], "bogus")` is called
- **THEN** an `Error` is thrown with message `"Invalid type"`

### Requirement: toArray returns all records

The system SHALL return an array of all stored records, frozen when
`immutable` is enabled.

#### Scenario: toArray returns every record

- **WHEN** `store.toArray()` is called on a store with 3 records
- **THEN** the result has length 3