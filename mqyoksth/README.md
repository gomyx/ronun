# selag

selag exists because factor metrics on measured quantities kept going wrong in our scripts.

selag - factor metrics for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx selag sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
selag [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
selag [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
selag [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
selag [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
selag [repair] quantity #5: dimensionless ratios still need a stated base to compare
selag [note] quantity #6: floating-point rounding makes repeated unit conversion drift
selag [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

selag only handles factor metrics for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

selag only handles factor metrics for measured quantities. Anything else is left to other tools.
