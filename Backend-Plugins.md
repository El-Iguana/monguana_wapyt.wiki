A **backend** is what a connection points at. MongoDB and tinymongo are
built in; a **plugin** is an ordinary Python package that adds another. Install
it where Monguana runs and restart, and **New connection → Connects to** offers
it.

The full guide, with the protocol in detail, is
[docs/BACKEND_PLUGINS.md](https://github.com/El-Iguana/monguana_wapyt/blob/main/docs/BACKEND_PLUGINS.md).
A complete working plugin is in
[examples/monguana-sandbox-backend](https://github.com/El-Iguana/monguana_wapyt/tree/main/examples/monguana-sandbox-backend):
throwaway in-memory databases, on tinymongo's memory engine.

## Installing a plugin

| Install | How |
|---|---|
| Container | `MONGUANA_EXTRA_PACKAGES=<package>` in `.env`, then `docker compose up -d --build` |
| From source | `uv pip install <package>` |
| Windows installer | Not supported |

Then check it loaded:

```sh
python manage.py backends       # in the container: docker compose exec monguana python manage.py backends
```

It lists every backend, where it came from and what it supports, and any
plugin that was **left out** and why. It exits with status 1 if one was.

> A plugin runs inside the Monguana server, with access to every saved
> connection's credentials. Install only what you trust.

## Writing one

Declare the entry point:

```toml
[project.entry-points."monguana.backends"]
sandbox = "monguana_sandbox_backend:SandboxBackend"
```

and provide an object with:

| Member | Purpose |
|---|---|
| `name`, `label` | Stored identifier (unique; not `mongodb` or `tinymongo`) and display name |
| `capabilities` | Which optional features it has (below) |
| `fields()` | The connection editor's fields; their values arrive as the profile's `options` |
| `public_options(options)` | What the editor may show again. Never secrets |
| `validate(profile)` | `{field: message}` for bad values |
| `connect_options(profile)` | Everything that decides the connection; changes rebuild the client |
| `open(options)` | A PyMongo-shaped client. Must not block |
| `test(options)` | The Test button: `{"ok": True, "version": …, "ms": …}` or `{"ok": False, "error": …}` |
| `create_collection(database, name)` | Optional, when the client has no `create_collection` |

## Capabilities

Declare only what the client really does. Without one, Monguana falls back or
hides the feature:

| Capability | Without it |
|---|---|
| `authorized_listing` | Plain `list_databases()` |
| `collection_types` | Collections by name only |
| `create_collection` | No Create database / collection |
| `capped` | No capped collections |
| `rename` | No Rename |
| `stats` | Statistics show a count only |
| `sample` | Field sampling reads the first documents |
| `explain` | No Explain |
| `time_limits` | No server-side query time limits |
| `collmod` | Index changes rebuild; no hidden indexes |
| `ttl_indexes` | No TTL field |
| `raw_bson` | Dump/restore/copy decode and encode documents |
| `bulk_write` | Merge replaces one document at a time |
| `hello` | No replica-set status |

A plugin that fails to import, lacks a member, takes a used name or declares
an unknown capability is left out and reported; the others still load.
