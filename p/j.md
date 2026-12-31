# xopin

I wrote xopin after the third time lightdark breakdown in color values broke a release; it is one Python file.

xopin - lightdark breakdown for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m xopin sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
xopin [repair] color #1: alpha may be written as 0-1 or as a percentage
xopin [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
xopin [note] color #3: named CSS colors differ slightly from X11 names with the sam
xopin [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
xopin [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
xopin [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
xopin [repair] color #7: alpha may be written as 0-1 or as a percentage
xopin [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
xopin [note] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xopin only handles lightdark breakdown for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
