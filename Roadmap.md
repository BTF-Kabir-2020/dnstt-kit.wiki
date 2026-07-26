# Roadmap & status

**Tagged Release:** [v0.1.6](https://github.com/BTF-Kabir-2020/dnstt-kit/releases/tag/v0.1.6) · **`main` crate version:** v0.1.6

## Shipped (v0.1.x)

- [x] Cargo workspace: `dns-cli` + `scanner-core`
- [x] Scan presets `low` / `normal` / `fast`
- [x] Low-RAM scale scan: line-by-line input, bounded in-flight tasks, stream results to disk (`--preset low` / `--stream`)
- [x] Generate **NetMod** (`dns://`), **DMVPN** (`sn://dnstt?`), **SlipNet** URI
- [x] Shared **batch tag** + index on display names (`Remark-K7HM-01`) so same-day runs do not collide
- [x] Pipeline (`pipeline run`) with soft-fail slipnet
- [x] Offline-first slipnet vendor layout + opt-in fetch
- [x] Interactive menu + localhost web UI
- [x] Archive / backup / clean + SQLite run history
- [x] Cross-platform CI + Release binaries (Windows / Linux / macOS + Android `.so`)
- [x] FFI shared library (`scanner_core`) + Python notes
- [x] Decode / verify for `dns://`, `slipnet://`, `sn://dnstt?`
- [x] Per-resolver individual config files: DMVPN (`per/*.sn`), SlipNet (`per/*.slipnet`)

## Near-term ideas (good PR targets)

- [ ] More beginner-friendly Guide tab content / screenshots
- [ ] Extra smoke coverage for generate + pipeline edge cases
- [ ] Clearer doctor messages when `config/` or `testdata/` is missing
- [ ] Optional Termux / aarch64 usage notes in wiki
- [ ] Optional streaming FFI API (not full JSON in one blob)

## Intentionally not doing (for now)

- Mandatory GitHub download of slipnet at runtime
- Merging into other monorepos
- Rewriting slipnet itself in Rust
- One “universal” binary for all platforms
- Claiming multi‑million scans are “fast” on a single core (RAM can stay flat; wall-clock is still network-bound)
- Advertising unsupported third-party client formats until a concrete exporter exists

Design principles stay: **offline-first**, **optional network**, **soft failure**, **low-RAM stream presets**.

See also: [CONTRIBUTING](Contributing) · [Docs index](Docs-Index)
