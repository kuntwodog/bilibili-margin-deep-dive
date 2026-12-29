映间 MARGIN 是一个开源的 Chrome / Edge 扩展，把 B 站网页版重新设计了一遍：首页、播放、空间、消息、搜索、历史、动态、详情八类页面全部换成自己渲染的界面，保留了原生播放器、弹幕和评论；亮暗两套主题一键切换，Ctrl+K 打开命令面板，首页顶部挂一张「这一年你哪天在刷 B 站」的足迹热力图。

它也很好验证：项目 2026-10-27 才建仓，两个月后（12-20 的 v0.70.60）GitHub 上已经有 **1,357 star、86 fork、192 个 release**。仓库是 MIT 协议，源码全开，没有闭源脚本。

这篇文章拆的是代码本身：60,499 行 `src/` 到底怎么组织、一个只申请了 **storage + alarms** 两个权限的 MV3 扩展怎样接管八类页面、447 KB 的入口脚本怎么拆成 34 KB、足迹热力图为什么要精确到 15 秒一片、以及用 WebGPU 写的「流光」背景和 Wallpaper Engine 项目解析。

## 开箱：276 个文件，6 万行源码

先把仓库 clone 下来统计：`src/` 下 276 个文件、60,499 行、3.2 MB；`tests/` 另有 181 个文件、26,496 行；`CHANGELOG.md` 一份中文就有 2,650 行、164 KB。

![代码体量：UI 组件占一半，壁纸引擎和样式层各自上万行](./images/02-codebase.webp)

| 模块 | 文件 | 行数 | 干什么 |
| --- | ---: | ---: | --- |
| `content/ui` | 123 | 31,046 | 手写 DOM 组件：顶栏、卡片、抽屉、命令面板… |
| `content/*` | 41 | 7,041 | 入口、路由、皮肤、拦截、字体、调度 |
| `content/api` | 21 | 6,635 | 推荐流、历史、动态、天气等接口适配 |
| `wallpaper` | 13 | 5,753 | 本地壁纸库、WE 项目解析、沙盒渲染 |
| `content/styles` | 16 | 3,850 | 15 个 CSS 模块 + 拼接入口 |
| `content/bg` | 13 | 1,915 | 背景层、着色器、液态玻璃镜头、WebGPU |
| `shared` | 21 | 1,779 | 设置模型、足迹数据结构、解析工具 |
| `content/pages` | 15 | 1,254 | 13 个按路由加载的页面模块 |
| 其余 | 13 | 1,226 | 后台 SW、足迹、popup |

一个反直觉的地方：**整个项目没有用 React、Vue 或 Svelte，也没有 Tailwind**。界面全部是 `document.createElement` 加一个 `h()` 工具函数手写出来的，每个组件自己管状态、自己挂监听、自己清理。`package.json` 的运行时依赖只有四个：

- `dompurify` 3.5.1——评论区等富文本消毒；
- `qrcode-generator`——App 推荐流扫码登录；
- `three` 0.187——唱片/ 3D 装饰、Basis 纹理；
- `webwallgl` 3.1.1——WebGPU 渲染与 Wallpaper Engine 兼容层。

开发依赖是 `vite` 8、`typescript` 5.6、`playwright`、`vitest`、`vgpu` 和 `@vgpu/wgsl`。没有组件库、没有状态管理、没有 UI 框架。这套做法省掉了框架运行时和协调开销，代价是 31,046 行界面代码的维护成本——后面「工程评价」会展开。

## 架构：一个扩展，五种执行环境

`manifest.json`（MV3）很克制：`permissions` 只有 `storage` 和 `alarms`，`host_permissions` 只有 `https://app.bilibili.com/*`，`optional_host_permissions` 只有 `https://github.com/*`。没有 `tabs`、没有 `webRequest`、没有 `cookies`。真正干活的内容脚本按七组注入，其中四组声明 `world: "MAIN"`，直接跑在页面自己的 JS 环境里。

![架构：页面 MAIN 世界、隔离世界、后台 SW、沙箱 iframe 与 popup](./images/03-architecture.webp)

五个执行环境各管一段：

