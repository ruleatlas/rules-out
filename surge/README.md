# Surge

配置方法一：全量单文件（推荐）

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/<Name>/<Name>_All.list,Proxy
```

配置方法二：`.list` + `_Domain.list` 配对（域名走 `DOMAIN-SET`，加载更快）

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/<Name>/<Name>.list,Proxy
DOMAIN-SET,https://raw.githubusercontent.com/ruleatlas/rules-out/master/surge/<Name>/<Name>_Domain.list,Proxy
```

需要按域名解析出的 IP 命中时，把 `_All.list` 换成 `_All_Resolve.list`。某个规则集实际有哪些文件，见 `surge/<Name>/README.md`。
