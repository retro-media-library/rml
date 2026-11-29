# RML — Retro Media Library

*Skeleton for `github.com/retro-media-library/rml` (draft, 29 Nov 2026).*

RML is an open standard for preserving and sharing historic media and software: disk, tape, card, ROM
and flux images, scans of manuals and photos of the objects. An RML pack keeps the **originals**
untouched, keeps every **processed** version (restorations, conversions) beside them with a recorded **lineage**,
and says how to **start** it in an emulator. Packs are plain folders; repositories are static files any
web server, git host, object store or USB stick can carry; integrity comes from content hashes.

> Status: concept. Nothing here is normative yet. See [docs/concept.md](docs/concept.md).

## What is in the standard

| Part | Document |
|---|---|
| Pack format: originals / processed layers, external layers, lineage, identifiers, versions | `spec/core.md` |
| Running: default start, autostart steps, QA | `spec/run.md` |
| RMLc: remote media library configurations, machine descriptions | `spec/config.md` |
| Repositories: `rml-index/1`, backends, mirrors, archives | `spec/repo.md` |
| Integrity and trust: digest pins, observations, attestations | `spec/trust.md` |
| The registry | `spec/registry.md` |
| URIs and resolution | `spec/uri.md` |
| Extension: emulator adapters and launch hand-off | `spec/adapters.md` |
| Presentation hints | `spec/library.md` |

## Repository layout (proposed)

```
rml/
  README.md                  this file
  docs/concept.md            the concept this repository starts from
  GOVERNANCE.md              stewards, decisions, namespaces disputes
  CONTRIBUTING.md            change proposals, registries, conduct
  LICENSES/                  CC-BY-4.0.txt, MIT.txt, Apache-2.0.txt (+ the registry data licence)
  spec/                      the normative documents (CC BY 4.0)
    core.md run.md config.md repo.md trust.md registry.md uri.md adapters.md library.md
    proposals/               RML change proposals (RCP-0001 …)
  schema/                    JSON Schemas (MIT OR Apache-2.0)
    rml-2.json rmlc-1.json rml-index-1.json rml-repo-1.json rml-registry-1.json
    rml-attestation-1.json machine-description-1.json adapter-1.json
  registries/                controlled vocabularies (data)
    machines/ media-formats.yaml patch-formats.yaml artefact-kinds.yaml process-kinds.yaml
    check-kinds.yaml rights-statements.yaml
  examples/                  example packs, RMLc and a small repository (namespace `example`)
  validator/                 the reference validator and CLI (`rml validate`, `rml index`, …)
    vectors/                 the conformance suite: valid and invalid inputs with expected verdicts
  adapters/                  the adapter format, its schema and vectors; adapters listed with their maintainers
  registry/                  the reference registry: records (namespaces/, repositories/, hosts/), CI checks,
                             the snapshot generator, search shards
  browser/                   the static reference browser (later)
```

## Licences

- Specification text (`spec/`, `docs/concept.md`): **CC BY 4.0**.
- Code, schemas, registries, examples, validator, adapters, browser: **MIT OR Apache-2.0**.
- Registry data (`registry/`): CC0 1.0.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Changes to the specification go through RML change proposals in
`spec/proposals/`; registry entries and examples by pull request. Registering a namespace is described in
`spec/registry.md`.

## Governance

Read [GOVERNANCE.md](GOVERNANCE.md).
