# zamor

zamor grew out of a script I kept copying between projects to handle hook trace in Git repositories.

zamor: compact git utility for hook trace (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hook trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zamor/releases) and [wiki](https://github.com/fehoz/zamor/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: default branch names vary between main, master and others, and shallow clones hide history that age checks depend on.

## Usage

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

## Edge cases it handles

- Commit dates and author dates differ after a rebase.
- Tags can be lightweight or annotated, with different metadata.
- Branch names can contain slashes, which look like paths.
- Merged branches are not always deleted on the remote.

## Install

```sh
pip install git+https://github.com/fehoz/zamor
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N refs |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Commit dates and author dates differ after a rebase. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote.

## Example report

```
zamor: ref 1: ok - default branch names vary between main, master and others
zamor: ref 2: ok - shallow clones hide history that age checks depend on
zamor: ref 3: fix - commit dates and author dates differ after a rebase
zamor: ref 4: fix - tags can be lightweight or annotated, with different metadat
zamor: ref 5: warn - branch names can contain slashes, which look like paths
zamor: ref 6: ok - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
