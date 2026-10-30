# Development

The repository is developed and tested in Linux/WSL. Keep the checkout on the Linux filesystem. Normal builds use Clang, `make`, and `ar`; the C99 sources are also tested with GCC. Sanitizer and fuzzing targets use Clang.

```sh
make clean
make test
make clean
make test CC=gcc
make sanitize
make fuzz-smoke
make format-check
```

Clean between ordinary compiler or flag changes because make does not track command-line settings. Sanitizer artifacts use a separate `build/sanitize/` directory, so `make sanitize` does not change the normal library or CLI. Tests include constructed headers, malformed field values, boundary lengths, Unicode and JSON cases, API errors and deterministic random buffers. Every positive fixture also runs through both APIs at every shorter length in an exact-sized allocation. CI repeats compiler and sanitizer checks, plus a 10,000-run libFuzzer smoke test with synthetic seeds, including an EPUB-container fixture. Sustained fuzzing and a representative licensed corpus remain open work.

ZIP byte fixtures come from Python's independent ZIP writer and are checked into the repository. Python is optional for regenerating them; C tests run without it. They cover stored and compressed mimetype entries, streaming data descriptors and duplicate names, and are deliberately small synthetic containers rather than complete publications.

Audio tests construct FLAC, Ogg and MPEG Layer III headers and damage their fields, CRCs and boundaries. MPEG tests include variable bitrate, padding, version/rate combinations, ID3 tag bounds and footers, repeated tags and metadata-only inputs. An optional `make integration-audio` test uses FFmpeg with FLAC, libopus, libvorbis and libmp3lame encoders to generate independent streams under misleading filenames. MP3 cases cover three sample rates and no tag, ID3v2.3 or ID3v2.4. FFmpeg is not required for normal builds, the C tests or runtime use.

EBML tests exercise all size-integer widths, known/unknown Segment extents, profile defaults, duplicate/conflicting track metadata and exact-allocation prefixes. `make integration-ebml` optionally uses FFmpeg with libopus, libvpx, FLAC and FFV1 to generate audio/video WebM and Matroska files. The core test suite has no muxer dependency.

Font tests cover directories, offsets, overlaps, readable metrics, WOFF block extents and shared collection tables. `make integration-fonts` optionally uses Python's standard library, Fontconfig's `fc-scan` and an installed source font. It creates temporary wrappers under misleading names, checks the independent reader's results and removes those files. Use `FONT_SOURCE=/path/to/font.otf` to select another complete source within the scan limit. The runtime and core C tests have no font-renderer or decompression dependency.

The repository's `.clang-format` uses the requested LLVM-based settings: four spaces, no tabs, attached braces, a 100-column limit, right-aligned pointer stars, and expanded functions, conditionals and loops. Use `make format` to apply the style and `make format-check` to verify it. Both cover all C sources and headers, including tests. CI pins clang-format 18; format regenerated fixture headers before committing them.

When adding a format, cite its specification, state exactly which fields the rule checks, and test near-matches as well as positives. A container subtype needs evidence that survives misleading names and truncated metadata. Keep remaining gaps in issues and the coverage documentation.

The README is a short entry point. Put detailed behavior in `docs/` so it can be reviewed with the code. This wiki explains integration and links to those maintained documents. Write claims that can be checked against implementation and tests; avoid presenting header recognition as complete validation.

Current work is tracked in [GitHub issues](https://github.com/cupidthecat/cupidMIME/issues), including ZIP subtype evidence and broader corpus, encoding and format support. The repository has not selected a project license yet.
