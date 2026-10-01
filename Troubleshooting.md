**The page says `Invalid host header`.** You opened `localhost` or another
name. Use `http://127.0.0.1:8766/monguana` exactly, or set up a proxy
([Administration](Administration#reaching-it-from-other-machines)).

**`port is already allocated` / `address already in use`.** Something else
uses 8766. Set `MONGUANA_PORT` to a free port in `.env` and run
`docker compose up -d` again. On Windows the installer picks the next free
port by itself.

**A connection times out or is refused.** Run
`docker compose exec monguana python manage.py probe HOST PORT`. *Refused* on
Linux usually means MongoDB listens on `127.0.0.1` only; start Monguana with
`compose.host-network.yaml` and use host `127.0.0.1`
([Connections](Connections#mongodb-from-inside-a-container)).

**`docker compose ps` shows `unhealthy`.** `docker compose logs monguana`;
the last lines usually name the problem.

**Stored passwords stopped working after moving Monguana.** The data
volume's `secret.key` encrypts them; restoring the database without it loses
them. Move the whole volume, or re-enter the passwords.

**Forgot the admin password.**
`docker compose exec -it monguana python manage.py reset-password admin`, or
**Reset Monguana password** in the Windows Start menu.

**No tinymongo in *Connects to*.** The tinymongo root is not set
(`MONGUANA_TINYMONGO_ROOT`); `python manage.py backends` says so. The
container and the Windows installer set it; a source run does not.

**No DuckDB or Parquet engine.** Their packages are not installed:
`MONGUANA_EXTRA_PACKAGES=tinymongo[duckdb] tinymongo[parquet]` in `.env`, then
rebuild.

**"That folder does not exist under the tinymongo root".** Store folders are
relative to the root and must exist; create it first (in the container, inside
the `monguana-tinymongo` volume or your mounted folder).

**A plugin does not appear.** `python manage.py backends` lists plugins that
were left out and why.

**A menu entry or button is missing.** Monguana only offers what the
connection's backend can do; tinymongo has no Explain or Rename, for example.
See [tinymongo Stores](tinymongo-Stores#what-is-different).

**Windows: Monguana does not start.** The reason is in
`%LOCALAPPDATA%\Monguana\logs\server.log` (tray → Show log folder).

**The build fails downloading something.** The build needs github.com,
pypi.org and deb.debian.org; behind a proxy, configure it for your container
engine.

Still stuck? More in
[INSTALL.md §9](https://github.com/El-Iguana/monguana_wapyt/blob/main/INSTALL.md#9-troubleshooting),
or open an [issue](https://github.com/El-Iguana/monguana_wapyt/issues).

**The dashboard says "No server status", or lists no operations.** The
connection's MongoDB account lacks `clusterMonitor` (server status) or
`inprog` (other users' operations). See
[Dashboard and Profiler](Dashboard-and-Profiler#what-the-account-needs).

**The profiler says "not authorized".** Profiling needs `dbAdmin` on that
database. The `local` database cannot be profiled at all.

**The profiler is on but records nothing.** At **Slow only**, nothing was
slower than the threshold — or a profile filter is set and matched nothing
(the button reads **Filtered**). Try **All** briefly.
