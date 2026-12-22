# crud Specification

## Purpose

Defines the core record lifecycle of the `Haro` store: `set()`, `get()`,
`delete()`, `has()`, and `clear()`. Covers key resolution (explicit key, key
field from data, auto-generated UUID), merge-vs-override update semantics,
prototype pollution filtering, and the typed error messages for invalid
input.

## Requirements

### Requirement: set resolves the record key

The system SHALL resolve the record key in this order: an explicit `key`
argument (string or number), the configured key field's value in `data`
(`data[key]`), or an auto-generated UUID. The stored record MUST always carry
the key under the configured key field.

#### Scenario: Explicit key is used

- **WHEN** `store.set("user123", {name: "John"})` is called
- **THEN** the record is stored under `"user123"` and the result includes `id: "user123"`

#### Scenario: Key taken from the data's key field

- **WHEN** a store with `key: "userId"` receives `store.set(null, {userId: "u1", name: "x"})`
- **THEN** the record is stored under `"u1"`

#### Scenario: Key auto-generated when absent

- **WHEN** `store.set(null, {name: "y"})` is called on a default store
- **THEN** the record is stored under a generated UUID string

### Requirement: set merges by default and replaces on override

When updating an existing key, the system SHALL deep-merge the new data into
the existing record by default (arrays are concatenated, objects merged
recursively). When the `override` argument is `true`, the system SHALL
replace the record instead of merging.

#### Scenario: Update merges by default

- **WHEN** `store.set("k1", {a: 1})` is followed by `store.set("k1", {b: 2})`
- **THEN** the result contains both `a: 1` and `b: 2`

#### Scenario: Update replaces with override

- **WHEN** `store.set("k1", {a: 1})` is followed by `store.set("k1", {c: 3}, true)`
- **THEN** the result contains only `c: 3` (plus the key field)

### Requirement: set filters prototype pollution keys

The system MUST strip `__proto__`, `constructor`, and `prototype` keys from
the `data` argument before storing, so user-supplied objects cannot pollute
`Object.prototype`.

#### Scenario: Pollution keys are dropped

- **WHEN** `store.set("k", JSON.parse('{"__proto__": {"polluted": true}, "name": "x"}'))` is called
- **THEN** the stored record has no `polluted` property and `Object.prototype.polluted` remains `undefined`

### Requirement: get returns null for missing keys

The system SHALL return the record for an existing key, or `null` when the
key does not exist.

#### Scenario: Missing key returns null

- **WHEN** `store.get("nope")` is called on a store without that key
- **THEN** the result is `null`

### Requirement: delete removes a record and throws on invalid input

The system SHALL delete the record for the given key and remove it from all
indexes. It MUST throw an `Error` when the key is not a string or number
(`"delete: key must be a string or number"`) or when the key does not exist
(`"Record not found"`).

#### Scenario: Deleting a missing key throws

- **WHEN** `store.delete("nope")` is called on a store without that key
- **THEN** an `Error` is thrown with message `"Record not found"`

#### Scenario: Deleting with a non-string/number key throws

- **WHEN** `store.delete({})` is called
- **THEN** an `Error` is thrown with message `"delete: key must be a string or number"`

### Requirement: set validates key and data types

The system MUST throw an `Error` when the explicit key is neither `null`, a
string, nor a number (`"set: key must be a string or number"`), or when
`data` is not an object (`"set: data must be an object"`).

#### Scenario: Non-object data throws

- **WHEN** `store.set("k", "str")` is called
- **THEN** an `Error` is thrown with message `"set: data must be an object"`

#### Scenario: Object key throws

- **WHEN** `store.set({}, {})` is called
- **THEN** an `Error` is thrown with message `"set: key must be a string or number"`

### Requirement: clear empties the store

The system SHALL remove all records, indexes, and versions when `clear()` is
called, and return the instance for chaining.

#### Scenario: clear empties data and versions

- **WHEN** `store.clear()` is called on a store with records and versioning enabled
- **THEN** `store.size` is `0` and `store.versions.size` is `0`