# RR影视 · Agent 记忆（速查）

> 人类权威文档 = `harmony/HANDOFF.md`（鸿蒙，v3）。**先读 `HANDOFF-总览.md`**（一页纸入口：定位/现状/怎么跑/还剩什么）。
> ★**目录布局（2026-11-28 收整，勿再往根堆文件）**：`entry/` 鸿蒙工程根（hvigor 要求固定）｜`harmony/` 鸿蒙文档+工具+构建脚本｜`ios/` iOS 工程｜`docs/`（ios/ harmony/ archive/ brand/ screenshots/）｜`scripts/` 只留跨平台的 `clean.sh`。
> iOS 侧权威 = `ios/HANDOFF.md`。
> 问"某功能做没做"**先查鸿蒙 §7**（§7.0 已实现待验收 / §7.1 已闭环 / §7.2 真待办 / §7.3 已否决），别照旧清单重做。
> 完整技术细节（ArkUI 坑全表、AdFilter 参数、封面链实现）在HANDOFF §5；本文只留最常踩的。

## 0. 定位与快照
- 鸿蒙 NEXT / API 26 影视聚合播放器，ArkTS Stage 模型，QuickJS(type3) + Emby(type4)。
- **技术资产 / 作品集母体，不做上架**。公开物红线：不带内置源 / R18 / 去广告 / 域名清单；对外禁用 TVBox、聚合、爬虫、解析。
- `bundleName = com.rodger.rrvideo`；工程目录 `/Users/Rodger/Desktop/Project/RRVideo`（**不能中文名**，hvigor 报 00306003）。
  代码内 `tvbox_prefs` / `TvBoxConfig` 等标识**有意保留，勿改**。
- 规模 鸿蒙 ~89 个 `.ets` / 3.37 万行，iOS 56 个 `.swift` / 1.67 万行（引用数字前先实测）。
  鸿蒙最新批次 **第五十五批**（2026-11-07，页头/轮播/代理收尾），此后**定格待真机验收**；
  iOS 最新 **第三十一批**（2026-11-28，撤销 WebKit、添加源内联反馈、多仓自动首选/切换；
  见 `.workbuddy/memory/2026-11-28.md` 与 `ios/HANDOFF.md` §5.41–§5.46）。
- **收整后的体积口径**：工程 2.7G = `ios/build` 1.7G（增量缓存，别删）+ `ios/Vendor` 977M（VLCKit，别删）+ 源码文档约 20M。
  日常 `scripts/clean.sh soft`，交接 `deep`（`deep` 也**不会**删 Vendor）。
  ★`ios/build` 里只该有 `dev`（真机）与 `sim`（UITest）两个子目录；出现 `Build/`、`Index.noindex/`
  这种同级残留说明曾经用旧命令 `-derivedDataPath ./build` 构建过，与 dev/sim 重复，可直接删。
- git 远端已迁到 `github.com/Rodgervvv/rrvideo`（私有，2026-11-25 push 时 GitHub 报 moved，
  已 `git remote set-url` 改好），push/pull **必须走代理**（用户 2026-11-13 定稿：直连经常连不上）。
  代理已写入**仓库级 git config**：`http.proxy` / `https.proxy` + `http.version=HTTP/1.1`，
  直接 `git push` 即可，不要再手动加/去环境变量。
  ★**代理端口会变，别信旧值**：记忆里写死过 7897，2026-11-25 实测 7897 已关闭、**7890 才通**。
  连不上先 `nc -z 127.0.0.1 <port>` 试 7890/7897，再 `curl -x http://127.0.0.1:<port> https://github.com`
  确认，最后改 `.git/config` 里那两项。
  2026-11-07 提交 `4c174aa`（37 文件 / +4814 −1190）；2026-11-25 提交 `26c0c9b`
  （iOS 工程首次入库，130 文件 / +10 万行，含 UITests 与交接文档）。
  ★`build-profile.json5` **有意不入库**：仓库 HEAD 版本不含凭据，本机改动会首次写入签名口令
  （`keyPassword`/`storePassword`）+ 绝对路径；`.gitignore` 注释也写明"签名与本地凭据绝不入库"。
  提交时用 `git add -A && git restore --staged build-profile.json5` 排除，它常驻工作区为 ` M`。
