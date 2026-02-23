# pyca — Python Complexity Analyzer

Static analysis tool that infers runtime complexity (time, memory, concurrency) of Python code. Written in Rust, built on [ruff](https://github.com/astral-sh/ruff)'s parser and semantic model.

Profilers tell you what was slow in the run you did. pyca tells you what *will be* slow at scale — without executing your code.

## What It Does

```
$ pyca check src/

src/imports/assets.py
  L134  O(N²)  HIGH   find_one() inside for loop over query results (N+1 pattern)
  L201  O(N)   MED    list(db.find(...)) materializes full result set into memory
  L340  O(N*K) MED    aggregate pipeline: $unwind multiplies by array size

src/sync/service.py
  L88   O(N)   HIGH   requests.get() inside for loop — N sequential HTTP round-trips
  L202  O(N)   MED    unbounded asyncio.gather() — O(N) simultaneous connections

Found 5 findings (2 HIGH, 3 MEDIUM)
```

### Four dimensions of analysis

- **Time complexity** — O(1), O(N), O(N²), etc. per function/code region
- **Memory complexity** — materialized vs streaming, peak live data, accumulation in loops
- **Concurrency** — unbounded `gather()`/`TaskGroup`/`ProcessPoolExecutor.submit()` resource usage
- **Confidence** — High/Medium/Low based on how much the analyzer could resolve

## How It Works

1. **Parse** Python source via ruff's Rust crates (no custom parser)
2. **Detect** loops, recursion, DB calls, HTTP/gRPC calls, stdlib operations, async patterns
3. **Classify** database calls by query shape using heuristic plugins — MongoDB queries are inspected as Python dict literals, SQL strings are parsed into ASTs via [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs)
4. **Propagate** data sizes through variable assignments, comprehensions, function returns
5. **Compose** complexities across loops, call graphs, and file boundaries
6. **Report** per-line annotations with confidence levels

Key insight: database call complexity is inferrable from query shape without annotations. `find_one()` is O(1). `find()` with no limit is O(N). `find()` inside a loop is O(N*M). No code changes or manual configuration needed.

## What It Catches

### Algorithmic complexity

| Finding | Example | Severity |
|---|---|---|
| N+1 queries | `find_one()` / `SELECT` inside loop | O(N*M), High |
| Quadratic nesting | nested loops over scaled data | O(N²), High |
| Explosive aggregation | MongoDB `$unwind` + `$lookup` pipeline | O(N*K*M), Medium |
| Full materialization | `list(db.find({}))` on unbounded collection | O(N) memory, Medium |
| Recursive blowup | branching recursion without memoization | O(2^N), High |
| String concat in loop | `str += s` pattern | O(N²), High |
| Linear search | `x in list` where `set` would be O(1) | O(N), Medium |

### I/O in loops

| Finding | Example | Severity |
|---|---|---|
| HTTP call in loop | `requests.get()` per iteration | O(N) round-trips, High |
| gRPC call in loop | `stub.Method()` per iteration | O(N) round-trips, High |
| DB call in loop | `find_one()` per iteration | O(N) queries, High |

### Concurrency issues

| Finding | Example | Severity |
|---|---|---|
| Unbounded gather | `asyncio.gather(*[task for task in huge_list])` | O(N) simultaneous, High |
| Unbounded executor | `executor.submit()` in loop without semaphore | O(N) simultaneous, High |
| Unbounded TaskGroup | `tg.create_task()` in loop | O(N) simultaneous, High |

### Query pushdown suggestions

| Finding | Example | Suggestion |
|---|---|---|
| Count after fetch | `len(list(db.find(...)))` | Use `count_documents()` / `SELECT COUNT(*)` |
| Sort after fetch | `sorted(list(db.find(...)))` | Use `.sort()` / `ORDER BY` |
| Slice after fetch | `list(db.find(...))[0]` | Use `find_one()` / `LIMIT 1` |
| Filter after fetch | Python `if` filtering query results | Add to query filter / `WHERE` clause |

### Loop performance anti-patterns

| Finding | Example | Impact |
|---|---|---|
| Regex in loop | `re.match(pattern, s)` without pre-compile | ~2x slowdown (CPython) |
| Loop invariant | Constant computation repeated per iteration | Unnecessary work |
| Global lookup in loop | `os.path.join()` vs cached local reference | ~10-15% overhead |

## Database Support

### MongoDB (PyMongo)

Inspects Python dict literals passed to `find()`, `aggregate()`, etc.:

- **Query operators** (`$in`, `$regex`, `$exists`, etc.) classified by selectivity
- **Aggregation pipelines** analyzed stage-by-stage (`$unwind` = multiplier, `$lookup` = join, `$out` = write)
- **Index hints** based on [Dex](https://github.com/mongolab/dex) ESR rule (Equality → Sort → Range)
- Operator rules adapted from [mongo-parse](https://github.com/fresheneesz/mongo-parse)

### SQL (PostgreSQL, MySQL, SQLite)

Parses SQL string literals from `cursor.execute()` / SQLAlchemy using [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs):

- **Full SQL AST** — `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`, `LIMIT`, subqueries
- **ORM patterns** — `session.query().all()` vs `.first()` vs `.yield_per()`
- **Fetch classification** — `fetchall()` (materialized) vs `fetchone()`/iteration (streaming)

### Plugin system

New database backends (Neo4j, Redis, Pinecone, etc.) can be added via a Rust trait:

```rust
pub trait DbCallClassifier: Send + Sync {
    fn recognizes(&self, call: &ResolvedCall) -> bool;
    fn classify(&self, call: &ResolvedCall) -> DbCallClassification;
    fn name(&self) -> &str;
}
```

## Cross-File Analysis

pyca doesn't just analyze files in isolation. Using ruff's semantic model (based on Pyright's import resolution algorithm):

- **Import resolution** — follows `from package.module import func` across files
- **Call graph construction** — maps caller → callee with argument size propagation
- **Complexity composition** — if `process()` is O(N) and called inside a loop of M, the call site is O(N*M)
- **Wrapper unwrapping** — sees through retry decorators, `functools.partial`, any callable-forwarding pattern (detected by pattern, not by function name)

## Usage

```bash
# Check a project (summary output)
pyca check src/

# Filter by severity
pyca check src/ --min-confidence medium --min-complexity "N^2"

# Annotated source view (inline complexity on each line)
pyca annotate src/imports/assets.py

# Machine-readable output for CI
pyca check src/ --format json
pyca check src/ --format sarif

# Initialize config
pyca init

# Suppress a specific finding
pyca suppress src/file.py:134 --reason "bounded by domain constant"
```

## Configuration

`.pyca.toml` in project root:

```toml
[pyca]
min_confidence = "medium"     # low | medium | high
min_complexity = "N"          # 1 | logN | N | NlogN | N2 | N3 | 2N
exclude = ["tests/", "migrations/", "vendor/"]

[pyca.suppress]
"n-plus-one" = ["src/legacy/old_import.py"]

[pyca.db.mongodb]
enabled = true

[pyca.db.sql]
enabled = true
packages = ["psycopg2", "sqlite3", "sqlalchemy", "asyncpg"]
```

Inline suppression:

```python
results = list(db.find(query))  # pyca: ignore[full-materialization] — bounded by upstream filter
```

## Built On

| Dependency | Purpose |
|---|---|
| [ruff_python_parser](https://github.com/astral-sh/ruff) | Python parsing (hand-written recursive descent, fast) |
| [ruff_python_ast](https://github.com/astral-sh/ruff) | AST node types and visitor infrastructure |
| [ruff_python_semantic](https://github.com/astral-sh/ruff) | Scope analysis, import resolution (Pyright algorithm) |
| [sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs) | SQL string literal parsing into structured AST |
| [rayon](https://github.com/rayon-rs/rayon) | Parallel file parsing and analysis |

Ideas and classification rules adapted from [mongo-parse](https://github.com/fresheneesz/mongo-parse), [Dex](https://github.com/mongolab/dex), [perflint](https://github.com/tonybaloney/perflint), [COSTA](https://costa.fdi.ucm.es/papers/costa/alp12.pdf), [RAML](https://www.raml.co/), and a [40-repo loop performance study](https://stackinsight.dev/blog/loop-performance-empirical-study).

## Implementation Phases

1. **Foundation** — Rust project, ruff crate integration, loop detection, CLI skeleton, fixture test runner
2. **DB classifiers** — MongoDB plugin (query + aggregation analysis), SQL plugin (sqlparser-rs integration)
3. **Size propagation + memory** — Variable size tracking, materialization detection, peak liveness
4. **Cross-file + wrappers** — Import resolution, call graph, complexity propagation, wrapper unwrapping, recursion detection
5. **Async/concurrency** — gather/TaskGroup/executor detection, semaphore bound propagation, multiprocessing/threading
6. **Polish** — Confidence calibration, suppression system, JSON/SARIF output, loop anti-patterns, HTTP/gRPC detection, performance optimization
7. **LSP** — Language Server Protocol for inline editor hints and diagnostics

## Status

**Pre-implementation.** See [DESIGN.md](DESIGN.md) for the full design document covering architecture, data model, all heuristic tables, 140+ test fixtures, dependency analysis, and prior art survey.

## License

TBD
