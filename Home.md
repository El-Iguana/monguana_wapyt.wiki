**Monguana** is a self-hosted, browser-based MongoDB manager: a clean
alternative to Compass that runs in your browser and stays under your control.
It also opens **tinymongo** stores (MongoDB-style databases in SQLite, JSON,
DuckDB or Parquet files) and any backend a plugin adds.

![Monguana: a MongoDB server and a tinymongo store in the sidebar, and a filtered, sorted collection in a tab](https://raw.githubusercontent.com/El-Iguana/monguana_wapyt/main/docs/images/monguana.png)

Version 2 is a rewrite of the original Monguana onto
[pytincture](https://github.com/pytincture/pytincture) and the
[wapyt](https://github.com/WAwesome-AI/wa_pytincture_widgetset) widgetset: the
interface is Python running in your browser (Pyodide), and the server is a
pytincture backend-for-frontend.

## Start here

| I want to… | Read |
|---|---|
| Install it | [Installing](Installing) |
| Connect to a MongoDB server, or a tinymongo store | [Connections](Connections) |
| Browse, query and edit documents | [Querying and Editing](Querying-and-Editing) |
| Build aggregation pipelines | [Aggregation](Aggregation) |
| Manage indexes | [Indexes](Indexes) |
| Export, dump, restore, or copy between connections | [Export, Dump, Restore and Copy](Export-Dump-Restore-and-Copy) |
| Watch a server, find slow queries, kill one | [Dashboard and Profiler](Dashboard-and-Profiler) |
| Use databases without a MongoDB server | [tinymongo Stores](tinymongo-Stores) |
| Add another kind of backend | [Backend Plugins](Backend-Plugins) |
| Run it for other people, back it up, reset a password | [Administration](Administration) |
| Know what it protects and how | [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Work on Monguana itself | [Development](Development) |

## At a glance

- **Connections** per user: host and credentials, or a full `mongodb+srv://`
  string, tested before saving and encrypted at rest.
- **A sidebar tree** (server → database → collection) with right-click menus
  that fit what you clicked, and only offer what that connection can do.
- **Collection tabs** with table, JSON and tree views, a code editor with
  completions in every query box, a visual query builder, and
  `find`/`aggregate`/update/delete modes that preview writes before they run.
- **Aggregation** as stage cards or raw text; read-only by design.
- **Indexes**: create, edit (with a plan shown first), hide, drop.
- **Export** JSON/CSV; **dump and restore** in `mongodump` layout; **copy** a
  database or collection between any two connections, as jobs with progress.
- **A dashboard** per server — status, throughput with sparklines, databases,
  running operations you can kill — and a **query profiler** per database
  that groups recorded queries by shape and flags collection scans.
- **Accounts**: several users, each with their own connections.
- **About** shows the version and links, and a toolbar badge says when a newer
  release is out (see [Updating](Installing#updating)).

Monguana is MIT-licensed. The repository's
[README](https://github.com/El-Iguana/monguana_wapyt#readme) and
[INSTALL.md](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md)
are the reference for installation details; this wiki is the guide to using it.
