# toneq

toneq exists because cbc rubric on TLS certificates kept going wrong in our scripts.

toneq - cbc rubric for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m toneq sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
toneq [note] certificate #1: intermediate certificates must be sent by the server; client
toneq [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
toneq [note] certificate #3: public certificate lifetimes are capped and keep getting sho
toneq [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
toneq [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
toneq [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
toneq [note] certificate #7: intermediate certificates must be sent by the server; client
toneq [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
toneq [pass] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

toneq only handles cbc rubric for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
