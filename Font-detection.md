# Font detection

CupidMIME identifies supported modern SFNT TrueType/OpenType fonts, font collections and WOFF 1. It checks directories and selected readable headers rather than relying on file extensions or a bare signature. Runtime detection does not load a font renderer or compression library.

SFNT directories need correctly derived search fields, sorted unique printable tags, aligned offsets, nonoverlapping tables, and the required common and outline tables. Readable uncompressed `head`, `maxp` and horizontal-metric fields receive additional checks, including glyph-count-dependent extents. Glyph programs, character maps and complete table semantics remain unchecked.

Collections support versions 1.0 and 2.0. Face directories are protected from payload overlap, while tables may be shared across faces when their complete directory records agree. Partial overlaps and contradictory sharing metadata are rejected. Signature fields are checked as extents; signature authenticity is not verified.

WOFF checks stored/original table lengths, reconstruction size, table padding extents, and metadata/private block bounds and ordering. Compressed data is not decoded. A wrapper with plausible metadata around damaged compressed bytes can still identify as `font/woff`.

## Limits and evidence

Inspection caps are 128 tables per face and 32 collection faces. Counts above those caps remain unresolved. A complete directory can establish a font type while missing declared payload bytes add a truncation flag. In a known prefix or scan-limited view, that flag describes the available window rather than proving the original file is damaged.

Legacy flavors, historic short tables, bitmap-only profiles and WOFF2 remain outside this implementation. A WOFF2 signature yields the binary fallback with an ambiguity flag. The API does not claim font conformance or renderer safety.

Core tests use synthetic metadata and exact-allocation prefixes. Optional integration checks use an installed font to create temporary WOFF and shared-table collection files, then read them with both CupidMIME and Fontconfig. No font files are distributed with the repository. Both TrueType and CFF OpenType sources have been checked this way under misleading filenames.

The [full font policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/fonts.md) lists field checks, caps, validation limits and primary specifications. Wider font profiles and full validation remain tracked in [issue #3](https://github.com/cupidthecat/cupidMIME/issues/3).
