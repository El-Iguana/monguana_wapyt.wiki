*New in 2.3.0.* The **dashboard** shows what a MongoDB server is doing right
now; the **query profiler** records what queries ran in a database, how long
they took and how they found their documents.

## The dashboard

Right-click a server → **Dashboard**, or select it and click **Dashboard** in
the toolbar. One tab per server.

![The dashboard: server tiles and throughput per second with sparklines](https://raw.githubusercontent.com/El-Iguana/monguana_wapyt/main/docs/images/dashboard.png)

- **Server**: uptime, connections (current, active, available), clients
  reading and writing (and queued), resident memory, and how full the
  WiredTiger cache is.
- **Throughput**, per second: queries, getmores, inserts, updates, deletes,
  commands, requests, network in and out. Each has a sparkline of the last
  five minutes; hover it for a sample's time and value. The first numbers
  appear after the second refresh.
- **Databases**: collections, documents, data, storage, indexes, index size,
  size on disk, and whether the profiler is on. Double-click one to open its
  query profiler; right-click it to switch profiling on or off.
- **Running operations**, longest first: how long, the operation, the
  namespace, its plan, the app and client, and the command. Monguana leaves
  out what is not work — its own listing, every driver's connection monitor,
  and the server's background threads.

It refreshes every 5 seconds while its tab is in front (untick
**Auto-refresh** to stop); **Refresh** also re-reads the databases, which
auto-refresh does not.

### Killing an operation

Right-click a running operation → **Kill operation…**. You see what it is
before you confirm. MongoDB stops it at its next checkpoint and its client
gets an *Interrupted* error. A write that was killed half way keeps the
changes it had already made.

### What the account needs

Monguana uses the connection's own MongoDB account. The server tiles need
the `clusterMonitor` role; listing other users' operations needs `inprog`;
killing them needs `killop`. Without one, that part of the page says so and
the rest still works.

On a tinymongo store or a plugin backend without server status, the dashboard
shows the databases only.

## The query profiler

Right-click a database → **Query profiler**, or double-click it on the
dashboard. One tab per database.

![The query profiler, grouped by query shape, with collection scans flagged](https://raw.githubusercontent.com/El-Iguana/monguana_wapyt/main/docs/images/profiler.png)

### Turning it on and off

| Button | Records |
|---|---|
| **Off** | Nothing |
| **Slow only** | Operations slower than the threshold (100 ms by default) |
| **All** | Every operation — this costs the server; turn it off when done |

**slower than** and **sample** (the share of slow operations recorded,
`1.0` = all) apply when you click **Apply**. Both are **server-wide**: they
also decide what the server's log calls a slow query, for every database.
Switching profiling on or off from the dashboard leaves them as they are.

**Clear** deletes what was recorded and keeps the settings.

### Reading it

**By query shape** groups operations that differ only in their values —
`{status: "a"}` and `{status: "b"}` are one shape — with how often they ran,
the average, slowest and total time, documents examined against documents
returned, and the plan. Most total time is at the top. A red ⚠ marks a
**collection scan**: no index was used.

**Recent** lists each operation, newest first, with the same numbers plus
keys examined, documents changed and the app.

Narrow either by collection, operation type and minimum duration; tick
**Auto-refresh** to follow it live.

Double-click a row for everything recorded about it and a hint where there is
one — a collection scan, many documents read for few returned, or a sort done
in memory. **Open in a query tab** reruns a recorded `find` or `aggregate` in
a collection tab with its filter, sort and projection (or pipeline) filled
in, ready for **Explain** or a new [index](Indexes).

### The profile filter

**Filter…** sets a query on the profiler's own fields that decides what
**Slow only** records, instead of the threshold. Examples in the dialog:

| Records | Filter |
|---|---|
| Slower than 50 ms | `{millis: {$gte: 50}}` |
| Collection scans | `{planSummary: "COLLSCAN"}` |
| Reads only | `{op: {$in: ["query", "getmore"]}}` |
| Operations that read 1,000+ documents | `{docsExamined: {$gte: 1000}}` |
| Sorts done in memory | `{hasSortStage: true}` |
| One application | `{appName: "my-service"}` |

The editor completes the fields (`Ctrl+Space`). While a filter is set,
**Slow only** reads **Filtered**, the threshold and sample are not used —
neither for the profiler nor for the server's slow-query log — and **All**
still records everything. A filter belongs to one database. MongoDB stores it
in its own form, so it may read back differently from how you wrote it.
**Remove filter**, or saving it empty, goes back to the threshold.

### What the account needs

Profiling needs `dbAdmin` on the database (or `dbAdminAnyDatabase`). The
`local` database cannot be profiled. tinymongo stores have no profiler, so
the menu entry is not shown.