- 设备无线调试**端口每次都变**：`hdc list targets` 为空先 `hdc tconn <ip>:<port>`。
- ★★**绝不要用 `socket.connect_ex` / 端口段扫描 / ping / ARP 判 hdc 设备活**（2026-11-07 实测踩坑，
  白白扑空四轮）：无线调试端口**不接受普通 TCP 连接**，扫出 CLOSED、全端口段 0 开放、ping 不通、
  ARP incomplete，**都不代表设备离线**——DevEco 里明明一直连着。
  正确判活只有一条：`hdc list targets` 有设备 → 直接 `hdc -t <target> shell echo HDC_OK` → 通了就 install，
  **不要绕端口探测**；脚本里也不能只按"扫到开放端口"才走安装分支。
- `hdc kill` + `start -r` 会干扰 DevEco 已建立的连接，别在用户 IDE 连着时乱重置；
  `tconn` 回 `Target is connected, repeat operation` 不一定是假阳性，一律以 `list targets` 为准。
- ★`hdc install` 失败时 **exit code 仍是 0**，输出里是 `[Fail][E001005] Device not found or connected`；
  必须按输出内容判成功（成功为 `install bundle successfully`）。USB 连接最省事（无需端口、不受熄屏影响）。

## 1. 构建 / 装机
```bash
cd /Users/Rodger/Desktop/Project/RRVideo
./harmony/scripts/build.sh          # ★2026-11-28 起的一键入口（内部就是下面这条 hvigor 命令）
export DEVECO_SDK_HOME="/Applications/DevEco-Studio.app/Contents/sdk"
/Applications/DevEco-Studio.app/Contents/tools/node/bin/node \
  "/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw.js" \
  --mode module -p product=default assembleHap
```
- ★**必须非沙箱**（沙箱拦 hvigor 缓存写 → 卡 16 分钟后报 00308018）。★★**永不加 `--no-daemon`**。
- 提速靠**保缓存**：`.hvigor/cache`、`entry/.cxx`、`entry/build/default/cache` 勿删。
- 产物 `entry/build/default/outputs/default/entry-default-signed.hap`。
- 装机：`install -r <hap>` → `aa force-stop com.rodger.rrvideo` → `aa start -a EntryAbility -b com.rodger.rrvideo`（★force-stop 必须）。
- 日志 `hilog -x | grep A05456`（流式，单独跑）；截图 `snapshot_display -f`。
- 坑：macOS `grep` 不支持 `\|`；中文输入法会坏 `uiInput text`；真机 `uiInput click` 不可靠，**不要用它下结论**。

## 2. 用户定稿（勿回退）
- **回复风格**：每轮末尾只给「结论 / 待办 / 注意事项」三段，不堆长篇分节。
- **页头毛玻璃**：真·可变模糊，模糊对象是**滚动内容自己**（`common/GlassBlur.ets` + 滚动容器 `.linearGradientBlur(px, fractionStops)`）；页头只留底色渐变（`tv_head_glass` → `tv_bg_alpha0`）+ 内容。
  ❌ 多层 `backdropBlur` / `mask` / `DST_IN`；❌ stop 出现"恒定→下降"斜率突变（会显形）。沉浸态（首页大图）**只留底色不模糊**。
- ★**页头文字（RR影视、分类 chip）不加 textShadow**（2026-11-07 定稿）。
- ★**首页顶栏左右留白对称 `left:14 / right:14`**（2026-11-07 定稿）：`HomeView.HeaderStack` 与
  `NewHomeView` 顶栏原为 `left:14, right:6`，右侧「我的」按钮贴边；与下方筛选钮 `margin({right:14})`
  对齐后左右一致。真机截图左右各约 45–50px。勿回退。
- **首页轮播指示器要"跟手"**（2026-11-07 定稿）：`heroScrollA` 连续位置 + `heroDotW/heroDotOn` 插值，
  相邻点宽和恒为 21vp。❌ 原生 `DotIndicator` 不可用（Swiper 在 Stack 底层，被固定的 `HeroInfo` 渐变层压住）。
- 分类 chip 行与筛选面板横向选项行均加 `.edgeEffect(EdgeEffect.Spring, { alwaysEnabled: true })`；
  两个首页分类 `Scroll` 另加 `.fadingEdge(true, { fadingEdgeLength: LengthMetrics.vp(24) })`，
  让最后一颗 chip 与右侧固定筛选钮渐隐叠化（需 `import { LengthMetrics } from '@kit.ArkUI'`）。
