# ChinaCompanyIP · Surge

规则集 `ChinaCompanyIP` 的 Surge 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

| 文件 | 状态 | 说明 |
| --- | --- | --- |
| `ChinaCompanyIP.list` | 已生成 | 非域名规则 + 单标签宽后缀；IP 规则带 `no-resolve` |
| `ChinaCompanyIP_Resolve.list` | 已生成 | 同 `.list`；IP 规则不带 `no-resolve` |
| `ChinaCompanyIP_All.list` | 已生成 | 全量（含所有域名）；IP 规则带 `no-resolve` |
| `ChinaCompanyIP_All_Resolve.list` | 已生成 | 全量；IP 规则不带 `no-resolve` |
| `ChinaCompanyIP_Domain.list` | 未生成 | 仅域名，供 `DOMAIN-SET` 使用 |

未生成表示该变体没有规则，不会生成空文件。

## 推荐配置

该规则集没有域名规则，`ChinaCompanyIP_Domain.list` 不存在；加载 `ChinaCompanyIP.list` 即可：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/ChinaCompanyIP/ChinaCompanyIP.list,Proxy
```

## 说明

- 默认变体的 IP 规则带 `no-resolve`，不会为了匹配网段解析域名；需要按解析后的 IP 命中时，改用 `_Resolve` 变体。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