1. **页面 MAIN world 脚本**（`cdn.js`、`comment-location.js`、`autoplayExt.js`、`liveScSource.js`）：要动页面自己的播放策略、线路选择、评论属地，必须在页面上下文里执行。它们以经典脚本注入，不受隔离世界的限制。
2. **隔离世界的 `content.js`**：约 34 KB 的入口，`document_start` 同步执行，负责路由判断、读设置、注册字体、藏原版、装全局 CSS、跑足迹心跳；页面代码全部另存为 ES 模块，按路由动态 `import`。
3. **Shadow DOM 界面层**：接管式页面（首页、空间、消息、历史、动态）自己渲染整套 DOM，挂在 `#margin-root` 的开放 Shadow Root 里；换皮式页面（播放、搜索、直播）不重画，只换样式。
4. **background service worker**：`chrome.storage` 的串行读写队列（足迹记账）、alarms 定时、更新检查、给壁纸管理页/导入导出开消息口。
5. **Sandbox iframe**（`wallpaper-stage.html`、`wallpaper-visualizer.html`）：唯一允许 `unsafe-eval` 的地方，用来跑 Wallpaper Engine 的 Scene 包和音频可视化；与父页面只走 `postMessage`，碰不到扩展 API。

外部请求面写死在 CSP 的 `connect-src` 里：`app.bilibili.com`、`api.github.com` / `github.com`、天气用的 `ipwho.is`、`api.open-meteo.com`、`geocoding-api.open-meteo.com`、`www.nmc.cn`。B 站自家的推荐流、历史、动态全部用**页面同源身份**去 `fetch`，所以不需要把 `*.bilibili.com` 写进 host 权限。Firefox 里内容脚本 `fetch` 带不上页面 Cookie（一直显示未登录），入口干脆把 bilibili.com / hdslb.com 的请求改走 `content.fetch`，十几行的补丁。

## 构建：12 个 IIFE、13 个路由模块、1 个懒加载包

`scripts/build.mjs` 不到 200 行，不用任何框架 CLI，直接调 Vite 的 JS API 跑四次 `build()`：

![构建流水线：四次 Vite 打包与三套浏览器产物](./images/04-build-pipeline.webp)

- **12 个 IIFE 入口**：`content`、`courses`、`modalFrame`、`popup`、`background`、`autoplayExt`、`liveScSource`，再加 5 个壁纸脚本（舞台、音频、管理、两个沙箱页）。内容脚本不能是 ES module，所以逐个打成 `format: "iife"`。
- **13 个页面 ES 模块**：`home`、`watch`、`space`、`message`、`history`、`feed`、`detail`、`space-hooks`、`danmaku-jump`、`danmaku-airborne`、`channel-carousel`、`search-exact`、`live-sc`，一次 build 多入口，Rolldown 自动把共享代码拆成 `pages/chunk-*.js`。入口里用 `import(chrome.runtime.getURL('pages/home.js'))` 加载。
- **`flux.js`**：WebGPU 流光背景单独打，约 200 KB，只有用户选到「流光」才动态 import，target 提到 `chrome113`。
- **复制 `public/`** 并生成 `release-history.json`（解析 CHANGELOG 的全部历史版本，供「更新日志」页面展示），同时校验 `CHANGELOG` 的第一节必须就是当前版本。

`build.mjs` 顶部有三个自己写的 Vite 插件，对着源码打补丁：

- **`radiusPlugin`**：扫描所有 CSS 与 TS 里的 `border-radius`，把 `12px` 改写成 `calc(12px * var(--margin-rk, 1))`（设置里的圆角强度滑杆就靠这个变量），并补一行 `corner-shape: squircle`；`≥99px` 或含 `%` 的当成胶囊保持 `round`，已经在同一规则里写了 `corner-shape` 的则跳过。不需要运行时扫 DOM，也不引 per-frame 脚本。
- **`webwallglSandboxPlugin`**：给 `node_modules/webwallgl` 做三处字符串替换——`caches` 探测包 `try/catch`（不透明源会抛 `SecurityError`）、透传 `bake` 参数、把 `scale` 的数值广播转成 `{x,y,z}`。
- **`recordsBasisPlugin`**：把 `three` 的 `KTX2Loader` 资源地址置空，让唱片功能从扩展内 `pages/` 取 Basis 转码器，避免 Vite 再内联一份。

