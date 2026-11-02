# TVBoxHarmony 项目长期记忆（Agent 侧）

> ★**人类工程师请看 `交接文档.md`**（项目根目录，2026-10-16 合并的**单一权威版 v3**），本文只放 Agent 操作层的速查与不可回退的约定。
> ★**记忆只维护本目录一处**（2026-10-16 起）：`.workbuddy-ai/memory/` 与本文逐字节相同（md5 全等）、属纯冗余，**已删除** —— 不要再双写（双写必然漂移）。
> ★逐日过程日志（`2026-10-13..16.md`）已归档到 `archive/agent-memory/`；本文即 Agent 侧唯一的活记忆。
> ★**2026-10-17 订正**：按代码实况重核了**待办清单**（§7）与**工程规模**（§3），把"已实现却仍被当成欠账"的项全部摘出 —— 详见 §7 开头的说明。凡是本问"某功能做没做"，**先读 §7 再下结论**，不要照抄旧清单。

## 0. 项目一句话定位

鸿蒙（HarmonyOS NEXT / API 26）影视聚合播放器 TVBox 移植版：内置第三方影视源 → 抓数据 → 播放 + DLNA 投屏。
**定位 = 技术资产/作品集母体，不作上架主体**（影视聚合形态与合法上架互斥，详见交接说明 §0.2）。

## 1. 构建 / 环境（macOS 当前开发机）

- DevEco Studio：`/Applications/DevEco-Studio.app`（自带 SDK / node v24 / hvigor）；SDK 26.0.0。
- **构建命令（★必须非沙箱运行，沙箱拦 hvigor 缓存写会卡 16 分钟报 00308018）**：
  ```bash
  cd TVBoxHarmony
  export DEVECO_SDK_HOME="/Applications/DevEco-Studio.app/Contents/sdk"
  /Applications/DevEco-Studio.app/Contents/tools/node/bin/node \
    "/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw.js" \
    --mode module -p product=default assembleHap
  ```
- ★★**不要加 `--no-daemon`**：实测（2026-10-16 复核）增量 **1.5~1.8s** 墙钟、空转 **0.14s**、全量（删 `entry/build` 后）**~26s**；`--no-daemon` **32s+**（且 `CompileArkTS` 从 1.7s 涨到 10-15s）。根因是冷启 Node/编译 worker，**不是编译本身**。`execution.optimizationStrategy="performance"` 实测**无收益**（已回退，勿再加）。
- ★**原生 QuickJS 不是瓶颈**（曾误判）：`quickjs.c` 5.5 万行，但 ninja 增量生效（中间 `.o` 在 `entry/.cxx/.../CMakeFiles/jspider.dir/`，`BuildNativeWithNinja` 仅 **302ms**）。`entry/build` 下 `.o=0` 是被搬到 `.cxx`，正常。**不需要 ccache**。
- 产物：`entry/build/default/outputs/default/entry-default-signed.hap`；签名在 `~/.ohos/config/`（本机 KNyhjWf… 哈希，build-profile.json5 已指向，可用）。
- hdc：`/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc`。
- 装机三连：`list targets` → `install -r xxx.hap` → `aa force-stop com.scovis.tvbox` → `aa start -a EntryAbility -b com.scovis.tvbox`。
- **设备经常拔线**；真机 `uitest uiInput click` 命中率不稳 → 验证优先「编译 + 离线数据 + 用户手点」，不要用自动化点击下结论。

## 2. 环境类踩坑（反复踩）

- **macOS grep 不支持 `\|` 交替**，必须 `grep -E`（多次因此得到静默空结果）。
- **`hilog` 是流式输出**，`$HD shell "hilog | grep ..."` 会**挂住不返回**；须用 `hilog -x` 一次性导出，且长命令放后台跑。
- 替换跨越方法结束的大段代码时**必须连带清掉旧块尾部**，否则 `'return' outside of function`（`MyList` 替换 `showAlertDialog` 时多留一个 `}`）。
- **设备输入法为中文（拼音）时 `uitest uiInput text` 会被输入法截流**：灌 ASCII（URL/账号/密码）会变成拼音候选（实测把 `test.28.al` 输成 `.28.`）。要自动化填英文表单，先把设备输入法切到英文；否则人工输入。
- **弹窗自动化**：软键盘弹出会把对话框整体上移 → 填下一个字段前**必须重新 dump 布局取新坐标**；用旧坐标会点到遮罩、`autoCancel` 直接关掉弹窗（表现为"什么都没保存"）。
- **记忆位置**：只有 `.workbuddy/memory/` 一处（见文首）。

