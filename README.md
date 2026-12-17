# 通用分流规则

供支持域名规则集的客户端使用。此仓库只有通用规则，完整配置和节点由使用者自行管理。可按 24 小时间隔检查 main 分支，版本和 SHA-256 见 [version.json](version.json)。

| 用途 | Clash / Mihomo | Shadowrocket |
|---|---|---|
| 拦截 | [reject](clash/reject.yaml) | [reject](shadowrocket/reject.list) |
| 代理 | [proxy](clash/proxy.yaml) | [proxy](shadowrocket/proxy.list) |
| 直连 | [direct](clash/direct.yaml) | [direct](shadowrocket/direct.list) |
| 仅供 DNS 选路 | [dns-only](clash/dns-only.yaml) | 不适用 |

直连表为小范围公共服务白名单。DNS 表只用于解析器选择，勿当作直连授权表。上游新增或移除不保证自动进入正式版本。未通过检查时继续提供已发布版本。

## 来源及许可

通用域名取自 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的 direct、proxy、reject 及 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 geolocation-!cn 普通域名。保留原作者及各上游贡献者的权利和署名。2026-12-17 起由此项目筛选、合并、去重和转换格式。上游版本见版本清单。

按 [GPL-3.0](LICENSE) 提供，无担保。clash 目录的可编辑纯文本是完整域名源表，前缀 +. 表示包含根域和子域。小火箭文件为同一源表逐行转换，带此前缀的行移除前缀并加 DOMAIN-SUFFIX,，其余行加 DOMAIN,。不引入其他域名。
