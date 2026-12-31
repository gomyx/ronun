# sufim

sufim exists because document rubric on YAML documents kept going wrong in our scripts.

sufim - document rubric for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sufim sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces.

## Sample output

```
sufim [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
sufim [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sufim [note] document #3: anchors and aliases can expand exponentially (the billion la
sufim [pass] document #4: a document can hold several streams separated by ---
sufim [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sufim only handles document rubric for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

sufim only handles document rubric for YAML documents. Anything else is left to other tools.
