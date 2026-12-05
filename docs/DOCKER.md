# PostgreSQL in Docker

`docker-compose.yml` at the repository root runs PostgreSQL 16 with pgvector (`pgvector/pgvector:0.8.7-pg16-bookworm`) for cerebrollm. It replaces the PostgreSQL parts of the Quick start (steps 2 and 3 of the README); Python 3.12, Ollama and the models (step 4) are still needed.

## Steps

1. Install Docker Engine 28.0.0 or newer, with Compose v2. Older Engine releases can expose a port published on `127.0.0.1` to hosts on your network segment, so the loopback binding only holds from 28.0.0 (Docker Desktop includes an Engine; its version shows in the same command). Check: `docker version --format '{{.Server.Version}}'` prints 28.0.0 or higher, and `docker compose version` prints a version.
2. From the clone, choose a database password and start the database:

   ```
   export CEREBROLLM_PG_PASSWORD="choose-a-password"
   docker compose up -d --wait
   ```

   Check: `docker compose ps` lists `db` as `healthy`, and `docker compose port db 5432` prints `127.0.0.1:54329` (if it prints any other published address, such as `0.0.0.0`, a LAN address or a different port, run `docker compose down` and keep the database stopped until the effective mapping is `127.0.0.1:54329:5432` again, in `docker-compose.yml` and in any override file; then run `docker compose up -d --wait` and repeat the check. If it prints `:0` or nothing, which means nothing was published, run `docker compose down` and `docker compose up -d --wait`, and check again. Do not use the database until the check prints `127.0.0.1:54329`). Add the `export` line to your shell profile: cerebrollm reads the password from that variable and never from a file.
3. Create the Python environment, as `engine/setup/user.sh` does. On Ubuntu 24.04 install the venv package first (`sudo apt-get install -y python3.12-venv`; `engine/setup/root-ubuntu.sh` does this together with the host PostgreSQL, which you do not need here). Then run `python3.12 -m venv ~/.cerebrollm/venv && ~/.cerebrollm/venv/bin/pip install -r engine/requirements.txt`. Check: `(cd engine && ~/.cerebrollm/venv/bin/python -c "import cerebrollm")` prints nothing; the parentheses keep your shell in the clone.
4. Pull the models (README step 4). Check: `ollama list` shows both.
5. Put your Markdown files in place and copy the configuration with your rule (README, "First ask", steps 1 and 2); a full index stops with `refusing to index: the corpus scan found no files` when no file matches a rule. In that copy, replace the line `socket_dir = ...` under `[postgres]` with the two lines below, and give the Docker database its own state folder by changing `state_dir`:

   ```
   host = "127.0.0.1"
   password_env = "CEREBROLLM_PG_PASSWORD"
   ```

   ```
   state_dir = "~/.cerebrollm-docker"
   ```

   `port = 54329` already matches the published port. Check, from the clone: the last line of `engine/bin/cerebrollm --config ~/cerebrollm.toml status` is `postgres connection: tcp 127.0.0.1:54329  user cerebrollm  password from $CEREBROLLM_PG_PASSWORD`.
6. Once step 5 is complete, build the index with a full run: `engine/bin/cerebrollm --config ~/cerebrollm.toml index`. Check: `engine/bin/cerebrollm --config ~/cerebrollm.toml status` shows a row for the tier of your rule (`T2` for the rule in the README) with a chunk count above 0.

## Things to know