## 3. 工程结构（相对早期交接文档的增量）

- `Index.ets` 挂 **NewHomeView 聚合首页**（默认关，设置页可开）；路由 = **Navigation + NavStack 单例**（`main_pages.json` 仅剩 Splash/Index）。
- **2026-10-15 新增文件**：`common/DialogCenter.ets`、`components/DialogHost.ets`、`common/MediaSession.ets`、`common/MiniPlayerHost.ets`、`components/MiniPlayer.ets`、`common/LineProbe.ets`、`pages/Settings{Agg,Appearance,Data,Diag}.ets`、`resources/base/media/ic_pip.svg`。
- 规模（**2026-10-17 复核**）：**73 个 `.ets` / 27,289 行**；最大文件 `Player.ets`（**4,847** 行）、`HomeView.ets` 2,668、`Detail.ets` 1,834、`AppState.ets` 1,240、`NewHomeView.ets` 1,053、`Search.ets` 1,011。★引用数字前先实测（`find entry/src/main/ets -name '*.ets' | wc -l`），历史文档里的规模数字已多次漂移。
- **2026-10-16 新增**：`api/EmbyApi.ets`（type4 = Emby 媒体服务器，见交接文档 §3.8）、`resources/base/media/{ic_scan,ic_server}.svg`、根 `.gitignore`、`scripts/clean.sh`。
- **2026-10-16 工程整理**：删 `.workbuddy-ai/`、`.hvigor/outputs|report`、`.idea` clangd 索引、2 个 0 引用图标与 2 条 0 引用颜色；旧报告入 `archive/`；`R18.json`/`yw_clean.json` 移出工程到 `../TVBox_offline_assets/`；体积 89MB→55MB。详见交接文档 §1.6。
- `交接文档.md` = 项目**单一权威交接文档**（v3，2026-10-16 由 交接文档 v2 + 项目交接说明 + 四份规划文档合并整理，含统一待办清单）；原《项目交接说明.md》与四份规划文档已归档到 `archive/`（只读留档）。

## 4. 用户关键决策（**勿回退**）

