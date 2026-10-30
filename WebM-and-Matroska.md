# WebM and Matroska

CupidMIME uses EBML header and track metadata to distinguish WebM from Matroska and choose an audio or video MIME type. A signature or embedded document-type string alone does not establish the result.

Element identifiers and lengths are decoded with bounds checks. The parser distinguishes a child that exceeds its declared parent from one that merely exceeds the available input window. Reserved identifiers, zero length markers and unsupported widths do not become offsets. The walk is iterative and does not descend into arbitrary media payloads.

The header needs one supported `DocType` and consistent reader/profile fields. Default-valued numeric fields are supported, including empty elements with schema defaults. Unknown document types and newer reader requirements stay ambiguous. Matroska uses the registered `audio/matroska` and `video/matroska` names. WebM uses the audio/video names from the WebM project's guidelines.

## Track evidence

The supported Tracks table checks nonzero track numbers and roles, codec IDs, duplicate/conflicting declarations, and contradictions between declared audio/video settings and roles. Track numbers are checked for uniqueness using bounded stack storage, with a 128-entry inspection cap. WebM currently supports VP8/VP9 video and Opus/Vorbis audio declarations. Other codecs, including AV1, remain unresolved.

A checked declared video track can establish `video/webm` or `video/matroska` even in a prefix. Audio-only classification needs a complete supported Segment view, one complete Tracks table with only audio roles, and a complete input within the scan limit. Prefixes never establish `audio/webm` or `audio/matroska`.

Unknown-sized Segments can close at the end of a complete supplied resource. Unknown-sized children, including Clusters, stop inspection. Multiple documents/Segments, trailing data and unresolved boundaries prevent audio-only classification. These restrictions do not mean every such layout is invalid.

The detector does not decode media blocks, verify EBML CRC values, follow SeekHead/Cues, or validate the full schema. TrackUID uniqueness, block track references, timestamps, codec configuration and enabled-track semantics remain unchecked. The result describes declared metadata rather than proving that the file can play.

Read the [full policy and references](https://github.com/cupidthecat/cupidMIME/blob/main/docs/ebml.md) for the supported EBML profile and condition flags. The tests include exact-allocation prefixes, malformed metadata and independently muxed FFmpeg files under misleading names.
