# L

L is a columnar database and vector language in a single small binary:
an interpreter, a query engine, and a storage layer with no dependencies
and nothing to configure. You type a query; it runs at memory speed.

```sh
git clone https://github.com/l-labs/l-sdk.git && l-sdk/install.sh --yes
```

This installs L on Linux x86-64 or a Mac with Apple silicon, with clients for
C, Rust and Python, Parquet, ClickHouse files and SQL. It takes under a minute
on most machines. Open a new terminal and type `l`. L is an evaluation release:
each one starts for 30 days after it was built.

[Releases](https://github.com/l-labs/l-sdk/releases/latest) ·
[Language reference](https://github.com/l-labs/l-sdk/blob/main/docs/LREF.md) ·
[Docs](https://lv1.sh/docs) · [lv1.sh](https://lv1.sh)

## Repositories

| | |
|---|---|
| [l-sdk](https://github.com/l-labs/l-sdk) | Install L here. C, Rust and Python, IPC and in-process; plugins, debugger, examples |
| [ltrace](https://github.com/l-labs/ltrace) | See what a running L does, on Linux, without a restart |
| [db-benchmark](https://github.com/l-labs/db-benchmark/tree/main/l) | The groupby suite, L and DuckDB |
| [master-benchmark](https://github.com/l-labs/master-benchmark) | 135 operations, to compare engines that run q |

In l-sdk:

| | |
|---|---|
| [lPy](https://github.com/l-labs/l-sdk/blob/main/ffi/python/lpy/SETUP.md) | L and Python in one process: each calls the other |
| [C](https://github.com/l-labs/l-sdk/blob/main/docs/guides/C.md), [Rust](https://github.com/l-labs/l-sdk/blob/main/docs/guides/Rust.md), [Python](https://github.com/l-labs/l-sdk/blob/main/docs/guides/Python.md) | Query a server, or run L in your program (Enterprise) |
| [Parquet](https://github.com/l-labs/l-sdk/blob/main/docs/guides/Parquet.md), [ClickHouse](https://github.com/l-labs/l-sdk/blob/main/docs/guides/ClickHouse.md), [SQL](https://github.com/l-labs/l-sdk/blob/main/docs/guides/SQL.md) | Read and write other formats, query L's tables in SQL |
| [Debugger](https://github.com/l-labs/l-sdk/blob/main/dbg/README.md) | Breakpoints in the terminal, VS Code and Neovim |

## Why it's fast

**Fusion.** L reads whole expressions before executing them. A chain
like *filter, group, aggregate* compiles into one pass over the data,
so intermediate results are never materialized just to be thrown away.

**SIMD everywhere, threads when they pay.** Every kernel is written for
the vector units it runs on (AVX-512 on x86-64, NEON on ARM). A cost
model decides per operation whether to fan out across cores, so small
queries stay on one core and large scans use the whole machine, with no
tuning from you.

**Compute on compressed.** Columns are stored encoded, in memory and on
disk, and most operations run directly on the encoded form: filters
probe frame-of-reference codes, group-bys work on dictionary codes,
aggregates fold closed-form over blocks. Decompression is the
exception, not the rule, which means the working set stays a fraction
of the raw data.

## Performance

On the db-benchmark groupby suite at 50 GB (1 billion rows), L was faster than
DuckDB on nine of ten queries, 3.1× on the geometric mean, with row counts and
column checksums compared. This is from July 2026, with an earlier release:
[table, hardware and method](https://github.com/l-labs/db-benchmark/blob/main/l/RESULTS.md).

Reading: [why L](https://lv1.sh/blog/why-l),
[compute on compressed](https://lv1.sh/blog/compute-on-compressed),
[SIMD: making every cycle count](https://lv1.sh/blog/simd-making-every-cycle-count).
