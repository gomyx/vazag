# vazag

vazag handles lens info for image metadata with no configuration and no third-party packages.

vazag - lens info for image metadata, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
python -m vazag sample.exif
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.exif"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: XMP and IPTC can hold conflicting values for the same field, while metadata can leak location and device details when images are shared.

## Getting it

```sh
pip install git+https://github.com/gomyx/vazag
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Resizing tools often drop metadata silently.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing tag get fixed first.

## Notes on image metadata

XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Sample output

```
vazag [pass] tag #1: XMP and IPTC can hold conflicting values for the same field
vazag [pass] tag #2: metadata can leak location and device details when images ar
vazag [repair] tag #3: resizing tools often drop metadata silently
vazag [note] tag #4: EXIF date-times have no time zone unless the offset tags are
vazag [repair] tag #5: GPS coordinates in EXIF are rationals in degrees, minutes an
vazag [repair] tag #6: EXIF orientation means stored pixels may be rotated relative
vazag [repair] tag #7: XMP and IPTC can hold conflicting values for the same field
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- main: work in progress.