- ★**回复风格（2026-10-17）**：每轮回复末尾**只给「结论 / 待办 / 注意事项」三段**，不要堆长篇分节信息；详细报告仅在用户明确要看时给。
- 投屏：**不做电视音量控制**；**无「切回本机」**。
- 无搜索历史；无亮度/音量手势；**无后台播放**（AVSession 只做系统播控显示）；自动跳过仅中插广告（片头不做）。
- 夜间底色 = **纯黑 #000000**；`tv_bg_card`(#1A1A22) 保留做层次；投屏面板 `#FF121218` 保留。
- 播放控制三键：`Visibility.Hidden` 占位（位置恒定）+ 贴近居中（Row space 2）。
- **返回键层级**：面板 → 退全屏 → 直接退出播放。**竖屏返回不再弹选择框**（2026-10-15 定稿）；悬浮播放改为顶栏画中画按钮**主动触发、无二次确认**。
- **设置页规范**：只允许 4 种行形态（开关/单选/入口/动作），统一在 `components/SettingRows.ets`；**多选项一律"入口行 → 二级页纵向列表（每项带说明）"，禁止横向胶囊**；低频项进二级页。
- 内容取舍：内置源宁少勿死；片名合并「**宁可少合并、不可错合并**」。
- 去广告第一层回环代理**停用**（`AD_PROXY_ENABLED=false`），第二层 `maybeSkipAd` 生效。
- **合规**：影视聚合与合法上架互斥（AVSP 资质不可得 / 帮助侵权判例 / 商店存续风险）；「按播放工具类目上架」同样不成立（审核按实测功能判定）；伪装功能/云端解锁=欺骗审核。公开物红线：不携带 R18.json / yw_clean.json / rawfile 内置源 / 站点适配 / 去广告 / 域名清单；对外命名禁用 TVBox/聚合/爬虫/解析。
- ★**投屏 / 非投屏控制条 = 同一套（2026-10-17 用户定稿）**："大体一致，仅个别区别"：**同一顺序** `播放/暂停 → 当前时间 → 进度条 → 总时长 → ±10 秒 → 倍速/音轨/字幕/全屏 → 设置 → 退出投屏`；投屏时**能作用于电视的回到原位**（播控、拖进度 seek、±10 秒、设置里的选集/定时），**不能影响的置灰而非隐藏**（倍速/音轨/字幕/全屏/画幅）。★**不要再拆成两套布局**——旧版投屏分支没有进度条，用户想拖时点到空白区被 `toggleControls()` 收起，表现为"一拖就消失"。
- ★**投屏时 App 侧表现（用户定稿）**：看不到视频、听不到声音、只有遮罩（显示「正在投屏中 + 设备名 + 退出投屏按钮」），但进度与电视同步。★退出投屏后**本机必须继续播放**。
- ★**投屏面板 = 毛玻璃**（2026-10-17 用户定稿："应与设置面板样式一致"）：`backgroundColor('#66000000')` + `backgroundBlurStyle(BlurStyle.COMPONENT_THICK, { colorMode: SYSTEM, scale: GLASS_BLUR_SCALE })`，**无描边**（与设置侧栏同一套）；横屏 `padding.top = statusBarH + 12` 避让状态栏。★若真机上毛玻璃在视频 surface 上不生效，应回退深半透明实底 `#CC000000`，**不要加描边**。
- ★**状态栏图标：首页沉浸态「固定白色」+ 离开首页必须复位**（2026-10-18 **定稿**，亮度自适应已回退）。规则：
  · **首页沉浸态**（`topTab === ''`，含骨架屏）→ **固定白色 `#EDEDF2`**（顶部有黑色渐隐遮罩托底，深浅海报都够读）。
  · **非沉浸页面**（分类列表 / 我的 / 详情 / 设置…）→ **跟随主题**。
  · ★**切走必须复位**：`onVisibleAreaChange` 的 `!isVisible` 分支要调 `applyStatusBarTint(true)`，否则 HomeView 常驻 Index、切到「我的」仍是白图标 → **白底白字**（用户报障过）。
  · ★判定**不要用 `immersiveHead()`**（横幅未到位时为假，会导致图标"白→深→白"闪）。
  · ❌ **不要再做"按海报亮度自适应"**（`common/PosterTone.ets` 那套已实现后又整体回退：冷启海报未落盘会先白后变、双色图标在小尺寸状态栏上对比不稳，用户实测"效果不是很好"）。
  · ❌ **不要靠"加重顶部遮罩"来固定白图标** —— 用户明确反对"遮罩太重"（第六批已删过整条面纱）。

## 5. 不可违背的技术约定

### 5.1 投屏三铁律（用户 2026-10-15 明确要求）
1. **手机绝不为"同步进度"下发任何控制命令** —— `CastSession.tickNow()` 轮询纯只读 `getPosition`/`getTransportState`；进度靠本地插值 + `DRIFT_TOLERANCE_MS=1200` 阈值对齐。
2. **"查询失败" ≠ "电视断开"** —— 高码率时 SOAP 被 WiFi 挤超时；误判会 `cleanupCastUi` 结束会话（= 手机打断电视）。`LOST_GRACE_MS=30000` 宽限期内静默重试、保持上次状态、不升级断连。
3. **电视以最快网速播放** —— 投屏中本机**只解析地址不加载视频流**（`startSource` 投屏早退 + `castResolvedUrl`）；`probeLine` 投屏中 return；默认电视直连源站（手机不在数据路径）。

