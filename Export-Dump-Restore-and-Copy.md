Four ways to move data, all on every kind of connection.

| | From | What you get |
|---|---|---|
| **Export** | A collection tab | Every document the current query matches, as JSON or CSV |
| **Dump** | Right-click a database or collection | A ZIP in `mongodump` layout |
| **Restore** | Right-click a connection or database | A dump ZIP loaded back in |
| **Copy to…** | Right-click a database or collection | The data copied straight into another connection |

## Export

**JSON** or **CSV** in the tab's toolbar exports every match of the current
filter, sort and projection, not just the page on screen: up to a million
documents as JSON, 100,000 rows as CSV. JSON is one relaxed Extended JSON
document per line in an array, so it re-imports through **Insert** with its
types.

## Dump

**Dump database** or **Dump collection** writes `<db>/<collection>.bson` and
`<db>/<collection>.metadata.json` (indexes and options) into a ZIP, which
downloads when the job finishes. It is `mongodump`'s layout, so
`mongorestore` reads it too.

## Restore

**Restore dump…** takes a ZIP made here, or a zipped `mongodump` directory.

- **Target database:** blank restores each folder into the database it names;
  a name restores everything into that one database. System databases and
  `system.*` collections are skipped.
- **When a document already exists:** *skip it* (keep what is there),
  *replace it* (upsert by `_id`), or *drop each collection first*.

The largest ZIP accepted is 1 GiB by default (`MONGUANA_MAX_RESTORE_BYTES`).

## Copy to…

**Copy database to…** / **Copy collection to…** copies directly into any of
your connections: another MongoDB server, the same one under another name, a
tinymongo store, or back. Choose the target connection, the database (and
collection, which lets you rename it on the way), and the same three modes as
Restore. Documents are copied first, then the indexes. A copy onto itself is
refused.

## Jobs

Dump, restore and copy run in the background. A console shows a bar per
collection, a log and **Cancel**; closing it does not stop the job, and a dump
still downloads when it is done. What finished before a cancel is kept. Each
user can run three jobs at once, and finished ones are cleared after an hour.

## Between MongoDB and tinymongo

Dumps, restores and copies work in both directions. Two things to know:

- The target may refuse some indexes (tinymongo has ascending indexes only).
  Those are listed in the log, and the other indexes are still created.
- A small `NumberLong` comes back from tinymongo as a 32-bit integer.
  Dates, decimals, UUIDs, ObjectIds and large 64-bit numbers keep their types.
