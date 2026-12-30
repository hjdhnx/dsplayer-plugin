# dsplayer-plugin

DsPlayer 插件官方市场仓库：`market.json` 为市场索引（在线安装入口），`packages/` 存放插件包，`icons/` 存放条目图标。第三方应用的原始出处与取样版本见 [UPSTREAMS.md](UPSTREAMS.md)（上架第三方条目须同步补表）。

## 当前收录（80 个条目 = 环境 41 + 资源 23 + 应用 16）

条目带 `category` 字段（2026-09-20 起）：`env`=环境（引擎/运行时，给壳子供能力，默认归类）；`app`=应用。**2026-12-18 应用拆「资源/应用」**：`category` 保持 `env`/`app` 两值不变（**旧版 DsPlayer 只认 category，资源类条目仍归「应用」可见，不会漏条**）；`category=app` 的条目用 `subCategory` 细分：`resource`=资源（服务/源码/资源包等与 DsPlayer 强相关、要走 dsplayer 目录或服务链路）；`app`=应用（独立第三方 APK，与 DsPlayer 无直接耦合，按推荐安装）。市场内按类别过滤（全类别/环境/资源/应用），默认展示「环境」。

**platforms 规范（2026-10-10 起，官方仓铁律，check_market.py 闸门强制）**：全量条目显式声明 `platforms`，零缺省（缺省=不限平台的语义仅为三方市场兼容保留）。词表 `android`/`win32`（预留 `linux`）。二进制形态条目（import/apk）**恰好一个平台词**——一个条目一个平台、包内只含该平台二进制（禁多合一合包，跨平台插件拆 `-win` 独立条目、版本独立线）；数据类条目（live/server/source）无二进制，标全平台组合 `["android","win32"]`，新平台加入时按此账本补标。win32 条目必须设 `minApp`（承载 PC 插件支持的最低本体版本）。包内适配以 plugin.json 的 binaries 平台键终判。发版前先跑 `python check_market.py`，**九项全 PASS** 才允许 commit（README 条目表↔market.json↔packages/↔icons/↔分类分节一致性由它保证，不靠人肉）。

**abis 规范（2026-10-14 起，MARKET-ABI-ADAPT-DESIGN）**：二进制形态条目（import/apk）可选声明 `abis`（词表 `arm64-v8a`/`armeabi-v7a`/`x86_64`/`x86`，多值允许）。**缺省（未声明）= `["arm64-v8a"]`**——历史存量条目零改动即适用；纯资源形态（agent）显式 `[]` = 不限；32 位补位包声明 `["armeabi-v7a"]`（如 qjs-arm32，版本独立线）。客户端判定基准 = 宿主**进程 ABI**（非设备 abilist）：不匹配的条目在列表默认隐藏（「全部架构」开关可浏览，仍置灰禁装），安装入口硬拦截，包内 plugin.json 的 `abis` 声明为终判。

### 环境（env）

| 条目 | id | 版本 | type | 包 |
|---|---|---|---|---|
| 媒体代理服务 | `mediaProxy` | 1.2.5 | import（zip；platforms=android） | `packages/mediaProxy-1.2.5.zip` |
| 媒体代理服务（Windows） | `mediaProxy-win` | 1.0.2 | import（zip；platforms=win32，minApp 0.9.4） | `packages/mediaProxy-win-1.0.2.zip` |
| ~~媒体代理服务（1.2.4 回滚备用）~~ | `mediaProxy-1.2.4-legacy` | 1.2.4 | import（zip；platforms=android）**已下架**（原包原路径保留） | `packages/mediaProxy-1.2.4.zip` |
| ~~媒体代理服务（Windows，1.0.1 回滚备用）~~ | `mediaProxy-win-1.0.1-legacy` | 1.0.1 | import（zip；platforms=win32，minApp 0.9.4）**已下架**（原包原路径保留） | `packages/mediaProxy-win-1.0.1.zip` |
| Node.js 运行时 | `nodejs` | 1.0.0 | import（zip；platforms=android） | `packages/nodejs-1.0.0.zip` |
| Node.js 运行时（32 位设备） | `nodejs-arm32` | 1.0.0 | import（zip；abis=armeabi-v7a 补位包，minApp 1.1.11；platforms=android） | `packages/nodejs-arm32-1.0.0.zip` |
| Node.js 运行时（Windows） | `nodejs-win` | 1.0.0 | import（zip；platforms=win32，minApp 0.9.4） | `packages/nodejs-win-1.0.0.zip` |
| Linux 沙盒运行时（PRoot） | `proot` | 1.0.0 | import（zip；binary-runtime；platforms=android，minApp 0.9.10） | `packages/proot-1.0.0.zip` |
| PHP 运行时 | `php` | 1.3.2 | import（zip；platforms=android） | `packages/php-1.3.2.zip` |
| PHP 运行时（Windows） | `php-win` | 1.0.2 | import（zip；platforms=win32，minApp 0.9.4） | `packages/php-win-1.0.2.zip` |
| Python 运行时 | `python` | 1.0.3 | import（zip；platforms=android） | `packages/python-1.0.3.zip` |
| Python 运行时（Windows） | `python-win` | 1.2.4 | import（zip；platforms=win32，minApp 0.9.4；1.2.4 同步 BaseSpider.webview_fetch 过盾能力；模拟 `/sdcard` 需支持该能力的新本体，现有 v1.3.9 更新插件后仍可运行普通源） | `packages/python-win-1.2.4.zip` |
| Python 爬虫引擎 | `py` | 1.2.6 | **apk**（系统安装；platforms=android；**兼容 1.0 公开版与 2.x**；新增 BaseSpider.webview_fetch 过盾取页 + fs_guard） | `packages/DsPlayer-Python-plugin-1.2.6-arm64.apk` |
| Python 爬虫引擎（32 位设备） | `py-arm32` | 1.1.1 | **apk**（系统安装；platforms=android；abis=armeabi-v7a，独立版本线，Python 3.11；同步 1.2.6 的 webview_fetch + fs_guard） | `packages/DsPlayer-Python-plugin-1.1.1-arm32.apk` |
| ~~Python 爬虫引擎（1.2.5 回滚备用）~~ | `py-legacy` | 1.2.5 | **apk**（系统安装；platforms=android）**⚠️ 已下架**（`delisted: true`——仅作回滚备用不对外展示；1.2.5 已兼容 1.0 与 2.x，去掉标记即可恢复上架） | `packages/DsPlayer-Python-plugin-1.2.5-arm64.apk` |
| ~~Python 爬虫引擎（1.1.0 32 位回滚备用）~~ | `py-arm32-legacy` | 1.1.0 | **apk**（系统安装；platforms=android；abis=armeabi-v7a）**⚠️ 已下架**（`delisted: true`——仅作回滚备用不对外展示） | `packages/DsPlayer-Python-plugin-1.1.0-arm32.apk` |
| MPV 播放内核 | `mpv` | 1.0.7 | import（apk 直装包可导入；platforms=android；libmpv mpv 0.42.0；建议搭配本体 1.4.3+） | `packages/mpv-1.0.7.apk` |
| MPV 播放内核（32 位设备） | `mpv-arm32` | 1.0.1 | import（platforms=android；abis=armeabi-v7a，独立版本线，minApp 1.1.10；libmpv mpv 0.42.0；无 DASH/bv2C） | `packages/mpv-arm32-1.0.1.apk` |
| MPV 播放内核（Windows） | `mpv-win` | 1.1.0 | import（zip；platforms=win32，minApp 0.9.5；libmpv mpv 0.42.0） | `packages/mpv-win-1.1.0.zip` |

