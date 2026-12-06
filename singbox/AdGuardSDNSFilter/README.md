# AdGuardSDNSFilter · sing-box

规则集 `AdGuardSDNSFilter` 的 sing-box 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

- `AdGuardSDNSFilter.srs`：二进制 rule-set，体积小、加载快，推荐。
- `AdGuardSDNSFilter.json`：可读的 source rule-set，便于查看内容。

## 配置

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "adguardsdnsfilter",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/ruleatlas/rules-out/master/singbox/AdGuardSDNSFilter/AdGuardSDNSFilter.srs",
        "download_detour": "direct",
        "update_interval": "24h"
      }
    ],
    "rules": [
      { "rule_set": "adguardsdnsfilter", "outbound": "proxy" }
    ]
  }
}
```

## 说明

- 使用 JSON 版本时把 `format` 改为 `source`，URL 换成 `AdGuardSDNSFilter.json`。
- `.srs` 会把 IP 网段合并为更紧凑的等价前缀；`.json` 保留原始网段字符串。
- `URL-REGEX`、`USER-AGENT`、`AND` 不会出现在文件中；支持 `process_name`。
- sing-box 没有 `no-resolve`，IP 规则按解析后的目标地址匹配。
- `proxy` 是出站名称，按需替换。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
