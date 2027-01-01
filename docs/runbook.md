# Runbook

This repository holds no way to release the service to a host. It runs only where someone starts it.

## Start

Follow "Run locally" in the [README](../README.md): make a token for this run, then start `book_data_api.cli serve`.

## Check that it works

```bash
make test && make check
curl -fsS http://127.0.0.1:8080/healthz
```

`/healthz` answers 200 with `"status": "ok"`. The data is checked once, when the server starts: after a change of a file under `data/`,
start the server again.

## When it does not start

| Answer | Cause | What to do |
| --- | --- | --- |
| `CONFIG001` | no token, and no `--allow-unauthenticated-local` | make one as the README shows |
| `CONFIG002` | `--allow-unauthenticated-local` without a token, and a `--host` that is not on the list of local names in `config.py` | make a token, or use `127.0.0.1` |
| `STORE001`, `STORE002`, `STORE003` | a data file is missing or cannot be read | bring the file back from Git |
| another error with `code` and `message` | the data or the manifest breaks a rule of the schema, a path in the manifest is not allowed, or the two do not agree | `details` says more when there is more; see Way back |

Requests that the API handles are logged to stderr, one JSON line each, without headers or query strings. The first 256 characters of the path are kept: never
put a secret in it. A method that the
server does not know, such as `OPTIONS`, is answered with 501 and leaves no line.

## Way back

1. Stop the server (Ctrl+C).
2. `git revert <commit>` for the change that broke it. Code and data are in the same repository, so this brings both back.
3. `make test && make check`, then start the server again.

There is no database and no migration, so nothing else has to be restored.