- The container publishes `127.0.0.1:54329`. Do not change the mapping to `54329:5432`: that exposes the database to your network, and the connection is not encrypted. The database also needs the password you set, because the compose file refuses to start without it.
- The compose file names its project `cerebrollm` and its volume `cerebrollm-pgdata`, so every clone of this repository on the machine shares one project and one volume. A second clone's `docker compose up` reuses the existing database and the password stored in it, whatever `CEREBROLLM_PG_PASSWORD` says in that shell.
- If Compose runs from Windows and `cerebrollm` runs from WSL, set the same `CEREBROLLM_PG_PASSWORD` in both shells: a variable set in one does not reach the other. The recorded run set it in both from one value.
- Never run plain `docker compose config` with the real password exported: it prints the interpolated `POSTGRES_PASSWORD`. To validate the file use `docker compose config --quiet`, which prints nothing on success.
- PostgreSQL stores the password when it first creates the volume. Changing `CEREBROLLM_PG_PASSWORD` later does not change it; `docker compose down -v` deletes the volume (and the index in it), after which the next `up` uses the new value.
- `docker compose down` stops the database and keeps the data. The index can always be rebuilt from your files with `cerebrollm index`.
- The state folder (`state_dir`) holds `docstore.json`, the hashes of what one database contains, and `state.json`, which records that database's identity. `index --changed` uses them to skip unchanged files, so each database needs its own state folder. When `docstore.json` exists in the state folder, `index --changed` refuses with a message in three cases: the state folder was written for another database (`state.json` records a different identity); `state.json` records an identity and this database's identity cannot be read (the role lacks permission to run `pg_control_system()`); or the database is empty. Run a full `cerebrollm index`, which rebuilds the table and replaces `docstore.json` in that folder.
- A full index builds a new table next to the live one, creates its indexes, then swaps the two and drops the old one. The role in `[postgres] user` therefore needs to create tables and indexes in the schema its connection uses, to own (or be allowed to drop and rename) the live table, and, on a database without the `vector` extension, to create it (a superuser in practice). The Docker image's `cerebrollm` user has all of this and can read its identity, so the unreadable-identity refusal does not arise there; the other two refusals still can, for example when the Docker database is given the state folder of another database. If you use another role that lacks the function, either give the role what the rebuild needs and run a full `cerebrollm index`, or restore access and retry: as a superuser run `grant execute on function pg_control_system() to <role>;`, then connect to the intended database as that role, the one in `[postgres] user` (not as the superuser, which can always read it), and run `select system_identifier::text || '/' || current_database() from pg_control_system();`. The query must succeed and its output must equal `database_identity` in `state.json` (in your `state_dir`). Then run `index --changed` again with the same configuration, for example `engine/bin/cerebrollm --config ~/cerebrollm.toml index --changed`. With a `docstore.json` in the state folder, `index --changed` proceeds only when all of these hold: if `state.json` records an identity, this connection can read the live identity, and the two are equal; and the live table has at least one row. If the identities differ, the state folder belongs to another database; if the table is empty, the index is gone; in both cases run a full index. Without a `docstore.json`, `--changed` makes none of these checks.
- A full index also needs the corpus scan to find at least one file (otherwise it stops with `refusing to index`), and it swaps the new table in only when that table has rows and at least half as many rows as the live one. Otherwise it refuses, leaves the live table and `docstore.json` unchanged, keeps the new table `<table>_next` and prints the command that drops it.
- To go back to the socket database: in your configuration remove `host` and `password_env`, restore the `socket_dir` line and the original `state_dir`. The socket index and its state folder were not touched, because the Docker setup used its own `state_dir`. If you pointed the Docker database at the old `state_dir` instead, the next full index replaced its `docstore.json`: run a full `cerebrollm index` against the socket database to match it again.
- The engine creates the `vector` extension on first use. This works because the image's `POSTGRES_USER` (`cerebrollm`) is a superuser.
- Port 54329 is the engine's default. If another service uses it, change both the left side of `ports` in `docker-compose.yml` and `port` in your configuration.
- `[postgres] host` must be the IP address `127.0.0.1` or `::1`; `localhost` is accepted and read as `127.0.0.1`, so no name lookup decides where the connection goes. `port` is an integer from 1 to 65535. Any other host is refused when the configuration loads: remote databases are not supported in this release, because the connection has no `sslmode` setting and is unencrypted. The client connects to exactly that address (libpq `hostaddr`), so `PGHOSTADDR`, `PGHOST` and `PGPORT` in your environment cannot redirect it. A TCP connection that accepts and then stalls fails after 10 seconds.

## What was tested

- Unit tests (`engine/tests/test_postgres_tcp.py`) cover the configuration rules, the URL (a password with `@`, `:`, `/` and `#` is encoded), the `status` line and the MCP down message.
- The same test file starts its own throw-away PostgreSQL cluster that listens on 127.0.0.1 with password authentication, connects with `password_env`, writes a row through the vector store, runs a query through the async driver, and checks that a wrong password is refused. With `PGHOSTADDR`, `PGHOST` and `PGPORT` pointing elsewhere, every TCP path still reaches the configured server. A listener that accepts and never answers makes each driver reach its own timeout. `index --changed` refusals are tested with fakes and against an empty database. A manual run of `index`, `status`, `search` and `verify` against such a cluster also passed.
- `docker compose config --quiet` accepts the file with a dummy password and fails with a named message when the variable is unset (run with a dummy value, never the real password).
- These tests are client coverage against a stand-in cluster, not a run of this guide.
- The guide's database part and steps 5 and 6 were run on commit d47da1e, on Docker Desktop for Windows with `cerebrollm` from WSL: once under another project name (`-p`) on a new volume, and once with the plain `docker compose up -d --wait` on a volume an earlier run had left, where only `status` was run. [docs/evidence/docker-run-2026-12-05.md](evidence/docker-run-2026-12-05.md) is the record. Not run: steps 3 and 4 (existing environment and models), a plain `up` on a fresh volume, a clean machine, Docker Engine on Linux without Docker Desktop, and `docker compose down -v` with a new password.
