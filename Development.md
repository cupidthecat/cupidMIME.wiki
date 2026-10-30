# Development

The repository is developed and tested in Linux/WSL. Keep the checkout on the Linux filesystem. Normal builds need a C99 compiler, `make`, and `ar`; sanitizer and fuzzing targets need Clang.

```sh
make clean
make test CC=gcc
make clean
make test CC=clang
make sanitize
make fuzz-smoke
```

Clean between ordinary compiler or flag changes because make does not track command-line settings. Sanitizer artifacts use a separate `build/sanitize/` directory, so `make sanitize` does not change the normal library or CLI. Tests include constructed headers, malformed field values, boundary lengths, Unicode and JSON cases, API errors and deterministic random buffers. Every positive fixture also runs through both APIs at every shorter length in an exact-sized allocation. CI repeats compiler and sanitizer checks, plus a 10,000-run libFuzzer smoke test with synthetic seeds, including an EPUB-container fixture. Sustained fuzzing and a representative licensed corpus remain open work.

ZIP byte fixtures come from Python's independent ZIP writer and are checked into the repository. Python is optional for regenerating them; C tests run without it. They cover stored and compressed mimetype entries, streaming data descriptors and duplicate names, and are deliberately small synthetic containers rather than complete publications.

When adding a format, cite its specification, state exactly which fields the rule checks, and test near-matches as well as positives. A container subtype needs evidence that survives misleading names and truncated metadata. Keep remaining gaps in issues and the coverage documentation.

The README is a short entry point. Put detailed behavior in `docs/` so it can be reviewed with the code. This wiki explains integration and links to those maintained documents. Write claims that can be checked against implementation and tests; avoid presenting header recognition as complete validation.

Current work is tracked in [GitHub issues](https://github.com/cupidthecat/cupidMIME/issues), including ZIP subtype evidence and broader corpus, encoding and format support. The repository has not selected a project license yet.
