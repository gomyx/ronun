# xeqer

I wrote xeqer after the third time protorel triage in URLs broke a release; it is one Python file.

xeqer - protorel triage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xeqer sample.url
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
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
xeqer [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xeqer [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
xeqer [pass] URL #3: internationalized domain names are compared in punycode form
xeqer [note] URL #4: query parameter order is not significant to most servers but
xeqer [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
xeqer [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
xeqer [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xeqer [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
xeqer [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xeqer only handles protorel triage for URLs. Anything else is left to other tools.
