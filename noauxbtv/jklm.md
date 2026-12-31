# riwal

riwal is a Python utility that inspects TOML files for keypath recap issues and returns a precise exit code.

riwal - keypath recap for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m riwal sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
riwal [repair] table #1: a table cannot be defined twice, even with the same keys
riwal [repair] table #2: dotted keys and table headers can define the same table in c
riwal [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
riwal [note] table #4: integers are 64-bit, so larger values must be strings
riwal [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
riwal [pass] table #6: local date-times carry no offset and are easy to misread as 
riwal [repair] table #7: a table cannot be defined twice, even with the same keys
riwal [repair] table #8: dotted keys and table headers can define the same table in c
riwal [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
