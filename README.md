# Gary 直播源分流

直播源分流规则，从上游 gary 的 IPTV 列表拆分而来，按出口分组。每天自动同步上游，有变化才更新。

## 分流表

| 文件 | 条数 | 走哪里 | 说明 |
| --- | --- | --- | --- |
| gary-cdn.yaml | 114 | 美国节点 | cloudfront.net / akamaized.net，公共 CDN，走英国不通 |
| gary-uk.yaml | 240 | 英国节点 | 其余直播源（默认），含 slh.kop.homes 等 |
| gary-hk.yaml | 1 | 香港节点 | 163189.xyz |

条数为 2026-12-07 的数据，随上游更新会有变化。

## 使用

OpenClash / Clash rule-provider：

```yaml
rule-providers:
  gary-cdn:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/GtClash/Gary--/main/gary-cdn.yaml
    path: ./rule_provider/gary-cdn.yaml
    interval: 86400
  gary-uk:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/GtClash/Gary--/main/gary-uk.yaml
    path: ./rule_provider/gary-uk.yaml
    interval: 86400
  gary-hk:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/GtClash/Gary--/main/gary-hk.yaml
    path: ./rule_provider/gary-hk.yaml
    interval: 86400
```

规则顺序（先匹配先生效）：

```yaml
rules:
  - RULE-SET,gary-hk,🇭🇰 香港节点
  - RULE-SET,gary-cdn,节点选择
  - RULE-SET,gary-uk,🇬🇧 英国节点
```

## 自动同步

`.github/workflows/sync.yml` 每天 04:00（北京时间）从上游拉取最新列表，按上述分法重新生成三个文件，有变化才提交。

上游：https://github.com/marcuccilli/gary

## 说明

三个文件只有域名和 IP，没有任何节点信息。
