A **connection** is a saved profile that points at something Monguana can
open: a **MongoDB** server, a **tinymongo** store, or a backend a
[plugin](Backend-Plugins) adds. Each account has its own connections; nobody
else sees them.

**New connection** in the toolbar opens the editor. Its **Connects to**
dropdown chooses the kind (it appears when more than one is available);
the fields below it change to match. **Test connection** tries the values
before you save them.

Both kinds share two fields: **Folder** groups connections in the sidebar,
and **Notes** is free text shown in the tooltip.

## MongoDB

| Field | Meaning |
|---|---|
| Host, Port | The server. Default `localhost:27017`. |
| Username, Password | Leave empty for a server without authentication. |
| Auth database | Where the user is defined, usually `admin`. |
| Default database | Shown when your user may not list databases. |
| TLS | Connect with TLS. |
| Direct connection | Talk to this one host, not its replica set (on by default). |
| Connection string | A full `mongodb://` or `mongodb+srv://` string (Atlas, replica sets). When set, it replaces every field above. |

Passwords and connection strings are encrypted at rest and never sent back to
the browser. Editing a connection shows *(stored)*: leave the field empty to
keep it, or type a single space in **Connection string** to clear it.

A password with `@`, `:` or `/` in it works as typed; there is no need to
percent-encode it.

### MongoDB from inside a container

Inside a container, "this computer" is not `localhost`. Which host to use:

| Where MongoDB runs | Host |
|---|---|
| The bundled one (`--profile mongo`) | `mongo` |
| This computer, Docker Desktop (Windows, macOS) | `host.docker.internal` |
| This computer, Podman (Windows, macOS) | `host.containers.internal` |
| This computer, **Linux** | Start Monguana with `compose.host-network.yaml` and use `127.0.0.1` (a MongoDB bound to `127.0.0.1` refuses the container's network otherwise) |
| Another container | Its name, after `docker network connect monguana_default <container>` |
| Another machine, Atlas | Its host name, or the `mongodb+srv://` string |

To see whether the container can reach a host and port at all:

```sh
docker compose exec monguana python manage.py probe host.docker.internal 27017
```

It answers *reachable*, *does not resolve*, or *not reachable* with the reason.
The Windows installer runs Monguana directly, so none of this applies there.

## tinymongo

A store is a folder of files, one database per file. Choose **Connects to:
tinymongo**, then:

| Field | Meaning |
|---|---|
| Storage engine | SQLite, JSON, and DuckDB/Parquet when installed |
| Store folder | A folder inside the tinymongo root, relative to it; blank is the root itself. It must exist. |

The **tinymongo root** is set by whoever installed Monguana, and connections
can only open folders inside it. More in [tinymongo Stores](tinymongo-Stores).

## In the sidebar

A MongoDB connection has a server icon; a tinymongo connection a folder icon.
Expanding one connects; right-click offers **Connect / refresh**, **Create
database…**, **Restore dump…**, **Disconnect**, **Edit connection…**,
**Duplicate** and **Delete connection**, and **Show / hide system
collections** for MongoDB's `system.*` collections, which are hidden by default.

Menus only offer what the connection's backend can do: a tinymongo collection
has no **Rename**, for example. See
[tinymongo Stores](tinymongo-Stores#what-is-different).

Connections close after 15 minutes unused and reopen on the next click. An
edited connection takes effect on the next action.
