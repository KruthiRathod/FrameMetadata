# FrameMetadata v0.1.0

Functional command-line mini-tool: inspect FFprobe-observed container and stream metadata, or remove explicitly chosen supported global tags from a **new, independently verified media copy**. Original files are never edited.

## Install and run

Requires Python 3.10+, FFmpeg and FFprobe on PATH (tested locally with FFmpeg 7.1.6). Modern builds with libavformat support are recommended. From the extracted source directory:

```sh
python -m pip install .
framemetadata --version
framemetadata allowlist
framemetadata inspect source.mov
framemetadata inspect source.mov --json metadata-private.json
framemetadata strip source.mov --output review-copy.mov --remove comment --remove author
```

Or run `python -m framemetadata` without installing. No third-party Python dependencies.

**Inspect reports can expose private metadata, so keep them private.** Strip reports show only selected tag names and verification hashes, not metadata values. They are not a public-disclosure permission or a privacy certification.

## Explicit removal scope

The `allowlist` command returns the exact supported global keys (case-insensitive). Examples: `comment`, `author`, `email`, `contact`, `description`, `location`, `location-eng`, `com.apple.quicktime.location.ISO6709`, GPS coordinate tags and selected location descriptors. The operator decides which observed tags to remove; no implicit "strip everything" option. Technical tags, titles, copyright/artist attribution and other non-allowlisted tags cannot be silently removed.

Some muxers expose a location in multiple aliases. Inspect first and explicitly specify every alias you want removed. A command requesting one alias does not erase other observed aliases. An absent requested tag, unsupported key, unverified stream or mismatch returns HOLD without publishing output.

This is **not comprehensive anonymization**. Observed global FFprobe tags are only part of a media file's metadata. Proprietary container atoms, attachments, EXIF/XMP, encoded in-band SEI and other codec metadata, thumbnails, image content, spoken information and text are not redacted or certified absent. Packet contents are intentionally preserved, so metadata embedded in those packets necessarily stays. Stream metadata is inspected, but not selectively stripped in this version. Do not publish a sensitive file merely because FrameMetadata passed.

## Verified operation

- Read-only inspection of explicit local regular MOV, MP4 or MKV containers. No URL/network/playlist input.
- For strip, same-extension verified container copy using FFmpeg `-c copy`; no transcoding or pixel alteration.
- Preserve all observed global and stream tags except selected keys and limited muxer-bookkeeping exceptions (`encoder`, `duration`). The latter are reported by name if changed, and actual decoded timing is independently checked.
- Compare all stream ordering/types, codec signatures and extradata hashes, packet payload SHA-256 hashes/order, exact rational packet PTS/DTS/durations/flags and side data.
- Separately decode video and compare every frame's native-pixel-format SHA-256 content, count, PTS/duration and visible colour/interlace metadata. Autorotation is disabled during comparison, and stream orientation matrix/side-data must remain exactly equal.
- Decode canonical PCM audio, verify full sample checksum, decoded sample count, timestamps, per-frame durations, sample format/rate/channel layout, and stream start/end.
- Preserve stream dispositions, meaningful observed metadata, container major brand, format-level start/duration and stream timing. H.264/HEVC and other streams may be supported when every verification succeeds; unsupported cases deliberately HOLD.
- Refuse unsupported chapter/program/attachment/data/timecode tracks instead of silently dropping them. Source and output file hashes computed; source hash rechecked immediately before publication.
- Stage on destination volume; publish a new filename only using atomic no-clobber hardlink. A filesystem without hardlink support returns HOLD. No existing files can be overwritten. Source and destination directories should not be edited concurrently; hashes are a check, not an immutable snapshot.

A successful strip is labelled `PASS_SELECTED_TAG_REMOVAL` and lists exact removed key names, SHA-256 values and per-track verification. Exit 0 on success, exit 2 on HOLD. `inspect --json` refuses an existing report filename.

## Example (location alias)

```sh
framemetadata inspect camera.mov
# Only if all three keys are actually present:
framemetadata strip camera.mov --output location-clean.mov --remove location --remove location-eng --remove com.apple.quicktime.location.ISO6709
framemetadata inspect location-clean.mov
```

Inspect the output independently before sharing. It is possible for a file to contain sensitive data outside the FFprobe-exposed tag set.

## Testing

```sh
python -m unittest discover -s tests -v
```

Tests use only synthetic colour/video test patterns and sine-wave audio, generated locally by FFmpeg. No user footage or private files are bundled. CI workflow is provided for Windows/Linux; local test execution is not evidence hosted CI or physical camera/NLE testing has run.

Version 0.1.0: functional CLI source build, no GUI. Not a licensed product or an official privacy/security certification.
