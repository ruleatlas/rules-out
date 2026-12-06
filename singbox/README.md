# sing-box

配置方法一：远程 `.srs`（推荐）

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "<name>",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/ruleatlas/rules-out/master/singbox/<Name>/<Name>.srs",
        "download_detour": "direct",
        "update_interval": "24h"
      }
    ],
    "rules": [
      { "rule_set": "<name>", "outbound": "proxy" }
    ]
  }
}
```

配置方法二：远程 `.json`（可读源格式）

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "<name>",
        "format": "source",
        "url": "https://raw.githubusercontent.com/ruleatlas/rules-out/master/singbox/<Name>/<Name>.json",
        "download_detour": "direct",
        "update_interval": "24h"
      }
    ],
    "rules": [
      { "rule_set": "<name>", "outbound": "proxy" }
    ]
  }
}
```

把 `<Name>` 换成规则集名，`<name>` 换成小写 tag。
