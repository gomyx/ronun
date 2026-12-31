# pezuk

pezuk exists because banding scorecard on color values kept going wrong in our scripts.

pezuk - banding scorecard for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m pezuk sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
pezuk [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
pezuk [repair] color #2: named CSS colors differ slightly from X11 names with the sam
pezuk [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
pezuk [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
pezuk [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
pezuk [repair] color #6: alpha may be written as 0-1 or as a percentage
pezuk [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
pezuk [repair] color #8: named CSS colors differ slightly from X11 names with the sam
pezuk [pass] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pezuk only handles banding scorecard for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
