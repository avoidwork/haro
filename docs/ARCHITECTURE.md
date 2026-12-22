# Haro Technical Documentation

## Overview

Haro is a modern, immutable DataStore designed for high-performance data operations with advanced indexing, versioning, and batch processing capabilities. It provides a Map-like interface optimized for complex querying scenarios in modern JavaScript applications.

## Table of Contents

- [Architecture](#architecture)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [Indexing System](#indexing-system)
- [Mathematical Foundation](#mathematical-foundation)
- [Operations](#operations)
- [Configuration](#configuration)
- [Performance Characteristics](#performance-characteristics)
- [Usage Patterns](#usage-patterns)
- [2025 Application Examples](#2025-application-examples)
- [API Reference](#api-reference)
- [Best Practices](#best-practices)

## Architecture

Haro's architecture is built around five core components that work together to provide efficient data management:

```mermaid
graph TB
    A["🏗️ Haro Instance"] --> B["📊 Data Store<br/>(Map)"]
    A --> C["🔍 Index System<br/>(Map of Maps)"]
    A --> D["📚 Version Store<br/>(Map of Sets)"]
    A --> E["⚙️ Configuration<br/>(Options)"]
    
    B --> F["🔑 Primary Keys"]
    B --> G["📝 Record Data"]
    
    C --> H["📇 Field Indexes"]
    C --> I["🔗 Composite Indexes"]
    
    D --> J["📜 Version History"]
    D --> K["🔄 Change Tracking"]
    
    E --> L["🏷️ Key Field"]
    E --> M["🔒 Immutable Mode"]
    E --> N["📊 Index Fields"]
    E --> O["💾 Cache Settings"]
    
    classDef dataStore fill:#0066CC,stroke:#004499,stroke-width:2px,color:#fff
    classDef indexSystem fill:#008000,stroke:#006600,stroke-width:2px,color:#fff
    classDef versionStore fill:#FF8C00,stroke:#CC7000,stroke-width:2px,color:#fff
    classDef config fill:#6600CC,stroke:#440088,stroke-width:2px,color:#fff
    classDef detail fill:#666666,stroke:#444444,stroke-width:1px,color:#fff
    
    class A,B dataStore
    class C,H,I indexSystem
    class D,J,K versionStore
    class E,L,M,N,O config
    class F,G detail
```

## Core Components

### Private Fields

The Haro class uses the following private fields (denoted by `#` prefix):

- `#data` - Internal Map storing all records
- `#delimiter` - Delimiter for composite indexes
- `#id` - Unique instance identifier
- `#immutable` - Boolean flag for immutable mode
- `#index` - Array of indexed field names
- `#indexes` - Map of index structures
- `#key` - Primary key field name
- `#versions` - Map of version histories
- `#versioning` - Boolean flag for versioning
- `#warnOnFullScan` - Boolean flag for full scan warnings
- `#inBatch` - Boolean flag for batch operation state
- `#cache` - LRU cache instance (when enabled)
- `#cacheEnabled` - Boolean flag for cache state
- `#cacheSize` - Maximum cache size (when enabled)

These fields are encapsulated and not directly accessible from outside the class.

### Data Store (Map)
- **Purpose**: Primary storage for all records
- **Structure**: `Map<string, Object>`
- **Features**: Fast O(1) key-based access, automatic key generation

### Index System (Map of Maps)
- **Purpose**: Accelerated queries and searches
- **Structure**: `Map<string, Map<any, Set<string>>>`
- **Features**: Multi-field indexing, composite keys, automatic maintenance

### Version Store (Map of Sets)
- **Purpose**: Track historical versions of records
- **Structure**: `Map<string, Set<Object>>`
- **Features**: Immutable version snapshots, configurable retention

### Configuration

```javascript
const store = new Haro({
  // Primary key field (default: 'id')
  key: 'userId',
  
  // Index configuration
  index: ['name', 'email', 'department', 'name|department'],
  
  // Immutable mode - returns frozen objects
  immutable: true,
  
  // Version tracking
  versioning: true,
  
  // Composite key delimiter
  delimiter: '|',
  
  // Instance identifier (auto-generated if not provided)
  id: 'user-store-1',
  
  // Enable warnings for full table scan queries (only applies to where())
  warnOnFullScan: true,
  
  // Enable LRU caching for search/where (default: false)
  cache: true,
  
  // Maximum cache size (default: 1000)
  cacheSize: 500
});
```

### Query Processing Flow

```mermaid
flowchart TD
    A["🔍 Query Request"] --> B{"Cached Method?<br/>(search/where)"}
    
    B -->|Yes| C{"Cache Enabled?"}
    B -->|No| D{"Index Available?"}
    
    C -->|Yes| E{"Cache Hit?"}
    C -->|No| D
    
    E -->|Yes| F["💾 Return Cached Result"]
    E -->|No| D
    
    D -->|Yes| G["📇 Index Lookup"]
    D -->|No| H["🔄 Full Scan"]
    
    G --> I["📊 Fetch Records"]
    H --> I
    
    I --> J{"Immutable Mode?"}
    
    J -->|Yes| K["🔒 Freeze Results"]
    J -->|No| L["✅ Return Results"]
    
    K --> L
    L --> M["💾 Cache Result"]
    
    classDef query fill:#0066CC,stroke:#004499,stroke-width:2px,color:#fff
    classDef cache fill:#FF8C00,stroke:#CC7000,stroke-width:2px,color:#fff
    classDef index fill:#008000,stroke:#006600,stroke-width:2px,color:#fff
    classDef scan fill:#FF4500,stroke:#CC3700,stroke-width:2px,color:#fff
    classDef result fill:#6600CC,stroke:#440088,stroke-width:2px,color:#fff
    
    class A,B query
    class C,E,F,M cache
    class G index
    class H scan
    class I,J,K,L result
```

> **Note:** Cache is only used by `search()` and `where()` methods. Methods like `get()`, `find()`, and `filter()` do not use cache.

## Indexing System

Haro's indexing system provides O(1) lookup performance for indexed fields, including support for nested paths with dot notation:

### Index Types

```mermaid
graph LR
    A["🏷️ Index Types"] --> B["📊 Single Field<br/>name → users"]
    A --> C["🔗 Composite<br/>name|dept → users"]
    A --> D["📚 Array Field<br/>tags → users"]
    A --> E["🔍 Nested Path<br/>user.email → users"]
    
    B --> F["🔍 Direct Lookup<br/>O(1) complexity"]
    C --> G["🔍 Multi-key Lookup<br/>O(k) complexity"]
    D --> H["🔍 Array Search<br/>O(m) complexity"]
    E --> I["🔍 Nested Lookup<br/>O(1) complexity"]
    
    classDef indexType fill:#0066CC,stroke:#004499,stroke-width:2px,color:#fff
    classDef performance fill:#008000,stroke:#006600,stroke-width:2px,color:#fff
    
    class A,B,C,D,E indexType
    class F,G,H,I performance
```

### Internal Helper Methods

Haro uses private helper methods to centralize cross-cutting concerns. These are not part of the public API.

- `#freezeResult(result)` - Freezes individual values or arrays when immutable mode is enabled. Replaces inline `Object.freeze()` throughout all return paths in `get()`, `find()`, `filter()`, `limit()`, `map()`, `toArray()`, `sort()`, `sortBy()`, `search()`, and `where()`.
- `#fromCache(cached)` - Returns a cached result, cloning when mutable or freezing when immutable. Used by `search()` and `where()` for cache read.
- `#toCache(cacheKey, records)` - Stores results in cache when enabled. Used by `search()` and `where()` for cache write.
- `#getIndexKeysFrom(arg, source, getValueFn)` - Generates composite index keys using a value getter callback. Consolidates the former `#getIndexKeys` and `#getIndexKeysForWhere` methods. Used by `#setIndex()`, `#deleteIndex()`, and `find()`.
- `#getIndexValues(field, source)` - Extracts index values for a field from a source object, handling both composite indexes and scalar/array fields. Centralizes the deduplicated logic formerly in `#setIndex()` and `#deleteIndex()`.
- `#getNestedValue(obj, path)` - Retrieves nested values using dot notation (e.g., `user.profile.city`). Used by indexing, querying, and predicate matching.
- `#sortKeys(a, b)` - Type-aware comparator: strings use `localeCompare`, numbers use subtraction, mixed types coerced to string. Used by `find()`, `sortBy()`, and index key generation.
- `#merge(a, b)` - Deep merges values, skipping prototype pollution keys (`__proto__`, `constructor`, `prototype`). Used internally by `set()` when updating an existing key and the `override` argument is `false`; when `override` is `true`, `set()` replaces the record instead of merging.
- `#invalidateCache()` - Clears cache if enabled and not in batch mode (`#inBatch`). Called by write operations and lazy re-creation after `clear()`.
- `#getCacheKey(domain, ...args)` - Generates SHA-256 hash cache key from arguments for `search()` and `where()`.
- `#clone(arg)` - Deep clones values via `structuredClone` or JSON fallback. Used by `forEach()` to ensure non-mutable callback data and version snapshots.

### Query Strategy

Haro delegates predicate matching to an extensible Strategy Pattern implemented in `src/query-strategy.js`. The former `#matchesPredicate` method was refactored into separate classes following the Single Responsibility Principle:

```
┌──────────────────────────┐
│   PredicateStrategy      │
│   - of(op) factory       │
│   - matches() method     │
└──────────┬───────────────┘
           │ delegates to
           ▼
┌──────────────────────────┐     ┌─────────────────────┐
│ ValueMatcher             │     │ Strategy Modes      │
│ - match(val, pred)       │     │ OR (||) = some()     │
│ Handles:                 │     │ AND (&&) = every()   │
│  • string/num equality    │     └─────────────────────┘
│  • RegExp (either dir.)  │
└──────────────────────────┘
```

**Classes:**
- `ValueMatcher` - Low-level value comparison. Handles string/number equality and RegExp matching in both directions (`pred.test(val)` and `val.test(pred)`).
- `PredicateStrategy` - Composite strategy with `AND`/`OR` logic. Factory method `of(op)` creates strategy instances. The `matches(record, predicate, getNestedValue)` method checks if all predicate fields match the record.

**Algorithm:**
For a predicate object `{field1: val1, field2: val2}`:
$$\text{match} = \bigwedge_{f} \text{fieldMatch}(\text{record}, f, \text{predicate}[f])$$

Where `fieldMatch` uses `AND` or `OR` logic depending on the strategy mode when the predicate value is an array.

**Architecture benefit:** Predicating logic is now a standalone module, making it:
- Testable in isolation
- Extensible (new predicate types can be added without modifying Haro)
- Decoupled from the DataStore implementation

### Index Maintenance

```mermaid
stateDiagram-v2
    [*] --> IndexCreation
    IndexCreation --> IndexReady
    
    IndexReady --> RecordAdded: set()
    RecordAdded --> UpdateIndex: Add keys
    UpdateIndex --> IndexReady
    
    IndexReady --> RecordUpdated: set() existing
    RecordUpdated --> RemoveOldKeys: Delete old
    RemoveOldKeys --> AddNewKeys: Add new
    AddNewKeys --> IndexReady
    
    IndexReady --> RecordDeleted: delete()
    RecordDeleted --> RemoveKeys: Clean up
    RemoveKeys --> IndexReady
    
    IndexReady --> Reindex: reindex()
    Reindex --> RebuildComplete: Full rebuild
    RebuildComplete --> IndexReady
```

## Mathematical Foundation

Haro's operations are grounded in computer science fundamentals, providing predictable performance characteristics through well-established data structures and algorithms.

### Data Structures

| Structure | Purpose | Complexity | Operations |
|-----------|---------|------------|------------|
| `Map` (data) | Primary storage | $O(1)$ get/set | get, set, delete, has |
| `Map` (indexes) | Query optimization | $O(1)$ lookup | find, where, search |
| `Set` (index values) | Unique value tracking | $O(1)$ add/has | Index maintenance |
| `Set` (versions) | Version history | $O(1)$ add | Version tracking |

### Algorithmic Complexity

#### Basic Operations

| Operation | Complexity | Description |
|-----------|------------|-------------|
| GET | $O(1)$ | Direct hash map lookup |
| SET | $O(1) + O(i) + O(v)$ | Hash map insert + index updates + version storage (if versioning enabled) |
| DELETE | $O(1) + O(i)$ | Hash map delete + index cleanup |
| HAS | $O(1)$ | Hash map key existence check |

#### Query Operations

| Operation | Complexity | Description |
|-----------|------------|-------------|
| FIND | $O(i \times k)$ | i = number of indexes, k = composite keys generated |
| SEARCH (cached) | $O(1)$ | Direct cache lookup |
| SEARCH (uncached) | $O(n \times m)$ | n = total index entries, m = indexes searched |
| WHERE (cached) | $O(1)$ | Direct cache lookup |
| WHERE (uncached) | $O(1)$ to $O(n)$ | Indexed lookup or full scan fallback |
| FILTER | $O(n)$ | Predicate evaluation per record |
| SORT | $O(n \log n)$ | Full sort via comparator (returns frozen array in immutable mode) |
| SORTBY | $O(k \log k + n)$ | Sorting by indexed field (k = unique indexed values) |
| LIMIT | $O(m)$ | m = max records to return |

#### Composite Index Formula

For a composite index with fields $F = [f_1, f_2, \dots, f_n]$, the index keys are computed by concatenating field values with the delimiter:

$$IK = V(f_1) + \text{delimiter} + V(f_2) + \dots + \text{delimiter} + V(f_n)$$

Where:
- `$V(f)$` = Value(s) for field `f` (supports dot notation for nested paths)
- For array fields, each array element generates a separate key

**Example:**

For data `{name: 'John', dept: 'IT'}` with composite index `name|dept`:

Generated key: `'John|IT'`

For nested data `{user: {email: 'john@example.com', profile: {dept: 'IT'}}}` with composite index `user.email|user.profile.dept`:

Generated keys: `['john@example.com|IT']`

> **Note:** Array-valued fields are NOT expanded inside composite indexes. The composite key builder reads each field via nested-value lookup, which returns the array as-is rather than one key per element. A record `{name: ['John', 'Jane'], dept: 'IT'}` with index `name|dept` therefore produces no usable composite key, and `find({name: 'John', dept: 'IT'})` returns `[]`. Array expansion applies only to single-field indexes.

### Set Theory Operations

Haro's `find()` and `where()` methods use set operations for query optimization, including support for nested paths:

**Find operation (single composite index):**

`find()` resolves the where-keys into one composite index key and looks it up. It does NOT intersect separate single-field indexes. The AND semantics below hold only when a composite index covering all the fields exists:

```math
\text{find}(\{a: v_a, b: v_b\}) = \text{Index}(a|b = v_a + \text{delimiter} + v_b)
```

> **Gotcha:** With only separate indexes on `a` and `b` (no `a|b` composite), `find({a: v_a, b: v_b})` returns `[]` even when a record matches both. Use `where()` instead, which falls back to predicate matching across separate indexes.

**Where operation with OR logic (union of indexes):**

```math
\text{where}(\{t: [v_{t1}, v_{t2}]\}, '||') = \bigcup_{t \in \{v_{t1},v_{t2}\}} \text{Index}(t = v_t)
```

> Example: Records with tag 'a' ∪ Records with tag 'b'

**Where operation with AND logic (intersection of indexes):**

```math
\text{where}(\{s: v_s, r: v_r\}, '\&\&') = \bigcap_{f \in \{s,r\}} \text{Index}(f = v_f)
```

> Example: Records with status='active' ∩ Records with role='admin' (must have BOTH)

**Nested path example:**

```math
\text{find}(\{\text{user.email}: v_e, \text{user.profile.dept}: v_d\}) = \text{Index}(\text{user.email}|\text{user.profile.dept} = v_e + \text{delimiter} + v_d)
```

> Example: requires a composite index on `user.email|user.profile.dept`; records with user.email='john@example.com' AND user.profile.dept='IT'

### Cache Key Generation

Cache keys are generated using SHA-256 hashing of serialized query parameters:

$$CK = \text{domain} + \text{\\_} + \text{SHA256}(\text{JSON.stringify}(\text{args}))$$

Where:
- `$CK$` = Cache key
- `$\text{domain}$` = Query method name ('search' or 'where')
- `$\text{args}$` = Method arguments (value, index for search; predicate, op for where)

**Example:**
```javascript
// Cache key for where({ name: 'John' })
CK = 'where_' + SHA256(JSON.stringify([{ name: 'John' }]))
// = 'where_a3f2b8c9d4e5f6...'
```

### LRU Eviction Policy

When cache size exceeds maximum ($S > S_{max}$), the least recently used entry is evicted:

$$\text{evict}() = \text{LRU\\_head}$$

Where `$\text{LRU\\_head}$` is the oldest accessed entry in the doubly-linked list.

**Time Complexity:**
- Cache hit: `$O(1)$` - Direct hash lookup + move to end
- Cache miss: `$O(1)$` - Hash computation + insertion
- Cache eviction: `$O(1)$` - Remove head of LRU list

### Immutability Model

Objects are frozen using `Object.freeze()` via a centralized `#freezeResult()` helper method. This ensures consistent freezing across all public API return paths. Formally:

$$\text{freeze}(\text{obj}) = \text{obj} \text{ where } \forall \text{prop} \in \text{obj}: \text{prop is non-writable}$$

$$\text{deepFreeze}(\text{obj}) = \text{freeze}(\text{obj}) \text{ where } \forall \text{prop} \in \text{obj}: \text{deepFreeze}(\text{prop})$$

**Centralized freezing:** All query methods (`get()`, `find()`, `filter()`, `limit()`, `map()`, `toArray()`, `sort()`, `sortBy()`, `search()`, `where()`) delegate to `#freezeResult(result)` which handles both single objects and arrays (freezing each element). Version snapshots in `#merge()` are also frozen via `Object.freeze(this.#clone(og))`.

**Cache Mutation Protection:**

When returning cached results, a deep clone is created to prevent mutation, handled by `#fromCache(cached)`:

$$\text{return} = \begin{cases} \text{freeze}(\text{clone}(\text{cached})) & \text{if immutable} \\ \text{clone}(\text{cached}) & \text{if mutable} \end{cases}$$

**Cache write** is handled by `#toCache(cacheKey, records)` which stores raw records in the cache when enabled:

$$\text{cache}.\text{set}(\text{cacheKey}, \text{records}) \text{ when } \text{cacheEnabled}$$

### Security Model

Haro implements two security-focused protections against common injection attacks:

#### Prototype Pollution Prevention

When setting records, `set()` silently filters keys named `__proto__`, `constructor`, and `prototype` from the input data before storing. This prevents JavaScript prototype pollution attacks that could compromise the application:

```javascript
// Safe - prototype pollution keys are filtered
store.set('key1', {
  __proto__: { polluted: true },  // filtered out
  constructor: { polluted: true }, // filtered out
  prototype: { polluted: true },   // filtered out
  safeField: 'value'              // stored normally
});

// The store is safe:
Object.prototype.polluted === undefined; // true
```

This protection operates at the `set()` level (via spreading only safe keys into the record object) and at the `#merge()` level (skipping these keys during deep merge).

#### Regular Expression Denial of Service (ReDoS) Defense

The `search()` method applies a crude length guard before execution. Regular expressions whose `source` string exceeds 256 characters are rejected with an error:

```javascript
// Safe - normal patterns
await store.search(/^admin.*/, 'role');    // works
await store.search(/[a-z]*/, 'name');      // works

// Rejected - source string longer than 256 characters
await store.search(new RegExp('a'.repeat(300)), 'field');  // throws Error
```

> **Limitation:** This is a length check on the pattern's source text, not a ReDoS analysis. A short but pathological pattern such as `/a{200}/` (source length 6) passes the guard and is executed. The 256-character threshold only blocks very long patterns; it does not detect catastrophic backtracking. For untrusted input, validate or sanitize patterns before passing them to `search()`.

#### Attack Surface Summary

| Threat | Mitigation | Location |
|--------|-----------|----------|
| Prototype pollution | Filter `__proto__`, `constructor`, `prototype` | `set()`, `#merge()` |
| ReDoS (regex injection) | Limit RegExp source length to 256 chars (length check only, not backtracking analysis) | `search()` |
| Cache mutation | Deep clone on read, freeze in immutable mode | `#fromCache()` |

## Operations

### CRUD Operations Performance

| Operation | Time Complexity | Space Complexity | Notes |
|-----------|----------------|------------------|--------|
| **Create (set)** | O(i) | O(i) | i = number of indexes |
| **Read (get)** | O(1) | O(1) | Direct Map lookup |
| **Update (set)** | O(i) | O(i) | i = number of indexes |
| **Delete** | O(i) | O(1) | i = number of indexes |
| **Find** | O(i × k) | O(r) | i = indexes, k = composite keys, r = results |
| **Search** | O(n × m) | O(r) | n = index entries, m = indexes searched |
| **setMany** | O(n × i) | O(n) | n = records size, i = indexes |
| **deleteMany** | O(n × i) | O(n) | n = keys size, i = indexes |
| **Clear** | O(n) | O(1) | Remove all records |

### Batch Operations

```mermaid
graph TD
    A["📦 Batch Request"] --> B["📊 Process Items"]
    
    B --> C["🔗 Sequential Processing"]
    C --> D1["⚡ Item 1"]
    C --> D2["⚡ Item 2"]
    C --> D3["⚡ Item N"]
    
    D1 --> E["📝 Individual Operation"]
    D2 --> E
    D3 --> E
    
    E --> F["📊 Collect Results"]
    F --> G["✅ Return Results"]
    
    classDef batch fill:#0066CC,stroke:#004499,stroke-width:2px,color:#fff
    classDef process fill:#008000,stroke:#006600,stroke-width:2px,color:#fff
    classDef sequential fill:#FF8C00,stroke:#CC7000,stroke-width:2px,color:#fff
    
    class A,F,G batch
    class B,E process
    class C,D1,D2,D3 sequential
```

## Configuration

### Configuration Runtime Behavior

Configuration options are set at construction time and cannot be changed at runtime. To modify configuration, create a new Haro instance with the desired options.

### Initialization Options

```javascript
const store = new Haro({
  // Primary key field (default: 'id')
  key: 'userId',
  
  // Index configuration
  index: ['name', 'email', 'department', 'name|department'],
  
  // Immutable mode - returns frozen objects
  immutable: true,
  
  // Version tracking
  versioning: true,
  
  // Composite key delimiter
  delimiter: '|',
  
  // Instance identifier (auto-generated if not provided)
  id: 'user-store-1',
  
  // Enable warnings for full table scan queries (only applies to where())
  warnOnFullScan: true
});
```

### Runtime Configuration

> **Note:** Configuration is set at construction time. See [Initialization Options](#initialization-options) for details.

```mermaid
graph TD
    A["⚙️ Constructor Options"] --> B["🔑 Key Field"]
    A --> C["📇 Index Fields"]
    A --> D["🔒 Immutable Mode"]
    A --> E["📚 Versioning"]
    A --> F["🔗 Delimiter"]
    A --> G["💾 Cache Settings"]
    
    B --> H["🎯 Primary Key Selection"]
    C --> I["⚡ Query Optimization"]
    D --> J["🛡️ Data Protection"]
    E --> K["📜 Change Tracking"]
    F --> L["🔗 Composite Keys"]
    G --> M["⚡ Query Caching"]
    
    classDef config fill:#6600CC,stroke:#440088,stroke-width:2px,color:#fff
    classDef feature fill:#0066CC,stroke:#004499,stroke-width:2px,color:#fff
    
    class A,B,C,D,E,F,G config
    class H,I,J,K,L,M feature
```

## Performance Characteristics

### Memory Usage

```mermaid
pie title Memory Distribution (without cache) - Illustrative
    "Record Data" : 60
    "Index Structures" : 25
    "Version History" : 10
    "Metadata" : 5
```

```mermaid
pie title Memory Distribution (with cache enabled) - Illustrative
    "Record Data" : 50
    "Index Structures" : 20
    "Version History" : 10
    "Cache" : 15
    "Metadata" : 5
```

> **Note:** Actual memory distribution varies based on record count, index count, record sizes, and version history depth.

### Query Performance

```mermaid
xychart-beta
    title "Query Performance by Data Size (Relative)"
    x-axis [1K, 10K, 100K, 1M, 10M]
    y-axis "Relative Time" 0 --> 100
    line "Indexed Query" [1, 1.5, 2, 3, 5]
    line "Full Scan" [10, 100, 1000, 10000, 100000]
```

> **Note:** Actual performance varies based on hardware, data characteristics, and index configuration. Run `npm run benchmark` for environment-specific measurements.

## Usage Patterns

### Real-time Data Management

```javascript
// Configure for real-time updates
const realtimeStore = new Haro({
  index: ['userId', 'sessionId', 'timestamp'],
  versioning: true,
  immutable: true
});

// Handle real-time events
function handleUserEvent(event) {
  const record = realtimeStore.set(null, {
    userId: event.userId,
    sessionId: event.sessionId,
    timestamp: Date.now(),
    action: event.action,
    data: event.payload
  });
  
  // Broadcast to connected clients
  broadcastUpdate(record);
}
```

### Caching Layer

```javascript
// Built-in query cache
const store = new Haro({
  index: ['name', 'category'],
  cache: true,
  cacheSize: 1000
});

// First call - cache miss
const results1 = await store.where({ name: 'John' });

// Second call - cache hit (instant)
const results2 = await store.where({ name: 'John' });

// Get cache statistics
console.log(store.getCacheStats()); 
// { hits: 1, misses: 1, sets: 1, deletes: 0, evictions: 0 }

// Manual cache clear
store.clearCache();
```

### State Management

```javascript
// Application state store
const appState = new Haro({
  key: 'stateKey',
  index: ['component', 'namespace'],
  versioning: true,
  immutable: true
});

// State management functions
const stateManager = {
  setState(component, namespace, data) {
    return appState.set(`${component}:${namespace}`, {
      stateKey: `${component}:${namespace}`,
      component,
      namespace,
      timestamp: Date.now(),
      data
    });
  },
  
  getState(component, namespace) {
    return appState.get(`${component}:${namespace}`);
  },
  
  getComponentState(component) {
    return appState.find({ component });
  }
};
```

## 2026 Application Examples

### Edge Computing Data Store

```javascript
// Edge computing node data management
const edgeStore = new Haro({
  key: 'deviceId',
  index: ['location', 'deviceType', 'status', 'location|deviceType'],
  versioning: true,
  immutable: true
});

// Handle IoT device data
class EdgeDataManager {
  constructor() {
    this.store = edgeStore;
    this.syncQueue = [];
  }
  
  async registerDevice(device) {
    const record = this.store.set(null, {
      deviceId: device.id,
      location: device.coordinates,
      deviceType: device.type,
      status: 'online',
      lastSeen: Date.now(),
      capabilities: device.capabilities,
      metadata: device.metadata
    });
    
    // Queue for cloud sync
    this.queueSync('device-register', record);
    return record;
  }
  
  getDevicesByLocation(lat, lon, radius) {
    return this.store.filter(device => {
      const distance = this.calculateDistance(
        lat, lon, 
        device.location.lat, device.location.lon
      );
      return distance <= radius;
    });
  }
  
  async syncToCloud() {
    const batch = this.syncQueue.splice(0, 100);
    await this.cloudSync.setMany(batch);
  }
}
```

### Real-time Collaborative Platform

```javascript
// Collaborative document editing
const collaborativeStore = new Haro({
  key: 'operationId',
  index: ['documentId', 'userId', 'timestamp', 'documentId|timestamp'],
  versioning: true,
  immutable: true
});

class CollaborativeEditor {
  constructor(documentId) {
    this.documentId = documentId;
    this.store = collaborativeStore;
    this.operationalTransform = new OperationalTransform();
  }
  
  applyOperation(operation) {
    // Store operation with conflict resolution
    const record = this.store.set(null, {
      operationId: this.generateOperationId(),
      documentId: this.documentId,
      userId: operation.userId,
      timestamp: Date.now(),
      type: operation.type,
      position: operation.position,
      content: operation.content,
      transformedAgainst: operation.transformedAgainst || []
    });
    
    // Get concurrent operations for transformation
    const concurrentOps = this.getConcurrentOperations(
      operation.timestamp, 
      operation.userId
    );
    
    // Apply operational transformation
    const transformedOp = this.operationalTransform.transform(
      operation, 
      concurrentOps
    );
    
    // Broadcast to connected clients
    this.broadcastOperation(transformedOp);
    
    return record;
  }
  
  getConcurrentOperations(timestamp, excludeUserId) {
    return this.store.find({
      documentId: this.documentId
    }).filter(op => 
      op.timestamp >= timestamp && 
      op.userId !== excludeUserId
    );
  }
}
```

### AI/ML Feature Store

```javascript
// Machine learning feature store
const featureStore = new Haro({
  key: 'featureId',
  index: ['entityId', 'featureType', 'version', 'entityId|featureType'],
  versioning: true,
  immutable: true
});

class MLFeatureStore {
  constructor() {
    this.store = featureStore;
    this.computeEngine = new FeatureComputeEngine();
  }
  
  async storeFeatures(entityId, features) {
    const batch = Object.entries(features).map(([featureType, value]) => ({
      featureId: `${entityId}:${featureType}:${Date.now()}`,
      entityId,
      featureType,
      value,
      version: this.getNextVersion(entityId, featureType),
      timestamp: Date.now(),
      computedBy: 'feature-pipeline-v2',
      metadata: {
        pipeline: 'realtime',
        source: 'user-behavior'
      }
    }));
    
    return this.store.setMany(batch);
  }
  
  getFeatureVector(entityId, featureTypes, version = 'latest') {
    const features = {};
    
    for (const featureType of featureTypes) {
      const featureHistory = this.store.find({
        entityId,
        featureType
      });
      
      const feature = version === 'latest' 
        ? featureHistory.reduce((latest, current) => 
            current.version > latest.version ? current : latest
          )
        : featureHistory.find(f => f.version === version);
      
      if (feature) {
        features[featureType] = feature.value;
      }
    }
    
    return features;
  }
  
  async computeOnlineFeatures(entityId, context) {
    const onlineFeatures = await this.computeEngine.compute(entityId, context);
    return this.storeFeatures(entityId, onlineFeatures);
  }
}
```

### Serverless Function State

```javascript
// Serverless function state management
const functionState = new Haro({
  key: 'executionId',
  index: ['functionName', 'status', 'timestamp', 'functionName|status'],
  versioning: false,
  immutable: true
});

class ServerlessStateManager {
  constructor() {
    this.store = functionState;
    this.ttl = 15 * 60 * 1000; // 15 minutes
  }
  
  async trackExecution(functionName, executionId, input) {
    return this.store.set(executionId, {
      executionId,
      functionName,
      status: 'running',
      timestamp: Date.now(),
      input: this.sanitizeInput(input),
      startTime: Date.now(),
      region: process.env.AWS_REGION,
      memoryUsage: process.memoryUsage(),
      coldStart: this.isColdStart()
    });
  }
  
  async completeExecution(executionId, result, error = null) {
    const execution = this.store.get(executionId);
    if (!execution) throw new Error('Execution not found');
    
    return this.store.set(executionId, {
      ...execution,
      status: error ? 'error' : 'completed',
      endTime: Date.now(),
      duration: Date.now() - execution.startTime,
      result: error ? null : result,
      error: error ? error.message : null,
      finalMemoryUsage: process.memoryUsage()
    });
  }
  
  getExecutionMetrics(functionName, timeRange = 3600000) {
    const since = Date.now() - timeRange;
    const executions = this.store.find({ functionName })
      .filter(exec => exec.timestamp >= since);
    
    return {
      totalExecutions: executions.length,
      successRate: executions.filter(e => e.status === 'completed').length / executions.length,
      avgDuration: executions.reduce((sum, e) => sum + (e.duration || 0), 0) / executions.length,
      coldStarts: executions.filter(e => e.coldStart).length,
      errorRate: executions.filter(e => e.status === 'error').length / executions.length
    };
  }
}
```

### Progressive Web App Offline Store

```javascript
// PWA offline-first data store
const offlineStore = new Haro({
  key: 'id',
  index: ['type', 'syncStatus', 'lastModified', 'type|syncStatus'],
  versioning: true,
  immutable: false
});

class PWAOfflineManager {
  constructor() {
    this.store = offlineStore;
    this.syncQueue = [];
    this.isOnline = navigator.onLine;
    
    // Listen for online/offline events
    window.addEventListener('online', () => this.handleOnline());
    window.addEventListener('offline', () => this.handleOffline());
  }
  
  async saveOffline(type, data) {
    const record = this.store.set(null, {
      id: data.id || this.generateId(),
      type,
      data,
      syncStatus: 'pending',
      lastModified: Date.now(),
      createdOffline: !this.isOnline
    });
    
    // Queue for sync when online
    if (!this.isOnline) {
      this.queueForSync(record);
    } else {
      await this.syncRecord(record);
    }
    
    return record;
  }
  
  async handleOnline() {
    this.isOnline = true;
    
    // Sync all pending records
    const pendingRecords = this.store.find({ syncStatus: 'pending' });
    
    for (const record of pendingRecords) {
      try {
        await this.syncRecord(record);
      } catch (error) {
        console.error('Sync failed for record:', record.id, error);
        // Mark as failed for retry
        this.store.set(record.id, {
          ...record,
          syncStatus: 'failed',
          lastSyncError: error.message
        });
      }
    }
  }
  
  async syncRecord(record) {
    try {
      const response = await fetch('/api/sync', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(record)
      });
      
      if (response.ok) {
        this.store.set(record.id, {
          ...record,
          syncStatus: 'synced',
          lastSynced: Date.now()
        });
      }
    } catch (error) {
      throw new Error(`Sync failed: ${error.message}`);
    }
  }
  
  getOfflineData(type) {
    return this.store.find({ type });
  }
}
```

## API Reference

### Constructor

```javascript
new Haro(config)
```

**Parameters:**
- `config` (Object): Configuration options
  - `key` (string): Primary key field name (default: 'id')
  - `index` (string[]): Fields to index (default: [])
  - `immutable` (boolean): Enable immutable mode (default: false)
  - `versioning` (boolean): Enable version tracking (default: false)
  - `delimiter` (string): Composite key delimiter (default: '|')
  - `id` (string): Unique instance identifier (auto-generated if not provided)
  - `warnOnFullScan` (boolean): Enable warnings for full table scans (default: true)

### Core Methods

| Method | Description | Time Complexity (Uncached) | Time Complexity (Cached) |
|--------|-------------|----------------|----------------|
| `set(key, data)` | Create or update record | O(1) + O(i) + O(v) | O(1) + O(i) + O(v) |
| `get(key)` | Retrieve record by key | O(1) | O(1) |
| `delete(key)` | Remove record | O(1) + O(i) | O(1) + O(i) |
| `find(criteria)` | Query with indexes | O(1) to O(n) | O(1) to O(n) |
| `search(value, index)` | Search across indexes | O(n × m) | O(1) |
| `where(criteria, op)` | Advanced filtering | O(1) to O(n) | O(1) |
| `setMany(records)` | Bulk insert/update | O(n) + O(ni) | O(n) + O(ni) |
| `deleteMany(keys)` | Bulk delete | O(n) + O(ni) | O(n) + O(ni) |
| `clear()` | Remove all records | O(n) | O(n) |

> Note: O(v) = version storage overhead when versioning enabled, O(i) = number of indexes, O(n) = number of records, O(m) = number of indexes searched

### Query Methods

| Method | Description | Use Case | Time Complexity |
|--------|-------------|----------|----------------|
| `filter(predicate)` | Filter with function | Complex logic | O(n) |
| `where(criteria, op)` | Advanced filtering with AND/OR | Multi-condition queries | O(1) to O(n) |
| `sortBy(field)` | Sort by indexed field | Ordered results | O(k log k + n) |
| `limit(offset, max)` | Pagination | Large datasets | O(max) |
| `map(transform)` | Transform records | Data projection | O(n) |
| `reduce(fn, acc)` | Reduce to single value | Aggregations | O(n) |
| `search(value, index)` | Search across indexes | Full-text search | O(n) |

> Note: k = number of unique indexed values for sortBy

### Utility Methods

Haro's internal utility methods (`#clone()`, `#merge()`, `#freezeResult()`, `#fromCache()`, `#toCache()`) are implementation details and not part of the public API. See [Internal Helper Methods](#internal-helper-methods) for details.

## Best Practices

### Index Design

```javascript
// ✅ Good - Index frequently queried fields
const userStore = new Haro({
  index: ['email', 'department', 'status', 'department|status']
});

// ❌ Bad - Too many indexes impact write performance
const overIndexed = new Haro({
  index: ['field1', 'field2', 'field3', 'field4', 'field5', 'field6']
});
```

### Memory Management

```javascript
// ✅ Good - Use versioning selectively
const auditStore = new Haro({
  versioning: true,  // Only for audit trails
  immutable: true
});

// ✅ Good - Batch operations for bulk data
const records = [...largeDataset];
store.setMany(records);

// ❌ Bad - Individual operations for bulk data
largeDataset.forEach(record => store.set(null, record));
```



### Query Optimization

```javascript
// ✅ Good - Use indexed queries
const results = store.find({ status: 'active', department: 'engineering' });

// ❌ Bad - Full scan with filter
const results = store.filter(r => r.status === 'active' && r.department === 'engineering');
```

### Error Handling

```javascript
// ✅ Good - Graceful error handling
try {
  const record = store.set(null, userData);
  return { success: true, data: record };
} catch (error) {
  console.error('Store operation failed:', error);
  return { success: false, error: error.message };
}
```

---

*This technical documentation provides comprehensive coverage of Haro's capabilities and implementation patterns for modern applications. For additional support, refer to the [Code Style Guide](CODE_STYLE_GUIDE.md) and project examples.* 