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

Found 3 findings (1 HIGH, 2 MEDIUM)
```

Analyzes Python source and reports:

- **Time complexity** — O(1), O(N), O(N²), etc. per function/region
- **Memory complexity** — materialized vs streaming, peak live data
- **Concurrency** — unbounded `gather()`/`TaskGroup` resource usage
- **Confidence** — High/Medium/Low based on how much the analyzer could resolve

## How It Works

1. **Parse** Python source via ruff's Rust crates (no custom parser)
2. **Detect** loops, recursion, DB calls, stdlib operations, async patterns
3. **Classify** database calls by query shape using heuristic plugins (MongoDB, SQL)
4. **Propagate** data sizes through variable assignments, comprehensions, function returns
5. **Compose** complexities across loops, call graphs, and file boundaries
6. **Report** per-line annotations with confidence levels

Key insight: database call complexity is inferrable from query shape without annotations. `find_one()` is O(1). `find()` with no limit is O(N). `find()` inside a loop is O(N*M). No code changes or manual configuration needed.

## Features

- **Heuristic DB analysis** — MongoDB (PyMongo) and SQL (SQLAlchemy, psycopg2, sqlite3) out of the box
- **Cross-file analysis** — follows imports, propagates complexity across call boundaries
- **Wrapper unwrapping** — sees through retry decorators, `functools.partial`, any callable-forwarding pattern
- **Async awareness** — detects unbounded `gather()`/`TaskGroup`, recognizes semaphore bounds
- **Plugin system** — add new DB backends via a Rust trait
- **Suppression** — inline `# pyca: ignore` comments and `.pyca.toml` config
- **CI-ready** — JSON/SARIF output, configurable thresholds, exit codes

## Usage

```bash
# Check a project (summary output)
pyca check src/

# Filter by severity
pyca check src/ --min-confidence medium --min-complexity "N^2"

# Annotated source view (inline complexity on each line)
pyca annotate src/imports/assets.py

# Machine-readable output
pyca check src/ --format json
pyca check src/ --format sarif

# Initialize config
pyca init
```

## Configuration

`.pyca.toml` in project root:

```toml
[pyca]
min_confidence = "medium"
min_complexity = "N"
exclude = ["tests/", "migrations/"]

[pyca.db.mongodb]
enabled = true

[pyca.db.sql]
enabled = true
```

## Status

**Pre-implementation.** See [DESIGN.md](DESIGN.md) for the full design document covering architecture, data model, heuristic tables, test fixture suite, and implementation phases.

## License

TBD
