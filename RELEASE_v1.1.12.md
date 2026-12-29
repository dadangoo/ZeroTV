## 更新内容
- **新增 Gemini 实时同传（WebSocket）**：
  - 接入 Google Gemini Live API 双向音频直传同传协议，内置 `Gemini 4 同传` 与 `Gemini 3.5 同传` 快捷预设，兼容新旧 Google AI Studio API Key；
  - 锁定简体中文输出，支持 4 分钟无感会话轮换与异常平滑重连；代理设置自动适配（分组代理模式下自动代理海外 AI 接口、直连国内与局域网服务）；
  - 针对连续流式同传深度优化中英双语时间轴对齐、字符比例估算与晚到原文原地回填，大幅降低快语速解说场景下的漏原文与词尾偏移。
- **AI 字幕配置与稳定性优化**：
  - 缩短 HTTP 分片翻译单次超时并优化 Google OpenAI 兼容端点参数，避免请求阻塞导致字幕停顿；
  - 修复从早期版本跨版本升级及切换协议模式时硅基云端 ASR 密钥偶发丢失或串扰的问题，优化电视端协议下拉框收起时的过渡动效。

## 安装包说明

| 文件名 | 版本形态 | 架构 |
| --- | --- | --- |
| `ZeroTV-player-1.1.12-arm64-v8a-release.apk` | 直播 + Emby/Jellyfin 点播 | arm64-v8a（首选） |
| `ZeroTV-player-1.1.12-armeabi-v7a-release.apk` | 直播 + Emby/Jellyfin 点播 | armeabi-v7a（32位兼容） |
| `ZeroTV-live-1.1.12-arm64-v8a-release.apk` | 纯直播版（LIVE 角标） | arm64-v8a（首选） |
| `ZeroTV-live-1.1.12-armeabi-v7a-release.apk` | 纯直播版（LIVE 角标） | armeabi-v7a（32位兼容） |

> 提示：应用内「备份到本地」随软件私有目录存储，卸载或清除数据时会一并删除；卸载重装或换设备前，请通过「手机扫码配置 -> 数据备份与恢复」导出 `.json` 配置文件妥善保存。
> 本软件为纯本地媒体播放器，不内置或提供任何直播源与影视内容。
