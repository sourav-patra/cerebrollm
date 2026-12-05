# Docker quick-start run, 2026-12-05

One run of the database part of the [Docker guide](../DOCKER.md) on commit `ab974c8` of this branch, exported into a fresh folder. This page is the record of that run, from the operator's log, with machine paths, user names and the password removed. It is not a run of the whole guide: see "Not run" at the end.

Setup: Windows 11 with Docker Desktop (Engine 29.9.2, Compose v5.6.1). `docker compose` ran from Windows. The `cerebrollm` commands ran from WSL Ubuntu 24.04 in an existing Python virtual environment, with Ollama and `qwen3-embedding:0.6b` already installed. The configuration file was prepared beforehand: TCP settings as in step 5 of the guide and 20 rules (the guide's example has one). `CEREBROLLM_PG_PASSWORD` was set in both shells from one value: both read the password from the same file.

## 1. Validate the file

```
docker compose config --quiet                # with a dummy password exported: no output, exit 0
docker compose config --quiet                # with the variable unset: exit 1
```

The unset case printed:

```
error while interpolating services.db.environment.POSTGRES_PASSWORD: required variable CEREBROLLM_PG_PASSWORD is missing a value: export CEREBROLLM_PG_PASSWORD first, it becomes the database password
```

## 2. Start the database

The compose file says `name: cerebrollm`, so a plain `docker compose up -d --wait` reused the project and the volume (`cerebrollm_cerebrollm-pgdata`) that an earlier run on this machine had left. That container was stopped (its data kept) and the run was repeated under another project name, so that it used a new volume:

```
docker compose -p cl-ab974c8 up -d --wait
```

- First attempt: exit 1. Port 54329 was still held by the stopped project's container, because `docker compose stop` had not stopped it. That container was stopped with `docker stop`, and the command was run again.
- Second attempt: exit 0, `docker compose ps` showed `db` as `Up 11 seconds (healthy)`. The volume was `cl-ab974c8_cerebrollm-pgdata`.

## 3. Port check

```
docker compose -p cl-ab974c8 port db 5432
```

It printed `:0`: the container was healthy but `127.0.0.1:54329` was not published (the container's published ports were empty). The cause was not determined. The earlier container had exited 23 seconds before, but the log does not show that this was the reason. The container was recreated once:

```
docker compose -p cl-ab974c8 down
docker compose -p cl-ab974c8 up -d --wait
docker compose -p cl-ab974c8 port db 5432
```

Result: `db` healthy after 6 seconds, and the check printed `127.0.0.1:54329`.

## 4. The cerebrollm commands

Run from the clone, in WSL, with `--config` pointing at the prepared file:

```
engine/bin/cerebrollm --config ~/cerebrollm.toml status
```

Last line: `postgres connection: tcp 127.0.0.1:54329  user cerebrollm  password from $CEREBROLLM_PG_PASSWORD`

```
engine/bin/cerebrollm --config ~/cerebrollm.toml index
```

Exit 0. The corpus was one Markdown note, `notes/shared/note.md`, which holds the heading "# Release notes" and the line "The lighthouse keeper logs the weather at dawn every day.", under one rule. `status` afterwards:

```
tier status      documents  chunks
T2   current             1       1
files seen 1  matched no tier rule 0  duplicate paths collapsed 0
last index: 2026-12-05T11:41:59+0000  mode=full  duration=6.1s  chunks embedded=1
embedding model: qwen3-embedding:0.6b  digest: ac6da0dfba84a81fdbfbaf330198c33cd77c4cdfc53e8bc50eb581914a15621d  num_ctx: 8192
```

```
engine/bin/cerebrollm --config ~/cerebrollm.toml search "lighthouse weather"
#1 score=0.0385 T2 current shared/note.md L1-3@file shared | Release notes sha=9056401b66b9

engine/bin/cerebrollm --config ~/cerebrollm.toml verify shared/note.md "The lighthouse keeper logs the weather at dawn every day."
OK  shared/note.md@file sha256 9056401b66b9

engine/bin/cerebrollm --config ~/cerebrollm.toml index --changed
```

`index --changed` exited 0.

## 5. Wrong password

With `CEREBROLLM_PG_PASSWORD=wrong` set for the command, `status` exited 1. It printed a Python traceback that ends with:

```
psycopg2.OperationalError: connection to server at "127.0.0.1", port 54329 failed: FATAL:  password authentication failed for user "cerebrollm"
```

## Not run

- Step 3 of the guide (creating the Python environment): an existing environment was used, so its check was not run.
- Step 4 (pulling the models): the models were already present.
- A clean machine, Docker Engine on Linux without Docker Desktop, and `docker compose down -v` followed by a new password.
