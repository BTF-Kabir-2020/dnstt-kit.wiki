# Web UI

## Run

```powershell
.\dns-cli.cmd serve --bind 127.0.0.1:8787
# or: dnstt-kit-windows-x64.exe serve
```

Open: http://127.0.0.1:8787

## Tabs

**Start** · **Options** · **Guide** · **Status**  
(labels: English / Finglish for beginners)

On **Options**, free CLI samples include **flat dns.txt** (`generate dns` — v0.1.7+).

## Security (defaults)

- Binds to **localhost** by default
- Absolute `work_dir` masked in API responses
- Relative paths only (`..` rejected)
- Optional token: `DNS_CLI_WEB_TOKEN`

Details: [SECURITY.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/SECURITY.md) · [docs/SECURITY_WEB.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/SECURITY_WEB.md)

## Style (offline)

| File | Role |
|------|------|
| `dns-cli/static/tailwindcss.js` | offline Play CDN copy |
| `dns-cli/static/site.css` | buttons / panel |
| `dns-cli/static/index.html` | loads `/tailwindcss.js` |

More: [docs/WEB.md](https://github.com/BTF-Kabir-2020/dnstt-kit/blob/main/docs/WEB.md)
