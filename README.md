<div align="center">

# fly-rule

面向 Surge 与 mihomo（Clash Meta / OpenClash）的分流规则集，聚合 MetaCubeX、SukkaW 与 Aethersailor 上游，每日自动同步至 `release` 分支。

[![build](https://img.shields.io/github/actions/workflow/status/hoobnn/fly-rule/build.yml?branch=main&style=flat-square&label=build)](https://github.com/hoobnn/fly-rule/actions/workflows/build.yml)
[![release](https://img.shields.io/github/last-commit/hoobnn/fly-rule/release?style=flat-square&label=release)](https://github.com/hoobnn/fly-rule/tree/release)
[![Surge](https://img.shields.io/badge/Surge-RULE--SET%20%2F%20DOMAIN--SET-555?style=flat-square)](#surge)
[![mihomo](https://img.shields.io/badge/mihomo-rule--providers%20%C2%B7%20mrs-555?style=flat-square)](#mihomo)
[![license](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE)

**简体中文** · [English](README.en.md)

</div>

**fly-rule** 是一套开源（AGPL-3.0）的分流规则集，面向 Surge 与基于 mihomo（Clash Meta）内核的客户端。MetaCubeX 不提供 Surge 格式，各家规则的地址和写法也不统一；本项目负责格式转换、多源汇总与发布前校验，让两端共用同一套规则。

## 快速开始

所有产物都在 `release` 分支，URL 前缀为 `https://raw.githubusercontent.com/hoobnn/fly-rule/release/`。

把示例里的 `Proxy` 换成你的策略组名。**所有域名规则必须放在 IP 规则前面**，且 IP 规则要加 `no-resolve`，避免提前触发本地 DNS 解析。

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

SukkaW 的 `domainset/` 用 `DOMAIN-SET`，`non_ip/` 和 `ip/` 用 `RULE-SET`。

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

优先用 `.mrs`（体积小、加载快）。各目录对应的 `behavior` 与 `format`：

| 目录 | 文件 | `behavior` | `format` |
| --- | --- | --- | --- |
| `metacubex/geosite/mihomo/` | `.mrs` / `.yaml` / `.list` | `domain` | `mrs` / `yaml` / `text` |
| `metacubex/geoip/mihomo/` | `.mrs` / `.yaml` / `.list` | `ipcidr` | `mrs` / `yaml` / `text` |
| `metacubex/geosite/mihomo-classical/` | `.yaml` / `.list` | `classical` | `yaml` / `text` |
| `sukkaw/mihomo/domainset/` | `.txt` | `domain` | `text` |
| `sukkaw/mihomo/non_ip/` | `.txt` | `classical` | `text` |
| `sukkaw/mihomo/ip/` | `.txt` | `ipcidr` | `text` |
| `aethersailor/rule-mihomo/` | `*_Domain.mrs` / `*_IP.mrs` | `domain` / `ipcidr` | `mrs` |

## 上游与目录

`release` 分支按 `<上游>/<数据集>/<格式>/` 组织：

```text
metacubex/geosite/{surge,mihomo,mihomo-classical}/   1800+ 类（含 340+ 带属性变体）
metacubex/geoip/{surge,mihomo}/                       260+ 类
metacubex/geo-lite-geosite/, geo-lite-geoip/           30+ 类
sukkaw/{surge,mihomo}/{domainset,non_ip,ip}/          原样镜像
aethersailor/{rule-surge,rule-mihomo}/                双端适配版（rule/ 为上游原样）
custom/{surge,mihomo}/                                自定义规则产物
```

- 属性变体可直接引用，如 `youtube@ads.conf`、`adobe@cn.conf`、`airchina@!cn.conf`，URL 中的 `@` 和 `!` 无需转义。
- Aethersailor 请按端选用 `rule-surge/` 或 `rule-mihomo/`；Surge 侧额外提供拆分的 `Custom_Direct_Domain.list` 与 `Custom_Direct_Classical_IP.list`。
- 自定义规则只需在 `custom/` 维护一份 classical 源文件，推送后由 CI 秒级生成 Surge 和 mihomo（含 `.mrs`）产物，写法见 [`custom/README.md`](custom/README.md)。

## 构建与校验

本地全量构建约 15 秒，只用 Python 标准库；编译 `.mrs` 和实载核对需要本机安装 `mihomo`：

```bash
python3 scripts/build.py      # 同步上游（支持 --only <key>、--offline）
python3 scripts/custom.py     # 只重建自定义规则
python3 scripts/mrs.py        # 编译 custom 的 mrs
python3 scripts/verify.py     # 语法、重复与无损校验
python3 scripts/loadcheck.py  # 用 mihomo 实载核对条数
pnpm lint                     # ruff + markdownlint
```

CI 通过 `build.yml`（每天北京时间 04:30）和 `custom.yml`（`custom/` 改动时触发）发布到 `release` 分支（请勿手改 `release`）。每次发布前会经过 `verify.py`、`loadcheck.py` 和 `guard.py`（防止类别消失或条数异常骤降）三道检查。

双端语法差异处理：

| 规则 | Surge | mihomo domain / mrs |
| --- | --- | --- |
| `DOMAIN-KEYWORD` | 保留 | custom 剔除；Aethersailor `*kw*` 按 geosite 展开 |
| `DOMAIN-REGEX`（geosite） | 跳过并在文件头注明 | 上游已排除 |
| `DST-PORT` / `SRC-IP-CIDR` | 改写为 `DEST-PORT` / `SRC-IP` | classical 原样保留 |
| IPv6 写作 `IP-CIDR` | 改写为 `IP-CIDR6` | 原样保留 |

## 常见问题

**和直接用上游有什么区别？**
只用 mihomo 且只需要 MetaCubeX，直接用 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 即可。需要 Surge 格式的 MetaCubeX 规则，或希望 Surge 和 mihomo 共用一套规则与发布校验时，用本项目更省事。

**支持哪些客户端？**
支持 Surge，以及所有基于 mihomo（Clash Meta）内核的客户端（OpenClash、Clash Verge Rev、Mihomo Party、FlClash 等）。不提供 sing-box 格式，也不针对 Stash、Shadowrocket、Quantumult X 单独适配。

**怎么 fork 后加自己的规则？**
在 `custom/` 下写 classical 源文件（见 [`custom/README.md`](custom/README.md)），开启 fork 仓库的 GitHub Actions，再把配置里的 `hoobnn` 换成你的用户名即可。

## 免责声明与许可证

本项目仅整理并转换公开的分流规则数据，不提供代理服务或客户端软件，规则按现状提供，使用风险与合规责任由使用者自行承担。如上游作者认为镜像方式不妥，请提 issue，我们会及时移除。

本仓库采用 [AGPL-3.0](LICENSE) 开源；各上游规则版权归原作者所有，产物文件头保留来源与 commit，遵循原协议：

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（GPL-3.0）
- [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe)（AGPL-3.0；`china_ip.*` 为 CC BY-SA 2.0）
- [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules)（CC-BY-SA-4.0）
