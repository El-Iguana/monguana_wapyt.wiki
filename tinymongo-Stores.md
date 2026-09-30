[tinymongo](https://pypi.org/project/tinymongo/) keeps MongoDB-style
databases in ordinary files, with no server. Monguana opens them itself, in the
same place it runs, and gives them the same tree, tabs, queries and editor as
MongoDB.

## The root folder

tinymongo connections can only open folders inside one directory, the
**tinymongo root** (`MONGUANA_TINYMONGO_ROOT`). The folder is on the machine
Monguana runs on, so without this limit any signed-in user could read or write
any file the server can reach.

| Install | Root |
|---|---|
| Container (compose) | `/tinymongo`, on the `monguana-tinymongo` volume |
| Windows installer | `%LOCALAPPDATA%\Monguana\tinymongo` |
| From source | Off until you set `MONGUANA_TINYMONGO_ROOT` |

A connection's **store folder** is relative to the root, must already exist,
and may be blank for the root itself. `..`, absolute paths and symbolic links
that lead outside are refused — when saving, and again every time the store is
opened.

### Using your own folder in the container

Replace the volume line in `compose.yaml` with a folder on this computer
(`:z` is for SELinux on Fedora/RHEL):

```yaml
      - ./tinymongo:/tinymongo:z
```

## Engines

| Engine | On disk | Needs |
|---|---|---|
| SQLite | `<db>.sqlite` | nothing |
| JSON | `<db>.json` | nothing |
| DuckDB | `<db>.duckdb` | `tinymongo[duckdb]` |
| Parquet | a `<db>.parquet/` folder | `tinymongo[parquet]` |

DuckDB and Parquet appear in the editor once installed: in the container,
`MONGUANA_EXTRA_PACKAGES=tinymongo[duckdb] tinymongo[parquet]` in `.env` and a
rebuild; from source, `uv sync --extra duckdb --extra parquet`. The Windows
installer has SQLite and JSON.

A store's engine cannot be detected from its files, so a connection names it.

## What is different

Monguana hides or adapts what tinymongo does not have:

| Feature | On tinymongo |
|---|---|
| Statistics | Document count only; sizes show as — |
| Field sampling | The first documents, not a random sample |
| Explain, Rename, capped collections | Not offered |
| Collection types | Names only: no views or timeseries |
| Indexes | Ascending only; no TTL, hidden or collation; edits rebuild |
| Server time limits | None (tinymongo's `aggregate` refuses `maxTimeMS`) |
| Dump, restore, copy | Work, without the raw-BSON fast path; Merge replaces one document at a time |

Dump, restore and copy work in both directions with MongoDB; see
[Export, Dump, Restore and Copy](Export-Dump-Restore-and-Copy#between-mongodb-and-tinymongo).

### Refused, with tinymongo's own message

- **Aggregation stages** other than `$match`, `$sort`, `$skip`, `$limit`,
  `$count`, `$project`, `$set`/`$addFields`, `$unset` and `$group`: no
  `$lookup`, `$unwind` or `$replaceRoot`. `$group` has `$sum`, `$avg`, `$min`,
  `$max`, `$first`, `$last`, `$push` and `$addToSet`; the only expressions are
  `$ifNull`, `$literal` and `$size`.
- **Descending index keys** (`{field: -1}`) and **collations**.
- **Update pipelines** (`[{$set: …}]`): use update operators instead.

tinymongo's own documentation adds (not checked in Monguana): unique indexes
do not support ObjectId, date or object values, and text indexes are skipped
with a warning.

## Data fidelity

- **A small `NumberLong` comes back as a 32-bit integer.** tinymongo returns
  Int64 values as plain Python ints, so a round trip through a store — copy,
  dump or restore — stores a small one as Int32 in MongoDB. Large 64-bit
  values, dates, decimals, UUIDs and ObjectIds keep their types.
- **`$regex` uses Python's `re`**, not MongoDB's PCRE; an unusual pattern may
  match differently.

## Performance

- **Single inserts slow down as a collection grows.** In tinymongo 1.3.1, the
  release Monguana installs, each `insert_one` on SQLite and DuckDB reads the
  whole collection
  ([tinymongo#183](https://github.com/schapman1974/tinymongo/issues/183); fixed
  on tinymongo's master, not yet released). The **JSON engine** rewrites its
  whole file on every write, so each insert costs more as the store grows
  ([tinymongo#176](https://github.com/schapman1974/tinymongo/issues/176): closed
  on 2026-09-30 after several partial fixes on master, none released yet; the
  whole-file write remains). Measured on master, one small insert took about
  20 ms beside 1,000 documents and 430 ms beside 20,000; SQLite stays under
  1 ms. This affects **Insert** and **Clone** on large collections; Restore and
  Copy write in batches and are not affected. **For large stores, prefer
  SQLite.**
- **Counts are exact, never estimated**, which is slow on JSON and Parquet
  stores with big collections.
- **Sorted queries on SQLite load whole documents.**

## Good to know

- **No server:** tinymongo has no wire protocol yet, so Compass or `mongosh`
  cannot open a store; Monguana opens it in-process.
- Several processes may use a store at once; tinymongo locks writes. Parquet
  is best with one writer.
- On the JSON engine, merely opening a database creates its file.
- Creating a collection in Monguana inserts and removes one placeholder
  document, since tinymongo creates collections on first insert.
- The Windows installer has the SQLite and JSON engines only.
