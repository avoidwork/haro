# versioning Specification

## Purpose

Defines the version history tracking of `Haro` when constructed with
`versioning: true`. Covers snapshot capture on update, the `versions` map
exposure, and cleanup on delete and clear.

## Requirements

### Requirement: Updates capture prior versions

The system SHALL store a frozen deep clone of the previous record in
`versions` keyed by record key, before each update, when `versioning` is
enabled. The initial insert creates an empty version set.

#### Scenario: Two updates leave two versions

- **WHEN** a versioning-enabled store sets key `"k"` to `{value: 1}`, then `{value: 2}`, then `{value: 3}`
- **THEN** `store.versions.get("k")` contains the snapshots with values `1` and `2`

### Requirement: Delete removes version history

The system SHALL delete the key's version history when the record is deleted
and versioning is enabled.

#### Scenario: Delete clears versions

- **WHEN** `store.delete("k")` is called on a versioning-enabled store with history for `"k"`
- **THEN** `store.versions.has("k")` is `false`

### Requirement: versions map is exposed read-only by convention

The system SHALL expose the internal versions map via the `versions`
property. Consumers MUST treat it as read-only from the store's perspective;
the store manages its contents.

#### Scenario: versions property is accessible

- **WHEN** `store.versions` is read on a versioning-enabled store
- **THEN** it is a `Map` containing the version sets by key