# nuciz

nuciz exists because messageid leak on email addresses and headers kept going wrong in our scripts.

nuciz - messageid leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, display names with commas must be quoted.

## Running it

```sh
python -m nuciz sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
nuciz [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
nuciz [repair] address #2: display names with commas must be quoted
nuciz [note] address #3: header lines must be folded under 998 characters
nuciz [repair] address #4: the local part is case-sensitive by spec but almost never in
nuciz [pass] address #5: plus addressing (user+tag) is supported by many providers bu
nuciz [repair] address #6: a valid syntax says nothing about whether the mailbox exists
nuciz [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
nuciz [repair] address #8: display names with commas must be quoted
nuciz [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nuciz only handles messageid leak for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
