# volad

I wrote volad after the third time relay grade in email addresses and headers broke a release; it is one Python file.

volad - relay grade for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m volad sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while header lines must be folded under 998 characters.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
volad [repair] address #1: a valid syntax says nothing about whether the mailbox exists
volad [note] address #2: header lines must be folded under 998 characters
volad [repair] address #3: plus addressing (user+tag) is supported by many providers bu
volad [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
volad [repair] address #5: display names with commas must be quoted
volad [pass] address #6: the local part is case-sensitive by spec but almost never in
volad [note] address #7: a valid syntax says nothing about whether the mailbox exists
volad [repair] address #8: header lines must be folded under 998 characters
volad [note] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
