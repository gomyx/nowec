# nowec

nowec is a Python utility that inspects TOML files for version pin issues and returns a precise exit code.

nowec - version pin for TOML files, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/nowec/releases)
- [Wiki](https://github.com/gomyx/nowec/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/gomyx/nowec
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nowec sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
nowec [note] table #1: a table cannot be defined twice, even with the same keys
nowec [repair] table #2: local date-times carry no offset and are easy to misread as 
nowec [repair] table #3: dotted keys and table headers can define the same table in c
nowec [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
nowec [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
nowec [pass] table #6: integers are 64-bit, so larger values must be strings
nowec [repair] table #7: a table cannot be defined twice, even with the same keys
nowec [repair] table #8: local date-times carry no offset and are easy to misread as 
nowec [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
