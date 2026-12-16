# fokol

Need retry after for HTTP exchanges without pulling in a framework? fokol does that one job in plain Python.

fokol: compact http utility for retry after (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about retry after
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/fokol/releases) and [wiki](https://github.com/fehoz/fokol/wiki)

## Usage

```sh
python -m fokol input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/fokol
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter.

## Example report

```
fokol: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
fokol: request 2: fix - redirects drop or keep the method depending on the status co
fokol: request 3: warn - a CORS preflight is only sent for non-simple methods or head
fokol: request 4: warn - Vary: Origin is needed when the allowed origin depends on th
fokol: request 5: fix - header names are case-insensitive but some proxies still man
fokol: request 6: fix - a 304 response carries no body, so validators matter
fokol: request 7: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
