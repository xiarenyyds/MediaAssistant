# MDCx 媒体助手

连接 MDCx-Rust 与 Emby／Jellyfin，提供双向通信、演员管理、资料与封面更新，以及章节图片登记。

[最新发布](https://github.com/xiarenyyds/MediaAssistant/releases/latest) · [安装与使用](docs/INSTALLATION.md) · [更新日志](https://github.com/xiarenyyds/MediaAssistant/releases) · [MDCx-Rust](https://github.com/xiarenyyds/MDCx-Rust)

## 下载与安装

| 媒体服务器 | 插件文件 |
| --- | --- |
| Emby 4.9 及兼容的较新版本（.NET 8） | [MediaAssistant.dll](https://github.com/xiarenyyds/MediaAssistant/releases/latest/download/MediaAssistant.dll) |
| Jellyfin 12.4（.NET 10） | [MediaAssistant.Jellyfin.dll](https://github.com/xiarenyyds/MediaAssistant/releases/latest/download/MediaAssistant.Jellyfin.dll) |

将对应 DLL 放入媒体服务器插件目录并重启。Emby Docker 通常为 `/config/plugins`，LinuxServer Jellyfin 通常为 `/config/data/plugins/MediaAssistant`，以实际数据目录为准。两个平台使用各自的 DLL，不要交叉安装；每个平台的 Windows、Linux、macOS 使用同一份对应 DLL。

在插件设置底部生成访问令牌，然后在 MDCx“媒体助手 → 连接设置”填写媒体服务器地址与令牌，点击“开始连接”。连接长期保存、重启恢复、断线重连，无需另填 MDCx 地址或媒体服务器 API 密钥。

标准资料、收藏及图片请求经令牌通道转发至服务器本机原生 API；插件自动管理内部凭据，用户无需额外创建，解除授权时一并清理。章节及本地资料刷新保留扩展接口。升级此功能需同步更新 MDCx 与对应插件并重启媒体服务器。

## 功能

| 入口 | 功能 |
| --- | --- |
| 影片菜单 | 重新完整刮削、刷新元数据/封面/章节、重新生成封面、提取章节、翻译标题和简介 |
| 媒体库及文件夹菜单 | 确认后递归刷新本地资料，或提交批量章节、翻译任务 |
| 演员菜单 | 更新演员信息，由 MDCx 按演员管理设置获取及同步资料和图片 |
| MDCx 媒体助手 | 演员管理、NFO 洗版、批量翻译、章节提取与登记 |
| 计划任务 | 每天凌晨 4 点检查并安装当前平台插件新版，重启媒体服务器后生效 |
| Emby／Jellyfin Web 详情页 | 按设备显示可选外部播放器入口，支持多版本选择，可在插件设置中关闭或筛选播放器 |
| Emby／Jellyfin 302 设置 | 独立保存 115 Cookie 和路径映射，支持分别从后端同步，让其他客户端的标准原画请求使用 115 直链 |
| Emby 封面设置 | 按版本优先级自动选择本地封面，或按文件名显示版本标签；两项均默认关闭，可分别限定媒体库 |

刮削、图片、章节、翻译和演员任务交由 MDCx 后端执行，使用已保存的设置；日志在 MDCx“日志管理 → 媒体助手”中查看。刷新元数据/封面/章节由宿主读取本地文件、按变化刷新，不要求 MDCx 在线，日志保存在媒体服务器中。

插件操作原位更新 NFO、图片和章节，不移动或重命名视频。批量封面洗版由 MDCx“封面设置”负责。插件不注册远程影片刮削器，也不直接修改宿主数据库。

Emby 的封面版本标签复用 MDCx 已保存的水印素材、大小和位置，默认每小时同步，也可手动同步。图片被请求时按需生成展示缓存，原图保持不变；完成同步后 MDCx 离线仍可展示。详细设置见[封面设置](docs/INSTALLATION.md#emby-封面设置)。

发布附件为两个平台的 DLL 与 `SHA256SUMS.txt`。自动更新验证文件 SHA-256、程序集名称及版本，失败保留旧版，不降级或重复安装。

[安装与使用](https://github.com/xiarenyyds/MDCx-Rust/blob/main/docs/INSTALLATION.md) · [历史版本](https://github.com/xiarenyyds/MDCx-Rust/releases) · [Docker 使用说明](https://github.com/xiarenyyds/MDCx-Rust/blob/main/docs/DOCKER.md) · [Emby / Jellyfin 插件](https://github.com/xiarenyyds/MediaAssistant) · [数据库](https://github.com/xiarenyyds/databases) · [TG 交流群](https://t.me/mdcx_rust)
