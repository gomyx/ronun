# retam

retam exists because majorbump listing on version strings kept going wrong in our scripts.

retam - majorbump listing for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx retam sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
retam [repair] version #1: a leading v is common in tags but not part of the semver gra
retam [note] version #2: numeric pre-release identifiers compare numerically, others 
retam [repair] version #3: leading zeros in numeric fields are invalid
retam [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
retam [note] version #5: build metadata after + is ignored for precedence
retam [note] version #6: pre-release versions sort before the release with the same c
retam [pass] version #7: a leading v is common in tags but not part of the semver gra
retam [pass] version #8: numeric pre-release identifiers compare numerically, others 
retam [repair] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

retam only handles majorbump listing for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