同一份 `dist/` 再出两个包：`margin.zip` 给 Chrome / Edge；`scripts/firefox.mjs` 生成 `margin-firefox.zip`——把 `background.service_worker` 改成事件页 `background.scripts`，删掉 Firefox MV3 不支持的 `sandbox` 页与相关资源（Scene 壁纸在 Firefox 降级为静态封面），补上 gecko id、`strict_min_version: "140.0"` 与数据收集声明（`locationInfo`）。

发布前还有两道门：`release-check.mjs` 校验 `manifest.version`、`package.json`、`CHANGELOG` 三处一致，更新日志只能用白名单里的分类（新增 / 改进 / 修复 / 变更 / 移除 / 安全 / 权限变化 / 已弃用），空分组直接抛错；`security-checks.mjs` 跑 gitleaks、semgrep（含 5 条自定义规则）和依赖漏洞扫描，任一有发现即失败。

## 启动：和闪烁赛跑

B 站是服务端渲染 + 客户端水合的老式页面，扩展在 `document_start` 只有几十毫秒的窗口。MARGIN 的顺序很讲究（`main.ts` 610 行，注释是对着时间线写的）：

![启动：先把原版藏起来，再按路由加载页面模块](./images/05-startup.webp)

1. **藏原版**。入口先挂一段 `HIDE_CSS`：`body > :not([popover]):not([data-margin-ext]):not(canvas):not([id*="vimium"])… { display:none !important }`，`html` 保留滚动（滚动条隐藏），背景按 `prefers-color-scheme` 给 `#111` 或 `#f5f4f1`。白名单点名的 Vimium、Gesturefy、CrxMouse、SmartUp、SurfingKeys 是刻意放行的——这些键鼠扩展的浮层如果被一起藏掉，用户会以为坏了。同一时刻还挂上 `margin-ads-hide` 类，让默认开启的广告隐藏不用等异步设置。
2. **注册字体、全局 CSS、足迹心跳**。`injectFonts()` 插一个 `<link>` 到 `fonts/margin-sc.css`（几十片中文子集字体）和一段西文字体 `@font-face`——Chrome 不认 Shadow Root 里的 `@font-face`，所以字体必须注册在 document 上。
3. **路由判定**。`routes.ts` 里的 `isHome`、`isWatch`、`detailKind`、`spaceMatch` 只吃 `location`，同步出结果，分成 `startWatch` / `takeover` / `startLiveHome` 等分支。
4. **读镜像，先上皮肤**。上次设置的皮肤状态存在 localStorage 的 `margin:skin:<route>` 里。播放页/搜索页的换皮 CSS（`watch.css`、`pages.css`、`detail.css`、`live.css` 四份内联进入口，约 26 KB）同步挂载，不等 `chrome.storage` 的异步读取——所以从首帧就是新皮肤，不会先闪一下原版。
5. **读设置与动态 import**。`loadSettings()` 失败按 100 / 250 ms 重试；页面模块 `load(name)` 失败按 120 / 300 ms 重试，而且重试时给 URL 加 `?retry=n`——失败的 ES 模块会被浏览器 module map 缓存，不加参数永远拿不到第二次机会。
6. **挂载**。`new MarginApp()` / `new WatchSkin()` / `new PageShell()`，接管页把 `#margin-root` 接进 `body`，换皮页只留 `html` 上的几个类名（`margin-watch`、`margin-detail`、`margin-hd-active`…）。

退出路径也留了三条：设置里关掉重设计、链接加 `?margin=off`、或者手动切原版。手动切换会把 `margin:off` 记在 `sessionStorage`，并在左下角留一个「回到映间」小胶囊（GitHub #6 的反馈：切过去就回不来了）。

## 路由：只认地址的状态机

`routes.ts` 106 行，是整个扩展最值得先读的文件。它规定只按 `hostname / pathname / search` 判断页面，**不读 DOM、不 import 其他模块、不散落 hostname 正则**，每个谓词都能传一个假地址做单测。它输出两种分类：

- `SkinKind`：`watch` / `search` / `page` / `live` / `festival`，决定「用哪套皮肤」；
- `DetailKind`：`opus` / `dyn` / `read` / `bangumi`，决定详情页用哪种侧栏。

