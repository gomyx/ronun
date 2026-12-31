# gofij

gofij is a TypeScript utility that inspects dates and durations for holiday baseline issues and returns a precise exit code.

gofij - holiday baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx gofij sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
gofij [pass] timestamp #1: the IANA time zone database changes several times a year
gofij [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
gofij [repair] timestamp #3: adding a month to January 31 has no single right answer
gofij [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
gofij [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
gofij [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
gofij [pass] timestamp #7: the IANA time zone database changes several times a year
gofij [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gofij only handles holiday baseline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
