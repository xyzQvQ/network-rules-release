# 通用分流规则

供支持域名规则集的客户端使用。此仓库只有通用规则，完整配置和节点由使用者自行管理。可按 24 小时间隔检查 main 分支，版本和 SHA-256 见 [version.json](version.json)。

| 用途 | Clash / Mihomo | Shadowrocket |
|---|---|---|
| 拦截 | [reject](clash/reject.mrs) | [reject](shadowrocket/reject.list) |
| 代理 | [proxy](clash/proxy.mrs) | [proxy](shadowrocket/proxy.list) |

直连由客户端自行配置。请移除旧版直连库的下载、匹配及 DNS 引用。拒绝优先于普通业务，代理补充未命中的域名。

## 来源及许可

通用域名取自 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的 proxy、reject 及 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 geolocation-!cn 普通域名。保留原作者及各上游贡献者的权利和署名。2026-12-17 起由此项目筛选、合并、去重和转换格式。上游版本见版本清单。

按 [GPL-3.0](LICENSE) 提供，无担保。shadowrocket 目录中的 .list 是同一套条件的完整可编辑文本。DOMAIN 对应精确主机，DOMAIN-SUFFIX 对应根域和子域。将前者转为主机名、后者转为 +. 加域名，每行一项，用 Mihomo v1.19.35 的 convert-ruleset domain text 命令可生成相同的 MRS 文件。

## 历史保护 · 2026-12-17

历史条件已合入对应主表。保留拦截不代表对网站当前用途作出判断。代理覆盖也不表示网站归属于特定公司。旧条目仅在审核后淘汰。

- 拦截条件来自 [Loyalsoldier 历史版本](https://github.com/Loyalsoldier/clash-rules/blob/1feb568f137194b1ed4924f00500e5b5025b48f1/reject.txt)。
- 代理历史条件经 [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/993893eadac30eff36f70c6f63951d02c2c1028a)、[V2Fly 公共域名](https://github.com/v2fly/domain-list-community/tree/430e05f7eec645d5c54ef4c7a78a63d4f722e5ca/data)、[Yandex 分类](https://github.com/v2fly/domain-list-community/blob/3895d9a3a76de2c1598a10c5fefc38e3481117fa/data/yandex)及 [GFWList](https://github.com/gfwlist/gfwlist/blob/d7a1bfde95104c5e97840e8cfca2760bf0c7c3ab/gfwlist.txt)核对。原始许可见 [V2Fly MIT](LICENSE-V2Fly) 与 [GFWList LGPL](COPYING-GFWList)。

## 更新

Clash 使用域名型 MRS，Shadowrocket 使用 .list。计划每天北京时间 06:23 核对上游。独立的代理和拒绝新增项经校验后发布。范围冲突和撤销保护单独审核，未确认前保留原有条件。客户端可每 24 小时检查更新。
