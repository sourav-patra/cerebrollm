# Docker quick-start run, 2026-12-05

This page records two runs of the database part of the [Docker guide](../DOCKER.md) on 2026-12-05. Both used commit `d47da1e`, an ancestor of the head of this branch, exported with `git archive` into a fresh folder. Each run has a PowerShell transcript (`docker compose`) and a WSL transcript (`cerebrollm`), copied below as recorded.

What the transcripts show directly: Docker Engine 29.9.2, Compose v5.6.1, Ubuntu 24.04 (named in the WSL headers), the embedding model `qwen3-embedding:0.6b` (in the `status` output), and every command with its output.

Setup, as reported by the operator (not shown by the transcripts):

- Windows 11 with Docker Desktop.
- `docker compose` ran from Windows PowerShell; `cerebrollm` ran from WSL Ubuntu 24.04.
- An existing Python virtual environment, with Ollama and `qwen3-embedding:0.6b` already present.
- Both shells read the test password from one file.
- Run 2 reused the volume an earlier run had left under the project name `cerebrollm` (see ["Things to know"](../DOCKER.md#things-to-know)), with the password that volume was created with.

Exit codes: a command's `[exit N]` line follows its output, except for the `export` lines in the WSL transcripts, which are labels and have no exit code. When a command is piped to `tail -1` (`status | tail -1`, and the first wrong-password attempt), `[exit N]` is the exit status of `tail`, not of `cerebrollm`. The first wrong-password attempt shows the limit: blank output and exit 0, while the re-run without a pipe reports exit 1.

Edits to the transcripts: the byte-order mark was removed, Windows line endings became LF, spaces at the end of lines were removed from the PowerShell transcripts, and the blank line at the end of three transcripts was dropped. Nothing else was changed.

## Run 1: a new volume under another project name

Differences from the guide:

- `docker compose -p cl-run up -d --wait` in place of `docker compose up -d --wait`, so that the database used a new volume and not the one the earlier run left under the project name `cerebrollm`.
- `docker compose ps --format '{{.Service}} {{.Status}}'` in place of plain `docker compose ps`.
- The password was set with PowerShell `$env:CEREBROLLM_PG_PASSWORD = ...`, not with Bash `export`.
- Every `cerebrollm` command passed `--config ~/cerebrollm.toml`; `CEREBROLLM_CONFIG` was not exported (README "First ask", step 2).
- The connection line was read with `status | tail -1`, not from the last line of an unpiped `status`; the full unpiped `status` appears later in the same transcript.
- Checks beyond the guide's steps 5 and 6: `search`, `verify`, `index --changed`, and a wrong-password `status`. The wrong-password step was run three times, as the transcript explains.

### PowerShell side

```
# Transcript, Windows PowerShell side, tree d47da1e exported to a fresh folder, 2026-12-05T17:31:42.7702698+05:30

PS> docker version --format '{{.Server.Version}}'
29.9.2
[exit 0]

PS> docker compose version
Docker Compose version v5.6.1
[exit 0]

PS> $env:CEREBROLLM_PG_PASSWORD = "dummy"; docker compose config --quiet
[exit 0]

PS> (variable unset) docker compose config --quiet
error while interpolating services.db.environment.POSTGRES_PASSWORD: required variable CEREBROLLM_PG_PASSWORD is missing a value: export CEREBROLLM_PG_PASSWORD first, it becomes the database password
[exit 1]

PS> $env:CEREBROLLM_PG_PASSWORD = "<test password>"; docker compose -p cl-run up -d --wait
 Network cl-run_default Creating
 Volume cl-run_cerebrollm-pgdata Creating
 Network cl-run_default Creating
 Volume cl-run_cerebrollm-pgdata Creating
 Volume cl-run_cerebrollm-pgdata Created
 Volume cl-run_cerebrollm-pgdata Created
 Network cl-run_default Created
 Network cl-run_default Created
 Container cl-run-db-1 Creating
 Container cl-run-db-1 Created
 Container cl-run-db-1 Starting
 Container cl-run-db-1 Started
 Container cl-run-db-1 Waiting
 Container cl-run-db-1 Healthy
[exit 0]

PS> docker compose -p cl-run ps --format '{{.Service}} {{.Status}}'
db Up 6 seconds (healthy)
[exit 0]

PS> docker compose -p cl-run port db 5432
127.0.0.1:54329
[exit 0]
```

### WSL side

```
# Transcript, WSL Ubuntu 24.04 side (test user home), from the clone; 2026-12-05T12:02:15Z

$ mkdir -p ~/cerebrollm-corpus/notes && printf "# Release notes\n\nThe lighthouse keeper logs the weather at dawn every day.\n" > ~/cerebrollm-corpus/notes/note.md && ls ~/cerebrollm-corpus/notes
note.md
[exit 0]

$ cp engine/cerebrollm.toml ~/cerebrollm.toml && printf "\n[[rule]]\nroot = \"notes\"\nglob = \"notes/**/*.md\"\ntier = \"T2\"\nstatus = \"current\"\n" >> ~/cerebrollm.toml && tail -6 ~/cerebrollm.toml

[[rule]]
root = "notes"
glob = "notes/**/*.md"
tier = "T2"
status = "current"
[exit 0]

$ sed -i -e "s|^socket_dir = .*|host = \"127.0.0.1\"\npassword_env = \"CEREBROLLM_PG_PASSWORD\"|" -e "s|^state_dir = .*|state_dir = \"~/.cerebrollm-docker\"|" ~/cerebrollm.toml && grep -nE "^(host|password_env|port|state_dir) " ~/cerebrollm.toml
6:state_dir = "~/.cerebrollm-docker"
10:host = "127.0.0.1"
11:password_env = "CEREBROLLM_PG_PASSWORD"
12:port = 54329
[exit 0]

$ export CEREBROLLM_PG_PASSWORD="<the same test password as on the Windows side>"

$ engine/bin/cerebrollm --config ~/cerebrollm.toml status | tail -1
postgres connection: tcp 127.0.0.1:54329  user cerebrollm  password from $CEREBROLLM_PG_PASSWORD
[exit 0]

$ engine/bin/cerebrollm --config ~/cerebrollm.toml index
{
  "mode": "full",
  "duration_s": 3.3,
  "documents": 1,
  "chunks_embedded": 1,
  "chunks_located": 1,
  "chunks_per_min": 18,
  "skipped_rule": {},
  "skipped_secret": [],
  "no_rule": 0,
  "files_seen": 1,
  "duplicates_collapsed": 0
}
[exit 0]

$ engine/bin/cerebrollm --config ~/cerebrollm.toml status
cerebrollm status  domain=org  table=chunks
documents 1  chunks 1
tier status      documents  chunks
T2   current             1       1
indexed from never-index paths: 0
skipped by rule: 0  {}
skipped by secret scan: 0
files seen 1  matched no tier rule 0  duplicate paths collapsed 0
last index: 2026-12-05T12:02:21+0000  mode=full  duration=3.3s  chunks embedded=1
embedding model: qwen3-embedding:0.6b  digest: ac6da0dfba84a81fdbfbaf330198c33cd77c4cdfc53e8bc50eb581914a15621d  num_ctx: 8192
postgres connection: tcp 127.0.0.1:54329  user cerebrollm  password from $CEREBROLLM_PG_PASSWORD
[exit 0]

$ engine/bin/cerebrollm --config ~/cerebrollm.toml search "lighthouse weather"
#1 score=0.0385 T2 current notes/note.md L1-3@file notes | Release notes sha=9056401b66b9
# Release notes

The lighthouse keeper logs the weather at dawn every day.

[exit 0]

$ engine/bin/cerebrollm --config ~/cerebrollm.toml verify notes/note.md "The lighthouse keeper logs the weather at dawn every day."
OK  notes/note.md@file sha256 9056401b66b9
[exit 0]

$ engine/bin/cerebrollm --config ~/cerebrollm.toml index --changed
{
  "mode": "changed",
  "duration_s": 0.2,
  "documents": 1,
  "chunks_embedded": 0,
  "chunks_located": 0,
  "chunks_per_min": 0,
  "skipped_rule": {},
  "skipped_secret": [],
  "no_rule": 0,
  "files_seen": 1,
  "duplicates_collapsed": 0
}
[exit 0]

$ CEREBROLLM_PG_PASSWORD=wrong engine/bin/cerebrollm --config ~/cerebrollm.toml status 2>&1 | tail -1

[exit 0]


(re-run of the wrong-password step without a pipe, same database, same configuration)
$ CEREBROLLM_PG_PASSWORD=wrong engine/bin/cerebrollm --config ~/cerebrollm.toml status > out.txt 2>&1; echo "[exit $?]"; tail -1 out.txt
[exit 1]

(the last line of the output is blank; run again printing the last non-blank line)
$ CEREBROLLM_PG_PASSWORD=wrong engine/bin/cerebrollm --config ~/cerebrollm.toml status > out.txt 2>&1; echo "[exit $?]"; grep -v "^$" out.txt | tail -1
[exit 1]
psycopg2.OperationalError: connection to server at "127.0.0.1", port 54329 failed: FATAL:  password authentication failed for user "cerebrollm"
```

Note on the two re-runs that name `out.txt`: the displayed command is not the command that ran. Both re-runs came from one script file; its first version was overwritten by the second, so only the final version survives. The surviving script shows the final re-run redirecting to a temporary file outside the clone, printing `[exit $?]`, printing the last non-blank line with `grep -v "^$" | tail -1`, and removing the file afterwards. For the first re-run the operator states that it also redirected to a temporary file outside the clone, printed `[exit $?]` and removed the file afterwards, and that it printed the file's last line, which was blank; that version of the script is not available.

## Run 2: the plain startup on an existing volume

Differences from the guide: the machine already held the volume `cerebrollm_cerebrollm-pgdata` from an earlier run, so this run reused it. This is the case "a second clone's `docker compose up` reuses the existing database and the password stored in it" in "Things to know". The three Compose commands of guide step 2 (`docker compose up -d --wait`, `docker compose ps`, `docker compose port db 5432`) ran as written, without `-p`. The differences are that the password was set with PowerShell `$env:CEREBROLLM_PG_PASSWORD = ...` and not Bash `export`, and that it was the existing volume's password and not a newly chosen one. The same two substitutions apply to the WSL side: `--config ~/cerebrollm.toml` was passed and `CEREBROLLM_CONFIG` was not exported, and the connection line was read with `status | tail -1`; no unpiped `status` was run. Only the connection line of `status` was checked from WSL: no files or rule were prepared, and `index`, `search` and `verify` were not repeated. This run does not show a plain `up` on a fresh volume.

### PowerShell side

```
# Transcript, Windows PowerShell side, plain startup without -p, same exported tree d47da1e, 2026-12-05
# The machine already holds the volume cerebrollm_cerebrollm-pgdata from an earlier run; the password exported is the one that volume was created with.

PS> $env:CEREBROLLM_PG_PASSWORD = "<the password of the existing volume>"; docker compose up -d --wait
 Container cerebrollm-db-1 Recreate
 Container cerebrollm-db-1 Recreated
 Container cerebrollm-db-1 Starting
 Container cerebrollm-db-1 Started
 Container cerebrollm-db-1 Waiting
 Container cerebrollm-db-1 Healthy
[exit 0]

PS> docker compose ps
NAME              IMAGE                                   COMMAND                  SERVICE   CREATED         STATUS                   PORTS
cerebrollm-db-1   pgvector/pgvector:0.8.7-pg16-bookworm   "docker-entrypoint.s…"   db        8 seconds ago   Up 6 seconds (healthy)   127.0.0.1:54329->5432/tcp
[exit 0]

PS> docker compose port db 5432
127.0.0.1:54329
[exit 0]
```

### WSL side

```
# Transcript, WSL Ubuntu 24.04 side (test user home), status against the plainly started database; 2026-12-05

$ cp engine/cerebrollm.toml ~/cerebrollm.toml && sed -i -e "s|^socket_dir = .*|host = \"127.0.0.1\"\npassword_env = \"CEREBROLLM_PG_PASSWORD\"|" -e "s|^state_dir = .*|state_dir = \"~/.cerebrollm-docker\"|" ~/cerebrollm.toml && grep -nE "^(host|password_env|port|state_dir) " ~/cerebrollm.toml
6:state_dir = "~/.cerebrollm-docker"
10:host = "127.0.0.1"
11:password_env = "CEREBROLLM_PG_PASSWORD"
12:port = 54329
[exit 0]

$ export CEREBROLLM_PG_PASSWORD="<the same password as on the Windows side>"

$ engine/bin/cerebrollm --config ~/cerebrollm.toml status | tail -1
postgres connection: tcp 127.0.0.1:54329  user cerebrollm  password from $CEREBROLLM_PG_PASSWORD
[exit 0]
```

## Not run

- Step 3 of the guide (creating the Python environment): an existing environment was used.
- Step 4 (pulling the models): the models were already present.
- A plain `docker compose up -d --wait` on a fresh volume.
- `index`, `search` and `verify` against the database that the plain startup started.
- A clean machine.
- Docker Engine on Linux without Docker Desktop.
- `docker compose down -v` followed by a new password.
