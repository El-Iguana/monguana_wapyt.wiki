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
| Indexes | Ascending only; no TTL, hidden or collation; edits rebuild |
| Aggregation | `$match $sort $skip $limit $count $project $set $unset $group` |
| Update pipelines (`[{$set: …}]`) | Refused; use update operators |
| Server time limits | None |

Dump, restore and copy work in both directions with MongoDB; see
[Export, Dump, Restore and Copy](Export-Dump-Restore-and-Copy#between-mongodb-and-tinymongo).

## Good to know

- Several processes may use a store at once; tinymongo locks writes. Parquet
  is best with one writer.
- Creating a collection in Monguana inserts and removes one placeholder
  document, since tinymongo creates collections on first insert.
