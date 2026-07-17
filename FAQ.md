# FAQ

## Antivirus quarantines the Windows exe

Unsigned Rust CLIs sometimes get heuristic hits (e.g. Defender “generic”). Release builds are plain GitHub Actions artifacts (no UPX). Options:

1. Build yourself: `cargo build -p dns-cli --release`
2. Allowlist after verifying [release checksums](https://github.com/BTF-Kabir-2020/dnstt-kit/releases) (`SHA256SUMS.txt`)

## Where do I put the binary?

Next to `testdata/` and `config/` from the source zip (or a full clone). Running from an empty folder will fail doctor / profiles.

## What is the `demo` profile?

Sample profile pointing at `*.example.com`. Edit `config/profiles.json` (or copy from `profiles.example.json`) for real domains / keys.

## Do I need slipnet?

No. Scan + generate work without it. Slipnet is optional e2e; fetch is opt-in. See [docs/SLIPNET.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/SLIPNET.md).

## Low RAM / multi-million IP list?

Use `--preset low` (or `--stream`). The scanner reads the file line-by-line, keeps only a bounded number of tasks in flight, and writes results to disk as they arrive — peak RAM stays roughly O(workers), not O(file size). Details: [docs/MEMORY.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/MEMORY.md).

```text
dns-cli scan huge.txt --preset low --quiet
dns-cli scan huge.txt --preset low --limit 50000 --quiet
```

## Docker?

See [docs/DOCKER.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/DOCKER.md).

## Can I embed the scanner?

Yes — `scanner_core` shared library (Windows DLL / Linux `.so` / macOS `.dylib` / Android `.so`). See [docs/FFI_PYTHON.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/FFI_PYTHON.md).

## Commercial use?

Not allowed under the project [LICENSE](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/LICENSE). Personal / educational / research only.