再往上映射到设置里的五组重设计开关（`RedesignPage`：home / watch / feed / live / 其他 page），用户可以在 `pageOff` 里单独关掉某一类页面。几处边界写得很老练：`/tv/` 是电视剧频道，长得像语言前缀，正则以负向前瞻排除；空间页只接管默认页和自建收藏夹（`ftype=create`），收藏夹、追番、关注列表这些原生子页放回 B 站自己渲染，只套一层配色；原生空间是单页应用，点「主页 / 动态 / 投稿」只改地址不刷新，所以空间页里用 Navigation API 的 `navigatesuccess` 监听，Firefox 没有这个 API 就退回 400 ms 的地址轮询，一旦地址变成映间接管的路径就整页跳转。

## 两套皮肤：换皮与接管

接管八类页面用了两种完全不同的技术路线，这个区分是 MARGIN 能工作的前提：

**换皮（播放 / 搜索 / 直播 / 活动页）**：完全不重画 DOM。`WatchSkin` 只往 `html` 上加类名、注入样式表、挂几个增强模块，原生播放器、弹幕、评论、三连、选集全部照旧。增强逻辑都在旁边：顶栏、网页全屏、HD 分栏（左栏播放器 + 右栏独立滚动的评论/推荐）、自动连播扩展、HDR 增强、弹幕空降与跳跃、屏蔽词过滤、CDN 线路切换。

**接管（首页 / 空间 / 消息 / 历史 / 动态 / 详情）**：原版内容整体隐藏，由 Shadow DOM 重新渲染。`PageShell` 是这一类页面的公共外壳——Shadow DOM、顶栏、背景层、主题切换、设置 / 收藏夹 / 稍后再看抽屉、命令面板全在里面，所以空间页和消息中心的顶栏、配色、昼夜动画跟首页完全一致；首页的 `MarginApp` 是更早写的，自带一套组装逻辑。

为什么不全接管？播放器没法重写：弹幕渲染、HLS / DASH 切换、Seek、画质、字幕都在 B 站那几万行脚本里。换皮是唯一稳的做法。反过来首页这种信息流页面原生 DOM 结构复杂、样式耦合重，重新渲染反而更可控。

## 设计系统：写在 CSS 注释里的规范

`styles/01-base.css` 开头 60 行是整套设计系统的「宪法」：

- **字号**：以 14px 为基准、1.125 的 Major Second 阶梯，只用整数像素（10 / 11 / 12 / 13 / 14 / 16 / 18 / 20 / 24 / 28 / 44 / 56），理由是中文半像素发虚；
- **字体分工**：衬线（Instrument Serif + 霞鹜新致宋）只用于 ≥16px 的标题，无衬线（Geist + 思源黑体）管正文与控件，Geist Mono 只管数字、时间和大写眉标；
- **行高**：中文多行正文 1.6–1.8（引 W3C clreq），两行内标题 1.3–1.45；
- **间距**：4px 网格，12px 以内可用 2 / 6 / 10 半步，12px 以上只走 12 / 16 / 20 / 24 / 28 / 32 / 40 / 48 / 56 / 64 / 80；
- **圆角**：内圆角 = 外圆角 − 间距（Perfect Corner Radius）；
- **阴影**：movements.dev 的 Smooth Shadows，按 size + intensity 合成 6 层软阴影 + 0.5px 发丝环；
- **动效**：150ms 颜色/悬停、200ms 小位移、300ms 面板/卡片、400ms 大块进出，只用两条 ease-out（`cubic-bezier(.23,1,.32,1)` 与 `.77,0,.175,1`），弹性只给滑块和胶囊这类「被拨动」的东西。

`01-base.css` 还解释了一个 Chromium 老毛病：`#margin-root` 宿主固定视口（`position: fixed; inset: 0`），内部 `.app` 改用 absolute 贴满——否则 `html.scrollTop` 同步时合成层会把 Shadow DOM 里的 `.app` 瞬时带偏，嵌套 fixed + 吸顶 `backdrop-filter` 还会掉帧。

