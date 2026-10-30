# Audio detection

CupidMIME identifies native FLAC and checks Ogg containers without loading a codec library. Detection uses file bytes and the ordinary bounded buffer API. Encoded samples remain unchecked.

## Native FLAC

A complete STREAMINFO block must follow the `fLaC` marker. The detector checks block-size bounds, known frame-size ordering and sample depth, then walks metadata extents until the last-block flag. A missing extent is truncated; a duplicate STREAMINFO or forbidden metadata type is malformed. Once STREAMINFO establishes FLAC, later metadata failures retain that family alongside the condition flag.

Comments, pictures, seek tables, frames and decoded-audio MD5 are not validated. A prefix may establish FLAC while retaining the partial flag. RFC 9639 permits a zero sample rate for non-audio data, so a FLAC media-type result alone does not establish playable audio.

## Ogg

An Ogg capture pattern establishes a generic container family. Complete pages are checked for version, reserved flags, lacing-table and payload extents, and CRC. A supported single-stream walk also checks sequence and continuation state and requires an end page.

Audio specialization requires a complete resource within the scan limit and one supported identification packet alone on the beginning page: Opus version 1 with mono/stereo mapping family zero, or a valid checked Vorbis version-zero identification header. The result is `audio/ogg`. This establishes the declared codec family and container layout, not codec validity. Comment/setup packets, granule-position semantics and encoded samples are not validated.

Prefixes never receive the audio subtype: a later stream could contain other media. Chained streams, multiplexing, unknown codecs and unsupported mappings stay `application/ogg` with the ambiguity flag. A checked contradiction adds the malformed flag. Generic Ogg is a container-family identification rather than a claim of full registration or stream conformance.

The [full audio policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/audio.md) lists the checks and links to RFC 9639, RFC 3533, RFC 7845, the Vorbis specification and IANA registrations. MP3, additional mappings and broader stream layouts remain tracked in [issue #3](https://github.com/cupidthecat/cupidMIME/issues/3).
