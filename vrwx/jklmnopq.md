# gohem

I wrote gohem after the third time aliases hotspot in YAML documents broke a release; it is one TypeScript file.

gohem - aliases hotspot for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx gohem sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
gohem [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gohem [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
gohem [repair] document #3: anchors and aliases can expand exponentially (the billion la
gohem [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gohem [repair] document #5: tabs are not allowed for indentation, only spaces
gohem [pass] document #6: a document can hold several streams separated by ---
gohem [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gohem [pass] document #8: the Norway problem: unquoted NO, off and y become booleans u
gohem [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gohem only handles aliases hotspot for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