主题走 CSS 变量：`--canvas / --surface / --ink / --muted / --faint / --line / --chip / --accent` 一整套亮暗两套，暗色下把阴影 RGB 从 `24 22 20` 翻成 `0 0 0`、发丝环换成白色 12%。`--accent` 可以由壁纸取色（`margin-primary` / `margin-accent-light` / `margin-accent-dark` 三个注入变量），`accent-text` 还单独为小号文字调了对比度（亮色 `#006e9a` ≥4.6:1）。设置模型共 83 个字段，跟外观相关的就有主题、强调色、玻璃风格（soft / liquid / flat）、3 种液态玻璃光学预设、标题字体、等宽数字、正文自定义字体、内容缩放、圆角强度、评论区字号与不透明度、减少动画、控件动画、命令面板速度……

字体是另一个「抠」的例子：西文用 Geist / Geist Mono / Instrument Serif；中文是思源黑体与霞鹜新致宋的子集，按字频切成 **68 片**（两款各 34 片，`fonts/sc/`），`margin-sc.css` 里 68 条 `unicode-range` 的 `@font-face`，浏览器只下载页面出现的字所在的那几片。代价是字体请求数从 7 个涨到 37 个，换来首页字体字节从 3.25 MB 降到 1.68 MB。

## 交互：Ctrl+K 与「液态玻璃」

命令面板（`command-palette.ts`，589 行）是 Raycast 风格的两栏：左栏只管搜索——输入联想、最近搜索、B 站热搜；右栏是 MARGIN 的命令（`Cat` 分搜索 / 跳转 / 操作三类），按 `localStorage` 里记的使用次数排序。键盘 `↑↓` 选、`Tab` 切栏、`↵` 执行、`Esc` 关闭，打开时有弹簧缩放入场，连「搜索框展开时键帽从 `/` 变成 `Esc`」这种形变细节（`cp-morph-kbd`）都做了。设置里可以关掉 `Ctrl+K`（和其他扩展冲突时），`/` 键仍在。

「液态玻璃」不是简单的 `backdrop-filter: blur()`：`liquid-glass.ts` 用 **SVG 位移贴图**模拟折射——按每块玻璃的实际尺寸和光学预设（Apple 极清 / 强折射棱镜 / 轻磨砂水滴）现算 Squircle-Dome 的 Snell SDF 位移图（n=1.5），边缘 R/G/B 三通道按 (1±chrom) 错位做物理色散，中心平坦区零畸变，再配合 `12-materials.css` 里的 135° 对角高光丝和指针光池。注释里专门写了「零常驻 WebGL / rAF 开销」——它是一组 SVG filter + CSS，不是每帧跑 WebGL。悬停菜单用 Amazon 式 safe-triangle 判定，鼠标斜着移向子菜单不会把菜单弄没。

可访问性也不是摆设：命令面板有 `role="dialog"`、`aria-modal`、`combobox / listbox`，`focus-visible` 统一画 2px 强调色环；按 Tab 后在 Shadow DOM 宿主上打 `data-kbd`，让输入框外层的胶囊画聚焦环（输入框本身不画）。

设置面板 1,070 行，83 个字段。有意思的是注释里大量标注「（v0.47，B 站评论建议）」「（#258）」「评论区：想隐藏分区、大会员这些」——设置项基本是跟着 B 站评论区长出来的：字号太小、圆角太圆、连播放页 X/C 加减速 0.1×、Z 键切倍速都是评论里提的。

## 足迹热力图：15 秒一片的时间账本

首页顶部那张「一年里哪些天在刷 B 站」的热力图，背后是全项目最较真的一个子系统——因为多标签页、后台听歌、页面隐藏节流这三个场景很容易把时间算错。

![足迹：页面每 15 秒报一个时间区间，Service Worker 用 15 秒时间片取并集](./images/06-footprint.webp)

**页面端**（`footprint/beat.ts`）：每 15 秒报一次 `{from, to}`，报的是一整段区间而不是「+15 秒」。因为后台标签页的定时器会被浏览器节流到约 60 秒一次，每次报「上次心跳 → 现在」，最长 70 秒。活跃的判定分两种：页面可见时，90 秒内有指针/键盘/滚轮输入，或者有 `video` / `bwp-video` 正在播（静音也算）；页面隐藏时，只有在**有声播放**才算活跃——后台静音预览不计时。`visibilitychange` 和 `pagehide` 会补发不滿 15 秒的尾段。

