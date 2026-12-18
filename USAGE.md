# Using xuwup-smart-fix

This usage guide shows how to run xuwup-smart-fix on text strings, from a one-off smart fix check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |
