# Haro API Reference

## Overview

Haro is an immutable DataStore with indexing, versioning, and batch operations. Provides a Map-like interface with advanced querying capabilities.

## Table of Contents

- [Haro Class](#haro-class)
  - [Constructor](#constructorconfig)
  - [Properties](#properties)
- [Core Methods](#core-methods)
  - [set()](#setkey-data-override)
  - [get()](#getkey)
  - [delete()](#deletekey)
  - [has()](#haskey)
  - [clear()](#clear)
- [Query Methods](#query-methods)
  - [find()](#findwhere)
  - [where()](#wherepredicate-op)
  - [search()](#searchvalue-index)
  - [filter()](#filterfn)
  - [sortBy()](#sortbyindex)
  - [sort()](#sortfn)
  - [limit()](#limitoffset-max)
- [Batch Operations](#batch-operations)
  - [setMany()](#setmanyrecords)
  - [deleteMany()](#deletemanykeys)
  - [override()](#overridedata-type)
- [Iteration Methods](#iteration-methods)
  - [entries()](#entries)
  - [keys()](#keys)
  - [values()](#values)
  - [forEach()](#foreachfn-ctx)
  - [map()](#mapfn)
- [Internal Helper Methods](#internal-helper-methods)
  - [#freezeResult(result)](#freezeresultresult)
  - [#fromCache(cached)](#fromcachecached)
  - [#toCache(cacheKey, records)](#tocachekey-records)
  - [#getIndexKeysFrom(arg, source, getValueFn)](#getindexkeysfromarg-source-getvaluefn)
  - [#getIndexValues(field, source)](#getindexvaluesfield-source)
- [Index Management](#index-management)
  - [reindex()](#reindexindex)
- [Cache Control Methods](#cache-control-methods)
  - [clearCache()](#clearcache)
  - [getCacheSize()](#getcachesize)
  - [getCacheStats()](#getcachestats)
- [Export Methods](#export-methods)
  - [dump()](#dumptype)
  - [toArray()](#toarray)
- [Properties](#properties)
  - [registry](#registry)
  - [size](#size)
  - [id](#id)
  - [key](#key)
  - [index](#index)
  - [delimiter](#delimiter)
  - [immutable](#immutable)
  - [versioning](#versioning)
  - [warnOnFullScan](#warnonfullscan)
  - [versions](#versions)
  - [isBatching](#isbatching)
- [Factory Function](#factory-function)
  - [haro()](#harodata-config)
- [Query Strategy](#query-strategy)
  - [ValueMatcher](#valuematcher)
  - [PredicateStrategy](#predicstrategy)

---

## Haro Class

### Private Fields

The Haro class uses the following private fields:

- `#data` (Map) - Internal storage for records
- `#delimiter` (string) - Delimiter for composite indexes
- `#id` (string) - Unique instance identifier
- `#immutable` (boolean) - Immutable mode flag
- `#index` (Array) - Array of indexed field names
- `#indexes` (Map) - Map of index structures
- `#key` (string) - Primary key field name
- `#versions` (Map) - Map of version histories
- `#versioning` (boolean) - Versioning flag
- `#warnOnFullScan` (boolean) - Full scan warning flag
- `#inBatch` (boolean) - Batch operation state flag

### Constructor(config)

Creates a new Haro instance.

**Parameters:**
- `config` (Object): Configuration object
  - `cache` (boolean): Enable LRU caching for `search()` and `where()` (default: `false`)
  - `cacheSize` (number): Maximum cache entries (default: `1000`)
  - `delimiter` (string): Delimiter for composite indexes (default: `'|'`)
  - `id` (string): Unique instance identifier (auto-generated)
  - `immutable` (boolean): Return frozen objects (default: `false`)
  - `index` (string[]): Fields to index (default: `[]`)
  - `key` (string): Primary key field name (default: `'id'`)
  - `versioning` (boolean): Enable versioning (default: `false`)
  - `warnOnFullScan` (boolean): Warn on full table scans (default: `true`)

**Example:**
```javascript
const store = new Haro({ 
  index: ['name', 'email'], 
  key: 'userId', 
  versioning: true,
  cache: true,
  cacheSize: 500
});
```

---

## Core Methods

### set(key, data, override)

Sets or updates a record with automatic indexing.

**Parameters:**
- `key` (string|null): Record key, or null for auto-generate
- `data` (Object): Record data
- `override` (boolean): Override instead of merge (default: `false`)

**Returns:** Object - Stored record

**Security:** Keys named `__proto__`, `constructor`, or `prototype` in `data` are silently filtered to prevent prototype pollution attacks.

**Example:**
```javascript
store.set(null, {name: 'John'});
store.set('user123', {age: 31});
```

---

### get(key)

Retrieves a record by key.

**Parameters:**
- `key` (string): Record key

**Returns:** Object|null - Record or null

**Example:**
```javascript
store.get('user123');
```

---

### delete(key)

Deletes a record and removes it from all indexes.

**Parameters:**
- `key` (string): Key to delete

**Throws:** Error if key not found

**Example:**
```javascript
store.delete('user123');
```

---

### has(key)

Checks if a record exists.

**Parameters:**
- `key` (string): Record key

**Returns:** boolean - True if exists

**Example:**
```javascript
store.has('user123');
```

---

### clear()

Removes all records, indexes, and versions.

**Returns:** Haro - This instance

**Example:**
```javascript
store.clear();
```

---

## Query Methods

### find(where)

Finds records matching criteria using indexes. Supports dot notation for nested fields.

**Parameters:**
- `where` (Object): Field-value pairs to match (supports dot notation for nested paths)

**Returns:** Array<Object> - Matching records

**Example:**
```javascript
// Flat field
store.find({department: 'engineering'});

// Nested field with dot notation
store.find({'user.email': 'john@example.com', 'user.profile.department': 'IT'});
```

---

### where(predicate, op)

Filters records with predicate logic supporting AND/OR on arrays. Supports dot notation for nested fields. When indexed fields are found in the predicate, an index-based optimization is used. When no indexed fields match, a full table scan is performed as a fallback. Returns an empty array when indexed queries find no candidates.

**Parameters:**
- `predicate` (Object): Field-value pairs (supports dot notation for nested paths)
- `op` (string): Operator: '||' (OR) or '&&' (AND) (default: `'||'`)

**Returns:** Promise<Array<Object>> - Matching records (async). Always returns an array (never void/undefined).

**Example:**
```javascript
// Flat field
const results = await store.where({tags: ['admin', 'user']}, '||');

// Nested field with dot notation
const filtered = await store.where({'user.profile.department': 'IT', 'user.status': 'active'});
```

**Note:** Query predicates are matched via an extensible Strategy Pattern (`src/query-strategy.js`) implementing AND/OR logic across array predicates. When indexed fields match the predicate, an index-based optimization is used. When no indexed fields match, a full table scan is performed. Always returns an array (never void/undefined), even when indexed queries find no candidates.

---

### search(value, index)

Searches for records containing a value.

**Parameters:**
- `value` (*): Search value (string, function, or RegExp)
- `index` (string|string[]): Index(es) to search, or all

**Returns:** Promise<Array<Object>> - Matching records (async)

**Throws:** Error if value is null/undefined or if a RegExp has a source pattern longer than 256 characters (ReDoS protection)

**Example:**
```javascript
const results = await store.search('john');
const matches = await store.search(/^admin/, 'role');
```

**Security:** Regular expression patterns with `source.length > 256` are rejected to prevent ReDoS (Regular Expression Denial of Service) attacks.

---

### filter(fn)

Filters records using a predicate function.

**Parameters:**
- `fn` (Function): Predicate function (record, key, store)

**Returns:** Array<Object> - Filtered records

**Throws:** Error if fn is not a function

**Example:**
```javascript
store.filter(record => record.age >= 18);
```

---

### sortBy(index)

Sorts records by an indexed field.

**Parameters:**
- `index` (string): Field to sort by

**Returns:** Array<Object> - Sorted records

**Throws:** Error if index is empty

**Example:**
```javascript
store.sortBy('age');
```

---

### sort(fn)

Sorts records using a comparator function and returns a frozen array in immutable mode.

**Parameters:**
- `fn` (Function): Comparator (a, b) => number

**Returns:** Array<Object> - Sorted records

**Throws:** Error if fn is not a function

**Example:**
```javascript
store.sort((a, b) => a.age - b.age);
```

**Note:** In immutable mode, results are automatically frozen. The `frozen` parameter has been removed as immutable mode now handles this via `#freezeResult()`.

---

### limit(offset, max)

Returns a limited subset of records.

**Parameters:**
- `offset` (number): Records to skip (default: `0`)
- `max` (number): Max records to return (default: `0`)

**Returns:** Array<Object> - Records

**Example:**
```javascript
store.limit(0, 10);
```

---

## Batch Operations

### setMany(records)

Inserts or updates multiple records.

**Parameters:**
- `records` (Array<Object>): Records to insert or update

**Returns:** Array<Object> - Stored records

**Example:**

```javascript
store.setMany([{id: 1, name: 'John'}, {id: 2, name: 'Jane'}]);
```

### deleteMany(keys)

Deletes multiple records.

**Parameters:**

- `keys` (Array<string|number>): Keys to delete

**Returns:** Array<void>

**Example:**

```javascript
store.deleteMany(['key1', 'key2']);
```

### override(data, type)

Replaces store data or indexes.

**Parameters:**

- `data` (Array<Array>): Data to replace
- `type` (string): Type: 'records' or 'indexes' (default: `'records'`)

**Returns:** boolean - Success

**Throws:** Error if type is invalid

**Example:**

```javascript
store.override([['key1', {name: 'John'}]], 'records');
```

## Iteration Methods

### entries()

Returns an iterator of [key, value] pairs.

**Returns:** Iterator<Array<string|Object>> - Key-value pairs

**Example:**
```javascript
for (const [key, value] of store.entries()) { }
```

---

### keys()

Returns an iterator of all keys.

**Returns:** Iterator<string> - Keys

**Example:**
```javascript
for (const key of store.keys()) { }
```

---

### values()

Returns an iterator of all values.

**Returns:** Iterator<Object> - Values

**Example:**
```javascript
for (const record of store.values()) { }
```

---

### forEach(fn, ctx)

Executes a function for each record.

**Parameters:**
- `fn` (Function): Function (value, key)
- `ctx` (*): Context for fn

**Returns:** Haro - This instance

**Example:**
```javascript
store.forEach((record, key) => console.log(key, record));
```

---

### map(fn)

Transforms records using a mapping function.

**Parameters:**
- `fn` (Function): Transform function (record, key)

**Returns:** Array<*> - Transformed results

**Throws:** Error if fn is not a function

**Example:**
```javascript
store.map(record => record.name);
```

---

## Internal Helper Methods

Haro uses internal private helper methods for cloning, freezing, and caching operations. These are not part of the public API.

### #freezeResult(result)

Freezes individual values or arrays when immutable mode is enabled. Replaces inline `Object.freeze()` checks throughout the codebase.

**Parameters:**
- `result` (*): Value to freeze

**Returns:** * - Frozen or unchanged result

**Applies to:** `get()`, `find()`, `filter()`, `limit()`, `map()`, `toArray()`, `sort()`, `sortBy()`, `search()`, `where()`

**Example:**
```javascript
// Internal - used automatically by all query methods when immutable: true
```

### #fromCache(cached)

Returns a cached result, cloning when mutable or freezing when immutable.

**Parameters:**
- `cached` (*): Cached value

**Returns:** * - Cloned (non-immutable) or frozen (immutable) result

**Example:**
```javascript
// Internal - used by search() and where() for cache read
```

### #toCache(cacheKey, records)

Stores results in cache when enabled.

**Parameters:**
- `cacheKey` (*): Cache key
- `records` (Array): Result records to cache

**Example:**
```javascript
// Internal - used by search() and where() for cache write
```

### #getIndexKeysFrom(arg, source, getValueFn)

Generates composite index keys from data objects or where clauses using a value getter callback. Consolidates the former `#getIndexKeys` and `#getIndexKeysForWhere` methods.

**Parameters:**
- `arg` (string): Composite index field names
- `source` (Object): Source object (data or where clause)
- `getValueFn` (Function): Callback `(field, source) => value`

**Returns:** string[] - Index keys

**Example:**
```javascript
// Internal - used by setIndex(), deleteIndex(), and find()
```

---

### #getIndexValues(field, source)

Extracts index values for a field from a source object, handling both composite indexes and scalar/array fields. Centralizes the logic formerly duplicated in `#setIndex()` and `#deleteIndex()` into a single method.

**Parameters:**
- `field` (string): Field name or composite index path
- `source` (Object): Source object

**Returns:** Array - Array of index values

**Example:**
```javascript
// Internal - used by #setIndex(), #deleteIndex()
```

---

## Index Management

### reindex(index)

Rebuilds indexes.

**Parameters:**
- `index` (string|string[]): Field(s) to rebuild, or all

**Returns:** Haro - This instance

**Example:**
```javascript
store.reindex();
store.reindex('name');
```

---

## Cache Control Methods

### clearCache()

Clears the query cache.

**Returns:** Haro - This instance

**Example:**
```javascript
store.clearCache();
```

### getCacheSize()

Returns the current cache size.

**Returns:** number - Number of entries in cache

**Example:**
```javascript
console.log(store.getCacheSize()); // 5
```

### getCacheStats()

Returns cache statistics.

**Returns:** Object - Stats with hits, misses, sets, deletes, evictions

**Example:**
```javascript
console.log(store.getCacheStats()); 
// { hits: 10, misses: 2, sets: 12, deletes: 0, evictions: 0 }
```

## Export Methods

### dump(type)

Exports store data or indexes.

**Parameters:**
- `type` (string): Export type: 'records' or 'indexes' (default: `'records'`)

**Returns:** Array<Array> - Exported data

**Example:**
```javascript
store.dump('records');
```

---

### toArray()

Converts store data to an array.

**Returns:** Array<Object> - All records

**Example:**
```javascript
store.toArray();
```

---

## Properties

### registry

Array of all keys in the store (read-only).

**Type:** Array<string>

**Example:**
```javascript
console.log(store.registry);
```

---

### size

Number of records in the store (read-only).

**Type:** number

**Example:**
```javascript
console.log(store.size);
```

---

### id

Unique instance identifier (read-only). Auto-generated UUID unless provided via the `id` config option.

**Type:** string

---

### key

Primary key field name (read-only).

**Type:** string

---

### index

Array of indexed field names (read-only). Returns a copy, so mutating it does not affect the store.

**Type:** string[]

---

### delimiter

Delimiter used for composite indexes (read-only).

**Type:** string

---

### immutable

Whether immutable mode is enabled (read-only).

**Type:** boolean

---

### versioning

Whether versioning is enabled (read-only).

**Type:** boolean

---

### warnOnFullScan

Whether `where()` warns on full table scans (read-only).

**Type:** boolean

---

### versions

Map of version histories by record key, populated when `versioning` is enabled. Each value is a `Set` of frozen snapshots of prior record states. Managed by the store; treat as read-only.

**Type:** Map<string, Set<Object>>

**Example:**
```javascript
console.log(store.versions.get('api.timeout'));
```

---

### isBatching

Whether a batch operation (`setMany()`/`deleteMany()`) is currently in progress (read-only).

**Type:** boolean

---

## Factory Function

### haro(data, config)

Factory function to create a Haro instance.

**Parameters:**
- `data` (Array<Object>|null): Initial data (default: `null`)
- `config` (Object): Configuration (default: `{}`)

**Returns:** Haro - New Haro instance

**Example:**
```javascript
const store = haro([{id: 1, name: 'John'}], {index: ['name']});
```

---

## Query Strategy

Haro uses an extensible strategy pattern for predicate matching, implemented in the `src/query-strategy.js` module. This encapsulates the `#matchesPredicate` logic into reusable classes.

### ValueMatcher

Low-level value comparison logic used by all strategies.

**Static Method:**
- `ValueMatcher.match(val, pred)` - Compares a value against a predicate
  - Handles string/number equality
  - Handles RegExp matching (in either direction)

**Example:**
```javascript
import { ValueMatcher } from './query-strategy.js';
ValueMatcher.match('hello', 'hello');        // true
ValueMatcher.match('hello', /^hel/);         // true
ValueMatcher.match('hello', /xyz/);          // false
```

### PredicateStrategy

Implements AND/OR logic for matching records against field-level predicates.

**Static Method:**
- `PredicateStrategy.of(op)` - Factory creating strategy with `'&&'` (AND) or `'||'` (OR) logic
- `strategy.matches(record, predicate, getNestedValue)` - Checks if a record matches all predicate fields

**Example:**
```javascript
import { PredicateStrategy } from './query-strategy.js';

const strategy = PredicateStrategy.of('&&');
strategy.matches(
  { name: 'John', role: 'admin' },
  { name: 'John', role: 'admin' },
  (record, key) => record[key]
); // true
```

---

*Generated from src/haro.js*
