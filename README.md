# Clash Verge Rev 个人覆写

[personal-routing-override.yaml](./personal-routing-override.yaml) 用于已有的 Mihomo 订阅。文件包含 19 个手动策略组、15 个远程规则集和 26 条分流规则。节点及连接凭据由原订阅提供。

## 使用

1. 在 Clash Verge Rev 的「订阅」页右键目标订阅，选择「扩展覆写配置」。如果已有自定义内容，先备份，避免重复定义同名字段。
2. 粘贴 YAML 全文并保存，使用「规则」模式。覆写会替换原订阅的策略组及路由规则，保留节点，按名称合并远程规则集。
3. 在「节点选择」中手动选好常用节点。可按服务切换到直连，或指定香港、日本、美国（含加拿大）、新加坡、韩国、台湾中的一个地区组。使用同一地区组的服务共用该组当前选中的线路。
4. 如需各组独立切换，在支持此选项的版本中关闭「设置 → 杂项设置 → 选择节点时联动代理组」。若此前保存过选择，请确认 Bing 仍选中 `DIRECT`。

## 默认分流

| 服务组 | 未保存选择时的首选项 |
| --- | --- |
| Bing、OneDrive、Microsoft、SteamCN、Apple | DIRECT |
| GitHub、OpenAI、Gemini、AI、Google、Steam | 节点选择 |
| Final | 节点选择，可切换为 DIRECT |

局域网优先直连。OpenAI、Gemini 优先于 AI，其他收录的 AI 服务包括 Claude 和 Copilot。Bing、OneDrive、GitHub 优先于 Microsoft，SteamCN 优先于 Steam。未命中服务组的国内域名和国内 IP 直连，其余交给 Final。

GitHub 默认跟随「节点选择」，也可以单独指定地区。即使 GitHub 规则集尚未载入，`github.com`、`githubusercontent.com`、`githubassets.com` 及其子域名仍由本地规则分到 GitHub。AI 规则集收录的 GitHub Copilot 域名优先走 AI，npm 仍跟随 Microsoft。

## 策略组图标

图标通过 jsDelivr 加载。Bing 和 Gemini 使用 [Lobe Icons](https://github.com/lobehub/lobe-icons) 的彩色品牌图标。SteamCN 使用 [lige47](https://github.com/lige47/lige_icon) 的蓝色方形 Steam 图标，方便和国际版 Steam 的圆形图标区分。国际版 Steam 和其余策略组使用 [Qure Color](https://github.com/Koolson/Qure)。

更换图标时只需修改对应组的 `icon` 链接。图标加载失败不影响分流。

## 维护

- 「美国节点」同时收录美国和加拿大线路。加拿大节点可按国旗 🇨🇦、国家名、城市名（如多伦多、温哥华）、机场代码（如 YYZ、YVR）或编号（如 CA01、CAN02）匹配。
- 地区按节点名称匹配。若地区为空，支持 `empty-fallback` 的内核会使用 `REJECT`，可改用「节点选择」或调整对应的 `filter`。
- [MetaCubeX 规则集](https://github.com/MetaCubeX/meta-rules-dat/tree/meta/geo) 由内核每 24 小时更新，缓存在 `./ruleset/personal-manual/`。此更新只针对远程规则集。修改仓库中的覆写文件后，需在客户端重新应用。
- 保持仓库只存放覆写和说明。请勿提交订阅链接、代理节点凭据、客户端运行时配置或规则缓存。