- ★**全局网络代理已整体移除**（2026-11-07 用户定稿，勿按旧文档恢复）：`api/Http.ets` 不再有
  `ProxyConf` / `setProxy` / `applyProxy` / `usingProxy` / `@ohos.net.connection`；`AppState` 删了
  `net_proxy_v1` 持久化与 `init` 回灌；设置页删「网络」分组 + `NetCard` + `ProxyDialog`。所有请求直连。
  ⚠️ `CastProxy`（投屏防盗链转发）、`AdProxy`（去广告清单改写）是**本机服务代理**，与全局代理无关，保留。
- **控制条投屏/非投屏同一套同序**：播放暂停 → 当前时间 → 进度条 → 总时长 → ±10s → 倍速/音轨/字幕/全屏 → 设置 → 退出投屏；能作用于电视的回原位，不能的**置灰不隐藏**。退出投屏后本机立即续播。
- 首页沉浸态状态栏固定白 `#EDEDF2`；`onVisibleAreaChange` 未可见分支必须 `applyStatusBarTint(true)` 复位（否则白底白字）。
- 夜间底色纯黑 `#000000`。设置页 4 种行形态，多选项用二级页，**禁止横向胶囊**。
- 不做：搜索历史、投屏电视音量、切回本机、亮度/音量手势、后台播放、自动跳片头（**仅中插广告**）、多集连播队列。

## 3. 硬约定（最常踩）
- **投屏三铁律**：手机绝不为同步进度下发控制命令（只读轮询 + 本地插值，偏差 >1200ms 才拉回）；"查询失败"≠"电视断开"（30s 宽限、保持上次状态）；投屏中本机只解析地址不加载流。
- ★**建目录一律 `fs.statSync` + catch，不要 `fs.accessSync`**（真机静默失败且零日志）。
- ★**`ForEach` 的 key 必须包含会影响该条目 UI 的数据**——key 不变时只复用节点、不跑构建器（首页换高清图就靠这条）。
- `Image.onComplete/onError`、`@Reusable` 回调里**一律 `setTimeout(…,0)`** 再写状态；`@Builder` 不以 `const/let` 开头。
- surface 换绑**双向兜底**；LazyForEach 每个赋值点后都要 `replaceAll`。
- **Emby**：播放地址必须用 `MediaSources[0].DirectStreamUrl`；DeviceId 必须稳定（变化即 403 device limit）。
- **AdFilter**：宁可漏跳过、绝不误删正片；R4 候选 ≤16 段 / ≤60s；候选 ≥8 块或覆盖 >20% 判封装伪影整份放弃；禁用尾块规则。
- **封面链**：`api/CoverApi.ets` 源站升清 → 豆瓣 → 百科 → TVmaze；`promoteHero()` 是 `heroCover` 唯一写入口（先落盘再换 URL，并继承 `heroFillBand/heroFillDims`）。
- **海报双池**：`posters/` 40MB + `posters_hd/` 80MB，`hit()` 先 HD 后 LOW，**文件名哈希勿改**。

## 4. 方法论
涉及播放行为 / 内容识别 / 播放器干预的功能，**先真机埋纯观测日志探针 → 跑到问题场景 → 抓日志确认事实 → 再设计**。规则不生效就直接拉真实数据验证命中，不要假设规则正确。

## 5. iOS 侧（`ios/`，2026-11-25 起可用；权威文档 `ios/HANDOFF.md`）

- ★★**`ios/Tests/` 不能空**：它是 `project.yml` 里 unit-test target 的 sources 路径，
  git 不跟踪空目录 → 目录空掉后 `xcodegen generate` 直接报 `missing source directory`。
  现由 `Tests/PlaceholderTests.swift` 占位（2026-11-26 补，此前新人 clone 后第一步就挂）。
- 三个 `derivedDataPath` **别混**：`build/dev`（真机）/ `build/sim`（模拟器测试）。混用会踩缓存报假故障。
- 装机成功判据看输出 `App installed`；设备锁屏时 `process launch` 报 `Locked` 是设备状态，不是签名问题。
  真机构建必须带签名（`-allowProvisioningUpdates`，**不加** `CODE_SIGNING_ALLOWED=NO`），无签名包装不上。
