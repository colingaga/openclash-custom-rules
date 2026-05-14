# OpenClash Custom Rules

自用 OpenClash 规则集。

## custom_port_no_dns.yaml

`rule_provider/custom_port_no_dns.yaml` 是 `Custom_Port` 的本地/自托管版本：

- 保留常用强制代理端口：22、25、143、465、587、993、995、80、443
- 移除 DNS 端口：53、853
- 目的：避免 OpenClash/mihomo 自身 DNS 查询命中 `RuleSet(Custom_Port)`，导致 DNS 绕路或代理循环依赖

OpenClash rule-provider 示例：

```yaml
Custom_Port:
  type: http
  behavior: classical
  url: "https://raw.githubusercontent.com/<YOUR_GITHUB_USER>/openclash-custom-rules/main/rule_provider/custom_port_no_dns.yaml"
  path: "./rule_provider/custom_port_no_dns.yaml"
  interval: 28800
```

如果 OpenClash 支持本地 file provider，也可以用：

```yaml
Custom_Port:
  type: file
  behavior: classical
  path: "/etc/openclash/custom/custom_port_no_dns.yaml"
```
