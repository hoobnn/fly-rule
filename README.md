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

**fly-rule** 是一套免费开源（AGPL-3.0）的分流规则集，面向 Surge 以及所有基于 mihomo（Clash Meta）内核的客户端。MetaCubeX 上游不提供 Surge 格式，各家规则的 URL 与写法也不统一；本项目负责格式转换、多源汇总与发布前校验，让 Surge 和 mihomo 共用同一套规则：

- **统一来源**：将 MetaCubeX、SukkaW、Aethersailor 汇总到同一 `release` 分支，每日自动同步。
- **双端适配**：MetaCubeX 的 geosite / geoip 全部转为 Surge `RULE-SET`；mihomo 提供 `.mrs`、`.yaml`、`.list` 三种格式；Aethersailor 分别提供双端可用版本。
- **自定义规则**：在 `custom/` 维护一份 classical 源文件，自动生成 Surge 与 mihomo（含 `.mrs`）产物并秒级发布。

## 快速开始

所有产物均位于 `release` 分支，URL 前缀为：

```text
https://raw.githubusercontent.com/hoobnn/fly-rule/release/
```

将下例中的 `Proxy` 替换为你的策略组名。**所有域名规则须排在 IP 规则之前**，且 IP 规则需加 `no-resolve`，否则会提前触发本地 DNS 解析。

### Surge

