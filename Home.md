# dnstt-kit wiki

DNSTT toolkit in Rust: scan DNS resolvers, generate **NetMod** (`dns://`), **DMVPN** (`sn://dnstt?`), and **SlipNet** configs, optional offline slipnet, localhost web UI, backup helpers, Docker.

**Repo:** [BTF-Kabir-2020/dnstt-kit](https://github.com/BTF-Kabir-2020/dnstt-kit) · **Releases:** [v0.1.5](https://github.com/BTF-Kabir-2020/dnstt-kit/releases/tag/v0.1.5) · crate **v0.1.5**

---

## Start here

| Page | What it covers |
|------|----------------|
| [Quick-Start](Quick-Start) | Download, first run, menu / web UI |
| [Sanitize](Sanitize) | Clean & sort IP lists (dedup, exclude) |
| [Roadmap](Roadmap) | Current status and planned work |
| [CLI-Cheat-Sheet](CLI-Cheat-Sheet) | Common commands |
| [Web-UI](Web-UI) | Local panel at `127.0.0.1:8787` |
| [FAQ](FAQ) | Antivirus, profiles, slipnet, Docker, low RAM |
| [Docs-Index](Docs-Index) | Links into `docs/` in the main repo |
| [Contributing](Contributing) | PRs, tests, license notes |

---

## What this kit does

```text
IP list -> scan (scanner-core) -> resolvers.json
       -> [optional] slipnet e2e
       -> generate NetMod (dns://) / DMVPN (sn://dnstt?) / SlipNet
       -> runs/<id>/configs/{netmod,dmvpn,slipnet}/ + DMVPN/<timestamp>_<batch>_<remark>/
```

- Presets: `low` / `normal` / `fast` — **`low` streams to disk** (line-by-line; RAM ~ O(workers); good for huge lists on small VPS). Details: [docs/MEMORY.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/MEMORY.md)
- Offline-first slipnet under `vendor/slipnet/` (fetch is opt-in)
- Shared library FFI for Python / JNI / Android (small lists; not for multi-million JSON dumps)
- CI for Windows / Linux / macOS (+ aarch64)

---

## License & disclaimer

Non-commercial — see [LICENSE](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/LICENSE). AS IS for personal / educational / research use. No warranty.

Maintainer: [BTF Kabir](https://github.com/BTF-Kabir-2020)
