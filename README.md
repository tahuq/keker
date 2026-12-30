# feruf

This repository holds feruf, a dependency-free Python helper that makes cache guard on HTTP exchanges predictable.

feruf: compact http utility for cache guard (python)


## Links

- [Releases](https://github.com/tahuq/keker/releases) and [wiki](https://github.com/tahuq/keker/wiki)

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m feruf input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/tahuq/keker
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code.

## Example report

```
feruf: request 1: warn - a CORS preflight is only sent for non-simple methods or head
feruf: request 2: warn - header names are case-insensitive but some proxies still man
feruf: request 3: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
feruf: request 4: fix - Vary: Origin is needed when the allowed origin depends on th
feruf: request 5: warn - a 304 response carries no body, so validators matter
feruf: request 6: ok - redirects drop or keep the method depending on the status co
feruf: request 7: warn - a CORS preflight is only sent for non-simple methods or head
feruf: request 8: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
