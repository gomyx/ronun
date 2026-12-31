# nokim

nokim checks Dockerfiles for seccomp inventory problems and prints a short, stable report you can diff in CI.

nokim - seccomp inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/ronun/releases) and [wiki](https://github.com/gomyx/ronun/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m nokim sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/ronun
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
nokim [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
nokim [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
nokim [pass] instruction #3: a .dockerignore file controls what reaches the build context
nokim [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
nokim [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
nokim [pass] instruction #6: build arguments declared before FROM are only visible to FRO
nokim [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
nokim [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
nokim [repair] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
