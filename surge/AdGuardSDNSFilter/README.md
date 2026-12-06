# AdGuardSDNSFilter · Surge

规则集 `AdGuardSDNSFilter` 的 Surge 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

| 文件 | 状态 | 说明 |
| --- | --- | --- |
| `AdGuardSDNSFilter.list` | 已生成 | 非域名规则 + 单标签宽后缀；IP 规则带 `no-resolve` |
| `AdGuardSDNSFilter_Resolve.list` | 已生成 | 同 `.list`；IP 规则不带 `no-resolve` |
| `AdGuardSDNSFilter_All.list` | 已生成 | 全量（含所有域名）；IP 规则带 `no-resolve` |
| `AdGuardSDNSFilter_All_Resolve.list` | 已生成 | 全量；IP 规则不带 `no-resolve` |
| `AdGuardSDNSFilter_Domain.list` | 已生成 | 仅域名，供 `DOMAIN-SET` 使用 |

未生成表示该变体没有规则，不会生成空文件。

## 推荐配置

`AdGuardSDNSFilter.list` 只含非域名规则和单标签宽后缀，域名在 `AdGuardSDNSFilter_Domain.list` 中，两条规则需要一起加载：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/AdGuardSDNSFilter/AdGuardSDNSFilter.list,Proxy
DOMAIN-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/AdGuardSDNSFilter/AdGuardSDNSFilter_Domain.list,Proxy
```

不想维护两条规则时，可改用自包含的全量文件：

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/AdGuardSDNSFilter/AdGuardSDNSFilter_All.list,Proxy
```

## 说明

- 默认变体的 IP 规则带 `no-resolve`，不会为了匹配网段解析域名；需要按解析后的 IP 命中时，改用 `_Resolve` 变体。
- `_Domain.list` 只能用于 `DOMAIN-SET`，不能用于 `RULE-SET`。
- 不要只加载 `AdGuardSDNSFilter.list`，否则精确域名和多级后缀不会生效。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
