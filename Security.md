Monguana holds the credentials of your databases, so it is built to keep
them in.

## Credentials

- Every account's connections are its own; there is no way to read another
  account's.
- Passwords, connection strings and backend settings are encrypted at rest
  (Fernet, key in `secret.key`) and **never sent back to the browser**; the
  editor only knows that one is stored.
- Account passwords are hashed with bcrypt.

## Network

- Sign-ins are served over plain HTTP only on a literal loopback address
  (`127.0.0.1`). Anything else needs HTTPS in front; see
  [Administration](Administration#reaching-it-from-other-machines).
- The container publishes its port on `127.0.0.1` only, and runs as an
  unprivileged user.
- Requests are checked against the one configured origin and host names.

## Queries

- Server-side JavaScript (`$where`, `$function`, `$accumulator`) is refused
  anywhere in a query or pipeline, including inside arrays, `$or`, `$lookup`
  and `$facet`.
- Pipelines are read-only: `$out` and `$merge` are refused at any depth.
- Queries have a server-side time limit (30 s; counts 5 s) on MongoDB.
- Writes in query mode show what they match and wait for confirmation; an
  empty delete filter needs an extra one.

## tinymongo and plugins

- tinymongo connections can only open folders inside the administrator's
  tinymongo root, re-checked on every use; `..`, absolute paths and symlinks
  out of it are refused. The editor does not reveal the root's location.
- [Backend plugins](Backend-Plugins) run inside the server with full access,
  like any installed package. Install only what you trust.

## Recommendations

- Do not expose Monguana without TLS in front.
- Change the first account's password (Monguana insists).
- Back up `secret.key` with the database, and keep both private.
- Give Monguana's MongoDB users only the privileges you need in the UI.