### 5.2 ArkUI 六坑（全部踩过）
1. 纯展示全屏遮罩必须 `.hitTestBehavior(HitTestMode.None)`，否则吞下层手势。
2. `XComponent` surface 画面 = AVPlayer 拉伸铺满，**比例不符即变形**；"适应"必须让 surface 自身等比（横竖屏一致）。
3. **`Image` 的 src 热更新不可靠** → `PosterImage` 用「分支位翻转 + 双分支镜像」把"更新"转成"重建"。
4. 自定义组件**无装饰器成员 = 一次性赋值**（`SettingActionRow.sub` 踩过）→ 需随父状态变化的字段必须 `@Prop`；@Builder 内不要按值传状态。
5. `NavDestination.onShown` 从子页返回会二次触发 → 带初始化逻辑的页面必须在 `onEnter` 开头加防护「状态已就地更新 → 保持现状 return」（`Detail` 踩过）。
6. **`Curve` 常量大写 E**：只有 `EaseOut`/`EaseIn`/`EaseInOut`，小写 `easeOut` 报 10505001。

### 5.3 surface 换绑铁律（悬浮播放踩坑）
`XComponent.onLoad` 里 `p.surfaceId = id` **不能只在 `state === 'initialized'` 时做** —— 播放器已 playing 时 surface 仍指向旧 surface（页面/迷你条销毁后即"黑屏有声音"）。
**任何"surface 所属组件会换"的场景都必须双向兜底换绑**：`onLoad` 对任意已就绪状态绑一次 + 接管/恢复完成后再绑一次。

### 5.4 LazyForEach 改造铁律
数据源必须在**所有**赋值点后显式 `replaceAll`（ForEach 时代靠 @State 自动跟随，LazyForEach 不跟随）——漏一个同步点 = 该处"列表不更新"。
`Detail.ets` 有 **7 个**同步点、`Player.ets` **3 个**（共用一个 `epDs`），改动时同步核查。

### 5.5 弹窗统一规范（2026-10-15 定稿）
分级：L0 `Toast.ets`（系统 Toast 不自绘）/ L1 `DialogCenter.alert` / L2 `choice` / L3 `confirm`（危险色）/ L4 保留 `@CustomDialog`（长表单）/ P 播放器专属面板保留自绘。
**决策类一律「屏幕居中」，禁止底部弹层**（用户明确反馈底部升起观感割裂）。
宿主 `components/DialogHost.ets` 挂 Index 顶层（Navigation 之上、迷你条之下）。
⚠️ 宿主收不到 NavDestination 返回事件 → **各页 `onBackPressed` 首位必须加 `DialogCenter.isOpen() → close()`**（11 个页面已加）。
⚠️ **`DialogHost` 卡片必须显式宽度** `.width('86%')` —— 只靠 `constraintSize({maxWidth})` 时，内层 `width('100%')` 会解析到 Stack 宽度，导致选项行溢出卡片背景（真机复现过）。
⚠️ 危险按钮 `primary && danger` 同为真时，**文字色只按 primary 判定为白色**（先判 danger 会红字红底全糊）。

### 5.6 存储层性能约定
`favorites`/`history` 在 prefs 里是 JSON 字符串且读取路径被反复调用 → 已加解析缓存 `favCache`/`hisCache`（失效点统一在 `AppState.putString` 唯一写入口）。
`putString` 刷盘已合并（1s 内连续写入只落一次盘），`EntryAbility.onBackground`/`onDestroy` 调 `flushNow()` 兜底。
⚠️ 所有调用方必须"新建数组再返回/再写"，否则污染缓存。

### 5.7 原生组件复用边界
⚠️**修正此前误判**：项目**并非零虚拟化** —— `common/ArrayDataSource.ets`（IDataSource）早已存在，**HomeView/MyList/NewHomeView/Search 四个长列表页已用 List + LazyForEach**；真正的漏网是**三处剧集网格**（Detail 选集网格、Player 竖屏选集 + 横屏选集面板），已改为 Grid + LazyForEach。
**红线：播放器 `XComponent+AVPlayer` 不换**（投屏/多线路/画幅必需直接控制）；海报卡等业务定制组件不换。

### 5.7b @Reusable 复用的三条铁律（2026-10-17 真机定，吃过误判的亏）
① **`aboutToReuse` 里"用 `params` 回填"永远不该删**：`params` 携带的**始终是新数据**。
   · 若框架**已**更新 @Prop → 回填是**空操作（无害）**；· 若框架**未**更新 → 回填是**必要**的修复。
   ⇒ 见到"两边相同"**不要**推断成"回填把新数据覆盖回旧数据"（**真机 96 次复用日志证明该路径不存在**，日志左右完全一致）。本项目 `MovieCard`（回填 `movie`/`onSelect`）与 `PosterImage`（回填 `url`）都按此办理。★实测：框架**会**把新构造参数写回子组件 `@Prop`（`PosterImage` 的回填日志 0 次命中），子组件那份回填是**防御性**的、留着无害。
