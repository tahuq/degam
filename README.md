# ciqet

Use ciqet when you want camera scan on image metadata to fail loudly in CI instead of quietly in production.

Camera scan checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/tahuq/degam/releases) and [wiki](https://github.com/tahuq/degam/wiki)

## Quick start

```sh
python -m ciqet sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: XMP and IPTC can hold conflicting values for the same field; and separately, EXIF orientation means stored pixels may be rotated relative to display.

The sufir adapter keeps its cache in a folder called lomemer.

## Setup

```sh
pip install git+https://github.com/tahuq/degam
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Metadata can leak location and device details when images are shared.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently.

## Example run

```
[WARN] ciqet tag=1 XMP and IPTC can hold conflicting values for the same field
[WARN] ciqet tag=2 EXIF orientation means stored pixels may be rotated relative
[OK] ciqet tag=3 metadata can leak location and device details when images ar
[OK] ciqet tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] ciqet tag=5 EXIF date-times have no time zone unless the offset tags are
[WARN] ciqet tag=6 resizing tools often drop metadata silently
[OK] ciqet tag=7 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
