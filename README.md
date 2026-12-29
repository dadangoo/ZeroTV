# ZeroTV

面向 Android TV、电视盒子及大屏设备的直播与 Emby / Jellyfin 影音播放器。

本仓库仅用于发布安装包（Releases）、使用说明、更新清单（`latest.json`）与问题反馈（Issues）。

> 声明：ZeroTV 为纯本地媒体播放器，不内置、不提供、不分发任何直播源、订阅链接或影视内容。请自行配置合法合规的媒体源。

---

## 版本说明

ZeroTV 公开版提供两种安装包，桌面显示名称均为 **ZeroTV**，可按需选择或同时安装（包名独立）：

| 版本 | 安装包前缀 | 包名 | 功能范围 | 适用人群 |
| --- | --- | --- | --- | --- |
| **ZeroTV Player** | `ZeroTV-player-` | `com.zerotv.player` | 直播 + Emby / Jellyfin 点播 | 需要同时看直播与私人媒体库的用户 |
| **ZeroTV Live** | `ZeroTV-live-` | `com.zerotv.live` | 纯直播（启动直入直播） | 仅需纯净电视直播的用户（图标右下角带 LIVE 角标） |

---

## 安装包架构选择

每次发版均提供两种 ABI 架构包：

| 架构 | 适用设备 | 说明 |
| --- | --- | --- |
| **`arm64-v8a`** | 主流电视、电视盒子、手机/平板 | **首选推荐**，内存上限与软硬解码性能最佳 |
| **`armeabi-v7a`** | 部分 32 位精简系统老电视/旧盒子 | 当安装 `arm64-v8a` 提示不兼容时改用此包 |

