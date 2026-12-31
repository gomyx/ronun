# toqag

I wrote toqag after the third time kml measure in geographic coordinates broke a release; it is one Python file.

toqag - kml measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Running it

```sh
python -m toqag sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
toqag [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
toqag [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
toqag [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
toqag [pass] point #4: polygons that cross the antimeridian need special handling
toqag [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
toqag [note] point #6: ring winding order matters in GeoJSON RFC 7946
toqag [note] point #7: GeoJSON puts longitude before latitude, the reverse of most 
toqag [note] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