| IJK 播放内核 | `ijk` | 1.2.0 | **apk**（桥接式必须系统安装；platforms=android；ex_so 15.0.0 / FFmpeg n6.1.7，整套替换勿与旧版混装；无缝换集/内嵌字幕需本体 1.2.2+，旧宿主自动降级） | `packages/ijk-1.2.0.apk` |
| IJK 播放内核（32 位设备） | `ijk-arm32` | 1.2.0 | **apk**（系统安装；platforms=android；abis=armeabi-v7a，与主线同版本，minApp 1.1.10；ex_so 15.0.0；无 bv2C 软解） | `packages/ijk-arm32-1.2.0.apk` |
| ~~IJK 播放内核（1.1.2 回滚备用）~~ | `ijk-legacy` | 1.1.2 | **apk**（系统安装；platforms=android）**已下架**（`delisted: true`——仅作 1.2.0 异常时的回滚备用，不对外展示；原包原路径保留） | `packages/ijk-1.1.2.apk` |
| ~~IJK 播放内核（32 位设备，1.1.2 回滚备用）~~ | `ijk-arm32-legacy` | 1.1.2 | **apk**（系统安装；platforms=android；abis=armeabi-v7a，minApp 1.1.10）**已下架**（`delisted: true`——仅作回滚备用，不对外展示；原包原路径保留） | `packages/ijk-arm32-1.1.2.apk` |
| FS 播放内核 | `fs` | 1.0.4 | **apk**（桥接式必须系统安装；platforms=android；FSPlayer 1.2.0-beta-1，seek 复用缓冲 + 4K/HDR/ASS/bv2C；宿主协议不变，需本体 1.3.7+） | `packages/fs-1.0.4.apk` |
| FS 播放内核（32 位设备） | `fs-arm32` | 1.0.4 | **apk**（系统安装；platforms=android；abis=armeabi-v7a，minApp 1.3.7；与主线同步 seek 复用缓冲；无 bv2C 软解） | `packages/fs-arm32-1.0.4.apk` |
| ~~FS 播放内核（1.0.3 回滚备用）~~ | `fs-legacy` | 1.0.3 | **apk**（系统安装；platforms=android）**已下架**（`delisted: true`——仅作 1.0.4 异常时的回滚备用，不对外展示；原包原路径保留） | `packages/fs-1.0.3.apk` |
| ~~FS 播放内核（32 位设备，1.0.3 回滚备用）~~ | `fs-arm32-legacy` | 1.0.3 | **apk**（系统安装；platforms=android；abis=armeabi-v7a，minApp 1.3.7）**已下架**（`delisted: true`——仅作回滚备用，不对外展示；原包原路径保留） | `packages/fs-arm32-1.0.3.apk` |
| FFmpeg 软解 | `ffmpeg` | 1.0.2 | **apk**（系统安装；需本体 v0.6.2+；platforms=android） | `packages/ffmpeg-1.0.2.apk` |
| ByteVC2 软解 | `bytevc2` | 1.0.1 | **apk**（系统安装；仅 arm64；platforms=android） | `packages/bytevc2-1.0.1.apk` |
| QJS 爬虫引擎（dr2 + dr3 源） | `qjs` | 1.0.7 | import（platforms=android） | `packages/qjs-1.0.7.apk` |

