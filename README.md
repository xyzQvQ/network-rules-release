# 通用分流规则

供支持域名规则集的客户端使用。此仓库只有通用规则，完整配置和节点由使用者自行管理。可按 24 小时间隔检查 main 分支，版本和 SHA-256 见 [version.json](version.json)。

| 用途 | Clash / Mihomo | Shadowrocket |
|---|---|---|
| 拦截 | [reject](clash/reject.mrs) | [reject](shadowrocket/reject.list) |
| 代理 | [proxy](clash/proxy.mrs) | [proxy](shadowrocket/proxy.list) |
| 直连 | [direct](clash/direct.mrs) | [direct](shadowrocket/direct.list) |

直连表为小范围公共服务白名单。上游新增或移除不保证自动进入正式版本。未通过检查时继续提供已发布版本。

## 来源及许可

通用域名取自 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的 direct、proxy、reject 及 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 geolocation-!cn 普通域名。保留原作者及各上游贡献者的权利和署名。2026-12-17 起由此项目筛选、合并、去重和转换格式。上游版本见版本清单。

按 [GPL-3.0](LICENSE) 提供，无担保。shadowrocket 目录中的 .list 是同一套条件的完整可编辑文本。DOMAIN 对应精确主机，DOMAIN-SUFFIX 对应根域和子域。将前者转为主机名、后者转为 +. 加域名，每行一项，用 Mihomo v1.19.35 的 convert-ruleset domain text 命令可生成相同的 MRS 文件。

## 历史保护 · 2026-12-17

历史条件已合入对应主表。保留拦截不代表对网站当前用途作出判断。代理覆盖也不表示网站归属于特定公司。旧条目仅在审核后淘汰。

- 拦截条件来自 [Loyalsoldier 历史版本](https://github.com/Loyalsoldier/clash-rules/blob/1feb568f137194b1ed4924f00500e5b5025b48f1/reject.txt)。
- 代理历史条件经 [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat/tree/993893eadac30eff36f70c6f63951d02c2c1028a)、[V2Fly 公共域名](https://github.com/v2fly/domain-list-community/tree/430e05f7eec645d5c54ef4c7a78a63d4f722e5ca/data)、[Yandex 分类](https://github.com/v2fly/domain-list-community/blob/3895d9a3a76de2c1598a10c5fefc38e3481117fa/data/yandex)及 [GFWList](https://github.com/gfwlist/gfwlist/blob/d7a1bfde95104c5e97840e8cfca2760bf0c7c3ab/gfwlist.txt)核对。原始许可见 [V2Fly MIT](LICENSE-V2Fly) 与 [GFWList LGPL](COPYING-GFWList)。


## 三库版本 · 2026-12-17

两端当前只提供 direct、proxy、reject 三类域名表，域名及匹配类型逐条一致。旧版的独立 DNS 表和代理正则表已停用，手机代理表的旧兼容条目也已移除。请同步使用新版客户端配置，旧配置引用的已停用文件将无法刷新。


## 二进制版 · 2026-12-17

Clash 三库使用 type 为 http、behavior 为 domain、format 为 mrs 的规则提供者。请同时更新 URL 与缓存文件名，旧 YAML 地址已停用。小火箭仍用原 .list 地址。每日检查按北京时间 06:23 计划执行，未经审核的变更不进入发布库。
