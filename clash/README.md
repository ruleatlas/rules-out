# Clash

配置方法一：`classical` rule-provider

```yaml
rule-providers:
  <name>:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/ruleatlas/rules-out/master/clash/<Name>/<Name>.yaml
    path: ./rules/<name>.yaml
    interval: 86400

rules:
  - RULE-SET,<name>,Proxy
```

把 `<Name>` 换成规则集名，`<name>` 换成小写标识；`behavior` 必须是 `classical`。
