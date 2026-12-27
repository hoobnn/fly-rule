<div align="center">

# fly-rule

Routing rules for Surge and mihomo (Clash Meta / OpenClash), aggregated from MetaCubeX, SukkaW, and Aethersailor and synced daily to the `release` branch.

[![build](https://img.shields.io/github/actions/workflow/status/hoobnn/fly-rule/build.yml?branch=main&style=flat-square&label=build)](https://github.com/hoobnn/fly-rule/actions/workflows/build.yml)
[![release](https://img.shields.io/github/last-commit/hoobnn/fly-rule/release?style=flat-square&label=release)](https://github.com/hoobnn/fly-rule/tree/release)
[![Surge](https://img.shields.io/badge/Surge-RULE--SET%20%2F%20DOMAIN--SET-555?style=flat-square)](#surge)
[![mihomo](https://img.shields.io/badge/mihomo-rule--providers%20%C2%B7%20mrs-555?style=flat-square)](#mihomo)
[![license](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)

[简体中文](README.md) · **English**

</div>

**fly-rule** is a free, open-source (AGPL-3.0) routing rule set for Surge and mihomo (Clash Meta) clients. MetaCubeX does not publish Surge-compatible rules, and upstream rule sets use different formats and URLs; this repository handles format conversion, aggregation, and pre-publish validation so Surge and mihomo can share one consistent rule set:

- **Single source**: Collects MetaCubeX, SukkaW, and Aethersailor on one `release` branch with daily automated syncs.
- **Dual-client outputs**: Converts all MetaCubeX geosite / geoip categories to Surge `RULE-SET`, provides `.mrs`, `.yaml`, and `.list` for mihomo, and ships client-adapted builds for Aethersailor.
- **Custom rules**: Maintain one classical source file in `custom/` to generate Surge and mihomo (including `.mrs`) outputs, published in seconds.

## Quick start

All outputs live on the `release` branch under:

```text
https://raw.githubusercontent.com/hoobnn/fly-rule/release/
```

Replace `Proxy` below with your own policy group. **Place all domain rules before IP rules**, and add `no-resolve` to IP rules to avoid premature local DNS lookups.

### Surge

```ini
[Rule]
# --- domain rules ---
DOMAIN-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/sukkaw/surge/domainset/reject.conf,REJECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/openai.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/google.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/cn.conf,DIRECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/geolocation-!cn.conf,Proxy
# --- IP rules (after all domain rules, with no-resolve) ---
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/surge/telegram.conf,Proxy,no-resolve
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/surge/cn.conf,DIRECT,no-resolve
FINAL,Proxy
```

Use `DOMAIN-SET` for SukkaW's `domainset/` files, and `RULE-SET` for `non_ip/` and `ip/`.

### mihomo

```yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    format: text
    interval: 86400
    url: https://raw.githubusercontent.com/hoobnn/fly-rule/release/sukkaw/mihomo/domainset/reject.txt
  openai:
    type: http
    behavior: domain
    format: mrs
    interval: 86400
    url: https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/mihomo/openai.mrs
  cn:
    type: http
    behavior: domain
    format: mrs
    interval: 86400
    url: https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/mihomo/cn.mrs
  geolocation-not-cn:
    type: http
    behavior: domain
    format: mrs
    interval: 86400
    url: "https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/mihomo/geolocation-!cn.mrs"
  telegram-ip:
    type: http
    behavior: ipcidr
    format: mrs
    interval: 86400
    url: https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/mihomo/telegram.mrs
  cn-ip:
    type: http
    behavior: ipcidr
    format: mrs
    interval: 86400
    url: https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/mihomo/cn.mrs

rules:
  - RULE-SET,reject,REJECT
  - RULE-SET,openai,Proxy
  - RULE-SET,cn,DIRECT
  - RULE-SET,geolocation-not-cn,Proxy
  - RULE-SET,telegram-ip,Proxy,no-resolve
  - RULE-SET,cn-ip,DIRECT,no-resolve
  - MATCH,Proxy
```

`.mrs` is recommended (precompiled, compact, and fast to load). Match `behavior` and `format` to each directory:

| Directory | Files | `behavior` | `format` |
| --- | --- | --- | --- |
| `metacubex/geosite/mihomo/` | `.mrs` / `.yaml` / `.list` | `domain` | `mrs` / `yaml` / `text` |
| `metacubex/geoip/mihomo/` | `.mrs` / `.yaml` / `.list` | `ipcidr` | `mrs` / `yaml` / `text` |
| `metacubex/geosite/mihomo-classical/` | `.yaml` / `.list` | `classical` | `yaml` / `text` |
| `sukkaw/mihomo/domainset/` | `.txt` | `domain` | `text` |
| `sukkaw/mihomo/non_ip/` | `.txt` | `classical` | `text` |
| `sukkaw/mihomo/ip/` | `.txt` | `ipcidr` | `text` |
| `aethersailor/rule-mihomo/` | `*_Domain.mrs` / `*_IP.mrs` | `domain` / `ipcidr` | `mrs` |

For `custom/`, see [`custom/README.md`](custom/README.md) (Chinese).

## Upstreams & outputs

| Upstream | Handling |
| --- | --- |
| [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | Converted + mirrored |
| [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe) | Mirrored as-is |
| [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) | Mirrored + adapted builds for each client |

Outputs on `release` follow `<upstream>/<dataset>/<format>/`:

```text
metacubex/geosite/{surge,mihomo,mihomo-classical}/   1800+ categories
metacubex/geoip/{surge,mihomo}/                       260+ categories
metacubex/geo-lite-geosite/, geo-lite-geoip/           30+ categories
sukkaw/{surge,mihomo}/{domainset,non_ip,ip}/
aethersailor/rule/                                    upstream as-is, reference only
aethersailor/rule-surge/                              Surge-adapted build
aethersailor/rule-mihomo/                             mihomo-adapted build
custom/{surge,mihomo}/
```

- **Attribute variants**: 340+ attribute categories (such as `youtube@ads.conf`, `adobe@cn.conf`, `airchina@!cn.conf`) can be referenced directly; `@` and `!` do not need URL encoding.
- **Aethersailor builds**: The raw mirror in `rule/` contains entries that clients cannot load directly—use `rule-surge/` or `rule-mihomo/` instead. For Surge, split files (`Custom_Direct_Domain.list` and `Custom_Direct_Classical_IP.list`) are provided alongside the full `Custom_Direct.list` so domain and IP rules can be placed separately.

## Custom rules

Write a single classical source file in `custom/` (domains and IPs can be mixed). The build generates 8 outputs: 3 for Surge (mixed / domain-only / IP-only) and 5 for mihomo (classical, plus `.yaml` and `.mrs` for both domain and ipcidr). See [`custom/README.md`](custom/README.md) (Chinese).

Changes under `custom/` trigger `custom.yml`, which rebuilds and updates only `custom/` on `release` within seconds without waiting for the daily sync.

## Build & verification

A full local build takes ~15 seconds with no third-party Python dependencies. Compiling `.mrs` requires the `mihomo` binary (`mrs.py` is skipped automatically if it is not installed locally).

```bash
python3 scripts/build.py      # sync upstreams (--only <key>, --offline)
python3 scripts/custom.py     # rebuild custom rules only
python3 scripts/mrs.py        # compile custom mrs outputs (requires mihomo)
python3 scripts/verify.py     # syntax, duplicate, and lossless checks (--only-custom)
python3 scripts/loadcheck.py  # verify real load counts with mihomo (requires mihomo)
python3 scripts/surgecheck.py # verify with Surge CLI (macOS with Surge only)
python3 scripts/guard.py --repo <user>/fly-rule
pnpm lint                     # ruff + markdownlint
```

CI publishes to `release` through two serialized workflows (do not edit `release` directly):

| Workflow | Trigger | Action |
| --- | --- | --- |
| `build.yml` | Daily at 20:30 UTC (04:30 UTC+8) or upstream-related changes | Full sync and rebuild; skipped if unchanged |
| `custom.yml` | Changes to `custom/`, `custom.py`, or `mrs.py` | Updates `custom/` on `release` in place |

Code and docs linting (ruff, markdownlint) runs separately in `lint.yml` on pushes to `main` and does not block publishing.

Every publish runs three hard gates: `verify.py` (syntax and count checks), `loadcheck.py` (real mihomo loading), and `guard.py` (blocks publishing if a category disappears or drops by more than 50%; domain lists that only shrank through deduplication, with unchanged coverage, are allowed). Issues in byte-identical upstream mirrors are logged as warnings without altering upstream content.

Cross-client syntax differences are handled as follows:

| Rule | Surge output | mihomo domain / mrs |
| --- | --- | --- |
| `DOMAIN-KEYWORD` | Kept | Unsupported: excluded from custom; Aethersailor `*kw*` expanded via geosite |
| `DOMAIN-REGEX` (geosite) | Unsupported, skipped and noted in header | Excluded upstream |
| `DST-PORT` / `SRC-IP-CIDR` | Rewritten to `DEST-PORT` / `SRC-IP` | Kept in classical |
| IPv6 written as `IP-CIDR` | Rewritten to `IP-CIDR6` | Kept as-is (mihomo accepts both) |

## FAQ

### How is this different from using upstream directly?

If you only use mihomo and only need MetaCubeX rules, reference [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) directly. Use this repository if you need MetaCubeX in Surge format, or want Surge and mihomo to share one rule set with pre-publish checks.

### Which clients are supported?

- **Surge**: use the `surge/` and `rule-surge/` outputs directly.
- **mihomo (Clash Meta) clients**: OpenClash, Clash Verge Rev, Mihomo Party, FlClash, and other mihomo-based clients all work with the mihomo configuration above (use `aethersailor/rule-mihomo/` for Aethersailor rules).
- **Other clients**: sing-box format is not provided, and Stash, Shadowrocket, and Quantumult X are not separately adapted.

### Why should IP rules go after domain rules with `no-resolve`?

Rules match top to bottom. If an IP rule appears before domain rules—or without `no-resolve`—the client resolves the domain locally first, which can cause DNS leaks or extra latency. Putting domain rules first and adding `no-resolve` to IP rules avoids this.

### Can I fork it to add my own rules?

Yes. Add classical source files under `custom/` (see [`custom/README.md`](custom/README.md) (Chinese)), enable GitHub Actions in your fork, and replace `hoobnn` in the URLs with your GitHub username.

## Disclaimer

This repository only aggregates and converts publicly available routing rule data; it does not provide proxy services, servers, or client software. Rules are provided as-is without warranty of accuracy or freshness, and you are responsible for your own usage and compliance.

If an upstream author considers the mirroring here inappropriate, please open an issue and the relevant content will be removed promptly.

## License

This repository is licensed under [AGPL-3.0](LICENSE).

Upstream rules remain the copyright of their respective authors. Converted outputs retain the source repository and upstream commit in their headers and follow their original licenses:

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat): GPL-3.0
- [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe): AGPL-3.0 (`china_ip.conf` / `china_ip.txt` are licensed under CC BY-SA 2.0 per upstream)
- [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules): CC-BY-SA-4.0
