# ZeroTV v1.1.10

## 更新内容
- **订阅源管理与添加优化（Player / Live）**：
  - 统一标题与总频道数显示、进入自动定位当前源、编辑页新增「设为当前」；
  - M3U 与 JS 共用推送二维码消除切换跳动，手机端自动隐藏二维码以铺满表单。
- **AI 实时字幕修复（Player / Live）**：
  - 修复自定义 ASR / 翻译切换 Tab 丢失与跨模式串写问题，硅基云端 ASR 与翻译 API Key 独立设置。
- **点播 Emby / Jellyfin 优化（Player 版）**：
  - 新建默认使用 HTTPS、固定左侧「UA 预设：」标签并补齐「默认(ZeroTV)」预设，点播方案卡片选中高亮色对齐全局。
- **手机配置台与弹窗修复（Player / Live）**：
  - 补齐 UA 与台标兜底模板选中高亮态、修复网络代理开关排版，并修复手机端多处弹窗点击穿透误触问题。

## 安装包说明

| 文件名 | 版本形态 | 架构 |
| --- | --- | --- |
| `ZeroTV-player-1.1.10-arm64-v8a-release.apk` | 直播 + Emby/Jellyfin 点播 | arm64-v8a（首选） |
| `ZeroTV-player-1.1.10-armeabi-v7a-release.apk` | 直播 + Emby/Jellyfin 点播 | armeabi-v7a（32位兼容） |
| `ZeroTV-live-1.1.10-arm64-v8a-release.apk` | 纯直播版（LIVE 角标） | arm64-v8a（首选） |
| `ZeroTV-live-1.1.10-armeabi-v7a-release.apk` | 纯直播版（LIVE 角标） | armeabi-v7a（32位兼容） |

> 提示：本版本沿用正式发布签名，可从 `v1.1.8` / `v1.1.9` 直接覆盖安装升级。
> 应用内「备份到本地」随软件私有目录存储，卸载或清除数据时会一并删除；卸载重装或换设备前，请通过「手机扫码配置 -> 数据备份与恢复」导出 `.json` 配置文件妥善保存。
> 本软件为纯本地媒体播放器，不内置或提供任何直播源与影视内容。
