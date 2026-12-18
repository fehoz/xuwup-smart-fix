# xuwup-smart-fix

xuwup-smart-fix checks text strings for smart fix problems and prints a short, stable report you can diff in CI.

xuwup-smart-fix: compact text utility for smart fix (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about smart fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/xuwup-smart-fix/releases) and [wiki](https://github.com/fehoz/xuwup-smart-fix/wiki)

## Usage

```sh
python -m xuwup-smart-fix input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/xuwup-smart-fix
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Grapheme clusters, not code points, are what users see as characters.
- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
xuwup-smart-fix: string 1: fix - case folding is not the same as lowercasing for some scripts
xuwup-smart-fix: string 2: ok - whitespace includes more than space and tab in Unicode
xuwup-smart-fix: string 3: fix - a similarity ratio needs a stated denominator to be comparab
xuwup-smart-fix: string 4: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
