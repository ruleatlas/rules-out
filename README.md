# ruleatlas/rules-out

本仓库的**产物文件**由 [`ruleatlas/rules`](https://github.com/ruleatlas/rules) 的自动构建流程生成，请勿手工编辑（本 README 除外）。

- 每次构建对应一个提交，保留完整历史，可直接回滚到任意一次构建。
- 产物对应生成器版本见提交记录与 `rules` 仓库的 `RULEG_VERSION`。

## 订阅地址

```
https://raw.githubusercontent.com/ruleatlas/rules-out/master/<平台>/<Name>/<文件名>
```

例：

```
https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/Anthropic/Anthropic.list
```

## 产物目录

| 平台 | 目录 | 每个规则集的文件 | 用途 |
| --- | --- | --- | --- |
| Surge | `surge/<Name>/` | `<Name>.list`、`<Name>_Resolve.list`、`<Name>_All.list`、`<Name>_All_Resolve.list`、`<Name>_Domain.list`，最多 5 个 | `RULE-SET` / `DOMAIN-SET` 远端规则集 |
| Clash | `clash/<Name>/` | `<Name>.yaml` | `rule-providers`（`behavior: classical`） |
| Loon | `loon/<Name>/` | `<Name>.list` | `RULE-SET` 远端规则集 |
| Quantumult X | `qx/<Name>/` | `<Name>.list` | `[filter_remote]` 远端过滤器 |
| AdGuard | `adguard/<Name>/` | `<Name>.txt` | AdGuard Home / AdGuard 的 DNS 拦截清单 |
| sing-box | `singbox/<Name>/` | `<Name>.json`、`<Name>.srs` | `route.rule_set`（source / binary） |

每个平台根目录（如 `surge/README.md`）与每个 `<平台>/<Name>/` 目录下都有一份 `README.md`：平台根目录给出该平台的通用配置方法，规则集目录列出**实际生成**的文件（以及未生成的变体）并给出可直接复制的配置。优先看它们即可。

## 通用规则

### 文件头

除 sing-box 外，文件开头都有一组注释元数据，说明规则集名称、来源、更新时间（UTC+8）以及各类型规则数量：

```
# NAME: Anthropic
# AUTHOR: ruleatlas
# REPO: https://github.com/ruleatlas/rules
# UPDATED: 2026-12-04 12:00:00
# DOMAIN: 3
# DOMAIN-SUFFIX: 18
# TOTAL: 21
```

计数只统计**当前文件**实际包含的规则（例如 `_Domain.list` 的 `TOTAL` 只算域名规则）。AdGuard 使用 `!` 作为注释前缀；sing-box 的 JSON/SRS 是严格格式，没有注释头。

### 不支持的规则类型会被丢弃

各平台只导出自己表达能力范围内的规则类型，其余规则不会写入文件，也不会用其他类型近似：

| 平台 | 导出的类型 | 丢弃 |
| --- | --- | --- |
| Surge | 全部 | 无 |
| Clash | 除 `URL-REGEX`、`USER-AGENT`、`AND` 外的全部 | 同左 |
| Loon | 除 `AND` 外的全部 | `AND` |
| Quantumult X | `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`IP-CIDR6`、`URL-REGEX`、`USER-AGENT` | `IP-ASN`、`PROCESS-NAME`、`AND` |
| AdGuard | `DOMAIN`、`DOMAIN-SUFFIX` | 其余全部 |
| sing-box | `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`IP-CIDR6`、`PROCESS-NAME` | `IP-ASN`、`URL-REGEX`、`USER-AGENT`、`AND` |

因此同一个 `<Name>` 在不同平台的文件可能条目数不同，属正常现象。

### 空文件不会生成

不含任何规则的变体不会被生成（例如纯域名集没有 `<Name>.list` / `<Name>_Resolve.list`，纯 IP 集没有 `_Domain.list`），订阅前请先确认文件存在。

### IP 规则与 `no-resolve`

Surge、Clash、Loon、Quantumult X 的 IP 规则默认带 `no-resolve`：客户端**不会**为了匹配网段去解析域名，只有连接目标本身就是该 IP 时才会命中。

这可以避免额外的 DNS 解析，但也意味着「域名 → 解析出网段」的匹配不会发生。如果规则集里的 IP 网段需要按解析后的地址匹配，请使用 `_Resolve` 变体（不带 `no-resolve`）。sing-box 没有 `no-resolve` 概念，其 IP 规则按解析后的目标地址匹配。

## Surge

### 五种文件怎么选

| 文件 | 内容 | IP 规则带 `no-resolve` |
| --- | --- | --- |
| `<Name>.list` | 非域名规则（IP、DOMAIN-KEYWORD、URL-REGEX、USER-AGENT、PROCESS-NAME、AND 等）+ 单标签宽后缀（如 `cn`） | 是 |
| `<Name>_Resolve.list` | 同 `.list` | 否 |
| `<Name>_All.list` | 全量（含所有精确域名和多级后缀） | 是 |
| `<Name>_All_Resolve.list` | 全量 | 否 |
| `<Name>_Domain.list` | 仅域名，精确域名写 `example.com`，后缀写 `.example.com` | — |

命名含义：`_Resolve` = IP 规则**不带** `no-resolve`；`_All` = 包含全部域名类型；两者可组合为 `_All_Resolve`。

### 推荐用法一：`.list` + `_Domain.list`

`<Name>.list` 只含非域名规则和单标签宽后缀，绝大多数域名在 `_Domain.list` 里，需要两条规则一起加载（分别用 `RULE-SET` 和 `DOMAIN-SET`）：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/Anthropic/Anthropic.list,Proxy
DOMAIN-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/Anthropic/Anthropic_Domain.list,Proxy
```

这种方式域名走专门的 `DOMAIN-SET`，加载更快。**不要只加载 `<Name>.list`**，否则精确域名和多级后缀都不会生效。

`_Domain.list` 只能配合 `DOMAIN-SET` 使用，不能用于 `RULE-SET`。

### 推荐用法二：单个 `_All.list`

如果不想维护两条规则，直接用 `_All` 系列，它已经包含所有域名规则：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/Anthropic/Anthropic_All.list,Proxy
```

### 何时改用 `_Resolve`

默认的 `.list` / `_All.list` 中 IP 规则带 `no-resolve`，不会解析域名。若需要域名解析出来的 IP 也命中这些网段，改订阅 `Anthropic_Resolve.list` 或 `Anthropic_All_Resolve.list`。

## Clash

`<Name>.yaml` 是 `classical` 类型的 rule-provider，可同时包含域名规则和 IP 规则：

```yaml
rule-providers:
  anthropic:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/ruleatlas/rules-out/master/clash/Anthropic/Anthropic.yaml
    path: ./rules/anthropic.yaml
    interval: 86400

rules:
  - RULE-SET,anthropic,Proxy
```

注意：

- `behavior` 必须是 `classical`，不能用 `domain` 或 `ipcidr`，否则混合规则无法解析。
- `URL-REGEX`、`USER-AGENT`、`AND` 不会出现在文件中。
- IP 规则带 `no-resolve`。

## Loon

`<Name>.list` 是标准的远端规则列表，每行只有 `TYPE,value`，策略由 `RULE-SET` 行指定：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/loon/Anthropic/Anthropic.list,Proxy
```

`AND` 规则不会出现在文件中；IP 规则带 `no-resolve`。

## Quantumult X

`<Name>.list` 每行自带策略列（默认 `Proxy`），通过 `[filter_remote]` 引入：

```ini
[filter_remote]
https://raw.githubusercontent.com/ruleatlas/rules-out/master/qx/Anthropic/Anthropic.list, tag=Anthropic, force-policy=Proxy, enabled=true
```

注意：

- 文件里的策略名是 `Proxy`。本地必须有同名策略（如 `[policy]` 中的 `static=Proxy`），或者用 `force-policy` 覆盖成你要的策略。
- 规则类型使用 QX 写法：`HOST`、`HOST-SUFFIX`、`HOST-KEYWORD`、`IP-CIDR`、`IP6-CIDR`、`URL-REGEX`、`USER-AGENT`。
- `IP-ASN`、`PROCESS-NAME`、`AND` 不会出现在文件中；IP 规则带 `no-resolve`。

## AdGuard

`<Name>.txt` 是 `||domain^` 形式的 DNS 拦截清单，用法与分流规则不同：

- **AdGuard Home**：过滤器 → DNS 黑名单 → 添加黑名单 → 添加自定义列表，填入 raw URL。
- **AdGuard 应用**：过滤器 → 自定义过滤器 → 添加 URL。

注意：

- 这是**拦截清单**，不是代理分流规则：命中的域名会被直接阻止，没有策略/出口的概念。只适合广告、追踪、恶意域名类规则集，不要用于需要走代理的规则集。
- 只导出 `DOMAIN` / `DOMAIN-SUFFIX`，IP、URL、UA 等规则全部丢弃。
- AdGuard 的 `||domain^` 同时匹配该域名及其子域名，因此源数据里的精确 `DOMAIN` 规则在 AdGuard 中会扩大到子域名，属于该格式的表达限制。

## sing-box

同一份规则提供两种等价编码：

- `<Name>.srs`：二进制 rule-set，体积小、加载快，**推荐**。
- `<Name>.json`：可读的 source rule-set，便于查看内容。

远端引用（推荐 `.srs`）：

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "anthropic",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/ruleatlas/rules-out/master/singbox/Anthropic/Anthropic.srs",
        "download_detour": "direct",
        "update_interval": "24h"
      }
    ],
    "rules": [
      { "rule_set": "anthropic", "outbound": "proxy" }
    ]
  }
}
```

使用 JSON 版本时把 `format` 改为 `"source"`，URL 换成 `Anthropic.json`。本地文件则用：

```json
{ "type": "local", "tag": "anthropic", "format": "binary", "path": "./rules/anthropic.srs" }
```

注意：

- `.srs` 会把 IP CIDR 合并/归并后存储，因此网段可能被折叠成更紧凑的等价前缀；`.json` 保留原始网段字符串。
- `URL-REGEX`、`USER-AGENT`、`AND` 不会出现在文件中；支持 `process_name`。
- sing-box 没有 `no-resolve`，IP 规则按解析后的目标地址匹配。

## 其他

- 产物每日重建；建议使用 `raw.githubusercontent.com` 地址并配合客户端自身的定时更新。
- 各平台文件互不通用：Surge 文件不能给 Clash 用，`_Domain.list` 不能用于 Loon 的 `RULE-SET`，等等。
- 不要手工修改本仓库文件；需要调整规则请到 [`ruleatlas/rules`](https://github.com/ruleatlas/rules) 修改源数据。
