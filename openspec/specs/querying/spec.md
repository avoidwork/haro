# querying Specification

## Purpose

Defines the query methods of `Haro`: `find()`, `where()`, `search()`,
`filter()`, `sort()`, `sortBy()`, and `limit()`. Covers predicate matching
(AND/OR operators, RegExp, array predicates), index-backed vs. full-scan
execution, the full-scan warning, and input validation errors.

## Requirements

### Requirement: where supports AND and OR operators

The system SHALL evaluate `where()` predicates with the operator argument:
`"||"` (OR, the default) matches records satisfying any predicate field;
`"&&"` (AND) matches records satisfying all predicate fields. Array
predicates follow the same operator semantics.

#### Scenario: OR matches any field

- **WHEN** `store.where({tags: ["admin"]}, "||")` is called on records with tags `["admin"]`, `["user"]`, and `["admin","user"]`
- **THEN** the records with `["admin"]` and `["admin","user"]` are returned

#### Scenario: AND requires all values

- **WHEN** `store.where({tags: ["admin","user"]}, "&&")` is called on the same records
- **THEN** only the record with `["admin","user"]` is returned

### Requirement: where supports RegExp predicates

The system SHALL match RegExp predicate values against record field values,
using indexes when the field is indexed.

#### Scenario: RegExp predicate

- **WHEN** `store.where({name: /^A/})` is called on records named `"A"`, `"B"`, `"C"`
- **THEN** only the record named `"A"` is returned

### Requirement: where warns and falls back to a full scan when unindexed

When no predicate field is indexed, the system SHALL warn
(`"where(): performing full table scan - consider adding an index"`,
suppressible via `warnOnFullScan: false`) and evaluate the predicate by
scanning all records.

#### Scenario: Unindexed predicate scans all records

- **WHEN** `store.where({x: 1})` is called on a store with no index on `x`
- **THEN** the matching records are returned and the full-scan warning is emitted

### Requirement: search matches exact values, RegExp, and functions

The system SHALL search index keys for an exact value, test RegExp values
against index keys, and invoke function values as predicates over index
keys. It MUST throw an `Error` with message
`"search: value cannot be null or undefined"` for null/undefined values, and
the same error when a RegExp source exceeds 256 characters.

#### Scenario: Exact search

- **WHEN** `store.search("John")` is called on a store indexed by `name` with records `"John"` and `"Johnny"`
- **THEN** only the `"John"` record is returned

#### Scenario: RegExp search

- **WHEN** `store.search(/john/i)` is called on the same store
- **THEN** both records are returned

#### Scenario: Function search

- **WHEN** `store.search((k) => k === "Johnny")` is called on the same store
- **THEN** only the `"Johnny"` record is returned

#### Scenario: Null search value throws

- **WHEN** `store.search(null)` is called
- **THEN** an `Error` is thrown with message `"search: value cannot be null or undefined"`

#### Scenario: Oversized RegExp throws

- **WHEN** `store.search(new RegExp("a".repeat(300)))` is called
- **THEN** an `Error` is thrown with message `"search: value cannot be null or undefined"`

### Requirement: filter and map validate their callback

The system MUST throw an `Error` with message `"Invalid function"` when
`filter()` or `map()` is called with a non-function argument.

#### Scenario: Non-function filter throws

- **WHEN** `store.filter("nope")` is called
- **THEN** an `Error` is thrown with message `"Invalid function"`

### Requirement: sortBy sorts by an indexed field and auto-indexes

The system SHALL sort records by the values of the given field using
type-aware comparison. When the field is not indexed, it MUST reindex that
field first. It MUST throw an `Error` with message `"Invalid field"` when
called with an empty field name.

#### Scenario: sortBy ordered field

- **WHEN** `store.sortBy("n")` is called on records with `n` values 3, 1, 2
- **THEN** the records are returned in order 1, 2, 3

#### Scenario: sortBy empty field throws

- **WHEN** `store.sortBy("")` is called
- **THEN** an `Error` is thrown with message `"Invalid field"`

### Requirement: limit paginates with validated arguments

The system SHALL return at most `max` records starting at `offset` from the
registry. It MUST throw an `Error` when `offset` or `max` is not a number
(`"limit: offset must be a number"` / `"limit: max must be a number"`).

#### Scenario: limit returns a slice

- **WHEN** `store.limit(1, 2)` is called on records sorted by index order
- **THEN** the second and third records are returned

#### Scenario: Non-numeric offset throws

- **WHEN** `store.limit("a", 1)` is called
- **THEN** an `Error` is thrown with message `"limit: offset must be a number"`

### Requirement: sort validates its comparator

The system MUST throw an `Error` with message `"sort: fn must be a function"`
when `sort()` is called with a non-function argument.

#### Scenario: Non-function sort throws

- **WHEN** `store.sort("nope")` is called
- **THEN** an `Error` is thrown with message `"sort: fn must be a function"`