**后台**（`background/footprint.ts`）：service worker 的串行队列里读改写 `chrome.storage.local`，先夹紧 `to ≤ now + 5s`、`from ≥ to − 70s`，然后把区间拆进 15 秒的时间片：片的中点落在区间里就算这一片活跃，片号存在 `margin:activity-slots` 的 Set 里，已经记过的直接跳过。两个标签页同时开着 B 站，同一片只记一次，两个页面各活跃 47 秒最终只记 45 秒而不是 90 秒。数据结构是 `DayRecord = { s: 本机秒数, f: 首次打开 HH:MM, h: 历史估算秒数, hf: 历史最早 HH:MM }`，按 `YYYY-MM-DD` 存进 `margin:activity`；时间片只保留最近两天。

**历史回填**（`footprint/sync.ts`）：本机计时之外，还可以读 B 站观看历史补全过去。成功间隔 6 小时；失败退避 30 秒 → 2 分钟 → 10 分钟 → 30 分钟；「读到页数上限」不算失败，不重试也不刷接口；未登录 5 分钟后重试。多个标签页用 `navigator.locks` 互斥，Firefox 的 LockManager 解析不了扩展隔离世界的 Promise，退回进程内 `inFlight` 去重。每条历史最多估算 20 分钟，单日累计满 1 分钟才点亮。同步状态存在 `margin:activity-sync-v2`，带版本号——旧版一个可能误报的成功时间戳会被直接丢弃。导入导出都先过 `sanitizeActivity`：日期正则、`HH:MM` 校验、单日秒数上限 86400。

首页那张热力图只是把 `margin:activity` 读出来按天画，没有服务端，没有账号，数据留在 `chrome.storage.local`。

## 动态壁纸与 WebGPU

`wallpaper/` 13 个文件 5,753 行，比很多独立壁纸扩展都大。它管理的不是几张内置图，而是**本地壁纸库**：

- `we-scanner.ts`（716 行）用 `FileSystemDirectoryHandle` 或 `FileList` 递归扫描目录，识别 Wallpaper Engine 的 `project.json`（标题、类型、预览图、workshopid、scheme 颜色、preset、dependency），分成 video / scene / image / web 四类；会主动跳过 `node_modules`、`$recycle.bin` 以及 Steam 的 `common` / `shadercache` / `depotcache` 等「噪声目录」——用户选 `D:\Steam` 时不至于钻进几十万个游戏文件。预览图和主文件永远懒加载。
- `pkg-scene.ts`（980 行）解析 WE 的 `.pkg` 场景包索引，限制单条目的字节数，解析 preset 与依赖。
- `stage.ts`（934 行）在 `sandbox` iframe 里渲染 Scene 壁纸（WebGL2），父页面只通过 `postMessage` 发配置、收播放状态；`visualizer-sandbox` 做音频可视化。
- `manager.ts`（1,752 行）管导入/修复任务、轮换、音频控制、stage 预览、缩略图生成与取色。

「流光」背景是单独的 WebGPU 实现：`bg/flux/` 四个 WGSL 文件（`sim / dots / fade / composite`）加 `index.ts`，24,000 个粒子在旋度噪声流场里漂移带拖尾，用 `vgpu`（vercel-labs，MIT）做计算与渲染。它故意画到一张不进 DOM 的 WebGPU 画布上，再上传成 WebGL 纹理——这样热力图玻璃、昼夜渐变、滚动暂停全部沿用原来的 GL 管线，不用为两种画布写两套逻辑。还顺手绕了 Windows 上一个 Chromium 的坑：`requestAdapter()` 的 `powerPreference` 会被忽略并往控制台打警告（crbug.com/369219127），所以 Windows 上干脆不传这个参数，平台判断用扩展自带的 `getPlatformInfo()` 而不是会被冻结的 UA。

## 权限与隐私：只申请两个权限

把 `manifest.json` 摊开看：

| 项目 | 内容 |
| --- | --- |
| `permissions` | `storage`、`alarms` |
| `host_permissions` | `https://app.bilibili.com/*` |
| `optional_host_permissions` | `https://github.com/*` |
| `content_scripts` | 7 组，其中 4 组 `world: "MAIN"` |
| `sandbox` | 2 个壁纸页面（`unsafe-eval`） |
| `minimum_chrome_version` | 111（流光那段要 113） |

