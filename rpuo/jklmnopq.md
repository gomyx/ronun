# molet

molet is a Python utility that inspects URLs for slashes hygiene issues and returns a precise exit code.

molet - slashes hygiene for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m molet sample.url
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
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form.

## Sample output

```
molet [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
molet [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
molet [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
molet [note] URL #4: query parameter order is not significant to most servers but
molet [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
molet [note] URL #6: internationalized domain names are compared in punycode form
molet [pass] URL #7: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

molet only handles slashes hygiene for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
