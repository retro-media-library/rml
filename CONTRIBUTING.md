# Contributing (skeleton)

*Draft for `github.com/retro-media-library/rml`, 29 Nov 2026.*

## Ways to contribute

- **Change proposals** to the specification: copy `spec/proposals/TEMPLATE.md` to `RCP-<next number>.md`
  with motivation, the change, compatibility, and test vectors. Open a pull request; discussion happens
  there.
- **Registry entries** (machines, media formats, patch formats, artefact, process and check kinds): a
  pull request with a published reference for the format or machine. Ids are never reused.
- **Examples and vectors:** valid and invalid packs, repositories and RMLc with their expected verdicts.
- **Validator and tools:** pull requests with tests.
- **Adapters:** the adapter *format* lives here; each adapter names its maintainer, who decides whether it
  accepts outside contributions.
- **Registering a namespace:** follow `spec/registry.md` (identity proof, record, CI checks).

## Rules

- English for all documents and code comments.
- Specification text under CC BY 4.0; code under MIT OR Apache-2.0. By contributing you agree to these
  licences (no CLA).
- Examples use the `example` namespace and generic machines; no real institution, host or person.
- Emulator adapters and anything about third-party emulators are written from public documentation only;
  never from an emulator's source code. Cite the documents (URL, version, retrieval date, hash).
- No media whose redistribution is not clearly allowed in examples or vectors; use generated fixtures.
