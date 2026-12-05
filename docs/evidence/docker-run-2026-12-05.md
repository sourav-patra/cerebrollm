# Docker quick-start run, 2026-12-05

One run of the database part of the [Docker guide](../DOCKER.md) on commit `d47da1e`, an ancestor of the head of this branch, exported with `git archive` into a fresh folder, on 2026-12-05. Setup: Windows 11 with Docker Desktop (Engine 29.9.2, Compose v5.6.1). `docker compose` ran from PowerShell; `cerebrollm` ran from WSL Ubuntu 24.04 with an existing Python virtual environment and Ollama with `qwen3-embedding:0.6b` already pulled. The one departure from the guide is `-p cl-run`, used because this machine still holds the volume of an earlier run under the fixed project name `cerebrollm` (see ["Things to know"](../DOCKER.md#things-to-know)).

Below are the two transcripts as recorded, one per shell, with exit codes. The password is shown as a placeholder. Spaces at the end of lines were removed; nothing else was changed.

## PowerShell side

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

## WSL side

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

## Not run

- Step 3 of the guide (creating the Python environment): an existing environment was used.
- Step 4 (pulling the models): the models were already present.
- A clean machine.
- Docker Engine on Linux without Docker Desktop.
- `docker compose down -v` followed by a new password.
- A plain `docker compose up` without `-p`.
