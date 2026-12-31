# xefos

I wrote xefos after the third time refused coverage in DNS records broke a release; it is one TypeScript file.

xefos - refused coverage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/ronun
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xefos sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types.

## Sample output

```
xefos [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
xefos [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
xefos [pass] record #3: a CNAME cannot coexist with other records at the same name
xefos [note] record #4: trailing dots make a name absolute; without one it may be co
xefos [pass] record #5: TXT records longer than 255 bytes are split into several str
xefos [note] record #6: wildcard records do not match names that exist with other ty
xefos [repair] record #7: SPF allows at most 10 DNS lookups during evaluation
xefos [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
xefos [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
