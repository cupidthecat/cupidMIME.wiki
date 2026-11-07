# Integration

Build with `make`, then link `build/libcupidmime.a` and include `include/cupidmime.h`. The library uses standard C99. Its calls allocate no memory and have no mutable global state, so callers can run independent detections concurrently.

Pass a complete buffer to `cm_detect`, or a known prefix to `cm_detect_prefix`. The caller owns the bytes. Null data is valid only for zero-length input. A null result pointer is an argument error. Both calls inspect at most 1 MiB, and report when their view is partial.

Check the return status before reading the result. `CM_OK` means detection ran; an unknown or malformed file can still return that status. The result includes a static MIME string, evidence category, flags and a reason. Neither result string should be freed. Reason text is diagnostic and may change.

Evidence categories distinguish fallback, text, signature and structural checks. They are not confidence percentages. A structural result means only that the fields listed in the coverage documentation passed their checks. PNG CRCs and image data, for example, are not validated.

Flags may accompany a recognized type. A ZIP local header can establish the ZIP family while its declared entry extends past the supplied bytes. That result has a MIME type and `CM_TRUNCATED`. With `CM_PARTIAL`, this describes the inspection window rather than proving that the original resource is damaged.

Generic XML has an ambiguity flag even when the declaration is readable. A caller using several
detectors can prefer a more specific result. Supported SVG, XHTML, Atom, and RSS root tags
establish a subtype with signature evidence. This is identification of the header, including
complete root tags in known prefixes, rather than validation of the document.

Dynamic ELF returns application/x-elf with CM_AMBIGUOUS. Preserve that flag when combining
detectors so a system backend can distinguish a shared library from a position-independent
executable. Relocatable objects, executables, and core dumps return application/x-object,
application/x-executable, and application/x-coredump respectively. Those header classifications
do not validate the program or its payload.

For command-line use:

```sh
./build/cupidmime file.bin
cat file.bin | ./build/cupidmime -
./build/cupidmime -v -- -unusual-filename
```

Exit status 0 means the input was read successfully. Unknown types and malformed format fields do not change that status. Status 1 reports I/O or allocation errors; status 2 reports invalid usage. CLI filenames are printed literally, so integrations that need machine-readable records should use the library.

Read the [full API contract](https://github.com/cupidthecat/cupidMIME/blob/main/docs/api.md) before depending on result flags or scan limits. The API is still at version 0.1.0 and has no promise of ABI stability across releases.