没有 `tabs`、`scripting`、`webRequest`、`cookies`、`identity`、`unlimitedStorage`。原因前面提过：内容脚本本来就跑在 B 站页面里，DOM 和同源 `fetch` 都不需要额外权限；本地数据用 `chrome.storage.local` 的默认配额足够。唯一需要「离开页面」的请求是 App 推荐流（`app.bilibili.com` 扫码授权）和更新检查（GitHub，默认用可选权限，用户不授权时只能从 Releases 页面取版本）。

天气是唯一会把数据发出去的日常功能：天气卡默认开着，但任何对外请求都要先由用户允许「外部服务」（`privacyExternal` 默认关闭）；定位用 IP（`ipwho.is`）粗定位到城市，不调用浏览器定位权限；预报走 Open-Meteo，预警走中国气象网。关掉天气卡就不再请求。`PRIVACY.md` 把这些逐条写清楚了，`SECURITY.md` 写了漏洞报告流程，仓库还有 gitleaks 与 semgrep 检查。

设置与足迹只写本机：`chrome.storage.local` 存足迹、同步状态；localStorage 存皮肤镜像、命令使用次数、搜索历史（最多 8 条、30 天）。没有账号系统、没有遥测、没有服务端。

## 性能：从 447 KB 到 34 KB，以及代价

项目有一份很少见的习惯：每次大改性能都写测量记录，放在 `docs/performance-*.md`，共 5 份。v0.31.0 那份写得最完整，数字都标了测量环境和「只用于前后对比」：

![性能：入口脚本 -92%，字体 -48%，接管页挂载多出约 100ms](./images/07-performance.webp)

| 指标 | 之前 | 之后 | 变化 |
| --- | ---: | ---: | ---: |
| `content.js`（每个 B 站页面都跑） | 447.5 KB | 34.0 KB | −92% |
| 首页实际执行的 JS | 447.5 KB | 325.4 KB | −27% |
| 首页字体字节 | 3.25 MB | 1.68 MB | −48% |
| 首页挂载时间 | 162 ms | 259 ms | +97 ms |
| 播放页换皮 CSS | 153 ms | 139 ms | −14 ms |

做法就是前面架构里说的路由拆包：入口只留路由、设置、字体注册、足迹心跳、原版拦截和 26 KB 的换皮 CSS；首页、播放页各自 `import` 自己的模块和共享 chunk。不接管的页面（专题、活动页、关掉映间时）从 447 KB 降到 34 KB。代价是接管页挂载慢了约 100 ms——作者在文档里直接写了原因：单是动态 import 一个空模块，在这台 2 核 ARM 沙箱上要 22–90 ms（扩展资源要走浏览器进程取回），并注明「真实桌面机器应该小得多，未在真机上测」。

另外两项改动没有图表但影响很大：新增 `content/sched.ts`，全页面共用一个 `setTimeout` 调度器，页面隐藏时暂停所有周期任务、回到前台过期任务只补跑一次、到期时间相近的合并唤醒，6 处 `setInterval` 全部改掉；8 个 `MutationObserver` 逐个缩范围（原版脚本拦截看 document 子树是必须的，其余只看一两个属性）。开场引擎 28.7 KB、ID 卡二维码库 20.6 KB 也改成用到才加载。

## 质量与节奏：55 天 192 个版本

`tests/` 里 181 个文件、26,496 行：174 个 `*.mjs` 场景脚本（`tests/mocks.mjs` 起一个离线伪造的 B 站，Playwright 逐个跑页面），5 个 `*.ts` 的 vitest 纯函数单测（batch、cdn、comment-location、app-feed-time、classic-sources 等）。场景脚本的文件名就是它守的那个问题：`mount-timing.mjs`、`danmaku-airborne.mjs`、`frame-budget.mjs`、`watch-auto-mode.mjs`、`favorites-subscriptions.mjs`……几乎每个 GitHub issue 修复都会配一个。

![节奏：上线第一周 109 个版本，之后收敛到每周 3–9 个](./images/08-release-rhythm.webp)