- `ios/scripts/` 有 **7 个离线探针**（adfilter/jse/spider-config/jsspider/series/classtree/ratings），
  macOS 直跑无需模拟器。★`jsspider` 在**沙箱下会被拦** `Resources/js/lib/crypto-js.js` 读取，
  报 FAIL 是环境问题，非沙箱重跑即 PASS。
- 截图基线只准用 `scripts/rrmock` 假源拍（真实源内容不能进 docs）；`05-player` 已横屏（1300×555 条状）。

- 权威文档 `ios/HANDOFF.md`（§5.12–§5.17 是本轮四项需求的技术细节）；工程用 **XcodeGen**，
  新增 `.swift` 必须 `xcodegen generate` 才进 target（`project.pbxproj` 是生成物）。
- 真机/模拟器验收命令：`xcodebuild -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build`；
  UI 测试 `UITests/HomeFlowUITests.swift`（★优先点「奥德赛2026」，它是唯一三渠道全中的评分样本）。
- ★★**iOS 排障只能靠 `os.Logger` + `log show --info`**：`xcrun simctl spawn <UDID> log show --last 5m
  --info --predicate 'subsystem == "com.rodger.rrvideo"'`。**不加 `--info` 什么都看不到**
  （踩过：以为 MetaService 没生效，实际只是日志被过滤）；动态值必须 `\(v, privacy: .public)`。
- ★★**豆瓣匿名配额只有十几次**：`200 + []`（2 字节）与「确实没这部片」响应完全一样。
  必须 串行闸门（同时 1 个在飞）+ 金丝雀（空结果再探「庆余年」，也空→静默 3 分钟且**不写缓存**）
  + 落盘缓存 `meta_v1|`（命中 30 天 / 只有百科 6 小时）。**首页轮播只准读 `MetaService.shared.cached()`**
  ——轮播每 5 秒换一张，全去查会十几秒把配额打满，详情页豆瓣分跟着消失。
- ★**Core 层四文件（`MetaService` / `RatingsApi` / `TvmazeApi` / `RLog`）不能 import SwiftUI/UIKit**，
  这样 `scripts/ratings-probe/run.sh` 才能在宿主机直接编（少 `RLog.swift` 就编不过）。
- ★**Hero 渐变两段式**：Hero 内部压纯黑，出图后 **56pt**（130 → 88 → 56，2026-11-26 连收两次）
  单调递减到 0；**首点必须 `.black`（alpha 1）**，写 0.98 会留 RGB≈5 的缝；DOM 顺序
  `heroSection → heroFadeBand → heroDotsRow → continueWatching → mediaTypeSection`。
  验收靠截图逐行采样，**Δ≤3 才算过**（实测可见过渡 52.7pt / 1320 宽 @3x）。
- ★**Hero 高度 `min(530, max(360, width*1.22))`**（1.32×/560 → 1.12×/500 → 现在 1.22×/530）。
  两次调整：先因「海报墙离媒体类型空出一大段」（430pt 机器上 690pt、媒体类型被顶到 76%）
  收到 1.12，又因「海报高度上尽量完整」放宽到 1.22。★**1.3+ 会回到「首屏只有一张大图」**。
  ★`heroInfo` 必须 `.allowsHitTesting(false)`：它 `frame(height:) + contentShape` 盖住整块 Hero，
  否则轮播横滑全被截走（表现「海报墙划不动」）。回归用例 `testHeroSwipe`。
- ★**指示器不在 `heroInfo` 里**（2026-11-26 移出）：它画在过渡带收尾
  （`heroDotsRow`，`.padding(.top,-6)` + `.bottom,8`），距「媒体类型」约 12pt。
  颜色走 `AppTheme.text`，写死白色在浅色主题下等于消失；只有 >1 张海报才画点。
- ★**`PosterImage` hero 模式竖图顶部对齐裁切**：`.frame(alignment: .top)` 在子视图超出 frame 时
  **不生效**，必须自己算 `offset(y: (fill高度 - 容器高度) / 2)`。裁切全落底部，
  底部正好被压黑渐变盖住 → 观感等于完整海报。