② **复用回调里不要同步写状态**：`aboutToReuse` 处于**父组件渲染帧内**，同步写 `@State`/`@Prop` 会触发 "State variable has changed during render!"（真机表现为系统弹"如有界面异常，请重新打开应用"）→ 一律 `setTimeout(…, 0)` 挪到下一个宏任务。
③ **★最容易漏的一路：`Image.onComplete` / `onError` 也必须延后**（2026-10-17 真机抓到的真 bug）。磁盘缓存命中时 `onComplete` 会在**同一渲染帧内**同步触发，其中 `this.loaded = true` 照样报同一个错 —— 第三十三批只处理了 `onUrlChange`/`aboutToReuse`/`alts`/`@Prop 数组` 四路，**漏了这一路，于是"已修复"的错误在真机上一直复现**（往返滚动 5ms 内必现 6 条）。修法：两个回调整块 `setTimeout(…, 0)`；`onLoadedSize` 的逻辑 url 先固化成局部变量。修后复测 **96 次复用 → 0 条报错**。
④ 复用路径的**图片**另有老坑：`Image` 的 `src` 原地热更新时 `onComplete` 可能**永不触发** → `PosterImage` 用「先写 `imgUrl`、再翻 `imgBranch`」的双分支镜像强制**重建**，且**绝不用 `onComplete` 决定图片是否可见**（见 交接文档 §5.1#2）。
⑤ **真机复现手法**：`@Reusable` 复用**不会**在"一路滚到底"时发生（回收的节点没机会被再用）—— 必须**先滚到底翻一页，再下↓上↑往返滚动**。

### 5.8 type4 = Emby 媒体服务器（2026-10-16 新增，四条硬结论）
① 播放地址**必须用服务器下发的 `MediaSources[0].DirectStreamUrl`**（`MediaSourceId` ≠ `itemId`，带容器扩展名），**绝不可自行拼接**；`Static=true` = 原文件直出（用户指定"只做直连、不转码"，第三方共享服务器避免风控）。
② **服务器按设备数授权**：新 `DeviceId` 直接 403 `{"error":"device limit exceeded"}`（账号密码正确也照拒）。设备 Id 必须**稳定** → `AppState.embyDeviceId(host, account, override)` 由「服务器+账号」哈希派生，**不要再做成随机值**；配置面板「高级 · 设备 ID」可手填复用已注册设备。
③ token 是**设备绑定的 JWT**（payload `did`=DeviceId，约 90 天）→ 换 DeviceId 旧 token 立即失效。
④ **错误文案必须如实反映服务器**：403 可能是设备超限也可能是网关拦截，**不能一律说成"密码错误"**（首版就这么错过，把排查带偏）。

### 5.10 第三方服务器风控约束（Emby 源的硬规则）
只登录一次（token 落库复用，仅 401/403 重登一次）；所有请求经 `EmbyApi.call()` 串行 + 最小间隔 400ms；能缓存就缓存（Views 24h / 列表 10min / 详情 30min / 搜索 5min，键 `emby_v1|`）；不预取、不轮询、不做海报补拉泵；**零写入**（不发 `Sessions/Playing*`、不改 `UserData`，进度只存本机）。基线：一次启动应只有 1 次 Views + 1 次列表 + 按需详情/图片。

### 5.11 ★方法论：播放行为/内容识别类功能必须先实测再设计
2026-10-15 被用户**直接打回**的教训：仅凭用户口述"广告画幅与正片不同"就推导完整方案并实现（画幅突变识别 + 压音量 + 学习后跳过），既未验证画幅是否真突变、也未验证音量能否干预，还凭空假设"这不是 HLS 流"。
**正确顺序**：① 埋**纯观测探针**（只打日志、零处置）→ ② 真机跑到问题场景 → ③ 抓日志确认事实 → ④ 再出方案。
推论：**遇到"规则不生效"要直接拉真实数据验证规则命中情况，不要假设规则本身正确**（AdFilter R4 就是这么查出 bug 的）。

