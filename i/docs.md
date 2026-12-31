# goqon

goqon is a Python utility that inspects email addresses and headers for attachment lineage issues and returns a precise exit code.

goqon - attachment lineage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m goqon sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
goqon [repair] address #1: a valid syntax says nothing about whether the mailbox exists
goqon [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
goqon [repair] address #3: the local part is case-sensitive by spec but almost never in
goqon [note] address #4: plus addressing (user+tag) is supported by many providers bu
goqon [pass] address #5: header lines must be folded under 998 characters
goqon [repair] address #6: display names with commas must be quoted
goqon [repair] address #7: a valid syntax says nothing about whether the mailbox exists
goqon [note] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

goqon only handles attachment lineage for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
