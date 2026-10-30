# Audio detection

CupidMIME identifies native FLAC, checks Ogg containers and detects supported MPEG Layer III frame sequences without loading a codec library. Detection uses file bytes and the ordinary bounded buffer API. Encoded samples remain unchecked.

## Native FLAC

A complete STREAMINFO block must follow the `fLaC` marker. The detector checks block-size bounds, known frame-size ordering and sample depth, then walks metadata extents until the last-block flag. A missing extent is truncated; a duplicate STREAMINFO or forbidden metadata type is malformed. Once STREAMINFO establishes FLAC, later metadata failures retain that family alongside the condition flag.

Comments, pictures, seek tables, frames and decoded-audio MD5 are not validated. A prefix may establish FLAC while retaining the partial flag. RFC 9639 permits a zero sample rate for non-audio data, so a FLAC media-type result alone does not establish playable audio.

## Ogg

An Ogg capture pattern establishes a generic container family. Complete pages are checked for version, reserved flags, lacing-table and payload extents, and CRC. A supported single-stream walk also checks sequence and continuation state and requires an end page.

Audio specialization requires a complete resource within the scan limit and one supported identification packet alone on the beginning page: Opus version 1 with mono/stereo mapping family zero, or a valid checked Vorbis version-zero identification header. The result is `audio/ogg`. This establishes the declared codec family and container layout, not codec validity. Comment/setup packets, granule-position semantics and encoded samples are not validated.

Prefixes never receive the audio subtype: a later stream could contain other media. Chained streams, multiplexing, unknown codecs and unsupported mappings stay `application/ogg` with the ambiguity flag. A checked contradiction adds the malformed flag. Generic Ogg is a container-family identification rather than a claim of full registration or stream conformance.

The [FLAC/Ogg policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/audio.md) lists the checks and links to RFC 9639, RFC 3533, RFC 7845, the Vorbis specification and IANA registrations.

## MP3 and ID3

MPEG-1, MPEG-2 and MPEG-2.5 Layer III detection requires three complete compatible frames at computed boundaries. The frames must agree on version, sample rate and channel count; bitrate and padding may vary. Reserved fields are rejected, and free-format bitrate index zero remains unresolved. The result is `audio/mpeg`, whose registration covers MPEG audio more broadly than this supported Layer III subset.

Leading ID3v2.2, 2.3 and 2.4 tags can be skipped after checking header flags, synchsafe sizes, outer extents and extended-header bounds. A version 2.4 footer must agree with its header. Consecutive tags are supported and always advance the cursor. ID3 metadata alone does not establish MP3: the specification permits other audio formats and standalone metadata.

Missing candidate extents remain binary with truncated and/or ambiguous flags. A sufficiently long known prefix can establish three frames and retain the partial flag. This differs from Ogg's audio-only classification, which needs the complete supported stream layout.

The detector does not verify encoded samples, frame CRCs, side-information contents, later frames, ID3 payloads or metadata CRCs. Other MPEG layers, free-format rates, short streams, damaged streams needing resynchronization and dispatch from ID3 into other audio formats remain unsupported. Read the [MP3 policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/mpeg.md) for the exact rules and primary references. Wider format coverage remains tracked in [issue #3](https://github.com/cupidthecat/cupidMIME/issues/3).
