# xupix

xupix is a TypeScript utility that inspects version strings for ordering catalog issues and returns a precise exit code.

xupix - ordering catalog for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, leading zeros in numeric fields are invalid.

## Running it

```sh
npx xupix sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
xupix [pass] version #1: pre-release versions sort before the release with the same c
xupix [pass] version #2: leading zeros in numeric fields are invalid
xupix [note] version #3: build metadata after + is ignored for precedence
xupix [pass] version #4: numeric pre-release identifiers compare numerically, others 
xupix [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
xupix [note] version #6: a leading v is common in tags but not part of the semver gra
xupix [repair] version #7: pre-release versions sort before the release with the same c
xupix [note] version #8: leading zeros in numeric fields are invalid
xupix [pass] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xupix only handles ordering catalog for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

xupix only handles ordering catalog for version strings. Anything else is left to other tools.
