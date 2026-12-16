# Using xirif

This usage guide shows how to run xirif on URLs, from a one-off query dup check to a step in a CI job.

```sh
python -m xirif sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
