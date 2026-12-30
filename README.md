# fukan

fukan validates image metadata for software stats and reports problems in a stable, sortable format.

Software stats checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/keker/releases) and [wiki](https://github.com/tahuq/keker/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/keker
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fukan sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: XMP and IPTC can hold conflicting values for the same field. Example two: resizing tools often drop metadata silently.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] fukan tag=1 XMP and IPTC can hold conflicting values for the same field
[OK] fukan tag=2 resizing tools often drop metadata silently
[OK] fukan tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] fukan tag=4 EXIF orientation means stored pixels may be rotated relative
[OK] fukan tag=5 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fukan only handles software stats for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
