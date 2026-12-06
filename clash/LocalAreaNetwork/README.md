# LocalAreaNetwork · Clash

规则集 `LocalAreaNetwork` 的 Clash 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

- `LocalAreaNetwork.yaml`：`classical` rule-provider，域名与 IP 混合规则；IP 规则带 `no-resolve`。

## 配置

```yaml
rule-providers:
  localareanetwork:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/ruleatlas/rules-out/master/clash/LocalAreaNetwork/LocalAreaNetwork.yaml
    path: ./rules/localareanetwork.yaml
    interval: 86400

rules:
  - RULE-SET,localareanetwork,Proxy
```

## 说明

- `behavior` 必须是 `classical`，不能改成 `domain` 或 `ipcidr`，否则混合规则无法解析。
- `URL-REGEX`、`USER-AGENT`、`AND` 不会出现在文件中。
- `Proxy` 是策略组名，按需替换；provider 名称 `localareanetwork` 可自行修改，但要与 `rules` 中的引用保持一致。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
