# SQLite Database Engine (C++23)

A read-only query engine that works directly on the **SQLite binary file format**, with no SQLite library or other third-party dependencies. It parses pages, traverses table and index B-trees, decodes records and runs a small subset of `SELECT`.

![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

| Command or query | Result |
|---|---|
| `.dbinfo` | Page size and schema entry count |
| `.tables` | Table names |
| `SELECT a, b FROM t` | Selected columns, separated by `\|` |
| `SELECT a FROM t WHERE c = 'value'` | Equality filtering |
| `SELECT COUNT(*) FROM t [WHERE c = 'value']` | Row count |

An index scan is used for `companies.country` when the index `idx_companies_country` exists. Other queries scan the table.

## Build

**Requirements:** a C++23-capable compiler and CMake 3.20+.

```bash
git clone https://github.com/mehta-aryan/sqlite-implementation.git
cd sqlite-implementation
cmake -B build -S .
cmake --build build
```

`./your_program.sh` builds and runs in one step, but requires `VCPKG_ROOT` to be set.

## Usage

```bash
./build/sqlite <database-file> <command>
```

No sample database is included. With the `sqlite3` CLI installed, you can create one:

```bash
sqlite3 sample.db "
CREATE TABLE companies (id integer primary key, name text, country text);
CREATE INDEX idx_companies_country ON companies (country);
INSERT INTO companies (name, country) VALUES ('Acme','japan'), ('Globex','chad');
"

./build/sqlite sample.db .dbinfo
./build/sqlite sample.db .tables
./build/sqlite sample.db "SELECT id, name FROM companies"
./build/sqlite sample.db "SELECT name FROM companies WHERE country = 'chad'"
./build/sqlite sample.db "SELECT COUNT(*) FROM companies"
```

## Architecture

```mermaid
flowchart TD
    Q["SELECT query"] --> P["SQL parser"]
    P --> S["Schema lookup<br/>root pages and columns"]
    S --> D{"Supported index?"}
    D -->|yes| I["Index B-tree scan"]
    I -->|rowid| L["Table B-tree lookup"]
    D -->|no| F["Full table scan"]
    L --> R["Record decoder"]
    F --> R
    R --> O["Output"]
```

| Files (`src/`) | Responsibility |
|---|---|
| `pager.*` | Reads byte ranges from the database file |
| `btree.*` | Page types, headers and cell pointer arrays |
| `record.*` | Serial types and column values |
| `schema.*` | `sqlite_schema` entries and `CREATE TABLE` column mapping |
| `sql.*` | Minimal `SELECT` parser |
| `database.*` | Table scans, index scans, rowid lookups and output |
| `utils.hpp` | Big-endian integers and varints |

## How it works

**Pages.** The page size comes from the 100-byte file header. Each B-tree page is dispatched on its type byte:

| Byte | Page type |
|---|---|
| `0x02` | Interior index |
| `0x05` | Interior table |
| `0x0A` | Leaf index |
| `0x0D` | Leaf table |

**Records.** A record has a varint header of serial types followed by the column values. The decoder walks the serial type sizes to reach the requested column.

**Full scan.** Visits every child of each interior table page, down to the leaves, and applies the filter row by row.

**Index scan.** Descends only into index subtrees that can contain the search value. Each match yields a rowid, which is used to descend the table B-tree and fetch the row.

## Testing

There is no automated test suite. To check behavior manually, compare the engine's output with `sqlite3` for the same query on the same file.

## Limitations

- Read-only. No `SELECT *`, joins, `ORDER BY`, `LIMIT` or compound conditions.
- Index selection is hard-coded to one table, column and index name.
- The index scan does not return matches stored in interior index cells, so results can be incomplete on multi-level indexes.
- A `WHERE` on the integer primary key still performs a full scan.
- Overflow pages are not supported.
- `sqlite_schema` must fit on page 1.
- `CREATE TABLE` parsing splits on commas and treats any `PRIMARY KEY` column as the rowid.
- `REAL` and `BLOB` values print as empty, and negative integers decode incorrectly.
- There is no page cache, and bounds checking is partial, so use trusted database files.

## License

MIT. See [LICENSE](LICENSE).