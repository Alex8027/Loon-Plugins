# Loon-Plugins

个人维护的 Loon 插件仓库。仅发布经过核验的规则；测试中的插件会明确标注状态。

## 插件列表

| 插件 | 状态 | 适配目标 | 下载地址 |
| --- | --- | --- | --- |
| DREAME 去广告 | ❌ **不可用（尚未完成）** | iOS / iPadOS，DREAME 2.6.9 | [订阅地址](https://raw.githubusercontent.com/Alex8027/Loon-Plugins/refs/heads/main/DREAME-AdBlock.lpx) |

| Apple TV 直连优化 | 已迁移（原版规则，待新地址实播复测） | Loon，Apple TV 视频 CDN | [订阅地址](https://raw.githubusercontent.com/Alex8027/Loon-Plugins/refs/heads/main/AppleTV-Direct.lpx) |

### Apple TV 直连优化

从原有自用版本迁移，13 条精确视频 CDN 直连规则与固定 Host 映射保持不变，不包含字幕脚本或任何私人服务地址。尽量减少代理视频流量；不保证所有地区、直播或点播内容都适用。固定 CDN IP 可能变化，异常时关闭插件并复核。GitHub 下载内容已校验，新地址尚未进行电视实播复测。

### DREAME 去广告

目前没有有效的广告过滤规则。此前整域拦截商城 CDN 的测试影响了正常商城资源，相关规则已撤回。**请勿将本版本视为可用去广告插件。**

后续需要核实实际广告接口及响应字段，并验证开屏、首页、商城、设备控制、地图及固件更新等功能。

## 安装与更新

正式可用的插件可在 Loon 的插件页面通过订阅地址添加，并通过刷新获取更新。不可用或测试中的插件请保持禁用；遇到异常可先关闭对应插件。

## 更新记录

- 2026-12-30：迁移 Apple TV 直连优化原有规则至 GitHub。
- 2026-12-30：DREAME 验证版因误伤商城资源撤回拦截规则，添加 App 图标；待重新验证广告接口。

## 声明

本仓库为独立维护的第三方项目，与 Apple、追觅及 Loon 官方无关联。图标仅用于识别对应 App，来源：[IconResource](https://github.com/luestr/IconResource)。
