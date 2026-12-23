# 第三方资产溯源表（UPSTREAMS）

> 登记市场内收录的第三方应用/资产的原始出处、取样版本与取舍理由、完整性校验值与收录性质。
> **新上架第三方条目时必须同步在此补一行**（由来可追溯的唯一权威记录，market.json 的 changelog 只存摘要）。

## 模拟器家族（2026-11-29 首批收录）

| id | 上游 | 取样版本 | 完整性校验 | 许可/收录性质 |
|---|---|---|---|---|
| `j2me-loader` | [nikita36078/J2ME-Loader](https://github.com/nikita36078/J2ME-Loader) | 1.9.0（2026-11-27 stable release，当时最新） | sha256 `32f0cf81…c85c96`（与上游 Release digest 一致） | Apache-2.0，明确允许再分发 |
| `jl-mod` | [woesss/JL-Mod](https://github.com/woesss/JL-Mod)（J2ME Loader 活跃增强 fork，M3G 3D 支持） | **continuous 滚动线 2026-04-11 构建** `0.87.1-260411-f723a19`（versionCode 48，universal 包）；刻意不取 2024-07 的 stable 0.87.1——该 fork 活跃主线在 continuous，比 stable 新 9 个月 | sha256 `160f8f77…f09cc5`（与上游 Release digest 一致） | Apache-2.0，明确允许再分发；包名 `ru.woesss.j2meloader` 与原版不同、双开共存 |
| `nostalgia-nes` | [huzongyao/NostalgiaLite](https://github.com/huzongyao/NostalgiaLite) | v1.5.1（2026-05-13 stable release）的 `appnes` 资产 | sha256 `c6d54843…b11eae`（与上游 Release digest 一致） | 仓库开源可读但**未声明 LICENSE**——存档分发、版权归上游，条目已注明；同 release 尚有 appgbc/appgg 未收录 |
| `nesemu-cn` | **无上游（本地孤品）**：来源百度网盘 `nesemu汉化版最新版1.5.56中文版.apk`，汉化作者佚名、源头已失传 | 1.5.56（versionCode 16010556） | md5 `0f8f8eae…c2a557`（本地文件入库，无上游可对账，md5 即锚点） | 原作 Robert Broglia / plusalpha 的**商业软件汉化修改版**（Imagine 引擎）——存档收录、版权归原作、个人学习用途，条目已如实标注；性质与已下架的 `mtmanager` 同类，如需停分发加 `delisted: true`（包保留仓内） |
| `lemuroid` | [Swordfish90/Lemuroid](https://github.com/Swordfish90/Lemuroid)（Libretro 全平台模拟器前端，4568 星，自带 Android TV 形态） | 1.17.0（2026-04-21 stable release，当时最新）的 free-dynamic 官方资产 | sha256 `d44cfa0c…d88e51`（与上游 Release digest 一致） | GPL-3.0，允许再分发（源码可得性由上游仓库链接满足）；与 DsPlayer 本体零代码耦合（type=apk 系统安装），无许可传染 |
| `nes-games` | **无上游（自组资源包）**：素材 = 用户网盘收集的 `fcgame.zip`（170合一合集，204 文件）+ `rom-nes.7z`（分类 ROM 库，263 文件）；自组装 | 1.0.0：两包合并 → 内容级 md5 去重（433→285）→ 剔 .sav/.ss* 存档垃圾 → 按类型 11 目录（角色94/智力64/桌面30/射击28/其它15/合集24/动作10/格斗8/竞速8/冒险3/音乐1） | md5 `cdee00d0…7ce3a34`（自组包，入库时锁定） | 游戏文件（ROM）版权归各游戏厂商——网络收集存档性质，条目已注明；形态 = source 资源包（source.json target=dsplayer），安装落 /sdcard/dsplayer/game/nes/，可经「导入管理」反向清理 |
| `j2me-games` | **无上游（自组资源包）**：素材 = 用户收集的 `j2megame.zip`（22 jar，来源线索 = 包内下载站说明 `j2mecloud.ddns.net:3092`，站点已不可考）；自组装 | 1.0.0：剔非游戏工具（UC/欧朋浏览器、Anyview 阅读器、Nescube 模拟器）与下载站 txt → md5 去重无重复 → 乱码名按 MANIFEST.MF 修复（PPKDCDCB_N73→跑跑卡丁车、dxctwjs_w958c→地下城勇士之天帷巨兽）→ 18 款平铺一层 | md5 `b2458d28…f475ca`（自组包，入库时锁定） | 游戏文件（JAR）版权归各游戏厂商——网络收集存档性质，条目已注明；形态 = source 资源包（source.json target=dsplayer），安装落 /sdcard/dsplayer/game/j2me/，配 J2ME Loader / JL-Mod 游玩 |

## 服务与资源包（2026-12-02 起）

| id | 上游 | 取样版本 | 完整性校验 | 许可/收录性质 |
|---|---|---|---|---|
| `iptv-service` | [akiralereal/iptv](https://github.com/akiralereal/iptv)（自托管 IPTV 直播源聚合分发，80+ 抓取模块） | **5.23.0**（上游 tag `v5.23.0` / commit `2444494` 源码直出；1.0.0 曾以用户提供的 5.3.0 第三方精简包为基线，1.1.0/1.2.0 起为上游源码构建） | md5 `696563c9…1d81`（本包入库时锁定；上游 GPL-3.0 源码即许可锚点） | **GPL-3.0-only**：随包 `LICENSE` 全文 + `SOURCE-NOTICE.txt`（修改点逐条列明：esbuild 单文件 bundle、import.meta.url 资源重定向、puppeteer 静态 import→运行时懒加载、**裁掉上游三条运营教程短片（assets/ 约 8MB，SYSTEM_CHANNELS 置空+txt 空态短路，订阅不留公告分组与 /assets/ 死链）**、dsp-start 数据外置、图片 256 色重压、**首轮抓取窗口 ENOENT→503 友好提示**、5.23.0 新增 Worker 脚本 `utils/playerPageSandboxWorker.js` 与散装 py/mjs 资源随包铺放、裁 scripts/Resources/logo-remote；**业务逻辑零改动**）；`server` 形态独立进程执行，与本体无代码链接；源码可得性由上游仓库 + 主仓 `tools/iptv_pack/`（补丁与打包脚本留档）满足 |

| `lx-sync` | [XCQ0607/lxserver](https://github.com/XCQ0607/lxserver)（洛雪音乐同步服务端，上游 lyswhut/lx-music-sync-server） | **v2.2.1**（Release 资产 `lx-music-sync-server-v2.2.1-server.zip` 42.6MB；1.0.0/2.1.2 曾用旧 release 直装） | md5 `5c9c921c…61acf`（本包入库时锁定） | **Apache-2.0**：随包 `SOURCE-NOTICE.txt` 列明修改点（esbuild 单文件 bundle、入口改指 bundle、music-tag-native/sharp 原生能力换占位、裁 public/music/bin 的 23MB fpcalc、数据目录外置 DATA_PATH）；同步协议/用户体系/Web 前端逻辑零改动；构建脚本见主仓 `.agents/skills/node-service-bundler/` |

| `pan-driver` | **自研移植**：协议实现逐家移植自 [z7786/wenxi](https://github.com/z7786/wenxi)（文析助手，Flutter），源码 [hjdhnx/dsplayer-pan-driver](https://github.com/hjdhnx/dsplayer-pan-driver) | **1.0.1**（移植基线 wenxi commit `97d6a05` = 2.4.5；源码 tag `v1.0.1`——入口改为无条件启动，修 Android 上服务不启动；1.0.0 = tag `v1.0.0`） | md5 `78b49927…65596`（本包入库时锁定） | **AGPL-3.0-only**（wenxi 原许可，本项目为其移植作品故同许可；wenxi 自身的上游参考 115driver MIT / pikpak-kotlin MIT / OpenList AGPL-3.0 / BoxPlayer GPL-3.0 等见随包 `SOURCE-NOTICE.txt`）：随包 `LICENSE` 全文 + `SOURCE-NOTICE.txt`（改造点：**无状态化**——凭据随请求带入、变更经响应带回，wenxi 的 CredentialStore 不再存在；UI 回调改为 HTTP 登录步骤；未移植口令解析 / 上传 / 文件管理类操作 / 各家专属支线）；`server` 形态独立进程执行，与本体无代码链接；源码可得性由上述公开仓库满足 |

| `captcha-bypass` / `captcha-bypass-win` | 上游 [Hiram-Wong/captcha-bypass](https://github.com/Hiram-Wong/captcha-bypass)（Bun/TS）；市场分发 **Rust 复刻版** [FoxNick/captcha-bypass-rs](https://github.com/FoxNick/captcha-bypass-rs)（MIT）+ 我方 1.1.3 修复移植（rotate 角度规范化/CV 旋转方向取反/非法值校验；`crates/core/src/captcha/rotate.rs`，fork [hjdhnx/captcha-bypass-rs](https://github.com/hjdhnx/captcha-bypass-rs) commit `86b5409`） | **1.1.3**（上游 tag v1.1.3；Rust 复刻基线 1.1.2 + 移植 1.1.3 rotate 修复；模型与 1.1.2 相同 onnx 逐字节一致） | android md5 `a9e3b48f…df4e` / win md5 `93a01ee2…054c`（包入库时锁定，GitHub Release 分发） | **MIT**（FoxNick/captcha-bypass-rs）；Android arm64 用 NDK r27 交叉编译 + llvm-strip，Windows x64 用 MSVC 宿主构建；模型随包 `bin/models/`；均属独立子进程 binary 服务，与本体无代码链接 |

## 系统工具与权限（2026-12-12 起）

| id | 上游 | 取样版本 | 完整性校验 | 许可/收录性质 |
|---|---|---|---|---|
| `telemetrycleaner` | [Eynnzerr/TelemetryCleaner](https://github.com/Eynnzerr/TelemetryCleaner)（基于 Shizuku 免 Root 清除国行运营商 SystemHelper/RegService 等预置遥测组件，7.9k 星） | **v1.6**（2026-11-26 Release，当时最新；versionCode 9，包名 `com.eynnzerr.telemetrycleaner`，minSdk 29 / targetSdk 37） | sha256 `4f75a604…3ebe1b`（与上游 Release 资产 digest 一致）；md5 `8cf30721…48285` | **MIT**，明确允许再分发；**原样收录官方 Release 资产，零改动零重编译**（Kotlin/Compose 独立 App，与 DsPlayer 无代码耦合）。⚠️ 核心能力依赖 Shizuku（本表另一条目）或 Root，未装时只能浏览组件清单；受 ROM 保护的组件另需 Dhizuku 增强通道。图标从 APK adaptive icon 矢量（前景 `res/Qr.xml` + 背景 `#ff0d4538`）光栅化合成 192×192 |
| `shizuku` | [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)（免 Root 的 ADB 特权代理，36.2k 星；社区事实标准，Dhizuku/炼妖壶/各类系统工具的共同前置） | **v13.6.0**（2025-05-25 Release；versionCode 1086，versionName `13.6.0.r1086.2650830c`，包名 `moe.shizuku.privileged.api`，minSdk 24 / targetSdk 36） | sha256 `6e273ab0…7b790f`（上游 Release 资产**未提供 digest**，本仓入库时锁定为首个校验锚点）；md5 `2b891fca…ee1c` | **Apache-2.0**，明确允许再分发；**原样收录官方 Release 资产，零改动**。收录用途 = 给「遥测清理」等系统包管理类工具一次装齐前置依赖；与 DsPlayer 本体零耦合，装了不用也无副作用。图标提取自 APK `mipmap` 家族 xxxhdpi legacy 位图（192×192） |

## 应用与工具（2026-12-18 起）

> 本节条目在市场 `market.json` 中均为 `category: "app"` + `subCategory: "app"`（独立第三方 APK，与 DsPlayer 无直接耦合）；`subCategory: "resource"` 的资源类条目（服务/源码/资源包）见上节各表。

| id | 上游 | 取样版本 | 完整性校验 | 许可/收录性质 |
|---|---|---|---|---|
| `idroid` | [tiann/iDroid](https://github.com/tiann/iDroid)（在 Android 上原生运行未修改的 iOS 系统，15.4k 星） | **v0.10**（2026-12-17 Latest Release，当时最新；versionCode 961，包名 `dev.idroid.panel`，minSdk 26 / targetSdk 37，仅 arm64-v8a） | sha256 `fe09ed67…598c`（与上游 Release 资产 digest 一致）；md5 `1047de58…c1a5` | **GPL-3.0**，明确允许再分发；**原样收录官方 Release 资产，零改动**。应用本身不含 Apple 软件（首次启动从 Apple 服务器下载固件）；图标由仓库 `assets/idroid-logo.svg`（tools/gen_logo.py 生成）光栅化 192×192 |
| `dsh-go` | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-go)（DeepSeek Harness 移动端/桌面端社区客户端，61.5k 星） | **v2.1.0**（2026-12-17 Latest Release，当时最新；versionCode 12171406，包名 `io.github.ccch1mneyyy.dsh_app`，minSdk 26 / targetSdk 28，仅 arm64-v8a） | sha256 `a816d466…b188`（与上游 Release 资产 digest 一致）；md5 `ed019930…7431` | **AGPL-3.0**，明确允许再分发；**原样收录官方 Release 资产，零改动**（仅取 Android arm64 APK）；包体 275MB 走本仓 GitHub Release 分发；图标取自仓库 iOS AppIcon-1024.png 缩放 192×192 |
| `twoyi` | 官网 [twoyi.app/android](https://twoyi.app/android/) → [twoyi.ai/download](https://twoyi.ai/download)（两仪 TWIN，Android 虚拟分身手机 + AI 分身代理；历史开源仓 [twoyi/twoyi](https://github.com/twoyi/twoyi) MPL-2.0，0.5.4 为旧版） | **0.7.5-11131322**（2026-12-18 从官网下载页获取，302 → `dl.twoyi.ai/twoyi_0.7.5-11131322.apk`；versionCode 10375，包名 `io.twoyi`，minSdk 27 / targetSdk 36，仅 arm64-v8a） | sha256 `86ed3afa…f4e`（官网未提供 digest，本仓入库时锁定）；md5 `24b263d7…9eef` | **官网直链分发，APK 不搬运进本仓/release**（market.json url 直接指向官方 CDN 直链，客户端下载后按 md5 校验）；公测版免费下载，许可随官网/应用说明；图标取自 APK `res/o-.png`（192×192） |

## 维护约定

- **版本取舍原则**：上游活跃线优先——stable 线已停更时取 continuous/nightly 滚动线的最新构建（JL-Mod 实例），仓内留存的是**固定快照**（md5/sha256 锁定）；上游滚动 tag 更新后本仓文件不自动跟，追新版需重新拉取入库并更新本表。
- **收录性质分级**：① 明确开源许可（Apache-2.0 等）→ 常规分发；② 开源无 LICENSE 声明 → 存档分发＋注明版权归上游；③ 专有软件修改版/孤品 → 存档＋明确标注版权归原作＋个人用途限定（并保留随时 delisted 的选项）。
- 完整性校验值一律以本表 + `market.json` md5 字段双记录为准。
