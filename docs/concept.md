# RML: Retro Media Library, a standard for preserved media and software

Concept for an open, independent standard. Draft of 29 Nov 2026, prepared for the public repository
`github.com/retro-media-library/rml`. It is written for any maintainer, museum, archive or emulator
project; no implementation is assumed. Open questions are collected in section 18.

---

## 0. Summary

RML is a way to keep and share preserved media (disk, tape, card, ROM and flux images, scans of
manuals, photos of the objects) so that anyone can verify, understand and run them, with any emulator,
for decades. It has five parts that can be adopted separately:

1. **The pack format (RML 2).** A pack is a plain folder with a YAML description. It always keeps the
   **originals** (raw captures, bit for bit) and keeps every **restored** and **derived** version in
   separate trees, joined by a **lineage graph** that records which original each version comes from,
   which tool, version and parameters made it, how well it verified, and which version an emulator
   should start by default.
2. **RMLc, remote media library configurations.** A small YAML document that describes everything
   needed to start a machine exactly as intended (model, settings, attached devices, which layer goes
   into which drive, the view, speed, sound and autostart), validated against the machine description
   an emulator project publishes.
3. **Repositories.** A static, unsigned index (`rml-index/1`) that any web server, git host, object
   store, IPFS gateway or USB stick can carry. **Integrity comes from content hashes**: every reference
   that matters pins a digest.
4. **The registry.** One public list of repositories: who publishes under which namespace, where their
   indices and mirrors are, which digests were observed there, and a search index. It holds no pack
   bytes, verifies no signatures, and its snapshot is itself unsigned and hash-pinned.
5. **Attesting hosts.** Institutions (museums, archives) that validate, scan, review and mirror packs
   may publish signed **attestations** of the copies they serve. Attestations are the only signatures
   in the ecosystem; individual packs and configurations are never signed by their maintainers.

Resolution is one algorithm for every host, behind one URI form
`rml:<namespace>/<name>[@version | @sha256:<digest>][#key=value…]`. A visitor's **wallet** keeps
references with digest pins, not copies. An optional **emulator adapter** extension translates an RMLc
into the launch form of an existing emulator, for hosts that offer a hand-off.

---

## 1. Scope and roles

| Role | Who | Does |
|---|---|---|
| **Maintainer** | a person, group or institution | authors packs and RMLc under one or more namespaces; publishes repositories |
| **Repository** | storage a maintainer controls | serves `rml-index/1` files, manifests and (usually) blobs on one or more backends |
| **Mirror** | anyone | carries a repository's files unchanged; trusted for nothing |
| **Registry operator** | the steward of the public registry | lists namespaces, repositories, endpoints, observed digests, health; runs search; handles delistings |
| **Curating / attesting host** | a museum, archive or library | checks packs in (validation, malware scan, review), mirrors them, serves them under its own access policy, and may publish signed attestations of the copies it serves |
| **Host / emulator** | a web page, a desktop or embedded emulator, a catalogue | reads, resolves, verifies and starts packs; applies its own policy |
| **Emulator project** | the authors of an emulator | publish a **machine description** (models, settings, devices, connectors, slots) that RMLc target |
| **User** | a visitor or collector | keeps a wallet, saves personal configurations, starts packs |