安装包下载：[GitHub Releases](https://github.com/dadangoo/ZeroTV/releases)

---

## 界面预览

> 以下为手机横屏实机截图（电视大屏采用同源交互界面，局部私有源名与分类标签已做模糊脱敏）。

| 直播频道列表与分组抽屉 | 4K HDR 直播控制栏与实时 HUD |
| :---: | :---: |
| ![直播频道列表](docs/screenshots/01-live-channels.jpg) | ![直播底部控制栏](docs/screenshots/02-live-controls.jpg) |
| **AI 实时双语字幕（苹果毛玻璃）** | **音画融合伴音同步** |
| ![AI 实时双语字幕](docs/screenshots/03-ai-subtitle.jpg) | ![音画融合同步](docs/screenshots/04-audio-fusion.jpg) |
| **媒体与编码诊断抽屉** | **AI 实时字幕配置** |
| ![媒体与编码诊断抽屉](docs/screenshots/05-media-info.jpg) | ![AI 实时字幕设置](docs/screenshots/06-ai-settings.jpg) |
| **Emby / Jellyfin 点播海报墙** | **点播播放与多音轨控制** |
| ![Emby 点播海报墙](docs/screenshots/07-vod-home.jpg) | ![点播播放界面](docs/screenshots/08-vod-player.jpg) |

---

## 核心功能

### 1. 电视直播播放器
- 基于 Media3 ExoPlayer，集成 FFmpeg 软件音频解码兜底，支持 E-AC-3、DTS、TrueHD 等多声道音轨与立体声下混。
- 支持 M3U / M3U8 / TXT 订阅源与多源管理，支持单源独立刷新、排序与收藏跨源聚合排序。
- 支持多线路自动容错切换、数字键直达台号、换台方向反转、画面比例切换（适应/铺满/裁剪）与实时媒体编码诊断抽屉。
- 支持自定义 EPG 节目单地址与全局台标模板规则。
- 内置独立网络代理配置（HTTP / SOCKS），支持按订阅源、分组或单频道粒度切换直连/代理。

### 2. 音画融合（双路音轨对齐）
- 可为当前画面叠加任意其他源的独立音轨（例如高清画面搭配中文解说音轨）。
- 支持基于音频能量互相关的自动同步对齐，也支持毫秒级手动步进微调与按频道记忆偏移。

### 3. Emby / Jellyfin 点播（ZeroTV Player）
- 支持多服务器管理、新增/编辑/删除与快速切换，支持首次启动跳过点播先看直播。
- 支持电影/剧集海报墙、播放历史与续播进度，以及 Emby / Jellyfin 多版本与视轨切换（非杜比视界设备默认避开 Profile 5）、多音轨与服务端字幕切换；手机端提供右侧悬浮按钮与右侧滑出纵向选集抽屉。
- 内置局域网扫码推送服务，手机扫码即可快速填写与管理服务器信息。

### 4. AI 实时双语字幕
支持在直播中实时语音识别并翻译成双语字幕，内置两种协议模式：
- **阿里百炼实时同传 (WS)**：默认首选，端到端流式同传，延迟低、准确率高（支持 Qwen3.8 / Qwen3.5 LiveTranslate）。
- **HTTP 分片模式 (ASR + 翻译)**：
  - **硅基云端 ASR (免费)**：支持免费调用云端 SenseVoiceSmall，注册 siliconflow.cn 创建 API Key 填入即可（免费池连续调用可能触发限速）。
  - **自定义 / 自建 HTTP**：可接入局域网或自建兼容 OpenAI 接口的 ASR 服务。
  - 可搭配百炼 `qwen-mt-flash`、DeepSeek、硅基流动或自定义兼容翻译接口。
- 支持 **提前量 3～6 秒预缓冲同步**（公开版默认提前 3 秒）与 5 套字幕样式（苹果毛玻璃、柔和黑底、轻透影院、柔和描边、暖黄描边），支持贴底/标准/偏高位置与字号调节。

### 5. 局域网手机扫码配置台
- 在电视端「直播设置」点击「手机扫码配置」，使用手机浏览器扫码即可可视化管理：
  - 订阅源添加、编辑、排序与删除；
  - AI 字幕接口、密钥与样式参数配置；
  - 全局代理与数据备份恢复（导出/导入 `.json` 全量配置文件，支持跨设备与卸载重装后完整恢复）。

### 6. JS 直播源插件扩展
- 支持通过 `ZeroTV-declaration`（并兼容 `nanoTV-declaration`）声明的 JS 直播源脚本。
- 安装与升级前展示插件权限声明，经用户显式批准后才可挂载运行。

### 7. 应用内自动更新检测
- 基于本仓库 GitHub Releases 与根目录 `latest.json` 静态清单双源探测。
- 自动探测 GitHub 直连与国内加速镜像并择优下载，失败自动回退，按当前版本（Player / Live）与设备 ABI 架构精准匹配安装包。
- 可在「系统与关于」中开启或关闭「启动时自动检测更新」。

---

## 遥控器快捷键与触屏手势

### 电视遥控器
| 按键 | 功能 |
| --- | --- |
| **上 / 下**（或频道 +/-） | 切换频道（支持在设置中反转方向） |
| **左 / 右** | 切换当前频道线路（无多线路的回放/点播流为快退/快进 15 秒） |
| **确认 (OK)** | 打开频道列表抽屉（列表内长按确认或菜单键可收藏/排序） |
| **菜单键 (Menu)** | 打开底部快捷控制栏（EPG、线路、音轨、音画融合、比例、AI 字幕、代理、设置） |
| **数字键 (0-9)** | 直达台号 |
| **信息键 (Info / I)** | 打开实时媒体与编码诊断抽屉 |
| **返回键** | 关闭当前浮层；纯播放态 2 秒内连按两次退出 |

### 手机 / 平板触屏
- **单击**：打开频道列表抽屉
- **双击**：打开底部快捷控制栏
- **左侧上下滑**：调节亮度
- **右侧上下滑**：调节音量
- **中间上下滑**：切换频道
- **左右滑**：切换线路

---

## 常见问题

**Q1：国内电视检查更新或下载安装包较慢怎么办？**
无需手动切换线路。应用在检查更新和下载安装包时，会自动在 GitHub 直连与多条国内加速镜像之间并发探测择优，单条线路异常或超时会自动回退。

**Q2：如何备份配置，卸载重装或换设备时怎么避免丢失？**
ZeroTV 提供两种备份方式，请根据场景选择：
- **电视端「备份到本地」**：位于「直播设置 -> 系统与关于」，可快速保存订阅源、JS 脚本与凭证、收藏及全部设置，适合日常调参后回滚。注意该文件保存在应用私有目录中，**卸载应用或清除应用数据时会随软件目录一并删除**。
- **手机扫码导出 `.json` 备份（卸载重装/换设备推荐）**：打开「直播设置 -> 手机扫码配置」，在「数据备份与恢复」中点击「导出全量备份 (.json)」保存到手机本地。重装应用或更换电视/盒子后，再次扫码选择该文件点击「导入备份并立即同步到电视」，即可一键恢复全部订阅源、收藏与配置。

**Q3：添加 Emby / Jellyfin 服务器提示 HTTP 403 怎么办？**
部分服务端网关会对客户端名称做白名单或黑名单校验，陌生名称可能直接返回 `HTTP 403`。请在添加/编辑服务器时的「自定义 UA」输入框中点击下方快捷预设（或手动按 **`名称/版本号`** 格式填写），ZeroTV 会自动同步到 `User-Agent` 与 `X-Emby-Authorization` 的 `Client` / `Version` 字段，例如：
- `Infuse/8.0.5`
- `Yamby/1.8.8`
- `Hills/1.3.2`
- `SenPlayer/5.0.0`
- `Emby for Android/3.4.20`

注意不要填写长串浏览器 UA（如 `Mozilla/5.0 ...`），以免拆出的 `Client` 标识被网关拦截。若更换后仍报 `403`，请检查网络线路、IP 限制或账号设备数上限。

**Q4：反馈问题时应该提供哪些信息？**
请在「系统与关于」查看并附带：**版本形态（Player / Live）、版本号、运行架构（arm64-v8a / armeabi-v7a）、设备型号与系统版本**，以及复现步骤。

---

## 致谢与开源许可

ZeroTV 的构建离不开以下优秀的开源项目与社区贡献者：

### 开源项目
| 项目 | 协议 | 用途 |
| --- | --- | --- |
| [AndroidX Media3 (ExoPlayer)](https://github.com/androidx/media) | Apache-2.0 | 音视频与直播流播放引擎 |
| [Jellyfin Media3 FFmpeg Decoder](https://github.com/jellyfin/jellyfin-media3) / [FFmpeg](https://ffmpeg.org/) | LGPL / GPL | 软解音频扩展（E-AC-3 / DTS / TrueHD 及多声道下混） |
| [Jetpack Compose & AndroidX TV](https://developer.android.com/jetpack/compose) | Apache-2.0 | 大屏界面与遥控器交互框架 |
| [QuickJS](https://bellard.org/quickjs/) / [quickjs-wrapper](https://github.com/HarlonWang/quickjs-wrapper) | MIT | 轻量级 JS 沙盒运行时，驱动 JS 直播源插件 |
| [OkHttp](https://github.com/square/okhttp) / [Retrofit](https://github.com/square/retrofit) / [Gson](https://github.com/google/gson) | Apache-2.0 | 网络传输、代理分流、WebSocket 与 JSON 序列化 |
| [Coil](https://github.com/coil-kt/coil) | Apache-2.0 | 海报墙与台标异步图片加载缓存 |
| [ZXing](https://github.com/zxing/zxing) | Apache-2.0 | 局域网扫码配置台与项目主页二维码生成 |
| [Kotlin & Kotlinx Coroutines](https://github.com/Kotlin/kotlinx.coroutines) | Apache-2.0 | 核心开发语言与并发框架 |

### 社区公益台标服务
感谢以下社区公益项目提供便捷的台标与 EPG 模板参考（客户端「社区模板」默认不启用，仅作用户手动填入时的快捷参考；相关服务的可用性与版权由第三方社区自行维护，如站长或权利人要求移除，请提交 Issue，将第一时间处理）：
- 999 台标：`logo.999.team`
- 112114 EPG / 台标：`epg.112114.xyz`
- 范明明台标：`live.fanmingming.com`

---

## 免责声明

ZeroTV 仅作为本地音视频解码与界面展示工具，不托管、不存储、不推荐任何第三方直播源或影视站点链接。使用者应自行确保所配置内容来源的合法性，因使用第三方内容产生的任何纠纷或法律责任与本项目无关。
