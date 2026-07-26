# Quick Start

## Beginner (Windows, easiest)

1. Download `dnstt-kit-windows-x64.exe` from [Releases](https://github.com/BTF-Kabir-2020/dnstt-kit/releases)
2. Also download **Source code (zip)** and extract it (you need `testdata/` and `config/`)
3. Put the `.exe` inside that folder
4. Run with **no args** -> starter guide + interactive **menu**
5. Or run `dnstt-kit-windows-x64.exe serve` -> open http://127.0.0.1:8787

## From source

```powershell
cd ...\dnstt-kit
cargo build -p dns-cli --release

.\dns-cli.cmd doctor
.\dns-cli.cmd serve --bind 127.0.0.1:8787
.\dns-cli.cmd menu
```

## First useful commands

```powershell
.\dns-cli.cmd doctor
.\dns-cli.cmd scan testdata\dns_sample.txt --preset low --limit 3 --quiet
.\dns-cli.cmd generate all --profile demo --resolvers testdata\resolvers_sample.json --limit 10
```

Generate writes **DMVPN** links (`sn://dnstt?`) under `configs/dmvpn/` (+ per-resolver `per/*.sn` files) and (by default) a dated root `DMVPN/<timestamp>_<batch>_<remark>/` bundle — alongside NetMod (`dns://`) and SlipNet (`per/*.slipnet`). Each run shares a batch tag in display names (e.g. `Remark-K7HM-01`) — see docs/CLIENTS.md.

For huge IP lists on a small VPS, keep `--preset low --quiet` (streams to disk). See [FAQ](FAQ) — [docs/MEMORY.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/MEMORY.md).

Default sample profile is `demo` (`*.example.com` — edit `config/profiles.json`).

Full walkthrough: [docs/TUTORIAL.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/TUTORIAL.md) — Docker: [docs/DOCKER.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/DOCKER.md)
