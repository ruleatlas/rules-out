# iCloudPrivateRelay · AdGuard

规则集 `iCloudPrivateRelay` 的 AdGuard 产物，以下配置可直接复制。文件由 [ruleatlas/rules](https://github.com/ruleatlas/rules) 自动生成，请勿手工修改。

## 文件

- `iCloudPrivateRelay.txt`：`||domain^` 形式的 DNS 拦截清单，只包含域名规则。

## 用法

- **AdGuard Home**：过滤器 → DNS 黑名单 → 添加黑名单 → 添加自定义列表，填入：

```text
https://raw.githubusercontent.com/ruleatlas/rules-out/master/adguard/iCloudPrivateRelay/iCloudPrivateRelay.txt
```

- **AdGuard 应用**：过滤器 → 自定义过滤器 → 添加 URL，填入上面的地址。

## 注意

- 这是 DNS 拦截清单，不是代理分流规则：命中的域名会被直接阻止，没有策略或出口可以选择。
- 只导出 `DOMAIN` / `DOMAIN-SUFFIX`，IP、URL、UA 等规则会被丢弃。
- 只适合广告、追踪、恶意域名类规则集，不要用于需要走代理的规则集。

完整说明、规则类型与更新方式见 [rules-out 文档](../../README.md)。
