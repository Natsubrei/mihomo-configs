# Clash Party 使用指南

[Clash Party](https://clashparty.org/) 原名 Mihomo Party。为兼容已添加的远程覆写，继续使用原下载地址 [`dist/mihomo-party.yaml`](https://raw.githubusercontent.com/Natsubrei/mihomo-configs/main/dist/mihomo-party.yaml)。导入 **YAML 覆写** 无需 Python。

## 首次导入

1. 先导入自己的订阅，确认至少有一个节点能正常访问网络。
2. 下载入口文件，在客户端的「覆写」中导入本地 YAML。
3. 将覆写关联到需要的订阅；也可使用客户端的全局覆写功能。
4. 禁用其他负责整体替换 `proxy-groups` / `rules` 的覆写，避免互相覆盖。
5. 应用配置并选择**规则模式**。
6. 在代理页面查看「节点选择」「自动选择」及地区组，确认已出现自己的节点。

默认通过「自动选择」选择节点。AI、登录等对出口变化敏感的业务，可以在对应业务组中手动固定节点。

本入口不修改 TUN、顶层 IPv6、代理监听端口、局域网共享和控制接口。没经过 mihomo 的应用流量不会因此自动被代理。

## DNS 设置

`dns!` 整体替换订阅 DNS，默认开启 `redir-host`，返回真实 IP。Clash Party 随后按字段合并客户端设置。关闭客户端 DNS 接管时使用下表默认值。开启接管时，客户端可以改用 Fake IP 或其他上游，未覆盖的策略仍会保留。使用 TUN 劫持 DNS 时，请确认最终配置的 `dns.enable` 为 `true`。

| 查询对象 | 默认解析方式 |
|---|---|
| `.lan`、`.local`、`.home.arpa` | 系统 DNS |
| 代理节点域名、命中 `ChinaSite` 的域名 | 直连阿里和腾讯 DNSPod 的 DoH 服务 |
| 其他域名 | 通过「节点选择」访问 Cloudflare 和 Google DoH |
| DoH 服务器自身的域名 | 使用 `223.5.5.5` 和 `119.29.29.29` 引导解析 |

首次启动时请先确认「节点选择」有可用节点，并检查 `ChinaSite` 是否加载成功。未命中规则集的域名依赖代理解析，节点不可用时可能解析失败。自定义内网后缀需要在客户端补充 `nameserver-policy`。DNS 服务器的选择与最终流量走直连还是代理分别由 DNS 策略和分流规则决定。

## 远程导入与更新

在客户端创建远程 YAML 覆写，直接填入下面的原始文件地址，再关联订阅：

```text
https://raw.githubusercontent.com/Natsubrei/mihomo-configs/main/dist/mihomo-party.yaml
```

不要填写 GitHub 的 `blob` 文件浏览页面地址。若使用自己的 Fork，请将地址中的用户名和仓库名换成自己的。

- **更新订阅**：只要关联仍启用，客户端会重新应用覆写，节点变化不会清除公共策略。
- **更新本项目策略**：在客户端更新远程覆写，再应用配置。
- **使用本地文件**：需要自行下载新版本并重新导入；本地文件不会自动跟随 GitHub 更新。
- 如果以前导入的是另一个仓库的地址，请重新添加本仓库入口；新仓库不会自动接管旧地址。

不要把订阅 URL 填到本项目文件中，也不要直接修改客户端生成的最终配置来代替覆写。

## 如何确认已生效？

检查客户端的最终运行配置和日志：

- `proxy-groups` 包含「节点选择」「自动选择」「规则更新」。
- `rule-providers!` 和 `dns!` 已由客户端转换成普通 `rule-providers` 和 `dns`。
- 地区组有真实节点，或明确使用 `REJECT`，而不是 `COMPATIBLE`。
- 规则集加载成功，没有持续的下载或解析错误。

映射键末尾的 `!` 是 Clash Party 的整体替换语法，**mihomo 内核本身不会处理它**。其他 GUI 需要按自身的覆写机制适配。

## 常见问题

**启用后提示 `not found rule-set: local-domains`？**

更新并重新应用包含 `dns!` 的 YAML 覆写即可移除旧 DNS 对 `local-domains`、`cn-direct` 等规则集的引用，无需额外脚本。如果仍有报错，在最终配置中搜索报错的规则集名称，检查其他覆写、客户端 DNS 和 `sniffer`。本入口保留订阅的嗅探设置。

**某个地区没有节点？**

地区按节点名称匹配，不验证真实出口。可以在「节点选择」中直接选择节点，或使用「自动选择」。未识别地区的节点不会被主组丢弃。

**多个订阅没有合并？**

`include-all` 只读取当前生效配置里的节点和 providers，不会自动合并未启用的其他订阅。先在客户端或 Sub-Store 合并，或将多个 providers 放进同一份生效配置。

**应用后节点报依赖不存在？**

覆写会替换订阅原来的策略组和规则。如果节点的 `dialer-proxy` 或 provider 的 `proxy` 依赖旧组，需要自行保留或改写依赖。节点名也不能与策略组或内置代理重名。

**provider 节点健康状态不更新？**

在自己的 provider 配置中启用 `health-check`。组级测速不能替代所有 provider 的健康检查。Clash Party 入口不会修改未知 provider 的设置。

**规则更新失败？**

先确认「规则更新」选择的节点可用，或 GitHub 原站能够直连。更新失败时保留有效缓存，不要无条件清空 `ruleset/`。详见 [分流策略与排障](policy.md)。
