# liqoz

liqoz checks dates and durations for recur listing problems and prints a short, stable report you can diff in CI.

liqoz - recur listing for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx liqoz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
liqoz [pass] timestamp #1: adding a month to January 31 has no single right answer
liqoz [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
liqoz [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
liqoz [repair] timestamp #4: the IANA time zone database changes several times a year
liqoz [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
liqoz [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
liqoz [note] timestamp #7: adding a month to January 31 has no single right answer
liqoz [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
liqoz [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

liqoz only handles recur listing for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