- ★**媒体类型 = 源分类表的一级分类**（2026-11-26 第九批，用户定稿）：不再按关键词归并成固定几桶。
  `Core/ClassTree`（扁平表恢复两级，策略与鸿蒙 `ClassTree.ets` 一致）+ `MediaTypeCatalog.MediaKind`
  只当视觉皮肤。点圆钮 → **`CategoryView` 二级页**（`Route.category`），上方是常驻内联筛选器：
  `Core/CategoryFilters` 按 t → by → 源维度 → 兜底 year/area 装配（Emby 不给年份）。
  ★分类表必须**先于**列表拿到，否则父类「薄」时不知道 children、不做子类聚合（实测只显示 3 部）。
  回归 `scripts/classtree-probe/run.sh`；本地假源 `scripts/rrmock/`。
- ★**左滑返回只在二级页挂**（`SearchView` 按 `isRoot` 分支）；震动是 `settings.swipeBackHaptic`，
  一级 tab 根页挂上只会白震一下（没有上一页）。
- ★**多选项一律 `Picker(.menu)` + `SettingRow.Accessory.custom`**，不要平铺多行「已选择」。
  倍速文案用 `%g`：`%.2g` 会把 1.25 显示成「1.2×」。多季合并靠 `Core/TitleKey` + `Core/SeriesMerge`，
  回归 `scripts/series-probe/run.sh`。
- ★★**统一夜间模式，没有日间/跟随系统**（2026-11-26 定稿，勿恢复）：`AppTheme` token 直接写夜间值
  （无 `adaptive`）、根视图 `.preferredColorScheme(.dark)`、`Info.plist UIUserInterfaceStyle=Dark`
  （后者管系统 sheet/键盘，缺了会漏白）。`ThemeMode` / `AppearanceView` / `AppSettings.theme` 已删。
- ★★**内置源要能改能删**：`SourceManageView`（Route.sources）+ `AppStore.updateSite/removeSite`。
  `bootstrapIfNeeded` **不得覆盖已存在配置的 sites**（旧实现每次启动重写，删了又回来）；
  删空配置要保留空配置，别让 `configs.isEmpty` 触发整套重新灌入。`site.key` 永不变更。
- ★★**默认横屏的正解：刷方向锁要刷到「最顶层已呈现的 VC」**（2026-11-26 连错三轮）。
  `setNeedsUpdateOfSupportedInterfaceOrientations()` 只调 `rootViewController` **无效**——系统问的是
  `fullScreenCover` 宿主那个 VC。要沿 `presentedViewController` 链一路刷（见 `refreshOrientationLock`）。
  `enterPlayer()` 只设 mask 不发请求；`ensurePlayerLandscape()` 在 `PlayerScreen.onAppear` 发并重试
  （0.25s × 4，见横屏就停）。★**`errorHandler` 绝不能写 `{ _ in }`**：转屏失败完全静默，
  日志 `所有已请求的方向均不受视图控制器支持…` 是唯一线索。
- ★★**系统画中画（PiP）只吃 `AVPlayerLayer`**：VLC 自绘 CVPixelBuffer 物理上进不去，按钮置灰 + toast。
  源图层必须**常驻** key window（自建 2×2 `PiPHostLayerView`，`alpha 0.01`）——不能复用播放页那块
  （页面收起图层就销毁）；**不能 hidden、alpha 不能为 0**（隐藏图层 `isReadyForDisplay` 恒 false）。
  后台续播靠 `UIBackgroundModes=audio` + `AVAudioSession(.playback)`。
  ★**模拟器 `isPictureInPictureSupported()` 恒为 false**，PiP 只能真机验。
- ★★**播放器控制条 4 秒自动隐藏时，`player-*` 全从无障碍树消失** → 测试报「按钮没建」的假失败。
  点按钮前先 `ensurePlayerControls()`；★**不要为了露出控件去点画面**，那一下是切换，反而把显示的藏了。
  ★`app.statusBars` 在 iOS 17+ 恒为 0，状态栏只能靠导出截图看。
- 真机/模拟器判不了的：VLC 画面在模拟器只渲染右上角、AirPlay、锁屏播控、后台音频、性能、
  **系统画中画悬浮窗**。
- ★真机 `devicectl list devices` 显示 `unavailable` 时 xcodebuild 会报
  「Unable to find a destination … My Mac’s macOS platform doesn’t match」——不是工程坏了，是设备锁屏/断连。