## 6. 去广告机制现状

- 第一层回环代理（`ad/AdProxy.ets`）**停用**；第二层 `AdFilter` + `maybeSkipAd` 生效。
- `AdFilter`（`common/AdFilter.ets`，纯逻辑可单测）规则：R1 明文标记 / R2 广告路径 / R3 同素材重复 / R4 **成对 DISCONTINUITY 包裹的短块**；安全原则"宁可漏跳过，绝不误删正片"（分片数≤30、时长≤120s、剔除比例<40% 三道闸门）。
- **2026-10-15 已修 R4 bug**：原要求"成对 DISCONTINUITY **+ 目录突变** + 短块"三者同时成立，但全哈希命名的源分片直躺根目录（目录集合为空）→ `allForeign` 恒 false → 规则被否决 → 报 `clean`（实测 ffzy 36590：DISCONTINUITY 在 356.6/376.2 夹住 19.63s 广告，1695.8/1713.2 夹住 17.36s 第二段广告，全部漏判）。已把"目录突变"降级为**置信度加分项**，修复后命中 2 段、剔除占比 1.14%。
- **排查方法**：`curl -sL -H "Referer: <域名>" "<index.m3u8>"` 拉真实清单 → 看 master 是否有多个清晰度档 → `grep EXT-X-DISCONTINUITY` 找成对夹住的短块。
- ⚠️ **不能用分辨率做过滤依据**（既受内容影响也受编码/清晰度档影响）。

## 7. 待办与已知欠账（★2026-10-17 按**代码实况**订正，权威版见 交接文档 §7）

> ★**订正缘由**：本节此前照抄 2026-10-15 的旧清单，把**大量已实现**的功能当成欠账（例如"TV 遥控器焦点链未做、方向键完全不可用"是**错的**）。已逐条对照代码重核并摘除，避免下一轮会话照着假清单**重复实现**。

**A. 复用错位 —— ✅ 2026-10-17 真机闭环（本项已结案）**
- **真机结论（设备 56V0225828001061，Emby 源「华语电影」往返滚动）**：**96 次复用**下 `reuse:` 日志**左右完全一致** ⇒ 框架在 `aboutToReuse` **之前**已把新数据写进 @Prop ⇒ 回填是**空操作**。★**旧结论"同名即有害、应删掉回填"被真机证伪** —— `MovieCard.aboutToReuse` 里的 `this.movie = m` **必须保留**。`PosterImage reuse url backfill` **0 条** ⇒ 框架**会**更新子组件 `@Prop`，海报不会因复用错位（幂等回填保留作防御）。
- **★复现手法（重要）**：**一路滚到底不复用**（回收的节点没机会被再用）—— 必须先滚到底翻一页，再**下↓上↑往返滚动**才命中 `@Reusable` 复用。
- **★★本项真正的产出：修掉一个"文档声称已修、实际仍在"的真 bug** —— `Image.onComplete` / `onError` 在**渲染期**写状态（磁盘缓存命中时 onComplete 会在同一渲染帧内同步触发），报 6 条 `FIX THIS APPLICATION ERROR: @Component 'PosterImage': State variable 'loaded' has changed during render`。**已修**（两个回调整块延后到宏任务），复测 **96 次复用 → 0 条报错**、海报与名称仍一一对应。

