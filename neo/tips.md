# jituw

jituw exists because gte baseline on version strings kept going wrong in our scripts.

jituw - gte baseline for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx jituw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
jituw [repair] version #1: build metadata after + is ignored for precedence
jituw [note] version #2: numeric pre-release identifiers compare numerically, others 
jituw [repair] version #3: a leading v is common in tags but not part of the semver gra
jituw [note] version #4: pre-release versions sort before the release with the same c
jituw [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
jituw [repair] version #6: leading zeros in numeric fields are invalid
jituw [note] version #7: build metadata after + is ignored for precedence
jituw [note] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jituw only handles gte baseline for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
