# jican

jican exists because hillshade scorecard on geographic coordinates kept going wrong in our scripts.

jican - hillshade scorecard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m jican sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
jican [repair] point #1: ring winding order matters in GeoJSON RFC 7946
jican [note] point #2: degrees-minutes-seconds strings use several symbol conventio
jican [note] point #3: polygons that cross the antimeridian need special handling
jican [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
jican [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
jican [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
jican [note] point #7: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jican only handles hillshade scorecard for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