发布节奏夸张得不像个人项目：10-27 发布 v0.1.0，第一周（W44）发了 109 个版本，5 天后到 v0.6.65；11 月放缓到每月 88 个；12 月前 20 天 12 个。CHANGELOG 双语各一份、816 条变更、严格按分类分组，构建时还会把整份 CHANGELOG 解析成 `release-history.json` 放到扩展里当「更新日志」页。版本号用双轨：`version_name` 是三位 SemVer（`0.7.60`），`manifest.version` 是 Chromium 要求的数字版本（`0.70.60`），本地调试可再加第四段 `marginLocalRevision`。仓库里 `build.yml`、`smoke.yml`、`edge-retry.yml`、`amo-publish.yml`、`gitee-mirror.yml` 五个工作流，以及 Chrome / Edge / Firefox / Gitee 四个发布脚本。

## 工程评价

**值得学的**

- **权限与架构同构**：只申请两个权限不是省事，而是架构选择的结果——内容脚本跑在页面里、用同源身份取数、渲染放 Shadow DOM、重活放 sandbox，所以不需要「万能权限」。对做扩展的人来说，这张权限表比任何功能介绍都有说服力。
- **换皮与接管分开**：能改样式的页面绝不重画 DOM（播放页），必须重画的页面才用 Shadow DOM（首页）；两条路线各自抽象成 `WatchSkin` / `PageShell`，新页面照着接就行。
- **启动路径对着闪烁写**：HIDE_CSS 的第三方扩展白名单、localStorage 皮肤镜像、内联 26 KB 换皮 CSS、`?retry` 绕 module map 缓存——每一条都对应一个具体故障，注释里写了原因。
- **把权衡写进文档**：性能文档不止放数字，还放「为什么变慢了」「环境是什么」「没测什么」；`DATA-PLAN.md` 式的决策记录在 `README` / `CONTRIBUTING` / 代码注释里随处可见。
- **测量先于优化**：先量出 447 KB 是问题、再拆路由；字体切片后总量变大也照写不误，只讲清「浏览器只下用到的片」。

**代价与限制**

- **无框架的账单**：31,046 行界面代码全部手写 DOM、手写清理，组件间的状态传递靠函数参数与回调，依赖 83 个字段的 `Settings` 和严格的注释规范维持一致性。读代码时经常要在 1,000 行以上的单文件里找入口（`app.ts` 1,238 行、`watch.ts` 1,091 行、`settings-panel.ts` 1,070 行）；新人上手成本高，重构也只能靠测试兜底。
- **对 B 站 DOM 的依赖**：换皮路线完全依赖原站选择器与类名，B 站改版就得跟着修；174 个场景测试是安全网，但测试本身也跟着 DOM 走。
- **包体不小**：14.7 MB 的 zip（Firefox 14.4 MB），大头是两套中文字体 4 MB 和壁纸 / three 相关；拆包只解决了「每个页面都跑」的入口，字体总字节反而变大了。
- **浏览器覆盖有限**：只测 Chromium 111+ 与 Firefox 140+，Safari 不支持；Firefox 的 Scene 壁纸降级成静态封面，LockManager 等 API 还要逐个写降级分支。
- **注释高度「项目内化」**：大量 `#258`、`v0.47`、`评论区` 这样的注记，只有跟着 issue 一路看下来的人才能完全读懂；对外部读者，它们是线索也是噪音。

## 结语

如果只看功能列表，映间 MARGIN 像是一个「B 站美化包」；翻完 6 万行代码会发现，它真正花力气的地方都在不显眼处：**用 12 个 IIFE 和 13 个路由模块把入口压到 34 KB、用 15 秒时间片把多标签页的活跃时间算准、用 SVG 位移贴图而不是 WebGL 去做液态玻璃、用一份 106 行的路由文件收拢所有页面判断**。这些东西截图上看不出来，但决定了它在 B 站改版、浏览器升级、用户开十几个标签页时还能不能稳住。

项目地址：<https://github.com/jiuyang5354/bilibili-margin>（MIT，v0.70.60）。想读源码的话，建议从 `src/content/routes.ts`、`src/content/main.ts`、`src/shared/activity.ts` 这三个文件开始——一篇是地图，一篇是开场，一篇是最较真的账本。
