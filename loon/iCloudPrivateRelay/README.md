# iCloudPrivateRelay · Loon

规则集 `iCloudPrivateRelay` 的 Loon 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

- `iCloudPrivateRelay.list`：远端规则列表，每行 `TYPE,value`；策略由 `RULE-SET` 行指定，IP 规则带 `no-resolve`。

## 配置

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/loon/iCloudPrivateRelay/iCloudPrivateRelay.list,Proxy
```

## 说明

- `AND` 规则不会出现在文件中。
- IP 规则带 `no-resolve`，不会为了匹配网段解析域名。
- `Proxy` 是策略组名，按需替换。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
