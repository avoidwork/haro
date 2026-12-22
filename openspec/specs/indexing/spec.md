# indexing Specification

## Purpose

Defines how `Haro` builds and maintains indexes: single-field, composite
(delimiter-joined), nested (dot notation), and array-valued fields. Covers
automatic index maintenance on set/delete, `reindex()`, and the `delimiter`
configuration option.

## Requirements

### Requirement: Indexes are maintained automatically

The system SHALL add records to all configured indexes on `set()` and remove
them on `delete()` and on update, without requiring an explicit reindex call.

#### Scenario: Indexed lookup after set

- **WHEN** a store with `index: ["name"]` receives `store.set(null, {name: "Alice"})`
- **THEN** `store.find({name: "Alice"})` returns the record

### Requirement: Composite indexes join fields with the delimiter

The system SHALL support composite indexes declared as delimiter-joined field
paths (default delimiter `"|"`). `find()` with all composite fields present
MUST use the composite index. The `delimiter` option SHALL change the join
character.

#### Scenario: Composite index lookup

- **WHEN** a store with `index: ["a|b"]` receives records `{a: "x", b: "y"}` and `{a: "x", b: "z"}`, then `store.find({a: "x", b: "y"})` is called
- **THEN** only the `{a: "x", b: "y"}` record is returned

#### Scenario: Custom delimiter

- **WHEN** a store with `delimiter: "::"` and `index: ["a::b"]` receives `{a: "x", b: "y"}`, then `store.find({a: "x", b: "y"})` is called
- **THEN** the record is returned

### Requirement: Nested fields are indexed by dot notation

The system SHALL index nested object fields using dot-notation paths (e.g.
`"user.profile.department"`) and resolve them during `find()`, `where()`,
`search()`, and `sortBy()`.

#### Scenario: Deeply nested field lookup

- **WHEN** a store with `index: ["user.profile.department"]` receives a record with `user.profile.department: "Eng"`, then `store.find({"user.profile.department": "Eng"})` is called
- **THEN** the record is returned

### Requirement: Array-valued fields index each element

The system SHALL index each element of an array-valued field separately, so a
lookup by a single element value matches the record.

#### Scenario: Array field element lookup

- **WHEN** a store with `index: ["tags"]` receives `{id: 1, tags: ["admin", "user"]}`, then `store.find({tags: "admin"})` is called
- **THEN** the record is returned

### Requirement: reindex rebuilds indexes and can add new fields

The system SHALL rebuild the requested indexes from all current records. When
called with a field name or array, it MUST add that field to the configured
index list if not already present.

#### Scenario: reindex adds a new field

- **WHEN** a store created with no indexes calls `store.reindex("n")`
- **THEN** `store.index` includes `"n"` and the index is populated

### Requirement: find validates its argument

The system MUST throw an `Error` with message `"find: where must be an
object"` when the `where` argument is not an object (including `null`).

#### Scenario: Non-object where throws

- **WHEN** `store.find("nope")` is called
- **THEN** an `Error` is thrown with message `"find: where must be an object"`