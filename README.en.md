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

**fly-rule** is an open-source (AGPL-3.0) routing rule set for Surge and mihomo (Clash Meta) clients. MetaCubeX does not ship Surge formats, and upstreams differ in layout and URLs; this repo converts, aggregates, and checks them so both clients share one rule set.

## Quick start

All outputs live on the `release` branch under `https://raw.githubusercontent.com/hoobnn/fly-rule/release/`.

Replace `Proxy` with your policy group. **Place all domain rules before IP rules**, and add `no-resolve` to IP rules to avoid premature local DNS lookups.

### Surge

```ini
[Rule]
DOMAIN-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/sukkaw/surge/domainset/reject.conf,REJECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/openai.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/cn.conf,DIRECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/geolocation-!cn.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/surge/telegram.conf,Proxy,no-resolve
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geoip/surge/cn.conf,DIRECT,no-resolve
FINAL,Proxy
```

Use `DOMAIN-SET` for SukkaW's `domainset/`, and `RULE-SET` for `non_ip/` and `ip/`.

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
  - RULE-SET,cn-ip,DIRECT,no-resolve
  - MATCH,Proxy
```

`.mrs` is recommended (compact and fast to load). Directory mapping for `behavior` and `format`:

| Directory | Files | `behavior` | `format` |
| --- | --- | --- | --- |
| `metacubex/geosite/mihomo/` | `.mrs` / `.yaml` / `.list` | `domain` | `mrs` / `yaml` / `text` |
| `metacubex/geoip/mihomo/` | `.mrs` / `.yaml` / `.list` | `ipcidr` | `mrs` / `yaml` / `text` |
| `metacubex/geosite/mihomo-classical/` | `.yaml` / `.list` | `classical` | `yaml` / `text` |
| `sukkaw/mihomo/domainset/` | `.txt` | `domain` | `text` |
| `sukkaw/mihomo/non_ip/` | `.txt` | `classical` | `text` |
| `sukkaw/mihomo/ip/` | `.txt` | `ipcidr` | `text` |
| `aethersailor/rule-mihomo/` | `*_Domain.mrs` / `*_IP.mrs` | `domain` / `ipcidr` | `mrs` |

## Upstreams & layout

Outputs on `release` follow `<upstream>/<dataset>/<format>/`:

```text
metacubex/geosite/{surge,mihomo,mihomo-classical}/   1800+ categories (incl. 340+ attribute variants)
metacubex/geoip/{surge,mihomo}/                       260+ categories
metacubex/geo-lite-geosite/, geo-lite-geoip/           30+ categories
sukkaw/{surge,mihomo}/{domainset,non_ip,ip}/          mirrored as-is
aethersailor/{rule-surge,rule-mihomo}/                client-adapted builds (rule/ is raw upstream)
custom/{surge,mihomo}/                                custom rule outputs
```

- Attribute variants such as `youtube@ads.conf`, `adobe@cn.conf`, and `airchina@!cn.conf` work directly; `@` and `!` need no URL encoding.
- For Aethersailor, use `rule-surge/` or `rule-mihomo/`. Surge also gets split `Custom_Direct_Domain.list` and `Custom_Direct_Classical_IP.list`.
- Custom rules live as single classical files in `custom/` and build into Surge and mihomo (including `.mrs`) outputs on push. See [`custom/README.md`](custom/README.md) (Chinese).

## Build & verification

A full local build takes ~15 seconds using only the Python standard library (`mihomo` is needed for `.mrs` compilation and load checks):

```bash
python3 scripts/build.py      # sync upstreams (--only <key>, --offline)
python3 scripts/custom.py     # rebuild custom rules only
python3 scripts/mrs.py        # compile custom mrs outputs
python3 scripts/verify.py     # syntax, duplicate, and lossless checks
python3 scripts/loadcheck.py  # verify real load counts with mihomo
pnpm lint                     # ruff + markdownlint
```

CI publishes to `release` via `build.yml` (daily at 20:30 UTC) and `custom.yml` (on `custom/` changes); do not edit `release` directly. Every publish passes `verify.py`, `loadcheck.py`, and `guard.py` (blocks missing categories or unexpected drops).

Cross-client syntax differences:

| Rule | Surge | mihomo domain / mrs |
| --- | --- | --- |
| `DOMAIN-KEYWORD` | Kept | Excluded from custom; Aethersailor `*kw*` expanded via geosite |
| `DOMAIN-REGEX` (geosite) | Skipped and noted in header | Excluded upstream |
| `DST-PORT` / `SRC-IP-CIDR` | Rewritten to `DEST-PORT` / `SRC-IP` | Kept in classical |
| IPv6 written as `IP-CIDR` | Rewritten to `IP-CIDR6` | Kept as-is |

## FAQ

**How is this different from using upstream directly?**
If you only use mihomo with MetaCubeX rules, use [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) directly. Use this repo when you want Surge-formatted MetaCubeX rules or one shared, verified rule set across Surge and mihomo.

**Which clients are supported?**
Surge, plus mihomo (Clash Meta) clients such as OpenClash, Clash Verge Rev, Mihomo Party, and FlClash. sing-box format is not provided, and Stash, Shadowrocket, and Quantumult X are not separately adapted.

**Can I fork it to add my own rules?**
Yes. Put classical source files under `custom/` (see [`custom/README.md`](custom/README.md) (Chinese)), enable GitHub Actions in your fork, and replace `hoobnn` in the URLs with your username.

## Disclaimer & license

This repo only aggregates and converts public routing rules; it provides no proxy services or clients. Rules are provided as-is, and usage and compliance are your responsibility. If an upstream author objects to mirroring, open an issue and it will be removed promptly.

Licensed under [AGPL-3.0](LICENSE). Upstream rules remain under their original licenses (headers keep the source repo and commit):

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) (GPL-3.0)
- [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe) (AGPL-3.0; `china_ip.*` under CC BY-SA 2.0)
- [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) (CC-BY-SA-4.0)
