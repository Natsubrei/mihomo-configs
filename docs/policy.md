# 分流策略与常见问题

三个入口共用 [`templates/policy.yaml`](../templates/policy.yaml)，包含 31 个策略组、31 个规则集和 43 条分流规则。

## 默认如何选节点？

| 分组 | 值得知道的行为 |
|---|---|
| 节点选择 | 全网默认出口，默认「自动选择」 |
| 自动选择 / 故障转移 | 前者不追更快（`tolerance: 200`，差 200ms 才换）；后者按名单顺序取第一个健康节点，复活即切回。AI、登录服务建议钉固定节点 |
| OpenCode / DeepSeek | 默认直连 `opencode.ai`、`deepseek.com` |
| 规则更新 | 规则集从 GitHub 下载，失败时优先查这里 |
| 全球直连 | 国内域名由 ACL4SSR 和 MetaCubeX 规则集覆盖。靠前的业务与代理规则优先匹配 |
| 漏网之鱼 | 经过国内规则后仍未匹配的流量默认走代理 |

其余业务组都是 select 组，可直接在 GUI 改选：微软云盘、微软服务、微软Bing、苹果服务、游戏平台、国内媒体、网易音乐默认直连；谷歌FCM、电报消息、油管视频、奈飞视频、巴哈姆特、OpenAI 跟随主选择。谷歌FCM 承载推送长连接，建议在其中钉一个固定节点，否则自动选择每 300 秒重测会断推送。

例外：`copilot.microsoft.com` / `copilot.cloud.microsoft` 走节点选择，Bing 其余域名直连——Copilot 在国内直连不可用。

例外：`steamcommunity.com` 及 Steam 页面静态资源（`steamstatic.com`、`steamcommunity-a.akamaihd.net`、`steamuserimages-a.akamaihd.net`、`steamcdn-a.akamaihd.net`、`store.steampowered.com`）走节点选择——这些域名在国内直连不可用；游戏下载与国区资源仍由 SteamCN 规则直连。Steam 登录 CM（`steamserver.net`）归游戏平台组直连——登录 CM 走代理会让 Steam 按代理出口 IP 判定地区。游戏匹配到哪个区由 Steam 下载地区决定，需要在 Steam 设置里选中国大陆并重启 Steam。

不覆写内核的 `GLOBAL`。全局模式不使用上述分流规则，手动选择 `DIRECT` 仍然会直连。

## 地区匹配与信息条目

支持香港、台湾、日本、新加坡、美国、韩国、德国的常见中文、英文、国家代码和旗帜，例如 `HK01`、`Hong Kong`、`🇭🇰`、`Taipei`、`JP01`、`Singapore2`、`USA02`、`Seoul`、`Frankfurt`。

这是**节点名称的启发式分类**，不是出口位置验证。特殊名称可能匹配多个地区或没有命中；未识别地区的节点仍在主选择和自动组中。需要自定义时，修改源模板的 `filter` 后重新构建。

`exclude-filter` 排除典型的流量/到期信息名称，以及「不再支持」「更换客户端」「使用文档」一类公告条目，不使用 `GB`、`Music`、倍率等宽泛词。信息条目可能只是正常节点的重复别名，排除是为了整理列表，不能据此认定它们导致断联。

## 为什么空组不直连？

内核的 `COMPATIBLE` 是直连兼容回退。为了避免空地区组静默直连，动态组明确使用 `empty-fallback: REJECT`。

这只覆盖**没有候选节点**的情况，不是系统级防泄漏开关，也不保证候选节点全部失效时还能找到可用链路。配置中的显式直连规则仍会直连。

## 规则下载与缓存

- `.list` 含 `DOMAIN-SUFFIX,...`、`IP-CIDR,...` 等前缀，统一使用 **`classical/text`**，包括 `ChinaDomain.list` 和 `ChinaCompanyIp.list`。 [ACL4SSR 规则源](https://github.com/ACL4SSR/ACL4SSR)
- `ChinaSite` 使用 **`domain/mrs`**，补充 ACL4SSR 国内域名集的覆盖。 [MetaCubeX 国内域名规则集](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/cn.mrs)
- 缓存位于 mihomo 工作目录的 `ruleset/generic/`，不是配置仓库。
- 下载默认通过「规则更新」组，需要可用节点或 GitHub 原站直连能力。首次下载无法凭模板解决所有网络依赖。
- 更新失败不意味着全部 `RULE-SET` 立即失效；内核可能继续使用有效缓存。请检查日志，不要反复删除缓存。
- 不强制 GEOIP/GEOSITE 数据文件，未被规则覆盖的地址也可能走代理。

## 连接仍然不稳定？

1. 先确认节点及网络可用。TCP 超时不足以认定某种特定限制。
2. 健康检查成功只代表测试 URL 当时可用，不保证所有网站、地区解锁或长连接稳定。
3. 自动选择和故障转移都只影响后续连接，不能无缝迁移已经断开的下载或 AI 流式响应。
4. AI、登录服务建议手动固定经过验证的节点，减少出口变化。
5. 检查应用是否真的经过代理；默认配置不会接管所有系统流量。
6. 不要通过关闭 TLS 校验、公开无认证管理接口来解决断联。

若凭据曾被公开，应向提供方重置，而不是只删除文件或帖子。

## 参考

- [mihomo 策略组](https://wiki.metacubex.one/config/proxy-groups/)
- [mihomo 规则提供者](https://wiki.metacubex.one/config/rule-providers/)
- [mihomo 代理提供者](https://wiki.metacubex.one/config/proxy-providers/)
- [Clash Party 覆写合并实现](https://github.com/mihomo-party-org/clash-party/blob/main/src/main/utils/merge.ts)

第三方规则及商标受各自条款约束；本项目没有预设许可证。
