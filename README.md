<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="volmap: read-only CUBRID volume inspector">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

Volmap turns an offline CUBRID volume set into a navigable map of Volumes, Sectors, Pages, Files, and records without starting the database or modifying a byte. Inspect the same facts in the terminal UI, from the CLI, in the live web viewer, or as a self-contained HTML report.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Volmap architecture from volume discovery and format decoding to CLI, TUI, and web viewer">
  </picture>
</p>

`src/source.rs` discovers and opens volumes read-only by positional I/O, then `src/format/` decodes pages under the selected profile (`develop` by default or `feat-oos`), decrypting TDE user regions only when a local key file is supplied. `src/inspection.rs` assembles an immutable `GraphView` with typed diagnostics, while `src/follow.rs` polls manifests and debounces new generations during live `serve` sessions. `src/projection.rs` enforces explicit disclosure rules before feeding the CLI, TUI, Axum/React web viewer, and HTML exporter; optional page-buffer observations pass through an isolated `Broker` and never alter disk inspection facts.

## Quickstart

The `just` recipes pin Rust 1.97.1 and the frontend toolchain. The supported release artifact is a static Linux x86-64 musl binary:

```sh
just build-release
```

Run `just --choose` to pick a recipe interactively. Open a stopped database registered with CUBRID:

```sh
./target/x86_64-unknown-linux-musl/release/volmap tui --database demodb
```

Or inspect a copied volume set directly through its volume-info file:

```sh
./target/x86_64-unknown-linux-musl/release/volmap \
  tui --vinf /snapshot/demodb_vinf
```

Every command accepts one of these input forms:

```text
--database NAME [--databases-file FILE]
--vinf PATH [--volume-root DIR]
```

The CLI defaults to the CUBRID `develop` format profile. Pass `--format-profile feat-oos` for volumes created by the experimental OOS branch; Volmap does not infer that choice from the volume header.

## See it in action

### Terminal

Use the arrow keys to move, **Enter** to inspect, and **Esc** or **Backspace** to return.

![Drilling from a Volume into a Sector and Page in the Volmap TUI](docs/images/tui-demo.gif)

### Web

The browser viewer presents the same inspection facts with shareable entity URLs and a full-volume mosaic.

![Inspecting a slotted Page in the Volmap web viewer](docs/images/slotted-page-view.png)

## Usage and options

Volmap can inspect:

- Volume geometry, Sector reservation, and Page allocation
- File ownership and Page-to-table association
- Slotted-page structure, free space, slots, and record layout
- Heap, B-tree, catalog, vacuum, and `REC_BIGONE` overflow metadata
- OOS metadata and chains under `--format-profile feat-oos`
- Validated relocation and overflow chains
- TDE-encrypted Pages when an explicit local key file is supplied (`--tde-keys-file`)
- Typed record values only when the operator explicitly selects that record

Unsupported, encrypted, malformed, or incomplete evidence stays visible as a typed diagnostic instead of being guessed.

Get a human-readable summary:

```sh
volmap summary --vinf /snapshot/demodb_vinf --format human
```

Query one entity as JSON:

```sh
volmap inspect --vinf /snapshot/demodb_vinf page:0:129 --format json
```

Start the live web viewer on loopback:

```sh
volmap serve --vinf /snapshot/demodb_vinf --listen 127.0.0.1:8080
```

Enable the optional CUBRID page-buffer observation overlay by passing both flags together:

```sh
volmap serve --vinf /snapshot/demodb_vinf --listen 127.0.0.1:8080 \
  --runtime-page-buffer --runtime-socket /run/user/1000/cubrid/inspector.sock
```

The viewer verifies the producer's database and volume identities before supplying observations. Select a Page and click **Enable observations** to attach. Runtime attachment accepts loopback or an explicit IPv4 listener (such as `--listen 192.168.4.2:7777`) and rejects wildcard listeners. Direct LAN serving is unauthenticated plain HTTP; use SSH forwarding when keeping `serve` on loopback. There is no socket discovery or environment fallback.

For the local inspector-contract `demodb` setup, run `just user::serve-demodb-overlay` and open `http://192.168.4.2:7777` (an optional positional argument overrides the producer socket). `serve-overlay-preview` and `check-overlay` run against a synthetic fixture preview instead.

The capability endpoint uses bounded admission and returns sanitized, non-cacheable metadata; it never changes inspection facts, outcomes, revisions, TUI, or exports. Page-buffer observations do not prove memory/disk correspondence, commit visibility, durability, or event history.

Create a deterministic, self-contained HTML report:

```sh
volmap export html --vinf /snapshot/demodb_vinf --output report.html \
  --enrich page:0:129
```

Selectors use nonnegative decimal identifiers:

```text
volume:VOLID
sector:VOLID:SECTORID
file:VOLID:FILEID
page:VOLID:PAGEID
slot:VOLID:PAGEID:SLOTID
oos:VOLID:PAGEID:SLOTID
```

## Safety and scope

- Volmap is read-only. It never repairs or writes a CUBRID volume.
- Finite commands require a stopped database, immutable snapshot, or stable copy. If an input changes during inspection, Volmap invalidates the snapshot.
- `serve` follows on-disk changes by default and reports observed disk state, not transactionally committed database state. Pass `--no-follow` for one immutable reading.
- Optional runtime-observation sources are additive. If a source is absent, refuses attachment, or is unsupported, ordinary disk inspection continues with no overlay.
- Raw application bytes, ciphertext, and TDE secrets never appear in output. Decoded values appear only for explicitly selected records.
- The web server has no built-in authentication. Keep it on loopback or place remote access behind SSH, a VPN, firewall, or trusted TLS reverse proxy.
- This project targets two pinned CUBRID volume formats: `develop` commit `cd593bcf2d8643b4698f1cb311c4c23af23a9d57` (CLI default) and `feat/oos` commit `e1e651debf6cc100172bde96603b17424f9c135a` (`--format-profile feat-oos`). A selected profile is never switched automatically; contradictory evidence may emit a diagnostic suggesting an explicit retry with the other profile.

The disclosure policy is documented in [ADR-0001](docs/adr/0001-explicit-target-disclosure.md). See [CONTEXT.md](CONTEXT.md) for vocabulary and [docs/](docs/) for format contracts, design decisions, and research notes.

## Development and license

Run the full local gate before submitting a change:

```sh
just verify
```

After changing `web/src/`, regenerate the committed frontend bundle with `just vite::frontend-generate-artifacts`. `just verify` includes `just frontend-check`.

To regenerate the TUI GIF from a repository-controlled fixture, install `asciinema`, `agg`, and `expect`, then run:

```sh
docs/recordings/record-tui-demo.sh
```

Run `volmap licenses` to print the embedded project and dependency notices. Licensed under Apache-2.0 (`LICENSE`).
