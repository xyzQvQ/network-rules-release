# 通用分流规则

供支持域名规则集的客户端使用。此仓库只有通用规则，完整配置和节点由使用者自行管理。可按 24 小时间隔检查 main 分支，版本和 SHA-256 见 [version.json](version.json)。

| 用途 | Clash / Mihomo | Shadowrocket |
|---|---|---|
| 拦截 | [reject](clash/reject.yaml) | [reject](shadowrocket/reject.list) |
| 代理 | [proxy](clash/proxy.yaml) | [proxy](shadowrocket/proxy.list) |
| 代理正则 | [proxy-patterns](clash/proxy-patterns.yaml) | 兼容项合并在 proxy.list |
| 直连 | [direct](clash/direct.yaml) | [direct](shadowrocket/direct.list) |
| 仅供 DNS 选路 | [dns-only](clash/dns-only.yaml) | 不适用 |

直连表为小范围公共服务白名单。DNS 表只用于解析器选择，勿当作直连授权表。上游新增或移除不保证自动进入正式版本。未通过检查时继续提供已发布版本。

## 来源及许可

通用域名取自 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的 direct、proxy、reject 及 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 geolocation-!cn 普通域名。保留原作者及各上游贡献者的权利和署名。2026-12-17 起由此项目筛选、合并、去重和转换格式。上游版本见版本清单。

按 [GPL-3.0](LICENSE) 提供，无担保。clash 目录的可编辑纯文本是完整域名源表，前缀 +. 表示包含根域和子域。小火箭文件的共同部分为同一源表逐行转换，带此前缀的行移除前缀并加 DOMAIN-SUFFIX,，其余行加 DOMAIN,。平台专用部分见下节。

## 历史保留和平台适配 · 2026-12-17

历史条件已合入对应主表。保留拦截不代表对网站当前用途作出判断。代理覆盖也不表示网站归属于特定公司。旧条目仅在审核后淘汰。

- 拦截条件来自 [Loyalsoldier 历史版本](https://github.com/Loyalsoldier/clash-rules/blob/1feb568f137194b1ed4924f00500e5b5025b48f1/reject.txt)。
- 代理历史条件经 [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/993893eadac30eff36f70c6f63951d02c2c1028a)、[V2Fly 公共域名](https://github.com/v2fly/domain-list-community/tree/430e05f7eec645d5c54ef4c7a78a63d4f722e5ca/data)、[Yandex 分类](https://github.com/v2fly/domain-list-community/blob/3895d9a3a76de2c1598a10c5fefc38e3481117fa/data/yandex)及 [GFWList](https://github.com/gfwlist/gfwlist/blob/d7a1bfde95104c5e97840e8cfca2760bf0c7c3ab/gfwlist.txt)核对。原始许可见 [V2Fly MIT](LICENSE-V2Fly) 与 [GFWList LGPL](COPYING-GFWList)。
- 小火箭代理表末尾另含 29 个普通域名条件及 400 个通配条件，来自对公开 GeoSite 正则的适配。该部分以可编辑的明文保留。

## 代理正则 · 2026-12-17

proxy-patterns.yaml 使用 classical 格式，供连接和 DNS 共用。合并表达式来自已核对的 151 条代理正则，其中 149 条与清单所列 GeoSite 完全相同，2 条沿用原有兼容写法。小火箭继续使用现有通配和域名适配，不直接加载此文件。
