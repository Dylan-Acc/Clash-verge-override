# Clash Verge Rev 个人覆写

[personal-routing-override.yaml](./personal-routing-override.yaml) 用于已有的 Mihomo 订阅。文件包含 19 个手动策略组、17 个远程规则集和 81 条分流规则。节点及连接凭据由原订阅提供。

## 使用

1. 在 Clash Verge Rev 的「订阅」页右键目标订阅，选择「扩展覆写配置」。如果已有自定义内容，先备份，避免重复定义同名字段。
2. 粘贴 YAML 全文并保存，使用「规则」模式。覆写会替换原订阅的策略组及路由规则，保留节点，按名称合并远程规则集。
3. 在「节点选择」中手动选好常用节点。可按服务切换到直连，或指定香港、日本、美国（含加拿大）、新加坡、韩国、台湾中的一个地区组。使用同一地区组的服务共用该组当前选中的线路。
4. 如需各组独立切换，在支持此选项的版本中关闭「设置 → 杂项设置 → 选择节点时联动代理组」。若此前保存过选择，请确认 Bing 和 SteamCN 仍选中 `DIRECT`，GitHub 和 Steam 选中「节点选择」。

## 默认分流

| 服务组 | 未保存选择时的首选项 |
| --- | --- |
| Bing、OneDrive、Microsoft、SteamCN、Apple | DIRECT |
| GitHub、OpenAI、Gemini、AI、Google、Steam | 节点选择 |
| Final | 节点选择，可切换为 DIRECT |

局域网优先直连。国内域名和国内 IP 在各服务组之后匹配，其余交给 Final。Bing 优先于 Copilot，避免普通搜索被分到 AI。OpenAI 和 Gemini 各自优先匹配，AI 组使用 Anthropic 和 Copilot 规则集，并补充 Claude、Grok、Perplexity 等域名。通用 AI 的覆盖范围与旧版有差异。YouTube 继续走 Google。

GitHub 优先于 Microsoft。即使 GitHub 规则集暂时无法下载，`github.com`、`githubusercontent.com`、`githubassets.com` 及其子域名仍由本地规则分到 GitHub。GitHub Copilot 的专用域名走 AI，npm 跟随 Microsoft。

## Steam 下载与登录

| 用途 | 常见域名 | 默认策略 |
| --- | --- | --- |
| 游戏下载、补丁和客户端更新 | `*.steamcontent.com`、`steampipe.akamaized.net`、`client-update.akamai.steamstatic.com` | SteamCN → DIRECT |
| 国内内容分发 | `cdn-ali.content.steamchina.com`、`dl.steam.ksyna.com` | SteamCN → DIRECT |
| 登录、连接管理 | `login.steampowered.com`、`*.cm.steampowered.com`、`*.steamserver.net` | Steam → 节点选择 |
| 国际商店、社区和社区图片 | `store.steampowered.com`、`steamcommunity.com`、`*.steamusercontent.com` | Steam → 节点选择 |

[SteamCN](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/SteamCN/SteamCN.yaml) 包含部分登录和用户内容域名，所以先将它们分到 Steam，再匹配 SteamCN、补充下载域名和 [Steam](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/Steam/Steam.yaml)。同一下载域名也可能连接境外服务器。直连速度不佳时，可以单独切换 SteamCN。

**验证下载分流**时，在 Steam 中开始下载或更新游戏，打开 Clash Verge Rev 的「连接」，搜索 `steamcontent` 或 `steampipe`，查看规则和策略链。只登录时可能看不到 SteamCN。完全没有 Steam 连接时，检查流量是否经过 Clash，必要时用 TUN 模式复测。若连接只显示 IP，域名规则可能无法匹配。

## 策略组图标

图标通过 jsDelivr 加载。Bing 和 Gemini 使用 [Lobe Icons](https://github.com/lobehub/lobe-icons) 的彩色品牌图标。SteamCN 使用 [lige47](https://github.com/lige47/lige_icon) 的蓝色方形 Steam 图标，方便和国际版 Steam 的圆形图标区分。国际版 Steam 和其余策略组使用 [Qure Color](https://github.com/Koolson/Qure)。

更换图标时只需修改对应组的 `icon` 链接。图标加载失败不影响分流。

## 维护

- 「美国节点」同时收录美国和加拿大线路。加拿大节点可按国旗 🇨🇦、国家名、城市名（如多伦多、温哥华）、机场代码（如 YYZ、YVR）或编号（如 CA01、CAN02）匹配。
- 地区按节点名称匹配。若地区为空，支持 `empty-fallback` 的内核会使用 `REJECT`，可改用「节点选择」或调整对应的 `filter`。
- 覆写定义的全部远程规则集来自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash)。内核通过 jsDelivr 每 24 小时更新一次，缓存在 `./ruleset/personal-blackmatrix7/`。更新仓库中的覆写后，需在客户端重新应用。
- 国内域名使用 `ChinaMax_Domain`，国内 IPv4 和 IPv6 使用 `ChinaIPs_IP`。Apple 使用含域名的 `Apple_Classical`。OpenAI 和 Copilot 的部分 IP 规则依赖内核的 ASN 数据库，首次运行时可能自动下载。
- 保持仓库只存放覆写和说明。请勿提交订阅链接、代理节点凭据、客户端运行时配置或规则缓存。
