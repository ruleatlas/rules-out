# iCloudPrivateRelay · Quantumult X

规则集 `iCloudPrivateRelay` 的 Quantumult X 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

- `iCloudPrivateRelay.list`：每行自带策略列（默认 `Proxy`），通过 `[filter_remote]` 引入。

## 配置

```ini
[filter_remote]
https://raw.githubusercontent.com/ruleatlas/rules-out/master/qx/iCloudPrivateRelay/iCloudPrivateRelay.list, tag=iCloudPrivateRelay, force-policy=Proxy, enabled=true
```

## 说明

- 文件里的策略名是 `Proxy`，本地必须有同名策略（如 `[policy]` 中的 `static=Proxy`），或用 `force-policy` 覆盖。
- 规则类型使用 QX 写法：`HOST`、`HOST-SUFFIX`、`HOST-KEYWORD`、`IP-CIDR`、`IP6-CIDR`、`URL-REGEX`、`USER-AGENT`。
- `IP-ASN`、`PROCESS-NAME`、`AND` 不会出现在文件中；IP 规则带 `no-resolve`。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
