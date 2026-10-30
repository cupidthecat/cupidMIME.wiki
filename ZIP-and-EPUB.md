# ZIP and EPUB

The ZIP detector checks more than the opening magic bytes. For complete inputs within the 1 MiB inspection limit, it searches for an end record and checks the supported central directory against local entries. A local filename, flag, method, CRC or size that contradicts the directory prevents subtype recognition and reports a malformed condition. Entry and descriptor extents must fit before the directory.

An EPUB result requires a complete ordered archive and exactly one literal `mimetype` member. That member must come first, be stored without compression, have no local or central extra fields, contain exactly `application/epub+zip`, and have a matching CRC. A forged marker with conflicting directory metadata stays generic ZIP. Duplicate marker entries, compressed markers and partial input also stay generic.

This result identifies the EPUB container marker. It does not establish that the file contains a valid book. The detector does not parse container or package XML, validate publication resources, decompress other members or verify their CRCs. Unicode path aliases and duplicate names other than literal `mimetype` are not resolved.

## Why some archives remain generic

The supported directory walk follows contiguous local records in the same physical order. Reordered directories can be legal ZIP, but CupidMIME leaves them generic instead of allocating a sorting table or repeatedly scanning members. Gaps and overlapping references also stop subtype inspection. ZIP64, split archives, encrypted entries and compression methods other than stored or DEFLATE remain unsupported for the directory walk.

Ordinary signed and unsigned data descriptors are checked against the directory. Any descriptor currently prevents EPUB specialization. More than one plausible end record, including one hidden inside an archive comment, preserves ambiguity. Known prefixes are never promoted to EPUB even if they contain a complete-looking shorter archive.

Generic ZIP retains the ambiguity flag because its subtype is unresolved. A malformed flag means a checked constraint failed; it does not mean every entry was validated. Read the [full policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/zip.md) for field checks and unsupported cases.

The marker spelling and layout are documented in the [EPUB media-type registration](https://www.iana.org/assignments/media-types/application/epub%2Bzip) and [EPUB Open Container Format](https://www.w3.org/TR/epub-33/#sec-zip-container). Office recognition still needs content evidence beyond directory filenames and remains tracked in [issue #2](https://github.com/cupidthecat/cupidMIME/issues/2).
