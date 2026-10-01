Monguana runs in three ways. The step-by-step instructions for each are in
[INSTALL.md](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md);
this page helps you choose and covers the essentials.

| Way | For | Needs |
|---|---|---|
| **Container** (compose) | Most people, any OS | Docker or Podman |
| **Windows installer** | One Windows computer, no Docker | Windows 10/11, 64-bit |
| **From source** | Working on Monguana | Python 3.13+, uv, the wapyt checkout |

## Container

```sh
git clone https://github.com/El-Iguana/monguana_wapyt.git
cd monguana_wapyt
cp .env.example .env              # set MONGUANA_ADMIN_PASS
docker compose up -d --build      # or: podman compose up -d --build
```

Open **<http://127.0.0.1:8766/monguana>** and sign in as `admin`.

- **Use `127.0.0.1`, not `localhost`.** Monguana only serves sign-ins over plain
  HTTP on a literal loopback address; `localhost` answers
  *400 Invalid host header*.
- The first build takes 3–10 minutes and about 1.5 GB of disk.
- Add `--profile mongo` to also start a MongoDB to try it with (host `mongo`,
  port `27017`, user `root`).
- On Linux, a MongoDB listening only on this computer's `127.0.0.1` is not
  reachable from the container's network; use
  `docker compose -f compose.host-network.yaml up -d --build` instead. See
  [Connections](Connections#mongodb-from-inside-a-container).

Your accounts, connections and layouts live in the `monguana-data` volume and
survive updates: see [Updating](#updating).

### Optional packages

tinymongo's DuckDB and Parquet engines, and [backend plugins](Backend-Plugins),
are built into the image when listed in `.env`:

```sh
MONGUANA_EXTRA_PACKAGES=tinymongo[duckdb] tinymongo[parquet]
```

Rebuild after changing it.

## Windows installer

`Monguana-<version>-setup.exe` from the
[releases](https://github.com/El-Iguana/monguana_wapyt/releases): no
administrator rights, no container engine, no certificate. It runs Monguana in
the background on `127.0.0.1` for you alone, with a tray icon, and opens your
browser. The first sign-in is `admin` / `change_me`, and Monguana asks you to
change it.

- The installer is not code-signed yet: SmartScreen needs **More info → Run
  anyway**.
- Data (accounts, connections, keys, logs) is in `%LOCALAPPDATA%\Monguana`;
  tinymongo stores go in `%LOCALAPPDATA%\Monguana\tinymongo`.
- MongoDB is not included. One on the same computer is simply `127.0.0.1`,
  port `27017`.
- tinymongo has SQLite and JSON only here, and plugins are not supported.
- To update, run the new installer over the old one: see [Updating](#updating).

Details: [INSTALL.md §11](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md#11-windows-without-docker-native-installer).

## From source

Needs the wapyt checkout next to this one, at `../wa_pytincture_widgetset`:

```sh
cp .env.example .env
uv sync                                                 # add --extra duckdb --extra parquet for those engines
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode # the wheel the browser installs
uv run python service.py                                # http://127.0.0.1:8766/monguana
```

tinymongo is off in a source run until `MONGUANA_TINYMONGO_ROOT` names a folder.
More in [Development](Development).

## Updating

From **2.2.0**, Monguana tells you when a newer release is out: an
**Update x.y.z** badge in the toolbar, and a link in **About**. The server
checks GitHub every 6 hours; `MONGUANA_UPDATE_CHECK=off` turns that off. On
earlier versions, watch the
[releases](https://github.com/El-Iguana/monguana_wapyt/releases) on GitHub
(**Watch → Custom → Releases**).

Every update keeps your accounts, connections, layouts and the key for stored
passwords. A [backup](Administration#backups) first lets you go back.

| Installed as | To update |
|---|---|
| Container, cloned with Git | `git pull`, then `docker compose up -d --build`, with the same compose file and `--profile` you started with |
| Container, from a ZIP | Unzip the new version into a new folder, copy your `.env` into it, and run `docker compose up -d --build` there. The container and volumes have fixed names, so it takes over the same data. |
| Windows installer | Run the new `setup.exe`. **Don't uninstall first.** It installs into the same folder and stops a running Monguana before replacing files. |
| From source | `git pull`, `uv sync`, rebuild the wapyt wheel if wapyt changed, restart |

The database is updated on the first start and only ever gains columns or
tables. Going back to an older version means restoring the backup.
**About** shows which version you're running.

Details: [INSTALL.md §12](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md#12-updating).

## Other machines

To reach Monguana from anywhere but the computer it runs on, put an HTTPS
reverse proxy in front: see [Administration](Administration#reaching-it-from-other-machines).
