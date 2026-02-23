# pyca - Python Complexity Analyzer

## Goal

A Rust-based static analysis tool that infers runtime complexity (time and memory) of Python code by analyzing control flow, database call patterns, and data flow — without requiring code changes, instrumentation, or runtime profiling.

## Problem

Profilers measure what happened in a specific run. They can't predict what will happen at production scale. A function that's fast with 100 records might be O(N²) and kill production with 500k. The only way to find these today is a human reading the code and reasoning about scale.

pyca automates that reasoning.

## Approach

Parse Python source using ruff's Rust crates (parser, AST, semantic model). Classify database calls using heuristic plugins. Track data sizes through variable assignments. Compose complexities across loops, call chains, and file boundaries. Report per-line annotations with confidence levels.

## Success Criteria

- [ ] Correctly classifies all fixture test cases (loops, recursion, DB patterns, stdlib ops)
- [ ] Correctly reports "unknown" for unresolvable patterns (dynamic dispatch, eval, star imports)
- [ ] Handles errors gracefully (syntax errors, circular imports, binary files)
- [ ] Zero false negatives on O(N²)+ patterns in the fixture suite
- [ ] Runs on 200k+ line Python codebases in under 10 seconds
- [ ] MongoDB and SQL plugins ship with v1
- [ ] CLI output is immediately useful without configuration

## Non-Goals

- Not a profiler — does not execute code or measure wall time
- Not a type checker — uses type info when available but doesn't enforce it
- Not a linter — doesn't flag style issues, only algorithmic complexity
- Does not require annotations, decorators, or code changes to the analyzed codebase
- v1 does not include LSP (fast follow)

## Constraints

- Must build on ruff crates (ruff_python_parser, ruff_python_ast, ruff_python_semantic) — no custom Python parser
- DB plugins must be extensible via a trait — no hardcoded DB-specific logic in the core engine
- Wrapper detection must be pattern-based (callable-as-argument), not name-based (no hardcoded "retry_run")
- Must handle partial analysis gracefully — one unparseable file shouldn't block the rest

---

## Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                          CLI / Config                             │
│                  (args, .pyca.toml, exit codes)                   │
├───────────────────────────────────────────────────────────────────┤
│                      Complexity Reporter                          │
│              (file:line → time O(?), memory O(?),                 │
│               confidence, finding type, reason)                   │
├────────────────────────┬──────────────────────────────────────────┤
│     Time Analysis      │          Memory Analysis                 │
│  (total operations     │   (peak live data, materialization       │
│   executed)            │    vs streaming, accumulation)           │
├────────────────────────┴──────────────────────────────────────────┤
│                    Cross-File Composer                             │
│          (call graph traversal, complexity propagation,           │
│           parameter substitution at call sites)                   │
├──────────────┬──────────────────┬─────────────────────────────────┤
│    Loop      │    DB Call       │    Stdlib/Builtin               │
│   Analyzer   │   Classifier     │    Classifier                   │
│              │                  │                                 │
│  - for/while │  ┌────────────┐  │  - sort: O(N log N)            │
│  - compreh.  │  │  MongoDB   │  │  - x in list: O(N)             │
│  - generator │  │  plugin    │  │  - x in set: O(1)              │
│  - recursion │  ├────────────┤  │  - str concat: O(N²) in loop   │
│              │  │  SQL       │  │  - sorted(): O(N log N)         │
│              │  │  plugin    │  │  - list.append: amortized O(1)  │
│              │  ├────────────┤  │  - dict[k]: O(1)               │
│              │  │  Future    │  │  - list.index: O(N)            │
│              │  │  plugins   │  │                                 │
│              │  └────────────┘  │                                 │
├──────────────┴──────────────────┴─────────────────────────────────┤
│              Size Propagation + Liveness Tracking                  │
│                                                                   │
│   - Track variable sizes through assignments, comprehensions,     │
│     slicing, filtering, function returns                          │
│   - Track materialization (list() vs cursor iteration)            │
│   - Track accumulation (append in loop → growing collection)      │
│   - Track scope lifetime (what's alive simultaneously)            │
├───────────────────────────────────────────────────────────────────┤
│                   Concurrency Analyzer                            │
│                                                                   │
│   - gather/TaskGroup: O(N) simultaneous resources                 │
│   - Semaphore-bounded: O(K) simultaneous resources                │
│   - Worker-queue: O(K) simultaneous resources                     │
│   - Unbounded gather flag: coroutine bomb risk                    │
├───────────────────────────────────────────────────────────────────┤
│                    Recursion Detector                              │
│         (cycle detection in call graph, depth bound               │
│          inference: linear, halving, branching)                   │
├───────────────────────────────────────────────────────────────────┤
│                  Wrapper/Delegate Unwrapper                        │
│       (detect callable-as-argument patterns, unwrap to            │
│        effective call for complexity analysis)                     │
├───────────────────────────────────────────────────────────────────┤
│                   ruff_python_semantic                             │
│          (scopes, imports, name resolution)                       │
├───────────────────────────────────────────────────────────────────┤
│             ruff_python_parser + ruff_python_ast                  │
│                   (parsing, AST nodes)                            │
└───────────────────────────────────────────────────────────────────┘
```

---

## Core Data Model

### Complexity Representation

```rust
/// Complexity class for a code region
pub enum Complexity {
    Constant,                          // O(1)
    Logarithmic,                       // O(log N)
    Linear,                            // O(N)
    Linearithmic,                      // O(N log N)
    Quadratic,                         // O(N²)
    Polynomial(u32),                   // O(N^k)
    Exponential,                       // O(2^N)
    Product(Box<Complexity>, Box<Complexity>), // O(N * M), O(N * K * M)
    Unknown(String),                   // can't determine, with reason
}
```

### Size Annotations

```rust
/// Tracks the inferred size of a variable or expression
pub struct SizeAnnotation {
    pub size: Complexity,
    pub materialized: bool,       // in memory vs streaming
    pub source: SizeSource,
}

pub enum SizeSource {
    DbCall,                       // from a database query result
    LoopAccumulation,             // built up via append/extend in a loop
    Derived,                      // filtered/mapped/sliced from another sized value
    Literal(usize),               // known constant (range(10), hardcoded list)
    Parameter,                    // function input, size is N
    Unknown(String),              // can't determine, with reason
}
```

### Findings

```rust
pub struct Finding {
    pub file: PathBuf,
    pub line: usize,
    pub col: usize,
    pub time_complexity: Complexity,
    pub memory_complexity: Option<Complexity>,
    pub concurrency: Option<ConcurrencyProfile>,
    pub confidence: Confidence,
    pub finding_type: FindingType,
    pub reason: String,           // human-readable explanation
}

/// Tracks concurrent resource usage (async patterns)
pub struct ConcurrencyProfile {
    pub simultaneous: Complexity,  // O(N) concurrent, O(K) bounded
    pub bounded: bool,             // true if semaphore/worker-limited
    pub bound: Option<usize>,      // the K value if bounded
}

pub enum Confidence {
    High,    // deterministic pattern, no ambiguity
    Medium,  // heuristic applied, likely correct
    Low,     // multiple interpretations possible
}

pub enum FindingType {
    // Complexity findings
    NPlusOne,                     // DB call inside loop
    QuadraticNesting,             // nested loops over scaled data
    FullMaterialization,          // list() on unbounded query
    AccumulatorGrowth,            // growing collection in loop
    ExplosiveAggregation,         // $unwind * $lookup
    StringConcatQuadratic,        // str += in loop
    LinearSearch,                 // x in list (should be set)
    RecursiveBlowup,              // exponential recursion
    UnboundedMemory,              // large data alive simultaneously
    UnboundedConcurrency,         // gather/TaskGroup/executor.submit without bound

    // I/O in loops
    HttpCallInLoop,               // requests.get/httpx/aiohttp inside loop body
    GrpcCallInLoop,               // gRPC stub call inside loop body

    // Query pushdown suggestions
    PushdownCount,                // len(list(find())) → count_documents / SELECT COUNT
    PushdownSort,                 // sorted(list(find())) → .sort() / ORDER BY
    PushdownLimit,                // list(find())[0] or [:N] → find_one/.limit / LIMIT
    PushdownProjection,           // field extraction in comprehension → projection / SELECT fields
    PushdownFilter,               // Python if-filter after fetch → query filter / WHERE clause

    // Loop performance anti-patterns (constant-factor, not Big-O)
    RegexInLoop,                  // re.match/search/sub without pre-compiled pattern
    LoopInvariant,                // computation in loop body that doesn't change per iteration
    GlobalLookupInLoop,           // dotted/global name access in tight loop
    UnnecessaryListCast,          // list() on already-iterable in for loop
    DictIteratorMisuse,           // .items() when .keys() or .values() suffices

    // Meta
    Unknown,                      // can't analyze
    Error,                        // parse/analysis failure
}
```

---

## DB Call Classifier — Plugin Trait

```rust
pub struct DbCallClassification {
    pub time: Complexity,
    pub memory: MemoryProfile,
    pub confidence: Confidence,
    pub reason: String,
}

pub enum MemoryProfile {
    Streaming,                    // O(1) at a time (cursor iteration)
    Materialized(Complexity),     // loaded into memory
    Batched(usize),               // O(batch_size) at a time
}

/// Every DB plugin implements this trait
pub trait DbCallClassifier: Send + Sync {
    /// Does this plugin recognize this call pattern?
    fn recognizes(&self, call: &ResolvedCall) -> bool;

    /// Classify the call's time and memory complexity
    fn classify(&self, call: &ResolvedCall) -> DbCallClassification;

    /// Name for reporting (e.g., "mongodb", "sql")
    fn name(&self) -> &str;
}
```

### MongoDB Plugin Heuristics

| Call Shape                              | Time       | Memory                 | Confidence |
|-----------------------------------------|------------|------------------------|------------|
| `find_one(...)`                         | O(1)       | Materialized(O(1))     | High       |
| `find({'_id': x})`                      | O(1)       | Streaming              | High       |
| `find({...}).limit(K)`                  | O(K)       | Streaming              | High       |
| `find({...}).sort().limit(K)`           | O(K)       | Streaming              | High       |
| `list(find({...}))`                     | O(N)       | Materialized(O(N))     | High       |
| `for x in find({...})`                  | O(N)       | Streaming              | High       |
| `count_documents(...)`                  | O(1)       | Materialized(O(1))     | Medium     |
| `find()` inside loop                    | O(N*M)     | O(1) per call          | High       |
| `aggregate` simple (`$match → $group`)  | O(N)       | Streaming              | Medium     |
| `aggregate` + `$lookup`                 | O(N*M)     | Streaming              | Medium     |
| `aggregate` + `$unwind`                 | O(N*K)     | Streaming              | Medium     |
| `aggregate` + `$unwind` + `$lookup`     | O(N*K*M)   | Streaming              | Medium     |
| `aggregate` + `$out`                    | O(N)       | O(N) write             | Medium     |
| `update_one(...)`                       | O(1)       | N/A                    | High       |
| `update_many(...)`                      | O(N)       | N/A                    | Medium     |
| `delete_many(...)`                      | O(N)       | N/A                    | Medium     |
| `insert_one(...)`                       | O(1)       | N/A                    | High       |
| `insert_many(batch)`                    | O(K)       | N/A                    | High       |
| `bulk_write(ordered=False)`             | O(K)       | O(K)                   | High       |
| `bulk_write(ordered=True)`              | O(K)       | O(K)                   | Medium     |
| `find_one_and_update(...)`              | O(1)       | O(1)                   | High       |
| `distinct(...)`                         | O(N)       | Materialized(O(N))     | Medium     |

### SQL Plugin Heuristics

| Call Shape                              | Time       | Memory                 | Confidence |
|-----------------------------------------|------------|------------------------|------------|
| `SELECT ... WHERE pk = ?`               | O(1)       | Materialized(O(1))     | High       |
| `SELECT ... WHERE col = ?`              | O(N)       | depends on fetch       | Medium     |
| `SELECT ... (no WHERE)`                 | O(N)       | depends on fetch       | Medium     |
| `SELECT ... LIMIT K`                    | O(K)       | depends on fetch       | High       |
| `SELECT ... JOIN ...`                   | O(N*M)     | depends on fetch       | Medium     |
| `cursor.fetchall()`                     | (query)    | Materialized           | High       |
| `cursor.fetchone()` / iteration         | (query)    | Streaming              | High       |
| `cursor.execute()` inside loop          | O(N*M)     | O(1) per call          | High       |
| `session.query(...).all()`              | O(N)       | Materialized(O(N))     | High       |
| `session.query(...).yield_per(K)`       | O(N)       | Batched(K)             | High       |
| `session.query(...).first()`            | O(1)       | Materialized(O(1))     | High       |
| `session.query(...).count()`            | O(1)       | Materialized(O(1))     | Medium     |
| `INSERT ... VALUES`                     | O(1)       | N/A                    | High       |
| `executemany()`                         | O(K)       | N/A                    | High       |

**SQL string parsing:** When the argument to `execute()` is a string literal, the plugin uses [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs) to parse it into a full SQL AST. This gives us structured access to `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`, `LIMIT`, and subquery nodes — no heuristics needed for the query structure itself. When the SQL is in a variable (not a string literal), confidence drops to Low.

### MongoDB Query-Level Analysis

Beyond classifying the Python call shape (`find_one` vs `find` vs `aggregate`), the MongoDB plugin inspects the **query dict literal** from the Python AST to understand operator usage and filter selectivity. Operator classification rules adapted from [mongo-parse](https://github.com/fresheneesz/mongo-parse):

| Operator in query dict | Selectivity signal | Complexity impact |
|---|---|---|
| `{'_id': value}` | Primary key lookup | O(1) — upgrade from O(N) |
| `{'field': value}` (equality) | Filtered, index-dependent | O(N) but more selective |
| `{'$in': [...]}` | Bounded set | O(K) where K = list length |
| `{'$gt'}`/`{'$lt'}`/`{'$gte'}`/`{'$lte'}` | Range scan | O(N) partition |
| `{'$regex': pattern}` | Full scan unless anchored (`^prefix`) | O(N) — flag if unanchored |
| `{'$exists': true}` | Sparse filter | O(N) scan unless indexed |
| `{'$or': [...]}` | Union of sub-filters | O(N) per branch |
| `{'$elemMatch': {...}}` | Array element filter | O(N) |
| `{}` (empty filter) | No filter at all | O(N) full collection scan — flag |
| Dynamic/variable filter | Can't inspect | Low confidence |

**Index optimization hints** adapted from [Dex](https://github.com/mongolab/dex) (MongoDB index analyzer):

Dex's ESR rule (Equality → Sort → Range) defines optimal index field ordering. When pyca can see both the query filter and a `.sort()` call, it can flag:

- Query has equality filters + sort + range but no compound index covering all three → suggest ESR-ordered index
- Query filters on field with `$regex` without `^` anchor → "unanchored regex forces collection scan"
- Empty filter `find({})` on large collection → "full collection scan, consider adding filter"
- `$in` with large list (>1000 elements) → "large $in list, consider batching"

These are suggestions, not complexity findings — reported as a separate `QueryOptimization` category with informational severity.

**Aggregation pipeline analysis** inspects the list-of-dicts structure:

| Pipeline stage | What to check | Complexity impact |
|---|---|---|
| `$match` | Should be first stage (reduces data early) | O(N) → O(filtered) if first |
| `$unwind` | Array field explosion | O(N * avg_array_size) |
| `$lookup` | Cross-collection join | O(N * M) |
| `$group` | Accumulation | O(N) |
| `$sort` | Without prior `$match` = sort entire collection | O(N log N) |
| `$out` / `$merge` | Write to collection | O(N) write |
| `$unwind` → `$lookup` | Multiplicative explosion | O(N * K * M) — flag |
| `allowDiskUse=True` | Indicates large pipeline | Informational flag |

### Future Plugin Stubs (Not in v1)

Graph DBs (Neo4j): `MATCH (n) RETURN n` → O(N), `MATCH (n {id: $id})` → O(1), `MATCH path = (a)-[*..5]->(b)` → O(N^K) path explosion.

Vector DBs (Pinecone, Weaviate, ChromaDB): `query(vector, top_k=K)` → O(K) by definition (ANN search is O(log N) internally but returns K), `upsert(batch)` → O(K).

---

## Wrapper/Delegate Unwrapper

Detects the pattern "function takes a callable as argument and calls it" without hardcoding specific function names.

**Detection heuristics (analyzing the wrapper function body):**

1. Parameter is used as a callable: `param(...)` or `param(*args, **kwargs)`
2. All other code in the function is constant-time overhead (retries, logging, timing)
3. Return value comes from the callable invocation

**When the wrapper function isn't available for inspection** (external library):

1. First argument is a function/method reference (not a regular value)
2. Remaining arguments match the callable's signature
3. Treat as transparent wrapper with Medium confidence

**Examples that should be detected:**

```python
# Pattern A: explicit callable forwarding
def retry_run(func, *args, **kwargs):
    for i in range(16):
        try: return func(*args, **kwargs)
        except: sleep(i)

# Pattern B: decorator-style
def with_timing(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        LOG.info("took %s", time.time() - start)
        return result
    return wrapper

# Pattern C: functools.partial
from functools import partial
query = partial(db.businessObjects.find, {'md.type': 'assets'})
results = list(query())  # effectively list(db.businessObjects.find({...}))
```

---

## Size Propagation Rules

| Operation                              | Input Size   | Output Size                   |
|----------------------------------------|-------------|-------------------------------|
| `x = list(db.find(...))`              | —           | O(N), materialized            |
| `for item in x`                        | O(N)        | loop runs N iterations        |
| `y = [f(i) for i in x]`              | O(N)        | O(N), materialized            |
| `y = [i for i in x if cond]`         | O(N)        | O(N) worst case               |
| `y = x[:k]` (k constant)             | O(N)        | O(K), materialized            |
| `y = x[:k]` (k variable)             | O(N)        | O(N) worst case               |
| `d = {i['id']: i for i in x}`        | O(N)        | O(N), materialized            |
| `x.append(item)` in loop of N         | —           | O(N) after loop               |
| `len(x)`                              | O(N)        | O(1) result                   |
| `item in x` (x is list)              | O(N)        | O(N) time, O(1) result        |
| `item in x` (x is set/dict)          | O(N)        | O(1) time, O(1) result        |
| `sorted(x)`                           | O(N)        | O(N log N) time, O(N) memory  |
| `x.sort()`                            | O(N)        | O(N log N) time, O(1) extra   |
| `x + y` (lists)                       | O(N), O(M)  | O(N+M)                        |
| `str += s` in loop of N               | —           | O(N²) time, O(N) memory       |
| Function return                        | —           | propagate callee's return size |
| Unknown function                       | —           | O(?) Low confidence            |

### Parameter Size Handling

Every function parameter representing a collection is treated as O(N) — complexity is expressed relative to input size. At call sites, if the argument has a known size, it's substituted in.

```python
def process(records):           # records = O(N)
    for r in records:           # O(N) iterations
        db.find_one(r['id'])    # O(1) per → O(N) total

# Call site:
results = list(db.find(query))  # O(M) where M = query result size
process(results)                # O(N) where N = M → O(M)
```

---

## Memory Analysis

### Materialization vs Streaming

The key distinction:

- `list(cursor)` → **materialized**: O(N) memory, all results in RAM
- `for doc in cursor` → **streaming**: O(1) memory per iteration (unless accumulating)

### Accumulation Detection

```python
results = []                      # O(0) initially
for doc in db.find(query):        # streaming O(1) per iteration
    results.append(doc)           # BUT: results grows to O(N)
# after loop: results is O(N) materialized
```

The analyzer tracks `.append()`, `.extend()`, list concatenation, and dict assignment inside loops to detect accumulation patterns.

### Peak Liveness

Track which O(N)+ variables are alive simultaneously:

```python
all_assets = list(db.find({...}))     # O(N) alive
all_vulns = list(db.find({...}))      # O(M) alive — BOTH in memory
# peak: O(N + M)

asset_map = {a['_id']: a for a in all_assets}  # O(N) alive
del all_assets  # or goes out of scope          # O(N) released
# peak remains O(N + M) from before del
```

---

## Cross-File Analysis

### Import Resolution

Uses `ruff_python_semantic` for import resolution (based on Pyright's algorithm). Handles:

- Standard imports: `from package.module import func` → resolved to file + symbol
- Relative imports: converted to absolute by ruff
- `__init__.py` re-exports: followed by ruff's semantic model

### Call Graph Construction

1. Parse all files in the project (parallel with rayon)
2. Build import graph from ruff's semantic model
3. For each function call, resolve to its definition via import graph
4. Build directed call graph: caller → callee with argument mapping

### Complexity Propagation

Bottom-up: analyze leaf functions first (no outgoing calls), then propagate upward.

```
process_all()       → O(N²)  [calls process_record N times, each is O(N)]
  └─ process_record() → O(N)  [calls db.find_one in loop]
       └─ db.find_one()  → O(1)
```

Cycles (recursion) are handled by the recursion detector before propagation.

### Unresolvable Calls

When a call target can't be resolved (dynamic dispatch, star imports, external libraries without stubs):

- Mark as `Unknown("unresolvable call target: {reason}")`
- Downgrade confidence of the containing function
- Still analyze the rest of the function normally

---

## Recursion Detection

### Classification

| Pattern                          | Complexity    | Detection                              |
|----------------------------------|---------------|----------------------------------------|
| `f(n-1)` — single recursive call | O(N)          | One self-call, linear reduction        |
| `f(n//2)` — halving              | O(log N)      | One self-call, division reduction      |
| `f(n-1) + f(n-1)` — branching   | O(2^N)        | Multiple self-calls, linear reduction  |
| `f(n//2) + f(n//2)` — divide    | O(N log N)    | Multiple self-calls, halving (Master theorem) |
| `f(n-1)` in loop of n           | O(N²)         | Self-call inside loop                  |
| Mutual: `f → g → f`             | Analyze cycle | Detect via call graph cycle detection  |

### Detection Method

1. Find cycles in the call graph (Tarjan's SCC algorithm)
2. For each cycle, analyze the recursive call:
   - How does the argument change? (n-1, n//2, n-k)
   - How many recursive calls per invocation? (1, 2, k)
   - Is there a base case that terminates?
3. Apply Master theorem or recurrence solving where applicable
4. If pattern doesn't match known forms → Unknown with reason

---

## Query Pushdown Detection

Beyond complexity analysis, pyca detects cases where Python code performs work that could be pushed down to the database layer. This is a separate finding category — not "this is slow" but "this could be faster by letting the DB do it."

### Detection Rules

**Flag (N+1 — query inside loop):**

```python
# ANTI-PATTERN: N+1 queries
for doc in db.collection.find(query):
    related = db.other.find_one({'_id': doc['ref_id']})  # ← Flag this
```

Finding: "N+1 query pattern — inner query executes once per outer result. Consider batch fetch with `$in`/`IN` clause, or JOIN/`$lookup`."

Applies identically to MongoDB and SQL:

| DB | Anti-pattern | Suggested fix |
|---|---|---|
| MongoDB | `find_one()` inside `for doc in find()` | Batch `$in` query or `$lookup` aggregation |
| SQL | `execute("SELECT ... WHERE id=?")` inside `for row in fetchall()` | `JOIN` in original query or `WHERE id IN (?)` batch |

**Flag with low confidence (simple pushdown):**

| Pattern | DB equivalent | Confidence |
|---|---|---|
| `for doc in find(): if doc['x'] == val` | Add filter to query / `WHERE` clause | Low |
| `len(list(find()))` | `count_documents()` / `SELECT COUNT(*)` | Medium |
| `sorted(list(find()), key=...)` | `.sort()` on cursor / `ORDER BY` | Medium |
| `list(find())[0]` | `find_one()` / `LIMIT 1` | Medium |
| `list(find())[:N]` | `.limit(N)` / `LIMIT N` | Medium |
| `[doc['field'] for doc in find()]` | Projection / `SELECT field` | Low |

Low confidence because these are often intentional (type validation, business logic filtering, defensive coding). The tool suggests but doesn't insist.

**Do NOT flag (already optimized):**

```python
# Two queries joined via dict — this IS the optimization
users = {u['_id']: u for u in db.users.find({'_id': {'$in': user_ids}})}
for order in db.orders.find(query):
    user = users.get(order['user_id'])  # O(1) lookup, no extra query
```

This pattern is often faster than `$lookup`/`JOIN` because:
- Two indexed queries can outperform one joined query on large datasets
- Avoids MongoDB's 16MB document size limit with `$lookup`
- Gives explicit control over memory and batching
- Common DBA guidance: separate queries + application join is valid for many workloads

The tool must distinguish "query inside loop body" (bad) from "query result used as lookup table" (good).

### Detection Logic

1. **N+1 detection:** Already handled by the loop analyzer + DB call classifier. If a DB call is inside a loop body, it's flagged. The pushdown suggestion is an annotation on that existing finding.

2. **Simple pushdown detection:** After identifying a DB call's result variable, check if the immediate downstream operations are:
   - `len()` wrapper → suggest count
   - `sorted()` wrapper → suggest DB sort
   - Index `[0]` or slice `[:N]` → suggest limit
   - Comprehension extracting fields → suggest projection
   - Loop with `if` filtering on document fields → suggest query filter (low confidence)

3. **Dict-join exemption:** If the result of a `find()` is used to build a dict (dict comprehension or loop with `dict[key] = value`), and that dict is only used for `.get()` lookups — do not flag. This is the batch+join pattern.

### Fixture Tests

```
tests/fixtures/
├── pushdown/
│   ├── n_plus_one_mongo.py              → Flag: find_one in loop over find
│   ├── n_plus_one_sql.py                → Flag: execute in loop over fetchall
│   ├── batch_in_pattern.py              → NO flag: $in batch fetch
│   ├── dict_join_pattern.py             → NO flag: two queries + dict join
│   ├── len_of_list_find.py              → Flag low: suggest count_documents
│   ├── sorted_list_find.py              → Flag low: suggest cursor .sort()
│   ├── slice_list_find.py               → Flag low: suggest .limit()
│   ├── index_zero_list_find.py          → Flag low: suggest find_one
│   ├── comprehension_field_extract.py   → Flag low: suggest projection
│   ├── filter_after_fetch_simple.py     → Flag low: could be query filter
│   ├── filter_after_fetch_complex.py    → NO flag: business logic, can't push down
│   ├── type_validation_after_fetch.py   → NO flag: isinstance checks can't be in query
│   └── sql_join_vs_python_join.py       → Flag: N+1 SQL, suggest JOIN
```

---

## Async/Concurrency Analysis

Async Python introduces a third dimension beyond time and memory: **concurrent resource usage.** A `gather()` of N tasks may have O(1) memory per task but O(N) simultaneous DB connections, which is the production killer.

### Patterns

| Pattern | Time | Memory | Concurrency | Confidence |
|---|---|---|---|---|
| `await db.find_one(...)` | O(1) | O(1) | O(1) | High |
| `async for item in cursor` | O(N) | O(1) streaming | O(1) | High |
| `await asyncio.gather(*tasks)` | O(N * per_task) | O(N) coroutines | **O(N) simultaneous** | High |
| `async with TaskGroup() as tg` | O(N * per_task) | O(N) coroutines | **O(N) simultaneous** | High |
| Semaphore-bounded gather | O(N * per_task) | O(N) coroutines | **O(K) simultaneous** | High |
| Worker-queue pattern | O(N * per_task) | O(K) workers | **O(K) simultaneous** | High |
| `asyncio.as_completed(tasks)` | O(N * per_task) | O(N) coroutines | **O(N) simultaneous** | High |
| `gather()` inside a loop | O(N * M * per_task) | O(M) per batch | **O(M) simultaneous** | High |
| Nested `gather(gather(...))` | O(N * M) | O(N * M) | **O(N * M) simultaneous** | Medium |
| `async with` context manager | Same as sync | Same as sync | O(1) | High |

### Key Findings to Flag

**Unbounded gather/TaskGroup** — the "coroutine bomb":

```python
# Creates N coroutines upfront, all run concurrently
# Benchmarked at 1.8GB RAM for 10k concurrent requests
results = await asyncio.gather(*[fetch(id) for id in all_ids])
```

Flag as: "unbounded concurrency — O(N) simultaneous resources. Consider semaphore bounding."

**Semaphore detection** — reduces severity:

```python
sem = asyncio.Semaphore(10)
async def bounded(id):
    async with sem:
        return await fetch(id)
results = await asyncio.gather(*[bounded(id) for id in all_ids])
```

The analyzer traces the semaphore into the gather tasks and reports O(K=10) concurrent rather than O(N). The O(N) coroutine objects still exist in memory, but active concurrency is bounded.

### What Needs No Special Handling

- `await single_call()` — same as sync for complexity purposes
- `async for` — identical to sync `for`
- `async with` context managers — same as sync `with`
- Cancellation/error handling — doesn't affect algorithmic complexity
- Async generator cleanup — correctness concern, not complexity

### Multiprocessing and Threading

The sync equivalents of `asyncio.gather`. Same concurrency analysis, different API surface:

| Pattern | Time | Concurrency | Confidence |
|---|---|---|---|
| `ProcessPoolExecutor(max_workers=K).map(fn, items)` | O(N * per_item / K) | O(K) processes | High |
| `ThreadPoolExecutor(max_workers=K).map(fn, items)` | O(N * per_item / K) | O(K) threads | High |
| `Pool(K).map(fn, items)` | O(N * per_item / K) | O(K) processes | High |
| `Pool().map(fn, items)` (no explicit K) | O(N * per_item / cpu_count) | O(cpu_count) | Medium |
| `executor.submit(fn)` in loop, no bound | O(N) submissions | **O(N) concurrent** | High |
| `executor.submit(fn)` in loop, with semaphore | O(N) submissions | **O(K) concurrent** | High |

The key distinction: `.map()` with explicit `max_workers` is bounded (O(K) concurrent). `submit()` in an unbounded loop is the same "coroutine bomb" problem as `gather` — flag it.

**Detection:** Recognize `ProcessPoolExecutor`, `ThreadPoolExecutor`, `multiprocessing.Pool` instantiation, extract the `max_workers`/pool size argument if present, and propagate to any `.map()` or `.submit()` calls on that object.

### Fixture Tests (Multiprocessing)

```
tests/fixtures/
├── multiprocessing/
│   ├── pool_map_bounded.py               → O(N) time, O(K) concurrent
│   ├── pool_map_default_workers.py        → O(N) time, O(cpu_count) concurrent
│   ├── executor_map_bounded.py            → O(N) time, O(K) concurrent
│   ├── executor_submit_unbounded.py       → O(N) time, O(N) concurrent ⚠
│   ├── executor_submit_with_semaphore.py  → O(N) time, O(K) concurrent
│   └── pool_inside_loop.py               → O(N*M) time ⚠
```

---

## External Call Detection (HTTP, gRPC, etc.)

Database calls aren't the only I/O that creates N+1 patterns. HTTP requests, gRPC calls, and other network I/O inside loops are the same anti-pattern — O(N) sequential round-trips where a batch call or concurrent execution would be O(1) or O(N/K).

### Recognized Libraries

| Library | Call patterns | Classification |
|---|---|---|
| `requests` | `requests.get/post/put/delete/patch()` | O(1) per call, O(latency) |
| `httpx` | `httpx.get/post()`, `client.get/post()` | O(1) per call |
| `urllib3` | `http.request()` | O(1) per call |
| `aiohttp` | `session.get/post()` | O(1) per call (async) |
| `grpc` | `stub.MethodName()` | O(1) per call |

### Detection Rules

Same logic as DB calls — the call itself is O(1), but inside a loop it's O(N) sequential round-trips:

```python
# ANTI-PATTERN: N+1 HTTP requests
for user_id in user_ids:
    response = requests.get(f'/api/users/{user_id}')  # ← Flag: O(N) HTTP calls
```

Finding: "HTTP call inside loop — O(N) sequential network round-trips. Consider batch API endpoint or concurrent execution."

**What to flag:**
- Any recognized HTTP/gRPC call inside a `for`/`while` loop body → N+1 network pattern
- `await http_call()` inside `async for` loop → same issue, sequential despite being async

**What NOT to flag:**
- HTTP calls inside `gather()`/`ThreadPoolExecutor.map()` → already concurrent
- Single HTTP call (not in a loop) → O(1), normal
- HTTP calls in retry wrappers → unwrap, treat as single call

### Fixture Tests (External Calls)

```
tests/fixtures/
├── external_calls/
│   ├── http_in_loop.py                   → Flag: O(N) sequential HTTP
│   ├── http_single_call.py               → No flag: O(1)
│   ├── http_in_gather.py                → No flag: concurrent
│   ├── http_in_executor_map.py           → No flag: concurrent
│   ├── grpc_in_loop.py                   → Flag: O(N) sequential gRPC
│   ├── aiohttp_sequential_in_loop.py     → Flag: sequential despite async
│   └── http_in_retry_wrapper.py          → No flag: unwrap, single call
```

---

## Loop Performance Anti-Patterns

Beyond algorithmic complexity and I/O patterns, certain Python-specific patterns inside loops have measurable constant-factor performance costs. These are lower severity than O(N²) findings but still worth flagging — especially when they're inside hot loops over large datasets.

Rules adapted from [perflint](https://github.com/tonybaloney/perflint) and the [loop performance empirical study](https://stackinsight.dev/blog/loop-performance-empirical-study):

| Pattern | Issue | Speedup | Confidence |
|---|---|---|---|
| `re.match(pattern, s)` inside loop | Regex recompiled per iteration | ~2x (CPython) | High |
| Global/dotted name lookup in loop | `os.path.join()` in loop vs local ref | ~10-15% | Medium |
| `try/except` wrapping loop body | Exception handling overhead per iteration | Measurable | Low |
| `for i in list(already_iterable)` | Unnecessary materialization | Minor | High |
| Manual list building vs comprehension | `append()` in loop vs `[x for x in ...]` | ~25% | Medium |
| `str += s` in loop | Quadratic allocation (already covered in stdlib) | O(N) → O(N²) | High |
| `for _, v in dict.items()` | Should use `dict.values()` | Minor | High |

**These are FindingType::LoopInvariant or similar — distinct from complexity findings.** They don't change Big-O but they matter when N is large. Reported with informational severity unless inside a loop already flagged as O(N²)+, in which case they compound.

**Detection:** All are AST pattern matches inside loop bodies — the loop analyzer already walks these nodes. Adding these checks is a small extension of existing infrastructure.

### Fixture Tests (Loop Anti-Patterns)

```
tests/fixtures/
├── loop_antipatterns/
│   ├── regex_in_loop.py                  → Flag: re.compile outside loop
│   ├── regex_precompiled.py              → No flag: compiled outside
│   ├── global_lookup_in_loop.py          → Flag: cache as local variable
│   ├── try_except_in_loop.py             → Flag low: exception overhead
│   ├── unnecessary_list_cast.py          → Flag: list() on iterable
│   ├── manual_list_build.py              → Flag: use comprehension
│   ├── dict_items_discard_key.py         → Flag: use .values()
│   └── loop_invariant_computation.py     → Flag: hoist outside loop
```

---

## CLI Interface

### Commands

```bash
# Check mode (default) — summary of findings
pyca check src/
pyca check src/ --min-confidence medium --min-complexity "N^2"
pyca check src/ --format json
pyca check src/ --format sarif

# Annotate mode — show findings inline on source
pyca annotate src/imports/tenable_sc/tenable_sc_assets.py

# Suppress — add ignore comment to a finding
pyca suppress src/file.py:134 --reason "bounded by domain constant"

# Init — create .pyca.toml with defaults
pyca init
```

### Output Format (Check Mode)

```
src/imports/tenable_sc/tenable_sc_assets.py
  L134  O(N²)  HIGH   find_one() inside for loop over query results (N+1 pattern)
  L201  O(N)   MED    list(db.businessObjects.find(...)) materializes full result set
  L340  O(N*K) MED    aggregate pipeline: $unwind multiplies by array size

src/post_import/bo_merge.py
  L89   O(N²)  HIGH   nested iteration over query results with inner find_one()
  L412  O(N)   LOW    DBOpsHelper.flush() after N feed_one_op() calls

Found 12 findings (3 HIGH, 5 MEDIUM, 4 LOW)
```

### Output Format (Annotate Mode)

```python
 132 │       results = list(db.businessObjects.find(match))  # ← O(N) memory
 133 │
 134 │       for doc in results:                              # ← O(N) iterations
 135 │           related = db.businessObjects.find_one(       # ← O(1) × N = O(N)
 136 │               {'_id': doc['related']['asset']}
 137 │           )
 138 │                                                        # ⚠ TOTAL: O(N²) - N+1 pattern
```

Terminal colors: green = O(1), yellow = O(N), red = O(N²)+, dim = Low confidence.

### Exit Codes

- 0 = no findings above threshold
- 1 = findings found above threshold
- 2 = analysis error (parse failure, config error)

### Configuration (.pyca.toml)

```toml
[pyca]
min_confidence = "medium"     # low | medium | high
min_complexity = "N"          # 1 | logN | N | NlogN | N2 | N3 | 2N
exclude = ["tests/", "migrations/", "vendor/"]

[pyca.suppress]
# Suppress specific finding types for specific paths
"n-plus-one" = ["src/legacy/old_import.py"]

[pyca.db.mongodb]
enabled = true
# packages to recognize as pymongo
packages = ["pymongo"]

[pyca.db.sql]
enabled = true
# packages to recognize as SQL
packages = ["psycopg2", "sqlite3", "sqlalchemy", "asyncpg"]
```

### Inline Suppression

```python
results = list(db.find(query))  # pyca: ignore[full-materialization] — bounded to 50 by upstream filter
```

---

## Test Fixture Suite

The fixture suite is the source of truth for analyzer correctness. Every supported pattern has a fixture. Every fixture has a known-correct expected result. If the analyzer disagrees, the analyzer is wrong.

### Fixture Format

```python
# pyca-expect: complexity=O(N²) memory=O(N) confidence=high
# pyca-expect: finding=n-plus-one line=8

def process_all(db, sub_id):
    results = list(db.businessObjects.find({'info.owner.subID': sub_id}))
    enriched = []
    for doc in results:
        related = db.businessObjects.find_one({'_id': doc['related']['asset']})
        enriched.append({**doc, 'asset': related})
    return enriched
```

### Fixture Categories

```
tests/fixtures/
│
├── loops/
│   ├── simple_for_range.py              → O(N)
│   ├── nested_for_range.py              → O(N²)
│   ├── triple_nested.py                 → O(N³)
│   ├── for_with_break.py               → O(N) worst case
│   ├── while_with_counter.py            → O(N)
│   ├── while_halving.py                 → O(log N)
│   ├── while_unknown_bound.py           → Unknown: can't determine termination
│   ├── comprehension_list.py            → O(N)
│   ├── comprehension_nested.py          → O(N²)
│   ├── comprehension_with_filter.py     → O(N)
│   ├── generator_expression.py          → O(N) time, O(1) memory
│   └── enumerate_zip.py                 → O(N)
│
├── recursion/
│   ├── linear_recursion.py              → O(N)
│   ├── binary_recursion.py              → O(2^N)
│   ├── divide_and_conquer.py            → O(N log N)
│   ├── tail_recursion.py               → O(N)
│   ├── mutual_recursion.py              → O(N)
│   ├── no_base_case.py                  → Unknown: can't prove termination
│   └── variable_branching.py            → Unknown: branching factor not constant
│
├── stdlib/
│   ├── list_sort.py                     → O(N log N)
│   ├── membership_list_vs_set.py        → O(N) vs O(1)
│   ├── string_concat_in_loop.py         → O(N²)
│   ├── dict_comprehension.py            → O(N)
│   ├── sorted_builtin.py               → O(N log N)
│   ├── list_extend_vs_append.py         → O(K) vs O(1) per call
│   ├── list_index.py                    → O(N)
│   ├── set_operations.py               → O(min(N,M)) for intersection
│   └── dict_update.py                  → O(M) where M = other dict size
│
├── db/mongodb/
│   ├── find_one.py                      → O(1)
│   ├── find_by_id.py                    → O(1)
│   ├── find_all_list.py                 → O(N) time + memory
│   ├── find_iterate.py                  → O(N) time, O(1) memory
│   ├── find_with_limit.py              → O(K) constant
│   ├── find_sort_limit.py              → O(K) constant
│   ├── find_in_loop.py                  → O(N*M) ⚠ N+1
│   ├── find_one_in_loop.py             → O(N) ⚠ N+1
│   ├── aggregate_simple.py              → O(N)
│   ├── aggregate_lookup.py              → O(N*M)
│   ├── aggregate_unwind.py              → O(N*K)
│   ├── aggregate_unwind_lookup.py       → O(N*K*M) ⚠
│   ├── aggregate_out.py                 → O(N) time + O(N) write
│   ├── batch_fetch_generator.py         → O(N) time, O(batch) memory
│   ├── update_one.py                    → O(1)
│   ├── update_many.py                   → O(N)
│   ├── bulk_write_ordered.py            → O(K)
│   ├── bulk_write_unordered.py          → O(K)
│   ├── count_documents.py               → O(1) result
│   ├── distinct.py                      → O(N) time, O(unique) memory
│   ├── find_one_and_update.py           → O(1)
│   └── variable_collection_name.py      → Unknown: can't resolve collection
│
├── db/sql/
│   ├── select_by_pk.py                  → O(1)
│   ├── select_all_fetchall.py           → O(N) time + memory
│   ├── select_iterate_cursor.py         → O(N) time, O(1) memory
│   ├── select_with_limit.py             → O(K)
│   ├── select_with_join.py              → O(N*M)
│   ├── execute_in_loop.py               → O(N*M) ⚠ N+1
│   ├── sqlalchemy_all.py                → O(N) materialized
│   ├── sqlalchemy_yield_per.py          → O(N) time, O(batch) memory
│   ├── sqlalchemy_first.py              → O(1) materialized
│   ├── sqlalchemy_count.py              → O(1) result
│   ├── insert_many.py                   → O(K)
│   ├── executemany.py                   → O(K)
│   ├── dynamic_sql_string.py            → Unknown: SQL in variable, can't parse
│   └── raw_string_no_where.py           → O(N), Medium confidence
│
├── wrappers/
│   ├── transparent_callable.py          → unwraps to inner complexity
│   ├── retry_decorator.py              → unwraps to inner complexity
│   ├── functools_partial.py             → unwraps to inner complexity
│   ├── accumulator_pattern.py           → O(1) feed, O(N) flush
│   ├── cache_first_call.py              → O(N) first, O(1) after → Low confidence
│   ├── nested_wrappers.py              → unwraps through multiple layers
│   └── wrapper_modifies_result.py       → unwraps time, but memory may differ
│
├── memory/
│   ├── streaming_vs_materialized.py     → O(1) vs O(N)
│   ├── accumulate_in_loop.py            → O(N) growing
│   ├── dict_building.py                → O(N)
│   ├── nested_materialization.py        → O(N*M)
│   ├── string_concat_quadratic.py       → O(N²)
│   ├── scope_lifetime.py              → tracks when refs are released
│   ├── peak_two_collections.py          → O(N + M) simultaneous
│   └── generator_constant_memory.py     → O(1) despite O(N) throughput
│
├── size_propagation/
│   ├── assignment_tracking.py           → tracks through x = y
│   ├── filter_preserves_bound.py        → filtered list still O(N)
│   ├── slice_constant.py               → x[:10] is O(K)
│   ├── slice_variable.py               → x[:k] is O(N) worst case
│   ├── dict_from_list.py               → O(N) in, O(N) out
│   ├── len_is_constant.py              → len(x) is O(1) result
│   ├── function_return_propagation.py   → callee size flows to caller
│   ├── parameter_substitution.py        → N determined at call site
│   └── chained_transformations.py       → map → filter → sort preserves O(N)
│
├── cross_file/
│   ├── simple_import/
│   │   ├── module_a.py                  → calls module_b.process()
│   │   └── module_b.py                  → O(N) function
│   │   # expected: module_a inherits O(N) from module_b
│   ├── deep_call_chain/
│   │   ├── a.py → b.py → c.py          → each adds O(N)
│   │   # expected: a.py reports O(N) (not O(N³) — sequential, not nested)
│   ├── nested_cross_file/
│   │   ├── caller.py                    → loop calling imported func
│   │   └── callee.py                    → O(N) function
│   │   # expected: O(N²) — loop × imported O(N)
│   └── circular_import/
│       ├── mod_a.py                     → imports mod_b
│       └── mod_b.py                     → imports mod_a
│       # expected: handles gracefully, reports cycle, no infinite loop
│
├── unknown/
│   ├── dynamic_import.py                → Unknown: can't resolve dynamic import
│   ├── getattr_call.py                  → Unknown: getattr(obj, name)()
│   ├── star_import.py                   → Unknown: from module import *
│   ├── exec_eval.py                     → Unknown: exec()/eval() unanalyzable
│   ├── monkey_patched_method.py         → Unknown: method replaced at runtime
│   ├── conditional_import.py            → Unknown: import inside if/try
│   ├── variable_as_collection.py        → Unknown: db[table_name].find()
│   ├── unpacked_callable.py             → Unknown: func, args = get_task(); func(*args)
│   ├── metaclass_generated.py           → Unknown: class created by metaclass
│   ├── lambda_callback.py              → Unknown: callback passed as lambda
│   └── external_lib_no_stub.py          → Unknown: call into unanalyzable library
│
├── errors/
│   ├── syntax_error.py                  → Graceful: skip file, report parse error
│   ├── incomplete_file.py               → Graceful: analyze what's parseable
│   ├── circular_import_infinite.py      → Graceful: detect cycle, stop, report
│   ├── deeply_nested_100.py             → Graceful: hit depth limit, report
│   ├── empty_file.py                    → Graceful: no findings, no error
│   ├── no_python.txt                    → Graceful: skip non-Python
│   ├── binary_file.pyc                  → Graceful: skip, no crash
│   └── huge_file_10k_lines.py           → Graceful: completes, may be slow
│
├── mixed_confidence/
│   ├── known_and_unknown_mix.py         → O(N²) HIGH on L5, Unknown on L12
│   ├── partial_call_chain.py            → O(N) HIGH known part, Low at unknown link
│   └── wrapper_around_unknown.py        → wrapper resolved, inner unknown → Low
│
├── async/
│   ├── await_single.py                  → O(1), same as sync
│   ├── async_for_cursor.py              → O(N) time, O(1) memory
│   ├── gather_unbounded.py              → O(N) time, O(N) concurrent ⚠
│   ├── gather_bounded_semaphore.py       → O(N) time, O(K) concurrent
│   ├── taskgroup_unbounded.py            → O(N) time, O(N) concurrent ⚠
│   ├── taskgroup_bounded.py              → O(N) time, O(K) concurrent
│   ├── as_completed.py                   → O(N) time, O(N) concurrent ⚠
│   ├── worker_queue_pattern.py           → O(N) time, O(K) concurrent
│   ├── gather_in_loop.py                → O(N*M) ⚠ gather inside for loop
│   ├── nested_gather.py                  → O(N*M) ⚠ gather of gathers
│   ├── async_with_context.py             → same as sync, no special handling
│   └── blocking_in_async.py             → Unknown: blocking call in event loop ⚠
│
├── false_positives/
│   ├── small_constant_list.py           → NOT O(N): list(find({'_id': {'$in': [a,b,c]}}))
│   ├── cached_lookup.py                → NOT O(N) on second call
│   ├── early_return_in_loop.py          → NOT O(N): always returns first iteration
│   ├── bounded_by_domain.py             → NOT O(N): for x in STATUSES (5 items)
│   ├── constant_range.py               → NOT O(N): for i in range(3)
│   └── dict_literal_iteration.py       → NOT O(N): for k, v in {'a': 1, 'b': 2}.items()
│
└── suppression/
    ├── inline_ignore.py                 → Finding suppressed by # pyca: ignore
    ├── inline_ignore_specific.py        → Only named finding suppressed
    ├── config_file_ignore.py            → Suppressed via .pyca.toml
    └── ignore_does_not_spread.py        → Suppressed line doesn't affect others
```

### Assertion Types

| Category         | Asserts                                                        |
|------------------|----------------------------------------------------------------|
| Success          | Output matches expected complexity, memory, confidence exactly |
| Unknown          | Output says "unknown" with correct reason string               |
| Error            | No crash, clean error message, other findings still reported   |
| False positive   | No finding emitted for the annotated line                      |
| Mixed confidence | Correct findings AND correct unknowns in same file             |
| Suppression      | Finding exists but is suppressed in output                     |

### Test Runner

The test runner:
1. Parses `# pyca-expect:` headers from each fixture file
2. Runs the analyzer on the fixture
3. Compares actual output against expected
4. Reports mismatches as test failures

```bash
cargo test --test fixtures      # run all fixture tests
cargo test --test fixtures loops # run only loop category
```

---

## Implementation Phases

### Phase 1: Foundation
- Rust project setup with ruff crate dependencies
- Python file parsing via ruff_python_parser
- AST walking infrastructure
- Basic loop detection (for, while, comprehension)
- Iteration bound inference for simple cases (range(n), range(constant))
- CLI skeleton with check mode
- Fixture test runner infrastructure
- Loop fixture tests passing

### Phase 2: DB Classifiers
- DbCallClassifier trait definition
- MongoDB plugin (all heuristics from table above)
- SQL plugin (all heuristics from table above)
- Aggregation pipeline analysis ($unwind, $lookup, $group)
- DB fixture tests passing

### Phase 3: Size Propagation + Memory
- Variable size tracking through assignments
- Materialization detection (list() vs iteration)
- Accumulation detection (append in loop)
- Peak liveness tracking
- Memory complexity reporting
- Size propagation and memory fixture tests passing

### Phase 4: Cross-File + Wrappers
- Import resolution via ruff_python_semantic
- Call graph construction
- Complexity propagation across call boundaries
- Wrapper/delegate unwrapping (callable-as-argument pattern)
- Recursion detection and classification
- Cross-file and wrapper fixture tests passing

### Phase 5: Async/Concurrency
- gather/TaskGroup detection and concurrent resource analysis
- Semaphore bound detection and propagation
- Worker-queue pattern recognition
- Unbounded concurrency flagging
- Async fixture tests passing

### Phase 6: Polish
- Confidence system calibration
- Suppression system (inline comments + config file)
- JSON and SARIF output formats
- .pyca.toml configuration
- Unknown/error/false-positive/suppression fixture tests passing
- Performance optimization (target: 200k lines < 10 seconds)

### Phase 7: LSP (Fast Follow)
- Language Server Protocol implementation
- Inline hints in editor (complexity annotations)
- Diagnostics (warnings for O(N²)+)
- Code actions (suppress finding)

---

## Dependencies & Prior Art

### Direct Rust Dependencies

| Crate | Purpose | Status |
|---|---|---|
| [ruff_python_parser](https://github.com/astral-sh/ruff/tree/main/crates/ruff_python_parser) | Parse Python source into AST. Hand-written recursive descent parser, 2x faster than alternatives. | Mature. Used by ruff (>40M downloads). |
| [ruff_python_ast](https://github.com/astral-sh/ruff/tree/main/crates/ruff_python_ast) | Python AST node types and visitor infrastructure. | Mature. Core ruff dependency. |
| [ruff_python_semantic](https://github.com/astral-sh/ruff/tree/main/crates/ruff_python_semantic) | Scope analysis, import resolution (based on Pyright's algorithm), name resolution. This gives us cross-file call graph construction without building our own. | Mature. Powers ruff's 800+ lint rules. |
| [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs) | Parse SQL string literals into structured AST. Supports all major dialects (PostgreSQL, MySQL, SQLite, etc.). Pratt parser for expressions, recursive descent for statements. Visitor API for tree walking. | Mature. Apache-maintained, 8M+ crates.io downloads. Used by DataFusion, Polars, GlueSQL, LocustDB. |
| [rayon](https://github.com/rayon-rs/rayon) | Parallel file parsing and analysis. | Mature. Standard Rust parallelism crate. |

**Note on ruff crate stability:** ruff's internal crates aren't published with semver guarantees. We pin to specific ruff commits and update periodically. The [ty type checker](https://deepwiki.com/astral-sh/ruff/6-red-knot-type-checker) (formerly Red-Knot) is building on the same crates with incremental analysis via the Salsa framework — as that stabilizes, it may provide even richer semantic information we can leverage.

### Prior Art — Ideas and Rules Ported From

These projects are in different languages but their **classification rules, operator handling, and heuristic logic** inform our implementation:

| Project | Language | What we take from it |
|---|---|---|
| [mongo-parse](https://github.com/fresheneesz/mongo-parse) | JavaScript | Complete MongoDB operator classification: all comparison, membership, array, logical, and field-existence operators. How to parse dot-notation field access and nested queries. Projection analysis (inclusive vs exclusive). |
| [Dex](https://github.com/mongolab/dex) | Python | MongoDB index suggestion heuristics. The ESR rule (Equality → Sort → Range) for optimal index field ordering. Query-to-index comparison algorithm. Weighted recommendation scoring based on query frequency and cost. |
| [MongoDB C# Analyzer](https://github.com/mongodb/mongo-csharp-analyzer) | C# | Approach of translating ORM/builder expressions to raw query language at analysis time. Architecture pattern of using Roslyn (their AST framework) to intercept and analyze DB calls statically. |
| [COSTA](https://costa.fdi.ucm.es/papers/costa/alp12.pdf) | Java | Recurrence relation extraction from loop structures. Cost equation generation per function. Solver architecture for logarithmic, linear, polynomial, and exponential complexity classes. |
| [RAML](https://www.raml.co/) | OCaml | Amortized resource analysis for multivariate polynomial bounds. Technique for propagating size information through function parameters and return values. |
| [Difference Constraints](https://pmc.ncbi.nlm.nih.gov/articles/PMC6044401/) | Research | Modeling loop complexity through counter increments and resets. Handling of non-obvious iteration patterns (parsing, string matching routines). |
| [polyglot-sql](https://github.com/tobilg/polyglot) | Rust | Rust port of sqlglot with 33 SQL dialects and 9k+ tests. Alternative to sqlparser-rs if we need SQL transpilation or optimization analysis (not planned for v1, but available). |
| [perflint](https://github.com/tonybaloney/perflint) | Python (pylint plugin) | Python-specific loop performance anti-patterns: regex in loop, global lookups, unnecessary list casts, dict iterator misuse, loop-invariant statements, try/except in loop. Rules we subsume with better context (we know if the loop is over O(N) data, making constant-factor issues more relevant). |
| [Loop Performance Study](https://stackinsight.dev/blog/loop-performance-empirical-study) | Research (40-repo scan) | Empirical benchmarks of 6 loop anti-patterns across Python and JS. Key finding: regex in loop = 2x speedup in CPython when hoisted; nested loops with lookup = 1,864x speedup at N=10k when converted to dict join; sequential await in loop = 9-75x speedup when parallelized. Validates our detection rules with measured data. |

### What Doesn't Exist (Our Novel Contribution)

No existing tool combines these capabilities:

1. **Static complexity inference for Python** — COSTA does this for Java, RAML for OCaml, but nobody has built it for Python
2. **DB call heuristic classification** — Dex analyzes query logs at runtime; we do it statically from source code
3. **Cross-file complexity propagation** — Existing Python linters (ruff, pylint) don't track algorithmic complexity across call boundaries
4. **Unified time + memory + concurrency analysis** — Profilers measure one dimension at a time; we infer all three from code structure
5. **Query pushdown detection** — No tool flags "this Python post-processing could be a query filter/JOIN/$lookup"

## Key Decisions

| Decision | Rationale |
|----------|-----------|
| Rust, not Python | Need to parse 200k+ lines fast. Ruff crates are Rust-native. Single binary distribution. |
| Ruff crates, not tree-sitter | Purpose-built for Python, faster, includes semantic model and import resolution we need. |
| sqlparser-rs for SQL analysis | Parse SQL string literals from `execute()` calls into structured ASTs. Gives us `WHERE`/`JOIN`/`LIMIT`/`ORDER BY` analysis without heuristics. Apache-maintained, battle-tested. |
| Python AST for MongoDB analysis | MongoDB queries in Python are dict literals — no separate MQL parser needed. Inspect dict keys directly from the Python AST. Operator rules from mongo-parse, index heuristics from Dex. |
| Heuristic DB classification, not annotations | Users shouldn't need to modify their code. Query shape is sufficient for O(1) vs O(N) in most cases. |
| Plugin trait for DBs, not hardcoded | Extensible by community. Core engine doesn't know about MongoDB or SQL. |
| Pattern-based wrapper detection, not name-based | Works for any callable-forwarding function, not just retry_run. Future-proof. |
| Conservative heuristics (assume O(N) when unsure) | False positives are cheap to investigate. False negatives miss real problems. |
| Fixture suite as source of truth | Compiler-style testing. Every behavior is specified by a test case. |
| Confidence tiers, not binary | Users can tune signal-to-noise ratio for their codebase. |
| CLI first, LSP second | Get the analysis engine right before worrying about presentation. |

---

## Open Questions

1. **Type stub integration** — For external libraries without source (e.g., pymongo itself), we could use type stubs (.pyi files) to understand return types. Would improve confidence for library calls. Evaluate if ruff_python_semantic already handles this.

2. **Incremental analysis** — For LSP mode (Phase 7), re-analyzing the entire project on every keystroke is wasteful. ruff's ty type checker uses the Salsa framework for incremental computation. Evaluate if we can leverage this or need our own caching.

3. **Python version differences** — Pattern matching (3.10+), walrus operator (3.8+), async generators (3.6+) all affect AST patterns. ruff already handles all Python versions, so this should be covered by using their parser.

4. **sqlparser-rs dialect detection** — When analyzing `cursor.execute(sql_string)`, we need to know which SQL dialect to parse with. Could infer from the import (`import psycopg2` → PostgreSQL, `import sqlite3` → SQLite) or make it configurable in `.pyca.toml`.

5. **Dex heuristic scope** — Dex's index analysis is powerful but assumes knowledge of existing indexes. For static analysis, we can only flag obviously unindexed patterns (no filter, `$regex` without anchor, `$in` with huge list). Full index-aware analysis would require reading the DB schema, which is out of scope for v1 but could be a future config option.
