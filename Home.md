# CupidMIME

CupidMIME is a C99 library for identifying file types from their contents. It has no external runtime dependencies and does not use filenames or the system MIME database. A small CLI reads files and standard input in Linux or WSL.

Start with the [README](https://github.com/cupidthecat/cupidMIME#readme) for build commands. This wiki covers [integration](Integration), [detection and limits](Detection-and-limits), and [development](Development).

Detailed, versioned documentation lives in the repository:

- [API contract](https://github.com/cupidthecat/cupidMIME/blob/main/docs/api.md)
- [Detection policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/detection.md)
- [Format coverage](https://github.com/cupidthecat/cupidMIME/blob/main/docs/formats.md)
- [ZIP and EPUB policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/zip.md), with a [wiki overview](ZIP-and-EPUB)
- [FLAC/Ogg policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/audio.md) and [MP3/ID3 policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/mpeg.md), with an [audio overview](Audio-detection)
- [WebM and Matroska policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/ebml.md), with a [container overview](WebM-and-Matroska)
- [Font container policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/fonts.md), with a [font overview](Font-detection)
- [Standards and sources](https://github.com/cupidthecat/cupidMIME/blob/main/docs/standards.md)
- [Build, tests and contribution guidance](https://github.com/cupidthecat/cupidMIME/blob/main/docs/development.md)

The library is under development. A recognized format is evidence about content, not proof that a file is valid or safe. [Open issues](https://github.com/cupidthecat/cupidMIME/issues) track missing format coverage and container checks.