Out of scope: access policy (who may see, run or download what is each host's decision), payment,
accounts, and emulator code. RML packs are data; they never carry code a host executes.

---

## 2. Principles

| # | Principle |
|---|---|
| P1 | **The original is never touched.** Every capture is kept bit for bit, identified by its hash; restorations, conversions and user changes are separate, documented layers. |
| P2 | **Never lose media.** Nothing published is deleted; superseded material is retired, withdrawn material is hidden with its bytes kept. |
| P3 | **A hash is the truth; names, versions and URLs are for finding.** Every reference that matters pins a digest. Transports and mirrors are untrusted. |
| P4 | **Facts, not policy.** A pack states rights and provenance; each host decides access for its users. |
| P5 | **Data, never code.** A pack carries no executable code for the host; autostart is a closed step vocabulary. |
| P6 | **Readable without any particular software in fifty years.** Plain folders, Markdown, YAML/JSON, published media formats; the spec, schema and validator stand alone. |
| P7 | **Federated storage, central discovery.** Bytes live where their maintainer keeps them; one registry says where. Any part can be mirrored and used offline. |
| P8 | **No key handling for maintainers.** Packs are unsigned; trust in a copy comes from digests and, where wanted, from an attesting host's attestation. |
| P9 | **Small, independent changes.** A metadata fix is a revision, a new restoration a minor version; nothing needs a coordinated release. |

---

## 3. Glossary

| Term | Meaning |
|---|---|
| **Artefact** | The thing preserved: a tape side, a disk, a ROM chip, a printed manual, a module. A pack may hold several. |
| **Capture** | One act of reading an artefact into bytes (flux read, tape recording, scan, photo, ROM dump). Its output is an original layer. |
| **Layer** | One file of a pack, pinned by SHA-256 and size. |
| **Original / restored / derived layer** | As captured / content recovered from originals by an interpretation (decoded images, restored tapes, cleaned scans) / transformed for convenience without recovering anything (OCR text, thumbnails, conversions). |
| **Process** | A recorded activity (capture, restoration, derivation, import, assembly) with tools, versions, parameters, agent, date and verification. |
| **Lineage graph** | Artefacts, layers and processes with their `used` / `generated` edges. |
| **Default start** | The layer an emulator loads for an artefact on a given machine. |
| **Pack** | One catalogued unit: a folder with `rml.yaml`. |
| **Manifest / pack digest** | The canonical `rml.json` of one version and revision / its SHA-256. |
| **Version / revision** | Semver of the layer set / a counter of metadata-only edits of one version. |
| **Namespace** | The publisher part of an id, registered in the registry and controlled through an identity proof. |
| **RMLc** | Remote media library configuration: a recipe that starts a machine exactly configured (section 9). |
| **Machine description** | What an emulator project publishes about a machine: models, variants, settings, devices, connectors, slots, speeds, views, step support. RMLc name only what it declares. |
| **Repository / mirror / registry** | As in section 1. |
| **Snapshot** | The state of a repository index or of the registry at one time; unsigned, with a sequence number, pinned by digest. |
| **Observation** | A digest the registry recorded for a repository's snapshot or a pack version's manifest, with the time. |
| **Attestation** | An attesting host's signed statement about a copy it checked in and serves. |
| **Unverified source** | A pack started by digest pin without an attestation the host trusts. |
| **Trust level** | A host's or the registry's classification of a repository (section 11.5). |
| **Wallet** | A user's list of references (with digest pins) and own configurations and derived media. |
| **MyDiff** | A user's change to a medium, stored as a diff against a hash-pinned base. |
| **Adapter** | A translation of an RMLc into an existing emulator's launch form (extension, section 15). |

---

## 4. The specification set

### 4.1 Documents

| Document | Content |
|---|---|
| **RML-CORE** | pack folder, `rml.yaml`/`rml.json`, identifiers, versions, artefacts/layers/processes, provenance, rights, compatibility, status lifecycle, canonical JSON and digests |
| **RML-RUN** | autostart steps, default start, QA checks, the machine adapter interface for emulators |
| **RML-CONFIG** | RMLc and machine descriptions (section 9) |
| **RML-LIBRARY** | presentation hints a reader may ignore: shelves, document kinds, visuals, covers, thumbnails |
| **RML-REPO** | `rml-index/1`, snapshots, blob locations, mirrors, chunk lists, archives |
| **RML-TRUST** | integrity by digests, observations, attestation format, trust vocabulary, unverified-source behaviour |
| **RML-REGISTRY** | the registry data model, snapshot, API, claims, delistings |
| **RML-URI** | `rml:` URIs, https link parameters, the resolution algorithm |
| **RML-ADAPTERS** (extension) | the adapter format, capability matrices, the launch hand-off |
| **Registries** | machines (models, slots, families), media formats, patch formats, artefact kinds, process kinds, verification check kinds, rights statements |
| **Extensions** | namespaced blocks: `x-<namespace>-<name>:`, and registered machine blocks |

### 4.2 Versioning

- `format: rml/2` in `rml.yaml`. A reader refuses a major it does not know and ignores unknown keys within
  a known major. A publisher's own builder may be stricter (refuse unknown keys in its own packs).
- Minor versions add optional fields, registry entries, step and check kinds; a compiled manifest
  records `spec: "2.<minor>"`, the lowest minor whose features it uses.
- Registry entries carry `since` and `status` (`active`, `deprecated`, `withdrawn`); ids are never reused.
- An extension block that changes how a pack must run declares `required: true`; a runner that does not
  know a required block refuses to start the pack and says why.
- Deprecated features are read for the whole major and mapped by the next major's up-converter.

### 4.3 Conformance

| Level | Name | Requirement |
|---|---|---|
| **R0** | Archive reader | verifies every layer's hash and size, reads metadata, lineage and rights, extracts any layer |
| **R1** | Library reader | R0 plus lists packs from a repository index, shows them, respects `superseded` and `withdrawn` |
| **R2** | Runner | R1 plus default start, derived media and patches with base/result checks, autostart steps, RMLc application, refusal of unknown required extensions |
| **R3** | Curating host | R2 plus digest checks against pins and registry observations, check-in, own policy, QA, wallet, mirroring of what it serves; optionally attestation |
| **P1** | Valid publisher | packs pass the validator at a stated level |
| **P2** | Registered publisher | P1 plus a registered repository with an identity proof, every object digest-pinned, published versions never changed |
| **P3** | Preservation publisher | P2 plus originals kept (or an honest reason), complete process records, an independent mirror, a takedown contact |

### 4.4 The validator

One reference validator: `rml validate <path|uri> [--level R2|P3] [--profile <name>] [--json]`, as a
library and a CLI, with a conformance suite of valid and invalid packs, repositories and RMLc with
expected verdicts. **Format rules** (the spec) are separate from **house profiles** (a publisher's own
stricter rules), so no maintainer is failed by another's style rules.

---

## 5. Identifiers, versions, digests, status

- **Pack ids:** `<namespace>/<name>`. `namespace`: `[a-z0-9][a-z0-9-]{1,38}`, registered (section 12.4).
  `name`: `<machine-or-family>.<kind>.<slug>`, for example `example/homecomp.disk.word-processor`.
- **Aliases and moves:** a pack handed to another namespace keeps its old id as an alias; the old
  index publishes a `moved-to` record, confirmed by a registry record.
- **Versions:** semver of the **layer set** (major: a layer leaves the default set or a default start
  changes incompatibly; minor: layers added, such as a new restoration; patch: an identical-content
  repack); `rev` counts metadata-only edits.
- **Digests:** every layer has `sha256` and `size`; digests are also accepted as `sha256:<hex>` so a later
  algorithm can be added in a minor. The **pack digest** is the SHA-256 of the manifest in RFC 8785
  canonical JSON. References are `<id>@<version>` for people and `<id>@sha256:<digest>` for locks; a
  lock always carries the digest.
- **Status:** `active`; `superseded` (`superseded-by`, still resolvable for existing pins, never offered as
  new); `withdrawn` (`{date, reason-code, notice}`: not listed, not started for new users, bytes kept);
  layers that leave a version's set are `retired` and stay in earlier manifests. A published version is
  immutable; a repository keeps serving it or hands it to a mirror and records `archived-at`. There is no
  unpublish.

---

## 6. Pack layout: originals, restorations, derivations

### 6.1 The trees

```
Word Processor 2.0 (1983)/                the pack folder (human title; the id is in rml.yaml)
  rml.yaml                                the description: artefacts, layers, processes, start
  README.md  USAGE.md  CHANGELOG.md       prose (CommonMark; Mermaid allowed)
  original/                               CAPTURES, as received or captured; append-only
    disk-1/                               one folder per artefact
      cap-2026-03-01-flux/                one folder per capture process
        disk-1.scp                        the as-received bytes, original name kept
      photo-2026-03-01-label/
        label.jpg                         a photo of the object is an original too
  restored/                               RESTORATIONS: content recovered from originals
    disk-1/
      r1-flux-decode-1.0.0/               one folder per restoration process
        disk-1.img
        report.md
      r2-flux-decode-1.2.0/               a later restoration: added, never replacing
  derived/                                TRANSFORMATIONS that recover nothing new
    thumbs/  cover/  disk-1/d1-…/         thumbnails, covers, OCR text, conversions, access copies
  docs/                                   writing ABOUT the pack (notes, essays); never an artefact
  shots/                                  emulator screenshots (evidence of QA runs)
  patches/                                diffs for derived media
  extra/                                  anything else, hash-pinned
```

Rules:
1. **By what the bytes are**, not by use. The test between restored and derived: would a better tool
   tomorrow produce a *different* result from the same originals? Yes → restored; no → derived.
2. **Publications are artefacts.** A scanned manual is `original/manual/…`, its cleaned scan
   `restored/manual/…`, its OCR text `derived/manual/…`; `docs/` is only for text about the pack.
3. **Photos of the object are originals**; a drawn face or rendering is derived and labelled.
4. **One process, one folder**, named `cap-<date>-<source>`, `photo-…`, `r<n>-<tool>-<version>`,
   `d<n>-<tool>-<version>`; process ids are never reused within a pack.
5. **Append-only originals.** Every later version lists every earlier original layer with the same hash;
   the validator refuses otherwise. A better capture of the same object is a new capture.
6. **Restorations accumulate**; an older one becomes `superseded`, and is removed from the current set
   only by a major version (its bytes stay in the repository).

### 6.2 The lineage model

```mermaid
flowchart LR
  A(["artefact disk-1 (physical floppy)"])
  CAP["process cap-…-flux<br/>kind: capture<br/>device: flux reader, 5 revolutions"]
  O1[/"original/disk-1/cap-…/disk-1.scp"/]
  R1["process r1-flux-decode-1.0.0<br/>verification: partial, 638 of 640 sectors"]
  R2["process r2-flux-decode-1.2.0<br/>verification: verified, 640 of 640"]
  L1[/"restored/disk-1/r1-…/disk-1.img"/]
  L2[/"restored/disk-1/r2-…/disk-1.img"/]
  A --> CAP --> O1
  O1 --> R1 --> L1
  O1 --> R2 --> L2
  L2 -. "start (homecomp)" .-> S(("Start"))
```

```yaml
artefacts:
  - { id: disk-1, kind: disk, label: "Program disk", physical: { housing: floppy-525, label-text: "WP 2.0" } }
layers:
  - { id: disk-1.cap1, tree: original, artefact: disk-1, path: original/disk-1/cap-2026-03-01-flux/disk-1.scp,
      format: scp, form: flux, sha256: "…", size: 21000000, generated-by: cap-2026-03-01-flux }
  - { id: disk-1.r2.img, tree: restored, artefact: disk-1, path: restored/disk-1/r2-flux-decode-1.2.0/disk-1.img,
      format: img, role: disk, sha256: "…", size: 163840, generated-by: r2-flux-decode-1.2.0 }
processes:
  - id: cap-2026-03-01-flux
    kind: capture
    artefact: disk-1
    device: { kind: flux-reader, revolutions: 5 }
    agent: { name: "a contributor", role: capturer }
    generated: [disk-1.cap1]
  - id: r2-flux-decode-1.2.0
    kind: restoration
    used: [disk-1.cap1]
    tools: [{ id: example/flux-decode, version: 1.2.0, digest: "sha256:…" }]
    parameters: { encoding: mfm, tracks: 40, sides: 2, sector-size: 256 }
    verification:
      status: verified                    # verified | partial | failed | unverified
      checks: [{ kind: sectors, total: 640, recovered: 640 }]
      report: disk-1.r2.report
    generated: [disk-1.r2.img, disk-1.r2.report]
start:
  - machine: homecomp
    artefacts: [{ artefact: disk-1, layer: disk-1.r2.img, slot: drive-0 }]
    policy: explicit                      # explicit | best-verified (opt-in)
    fallbacks: [disk-1.cap1]
```

- **Process kinds** (registry): `capture`, `restoration`, `derivation`, `import` (bytes received already
  processed, history unknown), `assembly` (reconstruction from several sources).
- **Verification check kinds** (registry): `sectors`, `crc`, `records-checksum`, `ocr-confidence`,
  `round-trip`, `pcm-equal`, `reference-match` (a published known-good hash list), `visual-check`.
- **Tools are pinned** (id, version, digest where published) and **parameters are recorded**, so a
  restoration can be rerun and compared.

### 6.3 Honest gaps and re-encodings

- An artefact without any surviving original says `original: unavailable` with `original-reason`; its
  imported image is a `restored` layer of an `import` process, never an original.
- A lossless re-encoding of an original (WAV → FLAC, uncompressed → zipped flux) is a **derived** layer
  with an equivalence proof (`equivalent-to: {layer, by: pcm-sha256 | content-sha256, value}`). **It does
  not count as the original.** Where the as-received bytes are still at a public source but not in the
  pack, the artefact says `original: at-source` with the source and its hash, and a later version adds
  the original.

### 6.4 Default start, re-restoration

- `start` names, per machine, the layer for each artefact and its slot. `explicit` is the default;
  `best-verified` lets a host pick the newest active restoration with the best verification its machine
  can read, and the choice is recorded in the user's wallet so a MyDiff never changes base silently.
- A new restoration with a newer tool adds a process folder and layers, marks the earlier process
  `superseded`, and is a minor version; the validator proves originals unchanged. Changing the default is
  a minor version, or a major one where MyDiffs on the old default must be rebased.

### 6.5 Availability per tree

Originals can be large and can carry other rights than the restored image. A repository declares
availability per tree (`trees: { original: "auth", restored: "open", derived: "open" }`); a thin mirror
may omit `original/` blobs and says so. A layer that is not published at all appears in the manifest as
**a hash without a location** (`availability: restricted`), so lineage stays complete and any holder of a
copy can verify it; whether even that is shown is the pack's choice (`lineage-visibility: full |
hide-restricted`). Hosts apply their own policy per tree.

---

## 7. Metadata

```yaml
format: rml/2
id: example/homecomp.disk.word-processor
version: 2.1.0
rev: 1
kind: disk
title: "Word Processor 2.0"
maker: "Example Software Ltd."
year: 1983
machines: [{ machine: homecomp, models: [homecomp-64], relation: runs-on }]
provides: { formats: [img], platforms: [homecomp-dos] }
provenance: { source: "…", url: "…", retrieved: 2026-03-01, credit: "…" }
rights:
  statement: http://rightsstatements.org/vocab/InC/1.0/
  spdx: null
  holder: "Example Software Ltd."
  class: software                 # software | documentation | firmware | picture | sound
suggested-access:                 # a suggestion for hosts; never binding
  view: anyone
  run: anyone
  download: authorised            # anyone | authenticated | authorised | nobody
status: active
```

- `rights` holds facts; `suggested-access` is the maintainer's suggestion that a host may use to seed its
  own policy and is free to ignore or tighten.
- Compatibility is `machines[]` (with `relation`: `runs-on`, `plugs-into`, `documents`, `requires`,
  `same-family`) and optional `provides` for capability matching.
- People are named only as published credits; contacts live in the registry.

---

## 8. Autostart and QA (RML-RUN, summary)

Autostart is a closed vocabulary of steps played by a runner on the emulated machine: `insert`, `eject`,
`type`, `key`, `wait` (display text, prompt, screen region, time), `power`, `select`, `wind`, `setting`,
`attach`, `speed`, `panel`, `control`. An unknown step is an error, never a silent skip. QA checks run the
autostart and compare what the machine shows (`display`, `printer`, a screen region's hash) with an
expectation; results are recorded per (layer or RMLc digest, emulator build).

---

## 9. RMLc: remote media library configurations

### 9.1 Machine descriptions

An RMLc can only be as precise as the machine it targets. An **emulator project publishes a machine
description** per machine (in its own format, mapped to RML-CONFIG's minimal schema): models, variants,
settings (kind, options, defaults, `apply: live | power-on`, models), attachable devices and the
connectors they plug into, slots (bus, address, accepted media kinds and formats, hot-swap), speeds,
views (surfaces, full-screen choices, looks, monitors), the autostart steps it supports, optional
**open connectors** (section 9.6) and a **safety class** per setting (section 9.4). Ids in a machine
description are its contract: removing or renaming one is a breaking change for the emulator's machine
(or it keeps the old id as an alias).

### 9.2 The schema

An RMLc lives in an `rmlc:` block of any pack (that pack's named configurations) or as a pack of
`kind: rmlc` (a configuration combining several packs). Schema `rmlc/1`:

```yaml
format: rml/2
id: example/acme80.rmlc.dos-fpu
version: 1.0.0
rev: 1
kind: rmlc
title: "Disk OS on the Z80 card, with the floating-point board"
machines: [{ machine: acme80, models: [acme80-disk], relation: runs-on }]
rmlc:
  - name: default                       # the link parameter config=<name>
    target:
      emulator: example-emu             # the emulator project's machine description
      machine: acme80
      description: ">=1.4 <2.0"         # a version range of the machine description, or an exact pin
      model: acme80-disk
    variants: {}
    settings: { cpu-card: z80 }
    devices: { fpu-board: on, speech-board: off }
    media:
      drive-a: { ref: "rml:example/acme80.disk.dos-2@sha256:…", artefact: disk-1 }
      drive-b: { ref: "rml:example/acme80.disk.basic@sha256:…", artefact: disk-1 }
      tape: empty
    view: { mode: fullscreen, fullscreen: screen, surface: crt, keyboard: auto, look: sharp }
    run: { speed: real, start-speed: max, audio: on }
    start:
      power: cold                       # cold | resume (with state:)
      autostart:
        - { wait: { display: "A>", timeout: 120 } }
        - { type: "BASIC\n" }
      ready: { display: "READY" }
    qa: [{ name: "FPU answer", autostart: true, steps: [{ type: "PRINT SQR(2)\n" }], expect: { display: "1.41421" } }]
```

Rules: only ids the machine description declares, for the target model; values legal by its kinds and
options; devices without connector conflicts; media as digest-pinned references (or `self`, or `empty`);
autostart in the RML-RUN vocabulary (`inherit` keeps the pack's own, `none` powers on and waits). A
bundle of media in slots is an RMLc without settings.

### 9.3 Versioning and validation

- An RMLc pack is versioned like any pack (a changed setting, layer, view or autostart: minor; another
  target model or major description range: major), with `rev` and digest pins.
- The validator checks the schema, the target (range satisfiable, model present), every id and value
  against the machine description, device and connector exclusivity, media fit (role and format against
  the slot), safety classes and the step vocabulary; hosts run the same checks before starting.

### 9.4 Safety classes

Each setting, variant and device in a machine description carries `rmlc: allowed | ask | never`
(defaults: hardware, memory, display, input, sound, speed and date `allowed`; anything with effects
outside the emulated machine, such as networking or pointer capture, `ask`; host file or device access and
identifiers licensed software keys on `never`). A host asks the user before applying `ask` items and
refuses `never` items from any RMLc; RMLc from unverified sources are capped at `allowed`.

### 9.5 Applying an RMLc

```mermaid
sequenceDiagram
  participant U as User
  participant H as Host
  participant R as Resolver
  participant M as Emulated machine
  U->>H: open rml:…#config=default
  H->>R: resolve the RMLc pack (digest check)
  H->>H: pick an emulator build in the target range, validate against its machine description
  H->>H: policy: may this user run the target and every referenced layer
  H->>R: resolve and fetch every media layer (verified)
  H->>M: create the model with its variants, apply settings before the first power-on
  H->>M: attach devices, insert media
  U->>H: first gesture (full screen, sound need one in browsers)
  H->>M: power on or restore state, play autostart at start-speed, then speed
```

- Values from an RMLc hold for the session; they never overwrite the user's own saved settings unless
  the user saves them.
- Unknown ids or illegal values refuse the whole RMLc with the reason; only parts marked `optional: true`
  may be skipped, with a notice.
- QA results are recorded per (RMLc digest, emulator build); an untested combination may be marked so.

### 9.6 Extension: adding components

A machine description may **open connectors** for components from a component library the emulator
project maintains (`open: [{ connectors: [slot-5, slot-6], contract: bus-card@1, budget: { power: … } }]`).
An RMLc may then add such components (`components: [{ use: <component>@<exact version>, connector,
params }]`). The validator applies the emulator project's graph checks: connector fit (bus kind and
contract major), one device per connector, no overlapping memory or I/O ranges, free interrupt and DMA
lines, the power budget, legal parameters. Components are **code**, so they are never part of RML: the
emulator project builds and signs them under its own rules; a host loads only components its emulator
project vouches for, and refuses unknown ones. How the code arrives (a composed build of the machine
with the added components, or runtime modules for message-level devices) is the emulator project's
choice. RMLc from unverified sources may not add components.

### 9.7 Personal configurations

A user can save the running machine's recipe as a personal RMLc (`rml:user/<account>/rmlc.<name>`,
`origin: user`): model, variants, settings in effect, devices, each slot's medium as a reference (a
library layer by digest, or the user's own disk or MyDiff by wallet reference), view and speed; never
RAM (a saved state, which an RMLc may reference). It is kept in the wallet, shareable by link or export
(resolving only what each recipient may see), and never in a public index unless a maintainer publishes it.

### 9.8 Links

| Form | Meaning |
|---|---|
| `rml:example/acme80.disk.dos-2#config=fpu` | the pack's own configuration `fpu` |
| `rml:example/acme80.rmlc.dos-fpu` | an RMLc pack, configuration `default` |
| `rml:…#artefact=disk-1&config=x` | fragments as `key=value` pairs; a bare `#name` is an artefact |
| `https://<host>/open?rml=<URI-encoded rml:…>` | a host's https form (hosts may add their own parameters) |

---

## 10. Repositories and storage

### 10.1 `rml-index/1`

```
<repository root>/
  rml-repo.json          namespaces, maintainer, spec version, endpoints, tree availability, rate hints
  snapshot.json          every pack index file by digest + a monotonically increasing sequence number
  index/ex/example/homecomp.disk.word-processor.json   one file per pack (sharded)
  manifests/example/homecomp.disk.word-processor/2.1.0+1.json
  blobs/sha256/9f/9f2c…          optional: the layers, if this backend carries them
  packs/…                        optional: the human-browsable tree
  archives/…                     optional: .rml.zip downloads
```

A pack index lists every version with its manifest digest, status, a summary (title, kind, machines,
formats, rights class), sizes per tree and tree availability. Everything is **unsigned and
digest-pinned**: the snapshot pins index files, index files pin manifests, manifests pin layers. A
client never accepts a lower sequence, nor a published version whose manifest digest differs from the
one it (or the registry) observed before.

### 10.2 Backends

| Backend | Blobs | Notes |
|---|---|---|
| https (any web server, CDN) | `…/blobs/sha256/{hex}` | the reference backend; range requests required for large layers; immutable caching |
| git | in the tree (small packs) | git hosting is just transport |
| git + LFS | LFS objects; LFS oids are SHA-256 of the content | maps one to one |
| object stores | `…/blobs/sha256/{hex}` over https, public or presigned | cold tiers suit `original/` |
| IPFS-style | a CID per layer as a location hint, via https gateways | SHA-256 stays the truth (chunked CIDs differ from file hashes) |
| ftp | read-only legacy mirrors | native hosts only |
| file / USB | the same layout relative to the medium's root | kits and offline copies |
| archives | `.rml.zip`; BagIt (RFC 8493) export; a holey bag with `fetch.txt` as a reference pack | |

### 10.3 Mirrors, caching, integrity, large media

- Mirrors copy files verbatim and are verified by digest; thin mirrors may skip trees.
- Client caches are content-addressed; eviction never removes pinned items (wallet offline copies).
- Every layer is hash-checked before it reaches a machine. Layers read by byte range from a source other
  than the host's own verified store may carry a **chunk list** (`chunks: { size, sha256: <digest of the
  list> }`) so each range is verified.
- Limits a host may lower: 4 GiB per layer, 16 GiB per version, 1 MiB per manifest, 10,000 layers;
  archives with declared decompressed sizes, normalised paths, no links or devices.

---

## 11. Integrity and trust

### 11.1 No per-pack signatures

Packs and RMLc are **not signed** by their maintainers, and repositories are unsigned. Integrity comes
from content hashes: links, wallet entries, locks, collections and RMLc media pin digests. A digest proves
that the bytes are the bytes that were pinned, whoever served them; it does not prove who published them.
Where provenance of a copy matters, it comes from an attesting host (11.3).

### 11.2 Observations

The registry records, at each harvest, every repository's snapshot digest and sequence, and every pack
version's manifest digest (`index-observations`, `manifest-observations`). Because published versions are
immutable, a changed digest for an already-observed version means tampering or an error; resolvers and
the registry flag it. An unpinned reference resolves only to a version and digest the registry observed.

### 11.3 Attesting hosts and attestations

A curating host that checks a pack version in (validation at a stated level, a malware scan, a review,
a copy into its own store) may publish an **attestation**:

```json
{ "rml-attestation": 1, "attester": "<host id in the registry>", "id": "example/homecomp.disk.word-processor",
  "version": "2.1.0", "rev": 1, "manifest": "sha256:…", "layers": "sha256:<digest of the layer list>",
  "source": { "repository": "<repo id>", "observed-snapshot": "sha256:…" },
  "checks": { "validator": "<version>", "level": "R2", "scan": "<scanner and signature date>", "review": "<id>", "qa": "passed" },
  "trust": "reviewed", "checked-in": "2026-12-01T10:00:00Z" }
