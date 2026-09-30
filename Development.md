Monguana 2 is Python on both sides:
[pytincture](https://github.com/pytincture/pytincture) serves the app, runs
the interface in the browser under Pyodide, and exposes server classes to it
as **BFF** (backend-for-frontend) calls; the widgets come from
[wapyt](https://github.com/WAwesome-AI/wa_pytincture_widgetset). The
repository's `CLAUDE.md` is the detailed design record, including every trap
found along the way.

## Layout

```
service.py            ASGI entry point: configuration, hooks, routes
manage.py             the admin CLI
appcode/              pytincture's modules path
  monguana.py         the browser UI (Pyodide)
  services/
    connection_service.py, mongo_service.py, job_service.py, user_service.py, ui_state_service.py
                      BFF classes: what the browser calls
    mongo_pool.py     the client pool (a plain module, not a BFF)
    backends/         the backend registry, MongoDB, tinymongo; plugins load here
    transfer.py       plain routes for bytes: export, dump, restore; the copy engine
    jobs.py           background jobs with progress
    mql.py            the query parser (mongo shell syntax, Extended JSON) and safety checks
    docfmt.py, querybuilder.py, pipeline_text.py   shared by server and browser
  vendor/codemirror/  the editor bundle (built, committed)
docs/                 BACKEND_PLUGINS.md
examples/             a working backend plugin
tests/                unit tests; test_live.py against MongoDB; smoke/ for the browser
tools/windows/        the native Windows installer
```

## Running from source

Needs Python 3.13+, [uv](https://docs.astral.sh/uv/) and wapyt checked out
next to this repository:

```sh
uv sync
../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode   # after any wapyt asset change
uv run python service.py                                  # http://127.0.0.1:8766/monguana
```

## Tests

```sh
uv run --group dev pytest -q                                  # unit tests, incl. tinymongo on every engine installed
MONGUANA_TEST_MONGO='127.0.0.1:27018:root:secret' \
  uv run --group dev pytest tests/test_live.py                # against a real MongoDB
uv run python tests/smoke/seed_shop.py                        # the sample data
MONGUANA_PASS=… python3 tests/smoke/ui_smoke.py               # the UI in Chromium (Playwright)
```

A throwaway MongoDB for the live and smoke tests:

```sh
podman run -d --name monguana-mongotest -p 127.0.0.1:27018:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=root -e MONGO_INITDB_ROOT_PASSWORD=secret \
  docker.io/library/mongo:7
```

`uv sync --extra duckdb --extra parquet` makes the tinymongo tests cover
those engines too.

## Things that bite

- **A BFF module is re-executed on every call.** Anything that must persist
  (the pool, the backend registry, jobs) lives in a plain module, imported
  inside functions. A test fails on module-level state in a BFF module.
- **Imports in `services/` are absolute** (`from services.x import …`).
- **wapyt is installed non-editable**, or the app starts with no widgets;
  `uv sync --reinstall-package wapyt` after changing its Python.
- **Use `127.0.0.1`**, never `localhost`.
- **A server feature another backend might lack needs a capability**; see
  [Backend Plugins](Backend-Plugins#capabilities).

## Contributing

Work on a branch and open a pull request against `main`. The `windows`
workflow builds and tests the installer on every pull request. The
[roadmap](https://github.com/El-Iguana/monguana_wapyt/blob/main/ROADMAP.md)
records what each phase did and what is next.