```ini
[Rule]
# --- 域名类 ---
DOMAIN-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/sukkaw/surge/domainset/reject.conf,REJECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/openai.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/google.conf,Proxy
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/cn.conf,DIRECT
RULE-SET,https://raw.githubusercontent.com/hoobnn/fly-rule/release/metacubex/geosite/surge/geolocation-!cn.conf,Proxy
# --- IP 类（放在所有域名规则之后，并加 no-resolve）---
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

优先推荐使用 `.mrs`（预编译格式，体积小、加载快）。配置时需确保目录与 `behavior` / `format` 对应：

| 目录 | 文件 | `behavior` | `format` |
| --- | --- | --- | --- |
| `metacubex/geosite/mihomo/` | `.mrs` / `.yaml` / `.list` | `domain` | `mrs` / `yaml` / `text` |
| `metacubex/geoip/mihomo/` | `.mrs` / `.yaml` / `.list` | `ipcidr` | `mrs` / `yaml` / `text` |
| `metacubex/geosite/mihomo-classical/` | `.yaml` / `.list` | `classical` | `yaml` / `text` |
| `sukkaw/mihomo/domainset/` | `.txt` | `domain` | `text` |
| `sukkaw/mihomo/non_ip/` | `.txt` | `classical` | `text` |
| `sukkaw/mihomo/ip/` | `.txt` | `ipcidr` | `text` |
| `aethersailor/rule-mihomo/` | `*_Domain.mrs` / `*_IP.mrs` | `domain` / `ipcidr` | `mrs` |

`custom/` 的引用方式见 [`custom/README.md`](custom/README.md#怎么引用)。

## 上游与产物

| 上游 | 处理方式 |
| --- | --- |
| [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | 转换 + 镜像 |
| [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe) | 原样镜像 |
| [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) | 镜像，并生成双端适配版 |

`release` 分支的目录结构为 `<上游>/<数据集>/<格式>/`：

```text
metacubex/geosite/{surge,mihomo,mihomo-classical}/   1800+ 类
metacubex/geoip/{surge,mihomo}/                       260+ 类
metacubex/geo-lite-geosite/, geo-lite-geoip/           30+ 类
sukkaw/{surge,mihomo}/{domainset,non_ip,ip}/
aethersailor/rule/                                    上游原样，仅供对照
aethersailor/rule-surge/                              Surge 适配版
aethersailor/rule-mihomo/                             mihomo 适配版
custom/{surge,mihomo}/
```

- **属性变体**：支持直接引用 340+ 个带属性类别，如 `youtube@ads.conf`、`adobe@cn.conf`、`airchina@!cn.conf`，URL 中的 `@` 和 `!` 无需转义。
- **Aethersailor 适配**：原样镜像 `rule/` 中包含部分客户端不兼容的条目，请按端选用 `rule-surge/` 或 `rule-mihomo/`。Surge 侧额外提供拆分的 `Custom_Direct_Domain.list` 与 `Custom_Direct_Classical_IP.list`，方便将域名与 IP 规则分开放置；完整版 `Custom_Direct.list` 仍予保留。

## 自定义规则

在 `custom/` 下编写一份 classical 源文件（域名与 IP 可混写），构建时会自动生成 8 份产物：Surge 3 份（混合 / 仅域名 / 仅 IP）和 mihomo 5 份（classical，以及 domain / ipcidr 各自的 `.yaml` 与 `.mrs`）。详见 [`custom/README.md`](custom/README.md)。

修改 `custom/` 会触发 `custom.yml`，仅重建并更新 `release` 中的 `custom/`，几秒内生效，无需等待每日同步。

## 构建与校验

本地全量构建约 15 秒，不依赖第三方 Python 包；编译 `.mrs` 需要 `mihomo` 可执行文件（本地未安装时 `mrs.py` 会自动跳过）。

```bash
python3 scripts/build.py      # 同步上游（支持 --only <key>、--offline）
python3 scripts/custom.py     # 只重建自定义规则
python3 scripts/mrs.py        # 编译 custom 的 mrs（需 mihomo）
python3 scripts/verify.py     # 语法、重复与无损校验（支持 --only-custom）
python3 scripts/loadcheck.py  # 用 mihomo 实际加载并核对条数（需 mihomo）
python3 scripts/surgecheck.py # 用 Surge CLI 复核（仅限安装 Surge 的 Mac）
python3 scripts/guard.py --repo <user>/fly-rule
pnpm lint                     # ruff + markdownlint
```

CI 通过两个串行 workflow 发布到 `release` 分支（请勿直接修改 `release`）：

| workflow | 触发条件 | 说明 |
| --- | --- | --- |
| `build.yml` | 每天北京时间 04:30（UTC 20:30）或上游相关改动 | 全量同步并更新 `release`，无变化则跳过 |
| `custom.yml` | `custom/`、`custom.py` 或 `mrs.py` 改动 | 仅替换 `release` 中的 `custom/` |

代码与文档检查（ruff、markdownlint）由 `lint.yml` 在推送 `main` 时单独执行，不阻塞发布。

每次发布前都会执行三项强制门禁：`verify.py`（条数与语法检查）、`loadcheck.py`（mihomo 实载核对）和 `guard.py`（防止类别消失或条数骤降超过 50%；域名规则仅因去重变少、匹配范围不变时放行）。原样镜像若存在上游问题仅告警记录，不作篡改。

双端语法差异的转换处理如下：

| 规则 | Surge 产物 | mihomo domain / mrs |
| --- | --- | --- |
| `DOMAIN-KEYWORD` | 保留 | 不支持：custom 中剔除；Aethersailor 的 `*kw*` 按 geosite 展开 |
| `DOMAIN-REGEX`（geosite） | 不支持，跳过并在文件头注明 | 上游已排除 |
| `DST-PORT` / `SRC-IP-CIDR` | 改写为 `DEST-PORT` / `SRC-IP` | classical 原样保留 |
| IPv6 写作 `IP-CIDR` | 改写为 `IP-CIDR6` | 原样保留（mihomo 兼容） |

## 常见问题

### 和直接用上游有什么区别？

如果只用 mihomo 且只需要 MetaCubeX 规则，直接引用 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 即可。需要 Surge 格式的 MetaCubeX 规则，或希望 Surge 与 mihomo 共用一套规则与发布校验时，更适合用本项目。

### 支持哪些客户端？

- **Surge**：直接使用各目录下的 `surge/`、`rule-surge/` 产物。
- **mihomo（Clash Meta）内核客户端**：OpenClash、Clash Verge Rev、Mihomo Party、FlClash 等均可按上文 mihomo 方式引用（Aethersailor 规则请使用 `aethersailor/rule-mihomo/`）。
- **其他客户端**：不提供 sing-box 格式，也不针对 Stash、Shadowrocket、Quantumult X 单独适配。

### 为什么 IP 规则要放在域名规则后面并加 `no-resolve`？

规则按自上而下的顺序匹配。如果在域名规则之前遇到 IP 规则，或不加 `no-resolve`，客户端会先在本地对域名发起 DNS 解析，容易触发 DNS 污染或额外延迟。把域名规则放前面、IP 规则加 `no-resolve` 可以避免这个问题。

### 如何 fork 后添加自己的规则？

在 `custom/` 下编写 classical 源文件（见 [`custom/README.md`](custom/README.md)），开启 fork 仓库的 GitHub Actions，并将配置里的 `hoobnn` 替换为你的用户名即可。

## 免责声明

本项目仅整理并转换公开的分流规则数据，不提供任何代理服务、节点或客户端软件。规则按现状提供，不对其时效性或准确性作任何担保，使用风险与合规责任由使用者自行承担。

如上游作者认为本项目的镜像方式不妥，请提交 issue，我们会及时移除相应内容。

## 许可证

本仓库采用 [AGPL-3.0](LICENSE) 协议开源。

各上游规则的版权归原作者所有，转换产物的文件头均保留来源仓库与上游 commit，遵循各自原协议：

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：GPL-3.0
- [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe)：AGPL-3.0（其中 `china_ip.conf` / `china_ip.txt` 按上游声明使用 CC BY-SA 2.0）
- [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules)：CC-BY-SA-4.0