```

signed with the attesting host's own key (the key's public half listed in its registry record; rotation
by a statement signed by the current and next key; compromise by a statement signed by the other key,
voiding later attestations). An attestation says "this host checked these bytes this way on this date",
nothing about rights. Attestation files are never changed or deleted; withdrawals publish a revocation
statement beside them. How an attesting host keeps its history (an internal append-only record, a public
log) is its choice; a public log is not required.

### 11.4 Unverified sources

| Situation | Behaviour of a host |
|---|---|
| digest-pinned pack, no attestation the host trusts | may start it only where the host allows third-party sources, with a visible **"Unverified source"** note; RMLc from it are capped at `allowed` settings and may not add components |
| unpinned reference | resolved only to the registry's observed digest, shown before start; refused if the repository serves something else |
| attested copy from a trusted attesting host | served under the host's policy |

A curating host serves to its general audience only what it has checked in itself.

### 11.5 Trust vocabulary

| Level | Meaning | Set by |
|---|---|---|
| **unknown** | not in the registry, or delisted | — |
| **registered** | namespace registered with an identity proof, endpoints reachable, observations consistent | the registry |
| **reviewed** | a curating host reviewed the maintainer's rights posture and a sample of packs | each curating host |
| **endorsed** | long-standing, preservation-grade (P3), consistent, takedown contact answers | each curating host |

What each level allows is host policy.

---

## 12. The registry

### 12.1 What it holds

Namespaces (with identity proofs and contacts for takedown), repositories (endpoints per backend,
mirrors, primary), observations, health (last seen, consistency, error rates), declared policy (rights
posture, content policy accepted, takedown contact), attesting hosts and their public keys, a harvested
**search index** of openly published pack summaries, and delisting records. It holds no pack bytes,
no manifests beyond digests and summaries, no credentials, no user data, and no rows of restricted
material. It verifies no signatures.

```mermaid
erDiagram
  MAINTAINER ||--o{ NAMESPACE : controls
  NAMESPACE ||--|{ IDENTITY_PROOF : "proven by"
  NAMESPACE ||--o{ REPO_SERVES : "served by"
  REPOSITORY ||--o{ REPO_SERVES : serves
  REPOSITORY ||--|{ ENDPOINT : "backends + mirrors"
  REPOSITORY ||--o{ INDEX_OBSERVATION : "snapshot digest per harvest"
  REPOSITORY ||--o{ HEALTH_SAMPLE : probed
  REPOSITORY ||--|| POLICY_DECL : declares
  NAMESPACE ||--o{ PACK_ROW : "harvested summaries"
  PACK_ROW ||--o{ MANIFEST_OBSERVATION : "manifest digest per version"
  ATTESTING_HOST ||--|{ HOST_KEY : "publishes"
  NAMESPACE ||--o{ DELISTING : "abuse / takedown"
```

### 12.2 Operation

The source of truth is a public git repository of registry records (one file per namespace, repository
and attesting host), validated in CI and merged automatically when a claim passes its checks; a CI job
writes the static, **unsigned** `snapshot.json` with a sequence number, served under a neutral name and
mirrorable by anyone. An optional API proposes changes and serves search.

### 12.3 Snapshot, offline, registry down

- Each host **pins the digest of the snapshot it last accepted**; software builds ship with a current
  digest. A changed snapshot is fetched and **compared**: a higher sequence, every earlier observation
  unchanged (observations are append-only), records changed only in updatable fields. A snapshot that
  rewrites history is refused and reported.
- A mirror can withhold news but cannot rewrite what a host already saw. On first contact a host could be
  shown a forged registry; digest-pinned content stays safe, and unpinned resolution is shown as
  unverified anyway.
- Registry down: hosts resolve from their pinned snapshot; anything pinned by digest always resolves;
  kits carry a snapshot slice for offline use.

### 12.4 Registering

1. Prove control of an identity: a DNS TXT record (`_rml.<domain>` with a one-time claim code), a
   `/.well-known/rml.json` (RFC 8615), or organisation membership on a code host.
2. Submit the namespace record (repositories, endpoints, policy declaration, takedown contact).
3. CI checks: name free and not confusable, proof valid, index reachable and consistent, content policy
   accepted. Result: `registered`, first observation recorded.

Reserved names (machine ids, maker names, `rml`, `registry`, `admin`, well-known archives) wait for their
holders. Changes use the same proof; a lost identity freezes a record until the stewards decide.
Disputes are logged records.

### 12.5 Search

Harvested rows of openly published packs: id, version, digest, title, maker, year, kind, machines and
models, media formats, artefact kinds, rights class and statement, suggested access, status, repository,
trust level. Served as static shards plus an optional query API. Restricted material is never harvested.

### 12.6 Abuse and takedown

Repositories accept a content policy (no host malware, no personal data beyond credits, no knowingly
unlawful material, truthful rights statements, restricted material never on open endpoints). Takedown
requests go to the maintainer first; the stewards act when the maintainer does not answer in a stated
time or the content is plainly unlawful. The registry can delist a pack, namespace or repository (a
record with a reason code and date) and lower a trust level; it cannot delete third-party bytes. Hosts
propagate delistings with the next snapshot.

### 12.7 The repository interface

- **Browser (read side):** a static reference web app that reads any `rml-index/1` repository and the
  registry's search shards: facets, pack pages with lineage graph, layers per tree with availability,
  rights, versions, configurations with Start buttons that hand a link to a host the user chooses.
- **Workbench (write side):** a reference tool for maintainers (CLI first, a self-hostable web workbench
  later): lineage editor (captures, restorations, derivations), RMLc editor generated from the target
  machine description, diffs of revisions, versions, lineage and configurations, version assignment from
  the layer-set change, export to `rml-index/1`. Curating hosts build their own check-in and review on
  the same validator and, if they attest, their own signing job outside any web application.

---

## 13. Resolution and links

### 13.1 URIs

`rml:<namespace>/<name>[@<version> | @sha256:<pack digest>][#<key>=<value>&…][?repo=<repository id>]`;
`web+rml:` for browser protocol handlers; anything malformed is refused. Hosts offer an https form such as
`https://<host>/open?rml=<URI-encoded>`.

### 13.2 The resolver

```mermaid
sequenceDiagram
  participant H as Host
  participant C as Local cache
  participant G as Registry snapshot (pinned)
  participant R as Repository or mirror
  H->>H: parse the URI or wallet entry
  H->>C: pinned digest cached? then verify and go on
  H->>G: namespace to repositories and observed digests
  H->>R: snapshot, pack index, manifest (digest = pin or observation)
  H->>H: compatibility with the machine, host policy, trust and attestation status
  H->>H: pick layers by the start entry or the RMLc
  H->>R: fetch layers (cache, own mirror, primary, mirrors), verify sha256 and chunks
  H->>H: insert, play autostart, mark untested or unverified where applicable
```

Typed failures: `not-found-or-not-allowed` (one answer, no existence oracle), `withdrawn`,
`digest-mismatch`, `unverified-source`, `snapshot-old-offline`, `layer-unavailable`, `format-unsupported`,
`too-large`.

### 13.3 Browsers

https only (no mixed content); redirects at most 5, https only, to declared endpoints; size prompts and
streaming to browser storage for large layers; back-off on 429/503. Fetching from third-party
repositories needs CORS on those repositories (declared in `rml-repo.json`, checked by the registry's
probe). A curating host may instead mirror everything it serves and keep its pages on its own origin.

### 13.4 Restricted material

A restricted layer is a hash without a location in an open manifest; a private repository is an
`rml-index/1` tree behind authentication (bearer tokens, OAuth 2.0 device flow for native hosts,
presigned URLs). Its registry record may be unlisted (namespace, identity proof and an auth endpoint;
no harvested rows). Only hosts holding a credential resolve it, for users their policy allows.

### 13.5 Content risks

Parsers in memory-safe code inside the emulator's sandbox; archives checked for size, paths and links;
Markdown and Mermaid rendered sanitised; autostart a closed vocabulary; packs carry no host code; files
exported to the user's computer (which may carry guest-era malware) are offered as files with a neutral
warning; curating hosts scan before mirroring.

---

## 14. Wallet semantics

- An entry is a **reference with a pin**: `{ ref, pin: { version, rev, manifest }, start?, via?, label,
  added, offline?, mydiffs? }`. A newer upstream version shows as an update; moving the pin is the user's
  choice; MyDiffs follow rebase rules (never silently).
- Own items (written disks, restorations the user made, dropped packs, personal RMLc) are `rml:user/…`
  entries in the user's storage, never in public indices.
- Sync across devices is a host feature; the portable form is `wallet.json` (entries only, no bytes).
- Offline copies are pinned cache entries; copies of layers the user may run but not download carry a
  **lease** renewed online and dropped when access ends (best effort on the user's own hardware, not DRM).
- Permissions are checked at resolve time; an entry the user can no longer open says so with one neutral
  message and starts nothing.

---

## 15. Extension: launch hand-off and emulator adapters

An **adapter** translates an RMLc plus resolved media into an existing emulator's launch form (argument
vector, configuration file, media placement). Adapters are written **from the emulator's public
documentation only** and record the documents they rely on (URL, version, retrieval date, hash).

- **Adapter file** (`adapters/<emulator>.yaml`): the emulator and versions targeted; a model map; settings,
  devices, media and view/run maps; format conversions it may apply (lossless only); the generated
  **capability matrix** (honoured / approximated / dropped per RMLc part), shown to the user before launch.
- **Hand-off protocol:** the host checks its policy, issues a short-lived single-use launch ticket in a
  link of a dedicated URL scheme; a **launch helper** on the user's computer (registered as that scheme's
  handler) redeems the ticket at the host, fetches and verifies layers, builds the argument vector from the
  adapter's tables (no shell; only whitelisted values; typed keys filtered for the emulator's documented
  syntax), starts the emulator the user installed and configured, and reports what was honoured or
  dropped. The helper never downloads or installs emulators and never runs elevated.
- **Without a helper:** a launch kit (media, generated configuration, how-to text) where the user may
  download every layer in it.
- **Rights:** a hand-off moves bytes out of the host, so it is a **download** in policy terms: allowed only
  where the user may download each layer, or where the user supplies their own copy matched by hash. A
  host shows no third-party option where it would not offer a download.
- **Testing:** vectors (RMLc + files → expected argument vector and configuration) and black-box smoke
  tests with the emulator installed; never the emulator's source.

---

## 16. Governance, licences, project

- **Repository:** `github.com/retro-media-library/rml` (organisation `retro-media-library`), public from
  day one; layout in README.md.
- **Licences:** specification text CC BY 4.0; schemas, validator, examples, reference tools and adapters
  MIT OR Apache-2.0; registry data under CC0 1.0 (decision N2).
- **Changes:** RML change proposals (motivation, change, compatibility, vectors) in the repository;
  minor changes need one conforming implementation and vectors; major changes two independent
  implementations.
- **Stewards:** the founding maintainers until further maintainers join; then a steering group with one
  seat per active P2+ maintainer, lazy consensus; disputes over namespaces decided by the stewards with
  logged records. Details in GOVERNANCE.md.
- **Registries:** additions by pull request with a published reference; ids never reused.
- **Neutrality:** the standard names no implementation, institution or host; examples use the `example`
  namespace and generic machines.

---

## 17. Prior art (public documents and public data formats)

| System | Taken | Avoided |
|---|---|---|
| npm, Cargo / crates.io | namespaced ids, digest-pinned locks, sparse per-package index, yank-not-delete | unpublish; first-come squatting |
| OCI distribution | blobs and manifests by digest, mirrors | registry-only access |
| Debian archive | snapshots with sequence and validity, by-hash paths, untrusted mirrors, archive components as host collections | one central authority |
| Homebrew taps | any git repository as a source, curated core vs third-party | trust by hosting alone |
| TUF | monotonic snapshots, rollback defence (without signing roles here) | maintainer key management |
| Sigstore | signing ergonomics for attesting hosts | mandatory online signing |
| Nix | content-addressed store, caches verified by hash | — |
| Git LFS, IPFS | SHA-256 pointers; CIDs as location hints | P2P as a dependency |
| BagIt, OCFL | checksum manifests, holey bags, append-only versions | the `data/` wrapper as the authoring layout |
| OAIS, PREMIS, W3C PROV | originals as the archival core, representation information, events/agents/rights, entity/activity/agent lineage | heavyweight vocabularies |
| Internet Archive items | original vs derivative files with "made from" | regenerating derivatives in place |
| TOSEC / No-Intro DATs, emulator software lists | known-good dump hashes as `reference-match`; parts per artefact; support status | names as identity |
| Software Heritage SWHID, RFC 6920 | intrinsic identifiers | — |
| rightsstatements.org, SPDX | controlled rights and licence vocabularies | free text as the only record |

---

## 18. Decisions taken and open decisions of the standard

### 18.1 Taken (29 Nov 2026)

- The format is a new major, `rml/2`; the standard lives in the public repository
  `github.com/retro-media-library/rml`; specification text CC BY 4.0, code MIT OR Apache-2.0.
- Namespaced ids `<namespace>/<name>`, namespaces registered with an identity proof.
- **No per-pack signatures**: packs and RMLc are unsigned; integrity by digest pins; **attestations only
  by attesting hosts**; the **registry snapshot is unsigned and hash-pinned** (hosts pin the digest they
  last saw and compare a changed one).
- A lossless re-encoding does not count as the original (`original: at-source` where the original is
  still at its source).
- Explicit default start per machine; automatic choice only as an opt-in.
- Versions track the layer set; a revision counter for metadata; locks pin digests.
- `rml:` URIs, `web+rml:` handlers, https link forms.
- RMLc in both forms (a block in any pack, and `kind: rmlc` packs); RMLc values hold for the session;
  personal RMLc shareable by link, published only by a maintainer.
- RMLc may add components where the machine description opens connectors (extension, 9.6).
- Emulator adapters and the launch hand-off are an extension (section 15); a hand-off counts as a
  download; launch kits only where every layer may be downloaded; no third-party option where no download
  would be offered.

### 18.1a Taken (29 Nov 2026, operator questionnaire; issues #1, #2, #3, #14, #15)

- **N1 — schema `$id`:** `https://retro-media-library.github.io/rml/schema/…` as the stable interim.
  A dedicated neutral domain follows later; the interim ids then stay valid as aliases.
- **N2 — registry data licence:** CC0 1.0.
- **N3 — steering:** the founding maintainers act as stewards. Then each active P2+ maintainer gets
  one steering seat, with lazy consensus (as in GOVERNANCE.md).
- **Q25 — reference implementation order:** **Rust core first** (option b; the concept recommended
  JS first). Browser and JS use comes later from the same core (for example a WASM build).
- **R2 — registry public name:** **RML Registry**.

### 18.2 Open


Ids as in the combined concept, plus N1–N4 for the project itself. Decided items have moved to 18.1a.

| # | Question | Options | Recommendation |
|---|---|---|---|
| N4 | Who operates the reference registry | (a) the project's organisation (static files, CI), transferable to a neutral foundation later; (b) a foundation from day one | (a) (replaces R1) |
| Q7 | Restored/derived rule | (a) "would a better tool give a different result"; (b) two trees only | (a) |
| Q12s | Default suggested access for `original/` | (a) `download: authorised`, view as the pack; (b) no default | (a) |
| Q15 | Leases for offline copies of run-only/restricted layers | (a) leases; (b) no offline copies; (c) no expiry | (a) |
| Q17 | Index format | (a) sparse per pack; (b) one file | (a) |
| Q18 | IPFS | (a) CIDs as hints via gateways; (b) full nodes; (c) none | (a) |
| Q20 | Show restricted layers' existence | (a) per pack, `hide-restricted` default for sensitive classes; (b) never; (c) always | (a) |
| Q21 | Private repository authentication | (a) bearer tokens, OAuth device flow, presigned URLs; (b) brokered only | (a) |
| Q22 | Wallet portability | (a) `wallet.json` of references; (b) none | (a) |
| Q24 | Chunk hashes | (a) required over 64 MiB for range reads from foreign sources; (b) always; (c) none | (a) |
| R3 | Registration mode | (a) self-service auto-merge for `registered`; (b) all reviewed | (a) |
| R4 | Identity proofs | (a) any one of DNS, well-known, code-host org; DNS or well-known for higher levels; (b) DNS only | (a) |
| R6 | Who assigns trust | (a) registry `registered` only, hosts assign `reviewed`/`endorsed`; (b) registry assigns all | (a) |
| R7 | Search scope | (a) openly published rows only; (b) also titles of restricted material | (a) |
| R8 | Takedown procedure | (a) maintainer first with a stated response time, then stewards, logged delistings; (b) stewards directly | (a) |
| C4 | Safety classes in machine descriptions | (a) yes, with defaults; (b) none | (a) |
| C5 | RMLc targeting | (a) a range within a major, exact pin optional; (b) exact only | (a) |
| C6 | Machine-description ids as a checked contract | (a) yes, aliases for renames; (b) no | (a) |
| C9 | Fragment syntax | (a) `key=value` pairs, bare name = artefact; (b) path segments | (a) |
| C12 | Components from other component libraries in one machine | (a) not in this major; (b) allowed when the emulator project vouches | (a) |
| U2 | Where the reference browser lives | (a) beside the registry under the organisation; (b) elsewhere | (a) |
| U6 | Browser shows lineage of restricted layers | (a) as the pack declares (Q20); (b) never | (a) |
