# sohif

sohif checks TLS certificates for crl findings problems and prints a short, stable report you can diff in CI.

sohif - crl findings for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sohif sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
sohif [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
sohif [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
sohif [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
sohif [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
sohif [note] certificate #5: intermediate certificates must be sent by the server; client
sohif [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
sohif [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
sohif [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
sohif [pass] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