**B. 需真机才能定论/调优（代码均已实现）**
- 睡眠定时角标（`Player:4366`，`#33000000` + `HitTestMode.None`）与停止后锁屏浮层（`SleepLockOverlay` + `sleep_lock_v1`）—— 待点验。
- ★**Emby 播放已定论（2026-10-17，结案方向变了）**：探针实测同域名 `api(/System/Info)` **663ms 返 200**，而 `/Videos/*/stream` 在「带/不带 Referer、去/不去 `Static=true`」**四种组合下全部 8.6s 超时** ⇒ **服务器不放行媒体流**（非 App/播放器/鉴权的错）；另偶发 `CONTAINER_ERR`（AVPlayer 不认 MKV）。⇒ **该 Emby 源当前无法本机直连播放，需与服务器方确认媒体流权限**；`Player.probePlayUrl()` 探针保留待复验。
- ★**投屏 / 非投屏控制条统一改造**（同序布局 + 不可用项置灰 + 撤掉 ±10 秒 + 退出投屏移到遮罩）——**代码已完成、编译通过，但尚未真机走查**（改完设备断开）。验点：投屏中拖进度条不消失/滑块跟手、松手电视跳转显示「跳转中…」、倍速与画幅呈灰且点不动。
- ★**退出投屏 = "立即返回 + 后台收尾"**（2026-10-17 修三连报障）：旧版 `await castSession.stop()` 再 `cleanupCastUi()`，导致「点了没反应 / 延迟几秒才生效」；且只 `seek` **没 `play()`**，退出后本机停在静止画面。新顺序：本地插值快照 → **立即 cleanup（遮罩同帧消失=反馈）** → **立即 `seek`+`play()` 续播** → 后台 `stop()` 只做进度落盘校正。★**换设备时调 `stopCast(false)`**（不续播，避免本机闪一下）。
- AdFilter R4 跳过（`AdFilter.ets:277–298` 已把"目录突变"降级为置信加分）—— 播《人生切割术》S1E2 5:58 验证。
- 投屏 P0/P1（`onSeekDone`/`reconnect`/`resumeTick`/`NetConnection`）—— 切集/seek/WiFi 抖动点验。
- **TV 焦点链收尾**：基础**已完成**（`MovieCard:89`/`SeriesCard:109`/`HomeView:1559` `.focusable(true)` + 焦点视觉 + 确认键），剩焦点顺序 / `reuseId` / 全流程走查。
- 首屏 C 档（r<0.58）左右渐隐观感、旋转/折叠屏走查、角标重叠目视确认。

**C. 需拍板 / 需基准测试**
- **XBPQ 蜘蛛专项**（96 个 `csp_*` 源中 94 个同族，可在 QuickJS 宿主加解释器批量点亮）—— 待产品拍板。
- 海报解码降采样（ImageKit）—— 需先基准测试确认掉帧根因。
- 首页「如何浏览更多」入口（首页是单屏横幅，浏览其它内容靠分类 chip / 搜索 / 聚合首页）。
- AirPlay 1 视频推送（`tools/airplay_probe.py` 已产出，待用户自终端跑）；横屏视频「转回竖屏是否跟随」二选一。
- `SeriesCard.altPics()` 渲染期新建数组（`SeriesCard.ets:32`/`:140`）—— 与第三十三批 ①~④ 同类，按 §121(3)「渲染外预建」修。

**D. 已从待办中摘除（代码已实现，勿当欠账重做）**
- type3 **首启探测慢** → 实际已是「**展开片源面板才探测**」（`HomeView.probeSites()` 由片源胶囊点击触发，L2114–2116）+ 5min 会话缓存（`PROBE_TTL_MS`）+ 滑动窗口并发。
- 悬浮播放新交互、存储层优化（`favCache`/`hisCache` + 合并刷盘）、DialogHost 危险按钮白字、选集网格懒加载（`LazyForEach`）、投屏 P0/P1、睡眠定时器、配置源切换重载（`configEpoch`）、搜索 P0/P1 与 P2-1/2、迷你条原生 `Progress`、type3 `parse:1` 解析器、百科兜底、豆瓣否定缓存根治、高清海报补拉泵、四档比例适配 —— **均已实现**。
- `NewHomeView` 筛选面板迁 `bindSheet` → **明确不做**（内联展开非模态，迁了会遮挡内容；旧记忆与旧 §7.3 说"待迁"是错的）。
- 折叠屏 / 2in1 / 服务卡片（FormKit）/ 源探测三段校验 / type3 GBK 自动解码 —— 属「无设备或需拍板前不盲改」。

**E. 低优先（建议随手改，不集中改）**
- 非路由 deprecation 清理；`Player` 硬编码颜色收敛（约 87 处）；无障碍字号（固定 vp vs fp）；原生组件 P1 余项（`Menu`/`SegmentButton`/`Badge`/`SymbolGlyph`/`Marquee`）。

> ★**维护约定（2026-10-17 起）**：**每批改动收尾时扫一眼 §7（本文与交接文档同步）**，把本批已闭环的项摘掉 —— 否则"旧清单 + 新批次"会持续制造假欠账。
