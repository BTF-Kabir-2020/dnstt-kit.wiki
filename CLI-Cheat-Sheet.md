# CLI cheat sheet

> From the `dnstt-kit` folder: `.\dns-cli.cmd ...` or Release `.\dnstt-kit-windows-x64.exe ...`  
> **No args** → starter guide + interactive menu.

```text
dns-cli [--work-dir DIR] [COMMAND]
```

## First steps

```text
dns-cli                 # guide + menu
dns-cli init
dns-cli doctor
dns-cli menu
dns-cli serve           # http://127.0.0.1:8787
dns-cli info
```

## Scan / generate / pipeline

```text
# Huge lists / ~512MB VPS: use low (streams to disk)
dns-cli scan <ips.txt> --preset low --quiet
dns-cli scan <ips.txt> --preset low --limit 50000 --quiet
dns-cli scan <ips.txt> --preset low|normal|fast [--stream] [-j N] [--limit N]

dns-cli resolvers exclude --input resolvers.json --exclude bad.txt
dns-cli generate all|netmod|dmvpn|slipnet-uri --profile NAME ...
dns-cli pipeline run ... --preset low [--auto-archive] [--auto-backup]
dns-cli profiles list|show
dns-cli status
```

## Sanitize (clean IP lists)

```text
# Clean + sort + overwrite original
dns-cli sanitize dnsir.txt --inplace

# Dedup by IP only (ignore port)
dns-cli sanitize dnsir.txt --inplace --dedup-by-ip

# Exclude blacklisted IPs
dns-cli sanitize dnsir.txt --inplace --exclude bad_ips.txt

# Stats only
dns-cli sanitize dnsir.txt --dry-run
```

Large lists / RAM: [docs/MEMORY.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/MEMORY.md)

## Slipnet / archive / backup / clean

```text
dns-cli slipnet which|fetch|probe
dns-cli archive pack|restore|list
dns-cli backup create|list|restore|prune|watch
dns-cli clean [--runs-keep N] [--dry-run]
```

Full reference: [docs/CLI.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/CLI.md) · Flags: [docs/OPTIONS.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/OPTIONS.md) · Env: [docs/ENV.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/ENV.md)
