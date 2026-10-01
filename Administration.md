## Accounts

The first account is created on the first start: `MONGUANA_ADMIN_USER`
(default `admin`) with `MONGUANA_ADMIN_PASS`, or `change_me` when that is
unset. Monguana asks for a new password on every load until it is changed.

Administrators manage accounts from **Users** in the toolbar: create them,
reset their passwords, make or unmake administrators, and delete them. A
password someone did not choose themselves (a new account, or one an
administrator reset) is flagged the same way until its owner changes it.
Everyone changes their own password from **Password**.

Each account's connections are its own. Deleting an account deletes its
connections and closes them.

## manage.py

The command-line admin tool. In the container, prefix
`docker compose exec monguana` (add `-it` for the prompts):

| Command | Does |
|---|---|
| `python manage.py health` | Exits 0 when the app answers |
| `python manage.py probe HOST PORT` | Whether this machine (or container) can reach a host and port |
| `python manage.py users` | Lists accounts |
| `python manage.py reset-password NAME` | Sets a password (prompts twice); `--create` makes a new administrator, `--password-stdin` reads it from standard input |
| `python manage.py backends` | Lists backends, plugins and plugin load errors |

On Windows, **Reset Monguana password** in the Start menu runs
`reset-password`.

## Settings

Set in `.env` for the container, or the environment:

| Variable | Default | Meaning |
|---|---|---|
| `MONGUANA_ADMIN_USER` / `MONGUANA_ADMIN_PASS` | `admin` / `change_me` | The first account, created when there are none |
| `MONGUANA_PORT` | `8766` | Port on the host (compose) |
| `MONGUANA_CANONICAL_ORIGIN` | `http://127.0.0.1:<port>` | The one address the app is reached at |
| `MONGUANA_ALLOWED_HOSTS` | `127.0.0.1` | Host names accepted, comma-separated |
| `MONGUANA_SECRET_KEY` | generated | Fernet key for stored passwords; back it up |
| `MONGUANA_SESSION_SECRET` | generated | Cookie signing secret |
| `MONGUANA_MAX_RESTORE_BYTES` | 1 GiB | Largest dump ZIP accepted |
| `MONGUANA_TINYMONGO_ROOT` | container `/tinymongo`; unset from source | Folder tinymongo connections may open |
| `MONGUANA_EXTRA_PACKAGES` | — | Packages built into the image: tinymongo engines, plugins |
| `MONGUANA_UPDATE_CHECK` | `on` | `off` stops the server asking GitHub whether a newer release is out (toolbar badge, About) |
| `MONGUANA_DATA_DIR` | container `/data`, source `./data` | Database and keys. **Do not set it in `.env`** for the container: it would move the data out of the volume |

## Backups

Everything is in the data volume (`monguana-data`), or
`%LOCALAPPDATA%\Monguana` on Windows: the SQLite database with accounts,
connections and layouts, and **`secret.key`**, which encrypts the stored
MongoDB passwords. **Without `secret.key` those passwords cannot be read**, so
always keep it with the database.

Commands for Podman (`podman volume export`) and Docker (a throwaway `tar`
container) are in
[INSTALL.md §6](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md#6-everyday-tasks).
tinymongo stores live in their own volume (`monguana-tinymongo`) or folder;
back them up as files.

## Reaching it from other machines

Monguana refuses to serve sign-ins over plain HTTP anywhere but `127.0.0.1`,
because it holds credentials for your databases. Put an HTTPS reverse proxy in
front and tell Monguana its public address:

```sh
# .env
MONGUANA_CANONICAL_ORIGIN=https://mongo.example.com
MONGUANA_ALLOWED_HOSTS=mongo.example.com
```

```
# Caddyfile
mongo.example.com {
    reverse_proxy 127.0.0.1:8766
}
```

Keep the published port on `127.0.0.1` so only the proxy reaches Monguana. Any
proxy that sends `X-Forwarded-Proto: https` works (nginx, Traefik, a cloud load
balancer).

## Updating

See [Installing → Updating](Installing#updating) for every kind of install. In
short: `git pull && docker compose up -d --build` for the container, or the new
`setup.exe` over the old one on Windows. Data survives either way.

## About and release notices

**About** (toolbar) shows the version, the license, and links to this wiki,
the source, the releases and the issue tracker.

From 2.2.0 the server asks GitHub's releases API whether a newer version is
out: one request every 6 hours shared by all users (30 minutes after a
failure), sending nothing but the request and a `Monguana/<version>`
User-Agent. When there is one, everyone sees an **Update x.y.z** badge in the
toolbar, and About links to it. Set `MONGUANA_UPDATE_CHECK=off` on a server
that must not call out. About then says checks are off and links to the
releases page.
