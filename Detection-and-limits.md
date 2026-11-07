# Detection and limits

CupidMIME tests binary families before text. When a recognized family fails a checked constraint, the detector reports that condition instead of quietly treating the bytes as plain text. Rule order is fixed and deterministic.

Format checks go beyond a magic prefix where the implementation has enough evidence: PNG IHDR fields, SQLite page-size encoding, ZIP local extents, tar checksums, and ISO BMFF brands are examples. Some other rules remain signature checks. The [coverage table](https://github.com/cupidthecat/cupidMIME/blob/main/docs/formats.md) states the difference for each family.

UTF-8 detection rejects malformed sequences, overlong encodings, surrogate code points and values above U+10FFFF. A complete JSON object or array is parsed with a recursion bound. JSON scalar values remain text because a lone word or number gives little evidence of a file format. HTML uses selected leading tokens. XML subtypes use a complete root start tag: SVG, XHTML,
and Atom check the relevant namespace; RSS checks an unprefixed version 2.0 root. Prolog comments,
processing instructions, and DTD text do not establish the root type. Generic XML stays ambiguous
so callers can refine it with another detector. These checks do not validate document contents;
the [markup policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/detection.md)
describes namespace, entity, and prolog limits.

## Containers and ambiguity

A ZIP filename alone cannot establish Office or EPUB content. EPUB identification requires a complete supported ZIP directory and an intact first stored `mimetype` entry. Other ZIPs keep a generic type and ambiguity flag. See [ZIP and EPUB](ZIP-and-EPUB) for the checks and restrictions. The detector does not decompress entries or inspect nested archives. Unknown RIFF forms and unknown ISO BMFF brands also preserve ambiguity rather than inventing a subtype.

ELF reads the object-type field using the declared byte order. Relocatable objects,
executables, and core dumps receive specific MIME types. Dynamic ELF stays generic and
ambiguous because shared libraries and position-independent executables share that header
type. Another detector may refine the result. Program and section tables, dynamic tags,
symbols, relocations, and payloads remain unchecked.

Only one result is returned. Polyglots and conflicting embedded formats are not exhaustively enumerated. For BMFF, AVIF brands take precedence over MP4 brands, and M4A takes precedence over generic MP4. Media tracks remain unchecked.

RIFF detection walks outer chunk lengths and their padding extents within the declared container. Nested AVI lists and codec payloads remain unchecked. gzip detection checks optional extra fields, name and comment terminators, and optional header CRCs. Its compressed stream, trailer CRC and concatenated members remain unchecked.

Native FLAC checks STREAMINFO fields and metadata extents. Ogg checks available page boundaries and CRCs; audio specialization requires a complete supported single logical stream. Unknown codecs, prefixes, chained streams and multiplexed layouts stay generic. See [audio detection](Audio-detection) for the supported identification headers and remaining limits.

MP3 requires three complete compatible Layer III frames at computed boundaries, optionally after checked leading ID3v2 extents. ID3 metadata or isolated sync bytes alone do not establish audio. Encoded samples and later frames remain unchecked; see the [MP3 policy](https://github.com/cupidthecat/cupidMIME/blob/main/docs/mpeg.md).

WebM and Matroska use checked EBML document and track metadata. Declared video presence can establish a type in a prefix; audio-only classification requires a complete supported resource view. Unknown layouts/codecs and contradictory metadata prevent that audio-only claim. Media blocks and full schema validation remain unchecked; see [WebM and Matroska](WebM-and-Matroska).

Font detection checks supported SFNT, collection and WOFF directories and readable headers. Shared collection tables require identical sharing metadata. Compressed WOFF data, glyph programs and full conformance remain unchecked. Counts are capped and missing declared payload bytes retain condition flags; see [font detection](Font-detection).

## Standards

[RFC 2045](https://www.rfc-editor.org/rfc/rfc2045) and [RFC 2046](https://www.rfc-editor.org/rfc/rfc2046) define the MIME model and core media types. [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838) covers naming and registration, and the [IANA registry](https://www.iana.org/assignments/media-types/) provides registered names and specification references.

The [WHATWG MIME Sniffing standard](https://mimesniff.spec.whatwg.org/) supplies useful signature and token-boundary rules, but it also addresses browser and HTTP context that this library does not have. CupidMIME does not claim browser algorithm conformance. [Shared MIME-info](https://specifications.freedesktop.org/shared-mime-info/latest/ar01s02.html) describes magic priority, aliases and subclasses; CupidMIME currently has fixed rules and does not load its database.

Do not treat a MIME result as an upload safety verdict. Use the relevant decoder or validator before processing a file. The detector deliberately bounds its reads and parsing work, and leaves many payload checks to those tools.