| QJS 爬虫引擎（32 位设备） | `qjs-arm32` | 1.0.7 | import（platforms=android；abis=armeabi-v7a，minApp 0.9.10） | `packages/qjs-arm32-1.0.7.apk` |
| QJS 爬虫引擎（Windows） | `qjs-win` | 1.0.7 | import（zip；platforms=win32，minApp 0.9.5） | `packages/qjs-win-1.0.7.zip` |
| JAR 爬虫引擎（TVBox jar 源） | `jar` | 1.2.0 | import（zip，dex+快速 so 载体；应用内一键直装免系统安装；内置 zxing/sardine/slf4j/quickjs P1 依赖，支持本地 jar 源包/加固 CAT/wexguard jar；全 ABI（`abis: []`，quickjs so 四 ABI 全带）；minApp 1.1.6；1.2.0 起 plugin.json 携 format:2 双字段块，旧宿主兼容） | `packages/jar-1.2.0.zip` |
| JAR 爬虫运行时（Windows） | `jar-win` | 1.0.0 | import（zip；platforms=win32，minApp 1.1.8；jlink 裁剪 JRE 17 + dex2jar 2.4 + Maven 依赖库 + JVM 兼容层 9 jar（Win-box/MisaTV @ f91cc41，GPL-3.0，随包 LICENSES/ 与 UPSTREAMS.md）；binary-runtime 整包落位，SpiderHost serve 池空闲 45s 自动回收；加固壳源需另装 jar-guard） | `packages/jar-win-1.0.0.zip` |
| JAR 加固壳支持（Windows） | `jar-guard` | 1.0.0 | import（zip；platforms=win32，minApp 1.1.8；unidbg 0.9.9 ARM 仿真 18 jar（dynarmic）+ AwInit 垫片，binary-libs 纯库集整包落位、无 exe；遇加固壳且无 payload 缓存时一次性解包（20~60s），产物缓存后不再需要模拟器；依赖 jar-win） | `packages/jar-guard-1.0.0.zip` |
| 磁力播放插件 | `magnet` | 1.0.2 | import（zip；纯 so 边下边播；应用内解压免系统安装；platforms=android，abis=arm64-v8a+armeabi-v7a；1.0.2 起 plugin.json 携 format:2 双字段块，旧宿主兼容） | `packages/magnet-1.0.2.zip` |
| AI 助手界面 | `agent` | 1.1.0 | import（纯资源包 abis=[]；platforms=android+win32+ios） | `packages/agent-1.1.0.apk` |
| 验证码识别服务 | `captcha-bypass` | 1.1.3 | import（zip；binary 运行时服务；platforms=android，abis=arm64-v8a，minApp 1.0.6）**大体积走 GitHub Release 分发** | `captcha-bypass-1.1.3.zip`（[Release](https://github.com/hjdhnx/dsplayer-plugin/releases/download/captcha-bypass-1.1.3/captcha-bypass-1.1.3.zip)） |
| 验证码识别服务（Windows） | `captcha-bypass-win` | 1.1.3 | import（zip；binary 运行时服务；platforms=win32，minApp 0.9.4）**大体积走 GitHub Release 分发** | `captcha-bypass-win-1.1.3.zip`（[Release](https://github.com/hjdhnx/dsplayer-plugin/releases/download/captcha-bypass-win-1.1.3/captcha-bypass-win-1.1.3.zip)） |

| VPM 模块运行时 | `vpm-runtime` | 1.0.9 | apk（Android 应用插件；纯 Kotlin 单包双 ABI arm64+v7a 无 so；装 .vpm 模块（含 catvod 源）需先装运行时——原生 vpm/SDK/catvod 自本体拆出，装完自动续装暂存包；模块页沉浸式状态栏、桌面快捷方式直达模块页、各模块独立任务卡、模块卡片图标走运行时通道、启用表持久化；platforms=android，minApp 1.4.4） | `packages/vpm-runtime-1.0.9.apk` |
| ~~VPM 模块运行时（1.0.8 回滚备用）~~ | `vpm-runtime-legacy` | 1.0.8 | apk（Android 应用插件；platforms=android）**已下架**（`delisted: true`——仅作回滚备用，不对外展示；原包原路径保留） | `packages/vpm-runtime-1.0.8.apk` |

### 资源（app · resource）

| 条目 | id | 版本 | type | 包 |
|---|---|---|---|---|
| ~~插件整合包~~ | `bundle` | 1.1.0 | **apk**（系统安装；platforms=android）**⚠️ 已下架**（`delisted: true`——包内子插件版本落后市场单包，qjs 1.0.1/现 1.0.5、ijk 1.0.0/现 1.0.2、mediaProxy 1.1.0/现 1.2.2、php 1.3.1/现 1.3.2，建议直接装各单包；条目与包保留在仓库不删除，去标记即可恢复上架） | `packages/bundle-1.1.0.apk` |
| ~~IPTV 直播源（CCSH 采集）~~ | `iptv-ccsh` | 1.1.0 | **live**（直播源包；platforms=android+win32）**⚠️ 已下架**（`delisted: true`——源站卡顿体验不佳，推荐沙盒自建 ysp 直播服务；条目与包保留在仓库，去标记即可恢复上架） | `packages/iptv-ccsh-1.1.0.json` |
| 洛雪同步 | `lx-sync` | 2.2.1 | **server**（服务包；需先装 nodejs 运行时插件；上游 2.2.1，**单文件 bundle 形态**——node_modules 77MB→205KB、包体 25.29MB→7.00MB；数据外置 `server/node/lx-sync-data`；已裁 23MB fpcalc、原生能力降级为占位；Web 控制台 `/music/index.html`，端口 9527；platforms=android+win32） | `packages/lx-sync-2.2.1.zip` |
| 弹幕 API 服务 | `danmu-api` | 1.0.2 | **server**（服务包；platforms=android+win32） | `packages/danmu-1.0.2.zip` |
| iPTV 直播源管理服务 | `iptv-service` | 1.2.0 | **server**（服务包；需先装 nodejs 运行时插件；上游 5.23.0，单文件 bundle 零 node_modules，80+ 抓取模块聚合输出 m3u/txt/XMLTV，自带管理台与网页播放器，端口 1905；已裁上游运营教程短片（无「公告」分组）与图片重压，包 5.81MB；**首次启动约 1~2 分钟抓取期间管理台返回 503「正在首次抓取，请稍后刷新」（非故障）**；GPL-3.0，包内 SOURCE-NOTICE.txt；platforms=android+win32） | `packages/iptv-1.2.0.zip` |
| EPG 节目单服务 | `epg-tool` | 1.0.0 | **server**（服务包；runtime=php，需先装 php 运行时插件；platforms=android） | `packages/epg-tool-1.0.0.zip` |
| Edge 朗读 TTS 服务 | `ra-tts` | 0.2.0 | **server**（服务包；需先装 nodejs 运行时插件（Windows 侧 nodejs-win）；微软 318 音色，端口 38080，供阅读网络朗读音色包消费；**0.2.0 补齐包内 package.json + server.json version，修复市场识别不到更新**；platforms=android+win32） | `packages/ra-tts-0.2.0.zip` |

| 网盘驱动服务 | `pan-driver` | 1.0.7 | **server**（服务包；单文件 bundle 零 node_modules，约 0.26MB；需先装 nodejs 运行时插件（Windows 侧 nodejs-win）；17 家网盘的登录 / 分享检测 / 分享解析 / 取直链，协议逐家移植自 z7786/wenxi（AGPL-3.0，原许可随包）；本机回环 127.0.0.1:5870 令牌鉴权；**本体 ≥1.3.10 已接线**（网盘管理「网盘账号」登录入口 + Web 源 fm.pan 检测/播放）；platforms=android+win32+ios，minApp 1.3.10；1.0.7 修百度网页登录总报「已登录失效」（http.get 丢 Cookie/UA 真因 + 等网盘侧会话就绪再验证）；1.0.6 修微云 / 小飞机登录页站点白名单；1.0.5 跟进 wenxi 2.6.0：夸克账号下载走快传通道（不经转存直取直链，失败自动回退转存）；1.0.4 为 17 家移植偏差批量核对修复（光鸭密码账号自动重登断链、PikPak 个人盘列空、UC 分享下载路线次序、夸克 Cookie 老化取链失败、联通去重/降链、天翼大文件兜底、蓝奏 apifile2、城通 /v4、阿里 429 自愈与目录泄漏、微云 HttpOnly cookie、迅雷读重试等）；1.0.3 修百度网页登录「点完成拿不到 Cookie」（需本体 ≥1.4.2 配合）；1.0.2 修手机端百度 / 小飞机 / 蓝奏优享登录（需本体 ≥1.4.1）） | `packages/pan-driver-1.0.7.zip` |
| 演示源包 | `demo-sources` | 1.2.21 | **source**（源码包；platforms=android+win32+ios；1.2.21 修复 SeedHub[过盾] py 源（需 py 插件 ≥1.2.6）；1.2.20 新增 SeedHub 过盾双版源（hipy/「SeedHub[过盾]」py + dr3/「SeedHub[过盾]d3」，WebView 过盾验收样本，需含过盾宿主能力的新版本体，点播报网盘取流未开放是已知缺口）；1.2.19 新增 hipy/「sdcard读写探针」：手动触发、仅操作本次创建的样本，旧引擎或未授权显示跳过；dr3/ 含 **「快手直播d3」实时弹幕示例源**（1.2.18 新增：快手直播热门/分区/搜索/详情/多线路播放；play 经 ctx.danmakuUrl 返回弹幕订阅，danmaku 钩子每 2s POST recall 解 protobuf CommentFeed 逐条 emit，含 ready 握手/失败回溯/停止清理；需本体含 drpy3 实时弹幕支持）；**「dr3能力探针」引擎能力实测源**（分类列《drpy3 源写作指南》章节、条目即函数名，点一下实测 typeof+冒烟调用，8·效率基准组含**长文本 base64 编解码往返**：~256KB 混合载荷先校验往返一致再分编码/解码两段计时，与央视频d3 的 fastBase64 同场对照；零网络依赖，写源时验「壳子有没有这个函数」）——需本体 ≥1.3.5 生效于示例释放；js/ 含「牛牛视频」——**动态筛选示例源**：home 不带静态筛选、分类第 1 页响应下发 filters，进分类后筛选面板即时补齐（需支持该特性的新版本体，旧版本体可正常播放仅无动态面板）；html/ 含 bilibili 完整源 + Web 源演示 + 配置助手（壳内接口配置一键管理，内置清单含嗷呜 jar 线路，需本体 ds.profiles 桥；**1.2.16 新增「网盘账号」板块：Emby/WebDAV/Alist 网页快捷配置 + 2 个实测可用公开 Emby 预设，经 ds.netdisks 桥与实验室网盘管理同源**）+ 独狼影视聚合（6 站聚合便携 WebHome 应用，装磁力插件后磁力集推壳播放）+ 歪比巴卜 booster + fm 桥自验探针（fm-selftest.html / gm-probe.web.json+js）+ 五子棋宝典（先手必胜冲四套娃修炼，纯前端，双击即玩）+ **怀旧游戏（新增 1.2.15：12 站 jar/NES 老游戏站书签导航，jvgm/52emu 两站友链摸瓜验活收录，点卡片直达/一键复制地址）**——需本体 ≥0.9.7） | `packages/demo-sources-1.2.21.zip` |
| Web 规则源包 | `web-rules` | 1.0.2 | **source**（源码包；platforms=android+win32；`spider/html/` 11 个单文件 Web 源（含「写源推荐」工具导航：加解密 / 图片与 CORS 代理拼接 / 调试；「玩偶盘搜[盘]」1.0.2 更新到优化版 59.0，盘链检测走本体 fm.pan.check、播放走 fm.pan.play） + `ui/` 目录包源（23 套全源浏览皮肤 + 音乐播放器，入口 index.html 选择界面；目录含 index.html 自动成源、无需 UI.json；皮肤首次进入手贴 MCP token） | `packages/web-rules-1.0.2.zip` |
| 网页游戏资源包 | `web-games` | 1.1.0 | **source**（源码包；platforms=android+win32+ios；`spider/html/` 下 6 个 `*.web.json` 清单源，category=游戏——**一款游戏一个清单 = 独立源条目**，全屏/默认全屏/返回/站内存档全部原生正确（不是导航 HTML）。**入选门槛（在精不在多）= 单一游戏或高度适配平台 + 移动端布局 + 不强制装 App + 无重广告**，逐站真机 UA 审计过：自走勇者（像素放置刷宝）/ 小炼金2 / 人生重开模拟器 / 2048 + 精品平台 Poki 宝玩、CrazyGames（真机 UA 下卡片网格、无广告）；已剔除 7k7k（页游广告+强制游戏盒下载）、2144（充值页游+下载）、U7U9/灵动/反物质维度/Trimps（固定宽不响应移动端）、群虫（观感差）、A Dark Room（引导下 App）——明细见包 README 审计表；需本体 ≥1.3.3（清单 category/icon 字段，minApp 已声明） | `packages/web-games-1.1.0.zip` |
| catLib 引擎库包 | `catlib` | 1.0.1 | **source**（源码包；引擎库；platforms=android+win32；1.0.1 修复 zip 条目多带 payload/ 前缀致库文件落错目录） | `packages/catlib-1.0.1.zip` |
| 网盘工具类+玩偶源 | `netdisk-wogg` | 1.0.0 | **source**（源码包；platforms=android+win32+ios，minApp 1.4.4；dr3 网盘工具类 netdisk.js 落 catLib/（夸克/UC/百度/阿里/移动五家，其它 dr3/cat 源可 import 复用）+ 玩偶网 dr3 源落 spider/dr3/，Cookie 在源内「⚙ 网盘配置」页填、移动免登录；需含 dr3 本地模块 import 的新版本体，旧本体装载报模块不存在） | `packages/netdisk-wogg-1.0.0.zip` |
| Go Music DL 音乐下载 | `go-music-dl` | 1.1.10 | import（zip；binary 运行时服务；platforms=android） | `packages/go-music-dl-1.1.10.zip` |
| OpenList 网盘服务 | `OpenList` | 1.3.0 | import（zip；binary 运行时服务；platforms=android） | `packages/OpenList-1.3.0.zip` |
| frp 内网穿透客户端 | `frp` | 0.72.1 | import（zip；binary 运行时服务；platforms=android） | `packages/frp-0.72.1.zip` |
| FileBrowser 文件管理器 | `filebrowser` | 2.63.25 | import（zip；binary 运行时服务；platforms=android） | `packages/filebrowser-2.63.25.zip` |
| FileBrowser 文件管理器（32 位设备） | `filebrowser-arm32` | 2.63.25 | import（zip；platforms=android；abis=armeabi-v7a，独立版本线） | `packages/filebrowser-arm32-2.63.25.zip` |
| Clash Meta 代理内核 | `clash-meta` | 1.19.35 | import（zip；binary 运行时服务；platforms=android） | `packages/clash-meta-1.19.35.zip` |
| NES 经典游戏合集 | `nes-games` | 1.0.0 | **source**（资源包；source.json target=dsplayer，安装即落 /sdcard/dsplayer/game/nes/，285 款去重 ROM 按类型 11 目录，配 FCEmu/NES.emu/Lemuroid 游玩，需本体 ≥0.9.7；素材网络收集存档版权归原作者；platforms=android+win32） | `packages/nes-games-1.0.0.zip` |
| J2ME 经典游戏合集 | `j2me-games` | 1.0.0 | **source**（资源包；source.json target=dsplayer，安装即落 /sdcard/dsplayer/game/j2me/，18 款经典诺基亚时代游戏，配 J2ME Loader/JL-Mod 游玩，已剔非游戏工具、乱码名按 manifest 修复，需本体 ≥0.9.7；素材网络收集存档版权归原作者；platforms=android+win32） | `packages/j2me-games-1.0.0.zip` |

| 海阔小程序 | `miniapp` | 1.0.6 | apk（Android 独立应用插件，**自带引擎**；159 API/60 栅格渲染/规则订阅/历史收藏；主题/皮肤/背景/本地化/Toast 与本体一致；自带 QJS so 免另装引擎；图片通道/文件选择/存储回落齐备；播放/音乐/下载/投屏经深链回 DsPlayer 本体；无桌面图标，由 DsPlayer 小程序标签页直接拉起；首启自动导入宿主迁移数据；platforms=android，minApp 1.4.4；Windows/iOS 随本体内置无需安装） | `packages/miniapp-1.0.6.apk` |
| ~~海阔小程序（1.0.5 回滚备用）~~ | `miniapp-legacy` | 1.0.5 | apk（Android 独立应用插件；platforms=android）**已下架**（`delisted: true`——仅作回滚备用，不对外展示；原包原路径保留） | `packages/miniapp-1.0.5.apk` |

### 应用（app）

| 条目 | id | 版本 | type | 包 |
|---|---|---|---|---|
| IDM+ 下载器（1DM+） | `idmplus` | 18.2 | **apk**（系统安装；Release 分发；platforms=android） | `idmplus-18.2-CN.apk` |
| ~~MT管理器~~ | `mtmanager` | 2.14.5 | **apk**（系统安装；platforms=android）**⚠️ 已下架**（`delisted: true`——转发专有第三方应用无再分发授权，停止分发；条目与安装包保留在仓库不删除，去标记即可恢复上架） | `packages/mtmanager-2.14.5.apk` |
| AI 聚合网关 | `aigw` | 2.2.0 | **apk**（系统安装；本地 OpenAI 兼容聚合网关；platforms=android） | `packages/aigw-2.2.0.apk` |
| 小浣熊 | `raccoon` | 1.29 | **apk**（系统安装；本地 OpenAI 兼容 API 网关；platforms=android） | `packages/raccoon-1.29.apk` |
| 智谱清言网关 | `zhipu-gw` | 1.5.10 | **apk**（系统安装；智谱清言本地网关；platforms=android） | `packages/zhipu-gw-1.5.10.apk` |
| Docker 虚拟机（QEMU/arm64） | `docker-vm` | 1.1.1 | **apk**（系统安装；独立 VM 应用 applicationId `com.dsplayer.vm`；platforms=android，abis=arm64-v8a）**大体积走 GitHub Release 分发** | `docker-vm-1.1.1.apk`（[Release](https://github.com/hjdhnx/dsplayer-plugin/releases/download/docker-vm-1.1.1/docker-vm-1.1.1.apk)） |
| J2ME Loader | `j2me-loader` | 1.9.0 | **apk**（系统安装；J2ME（Java ME）模拟器，JAR/JAD 小游戏运行器，上游 nikita36078/J2ME-Loader Apache-2.0 允许再分发；platforms=android，abis=全四 ABI） | `packages/j2me-loader-1.9.0.apk` |
| FCEmu NES 模拟器 | `nostalgia-nes` | 1.5.1 | **apk**（系统安装；FC/NES 红白机模拟器，上游 huzongyao/NostalgiaLite v1.5.1 的 appnes（仓库开源、未声明 LICENSE，存档分发版权归上游）；platforms=android，abis=arm64-v8a+armeabi-v7a+x86） | `packages/nostalgia-nes-1.5.1.apk` |
| NES.emu 汉化版 | `nesemu-cn` | 1.5.56 | **apk**（系统安装；Imagine 引擎高精度 FC/NES 模拟器中文汉化版，汉化源头已失传、存档收录（原作 Robert Broglia/plusalpha 商业软件，版权归原作，个人学习用途）；platforms=android，abis=全四 ABI） | `packages/nesemu-cn-1.5.56.apk` |
| JL-Mod（J2ME 3D 增强版） | `jl-mod` | 0.87.1 | **apk**（系统安装；J2ME Loader 活跃增强分支，M3G/JSR-184 3D 游戏渲染，包名与原版不同可共存，上游 woesss/JL-Mod Apache-2.0，取 continuous 2026-04-11 构建 universal 包；platforms=android，abis=全四 ABI） | `packages/jl-mod-0.87.1-universal.apk` |
| Lemuroid 全平台模拟器 | `lemuroid` | 1.17.0 | **apk**（系统安装；Libretro 全能模拟器前端，FC/SFC/GBA/NDS/PSP/PS1 等数十平台，自带 Android TV 形态，上游 Swordfish90/Lemuroid GPL-3.0 允许再分发；platforms=android，abis=全四 ABI） | `packages/lemuroid-1.17.0.apk` |
| Shizuku（免 Root 特权代理） | `shizuku` | 13.6.0.r1086.2650830c | **apk**（系统安装；免 Root 的 ADB 特权代理，把 shell(UID 2000) 级系统 API 授权给其它应用，是「遥测清理」等系统包管理类工具的前置依赖；上游 RikkaApps/Shizuku Apache-2.0 允许再分发；minSdk 24；platforms=android，abis=全四 ABI） | `packages/shizuku-13.6.0.apk` |
| 遥测清理（TelemetryCleaner） | `telemetrycleaner` | 1.6 | **apk**（系统安装；检测并卸载国行固件预置的运营商遥测/自注册组件，14 个包名清单覆盖小米/OPPO/一加/realme/vivo/华为/荣耀/魅族/红魔，支持多空间权限查看与批量卸载恢复、周期自动清理；上游 Eynnzerr/TelemetryCleaner MIT 允许再分发；**核心能力依赖 Shizuku 或 Root，未装只能浏览清单**；minSdk 29；platforms=android，abis=全四 ABI） | `packages/telemetrycleaner-1.6.apk` |
| iDroid（Android 上跑 iOS） | `idroid` | 0.10 | **apk**（系统安装；独立应用，GPL-3.0 允许再分发；无需 Root/无 CPU 模拟，内置 ikernel 原生运行未修改 iOS；启动后从 Apple 服务器下载 iOS 固件；GPU 不受支持时引导页可选 CPU 渲染；platforms=android，abis=arm64-v8a，minSdk 26） | `packages/idroid-0.10.apk` |
| DSH Go（DeepSeek Harness 客户端） | `dsh-go` | 2.1.0 | **apk**（系统安装；独立应用，AGPL-3.0 允许再分发；手机本机运行 DSH + 远程遥控电脑 + Agent Hive 多 Agent 协同；platforms=android，abis=arm64-v8a，minSdk 26）**大体积走 GitHub Release 分发** | `dsh-go-2.1.0-arm64.apk`（[Release](https://github.com/hjdhnx/dsplayer-plugin/releases/download/dsh-go-2.1.0/dsh-go-2.1.0-arm64.apk)） |
| 两仪 TWIN（Android 分身手机） | `twoyi` | 0.7.5-11131322 | **apk**（系统安装；官网直链下载不搬运本仓；Android 虚拟分身手机 + AI 分身代理（自备模型 API Key）；公测版；platforms=android，abis=arm64-v8a，minSdk 27） | `twoyi_0.7.5-11131322.apk`（[官网直链](https://dl.twoyi.ai/twoyi_0.7.5-11131322.apk)） |

### 引擎类条目版本要点

| 条目 | 当前版本 | 要点 |
|---|---|---|
| `mediaProxy` / `mediaProxy-win` | 1.2.5 / 1.0.2 | Android 1.2.5 源自 [`drpy-plugin@c735ea4`](https://github.com/hjdhnx/drpy-plugin/commit/c735ea4)，改用 Android 系统 DNS，修复外部 Go 解析回源域名失败；地址与 HTTPS 校验保持不变，1.2.4 原包留作回滚。Windows 1.0.2 保持不变（[`drpy-plugin@fa4a290`](https://github.com/hjdhnx/drpy-plugin/commit/fa4a290)）。新版 DsPlayer 用受管本机会话加速网盘普通文件，旧版仍沿用原服务地址和启动参数。Windows 已装 1.2.1 合包的用户不做自动迁移。 |
| `php` | 1.3.2 | 1.3.2 t4_demo BaseSpider 代理统一：`getProxyUrl()` 拿本源代理基址（php -S 通道 run() 自感知自身脚本 `?do=proxy&` 端点；drpyS 桥通道接服务层 env 注入）+ `localProxy($params)` 钩子与 `do=proxy` 分发（五元组契约直出，空图透明 GIF 兜底）——php 源代理写法与其他引擎统一，配套壳内《源本地代理指南》。已装旧版：服务页「示例」重释放 t4_demo 壳文件后重启 T4-PHP 服务生效（自带 lib/spider.php 改过的不覆盖）。drpyS 侧配套改动在 drpy-node 仓（_bridge.php env 注入 + php.js methodMapping） |
| `python` | 1.0.2 | CPython 3.12.15（musl）独立进程运行时，对齐 nodejs/php 服务形态。插件卡专属「依赖管理」（pip 装卸/刷新/搜索/二次确认）+「爬虫一键装」九件套。**1.0.2 鸿蒙 4.2 兼容两连修**：TMPDIR/HOME 注入插件内可写目录（部分 ROM 无 HOME 无 /tmp，pip 报 No usable temporary directory）；musl 平台探测 spawn 失败防御（部分 ROM fork/exec 受限报 /lib/ld-musl ENOENT 整包失败，现回落伪造标签照常装 musllinux wheel）。1.0.1 pip 平台标签修复（musllinux wheel 识别，lxml/pycryptodome 等 C 扩展免编译直装）。内置 DNS shim + CA + py.sh wrapper。需 DsPlayer 0.8.5+。fastapi 不可用（pydantic-core 无 musl wheel），Flask/标准库可用 |
| `mpv` | 1.0.7 | 1.0.7 libmpv 升 mpv 0.42.0 + libplacebo 7.387.0（FFmpeg 9.0.3 不变，开源仓 build-20261226-bccefd9）：mpv 0.42 起 tls-verify 默认行为变化，本体已适配保持现有播放行为；PGS/bv2C/DASH 能力不变。so 改为插件构建期下载钉版（不再入库）。建议搭配本体 1.4.3+。1.0.5 换 2026-11-19 libmpv 构建（开源仓 build-20261119-bc71e09）：补 PGS 图形字幕解码（蓝光原盘 hdmv_pgs_subtitle 字幕轨此前 MPV 下不出字，Exo 正常）；bv2C/DASH 既有能力不变，libmpv 导出符号面未动，双 ABI 同构建（x86_64 一并脱离 20260824 旧包）；小米真机 mpv 内核起播回归通过；1.0.4 修 bytevc2 私有 codec id 双雷（0x21002 撞官方 VNULL 连续枚举值；desc 表按 id 升序 bsearch 下表尾插小值 id 必失配）——定稿 0x21004（ANULL 后空位）+ desc 表尾插入，真机 mpv 内核 Selected decoder: bytevc2 全片播放验证；1.0.3 libmpv 重编接入 ByteVC2 软解（B 站 bv2C 私有编码，bv2C 封装与 hvc1 壳伪装均可识别，mpv 内核直接软解播放；仅 arm64，随带 libbyteVC2dec.so 由 linker 按 DT_NEEDED 递归加载）；1.0.2 libmpv 重编入 DASH（MPD）demuxer（上游缺 libxml2 致 `ff_dash_demuxer` 未编入）；内核 1.2.5 → 1.2.6 |
| `mpv-arm32` | 1.0.1 | 1.0.1 同步升 libmpv mpv 0.42.0（v7a 构建 build-20261226-bccefd9，与 64 位包同源同版本；仍以 1.0.7 包为模板重建，v7a helper/event_loop 不变）。建议搭配本体 1.4.3+。首发（arm32 架构补位包，版本独立线，ARM32-KERNEL-PLUGINS-PLAN）：市场包模板重建零 gradle（照 qjs-arm32 先例），三件套 so **单源**取 media_kit_libs_android_video 钉定的 bggRGjQaUbCoE libmpv-android-video-build `20260824` v7a jar（jar md5 7748691a… 与 gradle 钉定值一致；mpv v0.41.0，与 64 位包 helper/event_loop 同源同字节对账过）。⚠️ fork bytevc2 版 v7a 不可用（NEEDED 硬链 32 位缺失的 libbyteVC2dec.so，dlopen 即败）——本包无 DASH（MPD 回落 Exo）/无 bv2C（32 位本就无该解码库）。宿主侧配套（2026-11-19）：mpv ABI 矩阵开放 v7a（MpvPluginId.supportedAbis 三架构）。需 DsPlayer 1.1.10+。64 位设备请用 `mpv` |
| `mpv-win` | 1.1.0 | 1.1.0 libmpv-2.dll 升 mpv 0.42.0 + FFmpeg n9.0.3 + libplacebo 7.387.0（fork mpv-winbuild-cmake 分支 dsplayer/mpv-0.42 CI 构建，Release libmpv-0.42.0-20261227；打包脚本构建期下载钉版并校验 sha256）。建议搭配本体 1.4.3+。首发（PC 拆包 P2）：Windows MPV 内核市场化——0.9.5 起 release 本体不含 libmpv-2.dll（空壳 override 剔分发 + /DELAYLOAD 延迟加载），装本插件后可在内核面板选 MPV；dll 与历史内置同源（fork mpv-winbuild-cmake 20260607） |
| `py` | 1.2.6 | 1.2.6 新增 BaseSpider.webview_fetch（宿主 WebView 过盾取页：自动盾静默过、交互盾弹手动页续跑，py 源 self.webview_fetch 直接调用）+ 同步爬虫 sdcard 映射与删除保护（fs_guard）。1.2.1 性能重构（「源忙」根除）：①读方法（home/homeVod/category/search/detail）绕实例锁并发执行——切分类新请求立即执行不再等旧请求，旧架构「源忙：上一个请求还在执行」瘫痪路径物理消除；②热路径零锁化（对标 FongMi 直通设计）：每调用 INFO 全参日志/实例键 Path.resolve+sha256 重算/全局管理锁×3/O(n) LRU 遍历全部消除，LRU 改 last_used 时间戳驱动；③写敏感方法（play/proxy/action/init）保持锁串行、等待 10s→3s。需 DsPlayer 本体 303e96f8+（源检测 py 桶并发 8 配套）。1.1.6 T3 桩代理地址跨源污染根修——_PYUTIL_PROXY 模块级全局此前仅在源创建时写一次，任何一次空 proxyUrl 的源创建（网关未就绪窗口）清空全局、污染此后所有源的 getProxyUrl()；改为实例携带 proxy_url + 每次调用前刷新（实例锁串行）。1.1.5 localProxy 大载荷槽文件直传根修。1.1.4 编程调试 execCode 通道。1.1.3 恢复插件存储读权限。1.1.2 并发与自愈（占锁 10s 快速报忙/实例创建移出全局锁）。1.1.1 修 BaseSpider 构造期崩溃。1.1.0 大响应 callBigFile 通道 + 抗杀保活开关 |同源长任务占锁时后续调用 10s 快速报忙（不再 30s 长队堆积）；源实例创建移出全局锁（新源首次加载不堵其他源）；修复 unloadSource 逐出通道自设计起静默空转；配套本体 v0.7.2+ debug（超时自动换实例 + 分发池 8 线程）后一个源失控不拖累其他源、失控源超时后秒级自愈。1.1.1 修 BaseSpider 构造期崩溃——`__init__` 不再调用可被子类重写的 `self.log`（改模块级 `_log` 直调）：源重写 log 且在 `super().__init__()` 之后才赋值其引用的属性时（hipy 源「资源管理」实锤 AttributeError），构造中断实例残废；T3 官方基类构造期不调 log，兼容性对齐，上游 drpy-node 已同步修。1.1.0 大响应 callBigFile 通道（AIDL 追加新方法，engine 1.1.0）+ 抗杀保活开关（插件页 py 卡片，BIND_IMPORTANT，默认关） |
| `py-arm32` | 1.1.1 | 1.1.1 同步 64 位线 1.2.6（BaseSpider.webview_fetch + fs_guard）。首发（arm32 架构补位包，版本独立线，PY-PLUGIN-DESIGN §3.1.1）：Chaquopy 17.0.0 + **Python 3.11.14**（3.12+ 无 32 位 target）构建，abiFilters=armeabi-v7a；预装依赖与 64 位线一致（lxml 5.3.0 / pycryptodome 3.21.0 等 cp311 Android wheel）。宿主侧配套（master 2026-11-18 cbf76e5）：py 插件 ABI 矩阵开放 v7a + pyc magic 3.11/3.12 双认；旧宿主可装可用（明文 .py 源），pyc 保护源需新宿主。64 位设备请用 `py` |
| `python-win` | 1.2.4 | 1.2.4 引擎同步 BaseSpider.webview_fetch（宿主 WebView 过盾取页，py 源 self.webview_fetch）+ 去掉旧版 base/spider 字节码缓存。1.2.3 只更新爬虫 worker、引擎和包元数据，内置 CPython 与预装依赖不变。模拟 `/sdcard` 及删除保护需搭配支持该能力的 Windows 本体；现有 v1.3.9 仍可运行普通源。1.2.1 引擎同步移动端 1.2.1 性能重构——读方法绕实例锁并发 + 热路径零锁化；PC 独有优化：worker 源文件三次 stat 探测改 dict 缓存、每请求 stdout 日志静音、Dart 端 HTTP keep-alive 连接复用（此前每调用新建 TCP）。1.1.2 引擎同步 1.1.6——T3 桩代理地址跨源污染根修。1.1.1 引擎同步 1.1.5（localProxy 槽文件直传根修）+ worker /ping 新增 engine_md5 引擎指纹（DsPlayer 收养扫描版本检查：插件升级后残留旧 worker 不再被收养复用）。1.1.0 新增 PC 端 py 源本地执行 worker（`bin/py_worker_server.py` 常驻 127.0.0.1，端口 57591~57610 探测递补）：复用移动端 Chaquopy 插件同款引擎 manager.py（构建期从 plugin_python 拷入，md5 对账），init 后带缓存（实例 LRU），DsPlayer 0.9.6+ PC 端 py-online/py-local 源直连可用；协议与移动端 AIDL envelope 完全一致；POST body 支持 chunked 解码。v1.0.0 首发：embeddable 3.12.10 + 爬虫九件套 + SSL 证书桥 |
| `ijk-arm32` | 1.2.0 | 1.2.0 与主线同步：ex_so 13.2.1→15.0.0（FFmpeg n4.3→n6.1.7 + OpenSSL 3.5.10），v7a 三 so 取 15.0.0 官方 AAR。建议搭配本体 1.4.3+。1.1.2 与主线同步修复无缝换集预载实例默认字幕未关闭，避免换集后与外挂双显（仍支持手动选轨）。1.1.0 与主线同版本（32 位补位线首次对齐）：含无缝换集（备用 IjkMediaPlayer + 备用 Surface 静音预热首帧后 commit 对调，需本体 1.2.2+；旧宿主自动降级）；与 1.0.6 起全部能力同承主线。首版（1.0.0）：gradle abi flavor 真构建（versionCode 共享线），v7a 三 so 取 gsyvideoplayer-ex_so 13.2.1 官方 AAR 自带 armeabi-v7a（无 bv2C 软解）。宿主侧配套（2026-11-19）：ijk ABI 矩阵开放 v7a（IjkPluginId.supportedAbis 双架构）。需 DsPlayer 1.1.10+。64 位设备请用 `ijk` |
| `qjs` | 1.0.7 | 1.0.7 so 升级（qjs_ultra CI build-20261202-b56f358）：**cheerio.load() 返回的 $ 补齐 .text()（R21）**——此前 `body&&Text` 特判在原生层抛 not a function，只能靠 drpy3 的 JS 兜底绕行；现走原生实现（默认模板的 tab_text/list_text 全是 body&&Text，CMS 源选集名直接受益）。ABI 零变化（67 导出逐条对齐，覆盖升级即得）。含 1.0.6 全部修复（timer 回调互锁 / cheerio 链式 UAF）。此前 1.0.6 so 升级（qjs_ultra build-20261030-0eac497）：①**定时器回调与前台等待互锁**——setTimeout/setInterval 回调可 settle await 链（async 源挂定时器等待不再永不返回，drpy3 异步源实锤）；②**cheerio 临时链式对象 UAF 修复**（`$(..).find(..).attr()` 即用即弃链式写法随机崩溃/脏值）。此前 1.0.5 so 升级（qjs_ultra build-20261001-975e55b）：**qjs_update_stack_top 根治 isolate 线程迁移假 stack overflow**——Dart isolate 迁移 OS 线程后栈基线失配，512MB 许可仍随机假爆（dr3 引擎 worker 化真机实锤，md5 级浅调用即触发；dr2 的 64MB 时代偶发假爆栈为同根因弱形态）。宿主每入口刷新基线（QuickjsEngine 执行链汇聚点），新增 1 导出（ABI 兼容旧宿主，exports.txt 已登记）。需 DsPlayer 0.7.6+（drpy3 引擎 worker 化版本）配合。此前 1.0.4 so 升级（qjs_ultra build-20260930-b221bd5）：**根修源码模式模块装载的随机假语法错误**——quickjs 契约要求 JS_Eval 输入以 NUL 结尾，此前缺终结符导致 lexer 读穿缓冲区把相邻堆字节当源码解析（dr3 源装载高频报 SyntaxError 的根因，DSPlayer 侧对照实验 15/30→0/30）。ABI 与 1.0.3 一致（66 导出闸门校验），旧本体兼容。此前 1.0.3 so 升级（cheerio 补齐 :gt/:lt 切片，选择器伪类 + 链式方法，外部贡献合入），drpy2/drpy3 源 HTML 解析选择器更全。ABI 与 1.0.2 一致（66 导出闸门校验），旧本体兼容。此前 1.0.2 drpy3 源运行时并入本插件（fjs 退役下架）+ 原生 WebAssembly（wasm3）+ 墙钟超时中断/结构化错误/值转换护栏；1.0.1 根治跨 isolate SIGABRT（回调 per-context 注册） |
| `qjs-win` | 1.0.7 | 1.0.7 dll 重编（qjs_ultra CI build-20261202-b56f358，MinGW x64）：**cheerio.load() 的 $ 补齐 .text()（R21）**——Windows 桌面遇到 `body&&Text` 此前一律走 drpy3 JS 兜底，现走原生。**同时补齐 16 个此前缺失的导出符号**（Promise 状态机 qjs_get_promise_state/result/settle_pending、BigInt、Date、qjs_request_interrupt/clear_interrupt、qjs_update_stack_top 栈基线刷新等）——Windows 端 dll 此前停在 10-23 旧引擎，长期跑在缺这些能力的版本上。ABI 67 导出逐条校验通过。此前 1.0.6 Windows dll WebAssembly 根修（qjs_ultra build-20261010-e2cfa2d，dll md5 5122b545）：MinGW PE 无 ELF mergeable .rodata，gcc LTO 常量传播把 wasm3 错误码物化成新字符串副本（与 m3_core.c 初始化字面量地址不同），指针同一性比较恒 false → LinkLibC 的 lookup-failure 抑制失效，WebAssembly.Instance 构造即抛 function lookup failed（最小 wasm 模块也炸；PC 央视频等 emscripten wasm 解密源全灭，Android ELF 同源码正常）。修复 = MinGW 构建下 wasm3 退出 LTO（Android 路径零影响），qjs_ultra CI 补 wasm 用例防假阳性。另累计三轮从未发过 Windows 包的 so 修复：1.0.3 cheerio 补齐（:gt/:lt 等）、1.0.4 模块装载 NUL 终结符（源码模式随机假语法错误）、1.0.5 qjs_update_stack_top（isolate 线程迁移假爆栈）。此前 1.0.0 首发（PC 拆包 P1）：Windows 引擎 dll 市场化——0.9.5 起 release 本体不再内置 quickjs_bridge.dll（CMake 改 Debug-only），dr2/dr3/cat 源与编程调试 js 通道按需安装本插件（native-lib 消费模式，落 plugins/qjs-win/bin/）。dll 与本体 vendored 逐字节一致（qjs_ultra 同源） |
| `qjs-arm32` | 1.0.7 | 1.0.7 首次与主线同版本号（此前 1.0.0 为独立线首版）：so 取 qjs_ultra CI build-20261202-b56f358 的 armeabi-v7a 产物，与 64 位包同源同功能——补齐 cheerio.load() 的 .text()（R21）+ 1.0.6 线的 timer 回调互锁 / cheerio 链式 UAF 修复；ABI 67 导出逐条对齐，包内只含 v7a so。此前 1.0.0 首发（arm32 架构补位包，MARKET-ABI-ADAPT-DESIGN §七）：so 取 qjs_ultra CI build-20261010-e2cfa2d 的 armeabi-v7a 产物（sha256 67e520f2…，含 qjs 1.0.5 的 qjs_update_stack_top 与随后的后台泵栈基线刷新）。宿主侧配套（DsPlayer 0.9.10 重发版 build 93+）：qjs 值编组的 NaN-boxing 位宽兼容（32 位下 JSValue 压成单 uint64：int/bool 取低 32 位、float64 走 C API 还原、exception 槽位按位宽分支）+ so 提取按宿主进程 ABI。64 位设备请用 `qjs` |
| `bundle` | 1.1.0 | **⚠️ 已下架**（`delisted: true`，包内子插件版本落后单包，详见上方条目表与 `delistedNote`）。最后版本要点：移除 fjs 子插件（drpy3 并入 qjs 1.0.2），全家桶现为 MPV/Python/QJS/Agent 四插件；此前 1.0.9 agent 1.0.0→1.1.0（NextChat v2.15.8 + injectCompat） |
| `ijk` | 1.2.0 | 1.2.0 ex_so 13.2.1→15.0.0（FFmpeg n4.3→n6.1.7 + OpenSSL 3.5.10）；arm64 三件套换为自编 bytevc2 版（插件构建期从 hjdhnx/ijkplayer Release 下载校验，不再入库）——整套替换，勿与旧版 so 混装。建议搭配本体 1.4.3+。原 1.1.2 双 ABI 包经 `ijk-legacy` / `ijk-arm32-legacy` 下架条目保留，仅作回滚备用。1.1.2 修复无缝换集预载实例默认字幕未关闭1.1.0 无缝换集（2026-11-23）——IKernelBridge 接口增 prepareNext/commitPrepared/releasePrepared（只增不改）：备用 IjkMediaPlayer + 备用 Surface 静音预热首帧后暂停，commit 与主实例对调，刷剧上下滑换集不再重建解码器（无黑窗/无转圈）。兼容：旧宿主不调新方法零影响；旧插件无新方法时新宿主反射探测自动降级。无缝能力需本体 1.2.2+。1.0.0 首版（DexClassLoader 桥接，CarGuo 修正版 ijkplayer，HTTPS/16K page size）真机播放/切集/连播/三内核切换全通；1.0.1 修 UA 透传——IJK n4.3 的 headers 字典不生效到 HTTP 请求头（部分 CDN/防盗链源拒默认 UA 报 400），UA 改走 user_agent 协议级 option 直达；1.0.2 桥 options 透传 FORMAT 类 setOption + protocol_whitelist 注入放行 rtmp/rtmps/rtsp/srt（rtmp 直播频道此前 Protocol not on whitelist 黑屏）；1.0.3 双修——①硬解恒软解根修：mediacodec-default_name 判定链首项显式设置 + mediacodec 系 PLAYER/CODEC 双字典写（720p 软解 CPU 102%→64% 真机实测）；②工程 jniLibs 自编 bytevc2 版 libijkffmpeg.so 覆盖 AAR 同名（pickFirst）+ libbyteVC2dec 0.9.7.1 随包，openssl 静态内嵌直连原始链接，真机播 bv2C 测试片出帧正常（VideoCodec: avcodec, bytevc2）；1.0.4 新增解码器实况上报——桥在 prepared 与首帧解码时点读 IjkMediaInfo 发 decoder 事件，宿主三点面板「解码方式」显示硬解/软解实况（三内核对齐，需配合新宿主包）；1.0.5 修 1.0.4 硬解实况误显示（mVideoDecoder 硬解值 "MediaCodec" 大小写判等归一 + 首帧渲染时点复核，宿主侧同步修复）。**必须 APK 直装**（files zip 导入会丢 dex 致本体探测失效） |
| `fs` / `fs-arm32` | 1.0.4 | 升级 FSPlayer 1.2.0-beta-1（上游 1.2.0 代码在分支 `1.2.0`，`main` 仍停 1.1.5；tag 名带 `-beta-1`）：上游 #116 seek 复用缓冲——seek 目标落在已缓冲 packet 范围内时直接裁队列复用，不再 `avformat_seek_file` + 清空重读，缓冲内拖动更快（`seek-in-buffer` 默认开）。arm64 `libfsplayer.so` 基于 fork `hjdhnx/fsplayer` 合并提交 `d585fec2` 重编（FFmpeg 静态库与 1.1.5 构建同源未重编，bv2C 软解保留；验收 NEEDED libbyteVC2dec、20 个 byteVC2dec_* 符号、导出符号较 1.1.5 仅增 #116 两新函数）；arm32 用官方 v7a so 同步获得 #116，无 bv2C。AAR Java 类清单 71 类与 1.1.5 零增减，宿主协议不变，Surface 握手宿主要求维持 1.3.7+。1.0.3 Surface 尺寸握手修复纯色画面；旧 1.0.3 双包原路径保留作回滚（`packages/fs-1.0.3.apk` / `packages/fs-arm32-1.0.3.apk`）。 |
| `ffmpeg` | 1.0.2 | 1.0.2 修复软解画面纯色闪烁（Flutter SurfaceProducer 尺寸协商，需搭配最新本体）；1.0.1 补载 NDK C++ 运行时 libc++_shared.so（真机实锤：FongMi 编的 libavcodec 等动态依赖它，缺失时 dlopen 直接失败）；1.0.0 首版——FongMi/media fork（release-1.11.0-fongmi）编出的 decoder_ffmpeg so 载体：音频软解（AC3/EAC3/DTS 全家/TrueHD/Atmos 等）+ 视频软解（H.264/H.265/AV1/VP9/MPEG-4/AVS2/AVS3，Dolby Vision 基础层映射），为 Exo 内核补第三层解码兜底（硬解不支持自动回落，硬解可用时零开销）。**需本体 v0.6.2+**（media3 切 fork 版 + FfmpegDecoderLoader 加载链），**必须 APK 直装** |
| `bytevc2` | 1.0.0 | 1.0.0 首版——B 站 ByteVC2（bv2C 私有 HEVC 变种）视频软解载体：bv2C 封装嗅探 Extractor（ftyp+前 1MB 含 bv2C）+ ByteVc2RenderersFactory（软解 renderer 插 MediaCodec 前，GL YUV 出帧）+ libbyteVC2dec 0.9.7.1（字节系私有解码库，**非开源，分发风险自负**）。MediaCodec 不识别该编码，装后播 B 站 bv2C 直链自动软解兜底，其余内容零影响。1.0.1 整合上游 Java 层双修复（fork 源码随**宿主包**生效，本包为配套版本元数据、so 经真机定责维持原版——同宿主同场景新 so 黑屏/旧 so 出帧变量隔离，后续上游重出 so 须先过同款定责）：①快速切集/切清晰度崩溃根修（decode/flush/release 串行化 + flush 后等关键帧重建参考基线，mc_dec reference index abort）；②画面缩小居中四周黑边根修（GL viewport 改用 EGL surface 实际尺寸）。**仅 arm64**；**必须 APK 直装**（so 载体与 ffmpeg 同形态，宿主 ByteVc2DecoderLoader 跨包 System.load） |

各包完整变更说明见 `market.json` 条目的 `changelog` 字段（DsPlayer 详情弹层直接展示）。

图标在 `icons/`（与条目 `icon` 字段对应；fjs.png 已随条目下架弃用，保留留档）。`iptv.png` 为已弃用的旧版图标（被 `iptv2.png` 取代，保留留档）。

弹幕 API 服务配套用法：服务启动后，DsPlayer 设置 → 播放器 → 弹幕接口 填 `http://127.0.0.1:9321`，播放无自带弹幕的影片即自动按标题匹配（兼容弹弹play 协议）。

Edge 朗读 TTS 服务配套用法：服务启动后，DsPlayer 阅读 → 设置 → 朗读引擎切「网络」导入音色包，URL 填 `http://127.0.0.1:38080/api/text-to-speech?voice=zh-CN-XiaoxiaoNeural&rate=0&volume=100&pitch=0&text={{speakText}}`（voice 可换 `/api/voices` 列表内任意音色；网络朗读引擎随新版本体提供）。

## 条目形态（type）与安装语义

| type | 包体 | 安装动作 | 典型条目 |
|---|---|---|---|
| `import` | zip / apk | 应用内静默导入（组件落应用内目录） | 引擎/运行时类 |
| `apk` | apk | 跳系统安装器直装 | py、bundle、ijk、ffmpeg、bytevc2、idmplus、mtmanager |
| `live` | JSON（`{"lives":[{name,url,ua,epg}]}`） | 写入直播配置并启用，切直播页生效；**订阅制**（内容指向外部地址时随源自动更新） | iptv-ccsh |
| `server` | zip（根部须有 `server.json` manifest：`serviceName/workDir/entry/port/healthType/desc`；**包内产物必须落在 workDir 同名目录下**——安装器解压根 = server/node/，ra-tts 0.1.0 曾平铺根部致「工作目录不存在」） | 解压到 `sdcard/dsplayer/server/node/`（覆盖式，数据目录保留）+ **自动创建服务配置**（nodejs 运行时启动；服务 id 约定 `svc-mkt-<条目id>`，已存在跳过） | lx-sync、danmu-api、ra-tts、pan-driver |
| `source` | zip（根部可选 `source.json` manifest：`{"dirs":["dr3","js"]}` 目录白名单缺省全解压；`{"target":"dsplayer"}` = 包内路径即 dsplayer 目录树整体解压，`spider/`、`server/` 等可共存） | 缺省解压到 `sdcard/dsplayer/spider/`（顶层目录与本地源扫描目录 `dr2`/`dr3`/`hipy`/`js` 同名直落位）；target=dsplayer 按包内路径落 `sdcard/dsplayer/` 树。覆盖式不影响包外文件；进对应本地源页自动扫描入库；已装态存 App 安装记录（更新 = 市场版本对比后重装）。**zip 文件名必须 UTF-8 编码**（7-Zip 默认按本地代码页打包中文名会乱码，用 Python zipfile/UTF-8 工具打包） | demo-sources |

`server` 包要求设备已装 `nodejs` 运行时插件；manifest 字段由 DsPlayer 市场安装器消费（见 DsPlayer 仓库 `MarketManager.installServerPackage`）。

大体积 APK（50MB 量级及以上）可不进 `packages/`，改发 GitHub Release 分发：tag 约定 `<id>-<version>`（升版本发新 tag，同名资产不覆盖——代理 CDN 缓存纪律同 packages/），asset 文件名避开 `+`/中文等需 URL 编码字符，条目 `url` 写**绝对直链**——客户端 `resolveMarketUrl` 对 `https://` 原样直通、`applyGithubProxy` 对 github.com 域自动套加速代理。首个样例 `idmplus`。

## 使用

DsPlayer → 插件中心 → 市场 → 添加市场，填入本仓库索引直链：

```
https://raw.githubusercontent.com/hjdhnx/dsplayer-plugin/main/market.json
```

### 镜像与加速

GitHub 直连不畅时，任选其一（DsPlayer 内「管理市场 → GitHub 加速代理」已内置前两个，无需手动拼地址）：

- jsDelivr CDN：`https://cdn.jsdelivr.net/gh/hjdhnx/dsplayer-plugin@main/market.json`
  - ⚠️ jsDelivr 对分支引用有 CDN 缓存（索引推送后可能滞后数小时）。索引更新后可主动刷新缓存：
    `https://purge.jsdelivr.net/gh/hjdhnx/dsplayer-plugin@main/market.json`（浏览器访问一次即可）
- gh-proxy 类前缀代理（实测推荐序，2026-09-17）：
  1. `https://gh-proxy.com/` —— 最快最稳，DsPlayer 内置默认
  2. `https://gh-proxy.playdreamer.cn/` —— 稳定
  3. `https://github.catvod.com/` —— 偶发 502/截断，备选
- 用法：前缀 + 完整原始 URL，如 `https://gh-proxy.com/https://raw.githubusercontent.com/hjdhnx/dsplayer-plugin/main/market.json`

## 索引格式

见 `market.json` 与 DsPlayer 仓库 `docs/plugin/PLUGIN-MARKET-DESIGN.md` §二：

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | ✓ | 条目唯一身份：binary/runtime 插件 = 包内 plugin.json 的 `name`；内置引擎 = `mpv/py/qjs/agent`；应用类自定（iptv-ccsh/lx-sync/danmu-api/demo-sources） |
| `name` / `version` / `url` | ✓ | 展示名 / 语义化版本 / 包地址（绝对直链或相对本索引的路径） |
| `type` | ✓ | `import` / `apk` / `live` / `server`（语义见上表） |
| `category` | | `env`（默认）/ `app`；未声明归 env。**旧版兼容：两值永不变** |
| `subCategory` | | 仅 `category=app` 生效（2026-12-18 应用拆「资源/应用」）：`resource`=资源（服务/源码/资源包等与 DsPlayer 强相关）；`app`=应用（独立第三方 APK）。缺省/非法回落 `app`；env 不声明 |
| `icon` | | 图标地址（绝对 URL 或相对本索引的路径），未声明回落首字母占位 |
| `size` / `author` / `desc` / `tags` / `changelog` | | 展示元数据 |
| `md5` | | 包校验和（32 位 hex）；**声明即强制校验**，不符拒装防篡改。官方仓全量声明，本地包可用 `md5sum packages/<包名>` 复核 |
| `minApp` | | 可选；要求的最低 DsPlayer 版本，不满足时安装按钮置灰 |
| `pkg` | | 可选；**type=apk 专属**——应用包名。声明后客户端走通用包探测判定已安装（第三方插件零壳子改动接入的关键：不在 DsPlayer 内置插件注册表的 apk 条目必须声明，否则市场 UI 恒判「未安装」） |
| `abis` | | 可选；二进制形态条目的 CPU 架构声明（词表 `arm64-v8a`/`armeabi-v7a`/`x86_64`/`x86`，多值允许）。**缺省（未声明）= `["arm64-v8a"]`**（历史存量语义）；显式 `[]` = 不限（纯资源形态）。客户端按宿主进程 ABI 判定：不匹配条目默认隐藏 + 安装拦截（MARKET-ABI-ADAPT-DESIGN） |
| `delisted` / `delistedNote` | | 可选；**下架标记**（2026-10-17）：`delisted: true` 表示条目已下架——**条目与包必须保留在仓库不删**（已装用户的本地记录/徽标匹配不受影响，去标记即可恢复上架）；客户端市场**列表/统计/更新检查一律排除**。`delistedNote` = 下架备注（理由/替代建议，仅记录，条目不在市场 UI 展示） |

## 发布约定（2026-09-20 起执行）

0. **发版闸门**：commit 前先跑 `python check_market.py`，九项全 PASS 才允许发布（退出码非零=拒绝；含 icon 文件存在项）；红项即待修清单。
1. **同名包绝不重传**：内容有任何变化一律升版本号并换新文件名（如 `lx-sync-2.1.2.zip`），代理/CDN 层对同名文件的缓存会导致客户端「md5 校验不符」假失败（lx-sync 实锤）。旧版本包删除（git 历史留档）。
2. `md5` / `size` / `version` / `changelog` 与包严格同步；顶层 `updatedAt` 每次发布刷新。
3. `server` 条目包内 `server.json` 为安装指令，DsPlayer 安装时跳过落盘；`live` 条目包体即数据。
4. 图标换图时**换文件名**（如 `iptv.png`→`iptv2.png`），客户端图片磁盘缓存按 URL 键控。

## 自建市场

任意能放静态文件的地址（GitHub 仓库 / 对象存储 / 本地 sdcard）都可作市场：一份索引 JSON + 包文件即可。第三方条目的 `id` 须与包内 `plugin.json` 身份一致（`live`/`server` 条目除外：`live` 无插件身份，`server` 以 manifest 建服务），否则已装判定不闭环。

## 做一个 DsPlayer 插件（作者入口）

**零门槛路径：拿 [DsPlayer 主仓的 `docs/plugin-build.md`](https://github.com/hjdhnx/DsPlayerOpen/blob/main/docs/plugin-build.md) 整份丢给任意 AI**，填上你的项目地址即可——那是与当前代码逐项核对过的提示词模板，覆盖：八种形态判定、每种形态的包结构与 manifest 真实 schema（含 2026-11-16 起的 format:2 双字段清单）、编译与打包纪律（Python zipfile 固定时间戳）、市场条目与上架流程、真机验证清单。

速记（细节以 plugin-build.md 为准）：

1. 判形态：独立二进制服务→binary；解释器→binary-runtime；Node/PHP Web 服务→server；影视/音乐源→source；电视源→live JSON；必须系统安装的→apk；TVBox jar 爬虫引擎→jar（dex 载体 zip）；纯 so/dll→so。
2. 写 manifest：新插件推荐 format:2 双字段（旧字段全保留 + `artifacts`/`provides`/`platforms` 声明，样例 = 本仓 `packages/jar-1.2.0.zip` / `packages/magnet-1.0.2.zip`）；只写旧字段同样可用（永久兼容）。
3. 打包：Python zipfile、固定时间戳（同内容同 md5）、manifest 在 zip 根部、二进制 ELF/PE 魔数真实。
4. 上架：包入 `packages/`（文件名带版本、同名不重传、旧版删除）→ `market.json` 条目（version/size/md5/changelog 同步 + 刷 `updatedAt` + `category`/`subCategory` 按资源或应用归类）→ README 条目表对应分节 → `python check_market.py` 九项全 PASS → 提 PR 或 issue 附包。

