# Using zamor

This usage guide shows how to run zamor on Git repositories, from a one-off hook trace check to a step in a CI job.

```sh
python -m zamor input.git
```

Or from code:

```python
from main import run

status = run(["--strict", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N refs |
| `--report json` | print findings as one JSON object per line |
