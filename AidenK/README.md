# i短剧（idj）插件仓库

## ThisAV（thisav33.net） · 1.0.0

- 插件 id：`com.thisav.video`
- 类型：video（成人内容，`adult: true`）
- 文件：`thisav-video-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/thisav-video-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/thisav-video-subscription.json

### 更新记录

- 1.0.0 新站点接入：ThisAV（MissAV/nJAV 镜像系），`/dm{数字}` 前缀自动剥离归一化，id 用番号。
- 分类：最近更新（首页）/新作上市/无码影片，`?page=N` 分页；搜索走 `/cn/search/{关键词}`；无需登录。
- 播放：详情页静态多路提取 HLS（m3u8 直链/字段/base64/packed 还原/surrit playlist），带 Referer/UA；广告与站外下载链接过滤，不模拟点击。
- 离线校验与冒烟通过，待真机验证（播放源提取、封面 CDN 域名）。

## 废文网（废文.com / SosadFun） · 1.0.0

- 插件 id：`com.sosadfun.novel`
- 类型：novel（成人内容，`adult: true`）
- 文件：`sosadfun-novel-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/sosadfun-novel-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/sosadfun-novel-subscription.json

### 更新记录

- 1.0.0 新站点接入：废文网 SosadFun，主域名废文.com，备用废文.net/.link、www 版与 sosad.fun 自动切换并记住可用域名。
- 频道分类（首页动态发现）+ 搜索 + 作品详情/章节目录 + 正文；搜索与书库需注册账号，插件内 WebView 登录（`loginUrl`），Cookie 由宿主持久化。
- 未登录可逛公开频道与公开章节；未登录搜索会提示登录。
- 离线校验与冒烟通过，待真机验证（登录态、搜索结果、受限章节）。

## 海棠文学（haitang30.com） · 1.0.1

- 插件 id：`com.haitang30.novel`
- 类型：novel（成人内容，`adult: true`）
- 文件：`haitang30-novel-1.0.1.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/haitang30-novel-1.0.1.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/haitang30-novel-subscription.json

### 更新记录

- 1.0.1 修复真机乱码：站点 HTTP `Content-Type` 不带 charset（页面 meta 才是 `charset=gbk`），宿主只按响应头猜编码、把 GBK 正文按 UTF-8 解码。改为 `responseType: base64` 取原始字节，插件内用 GBK 表反查解码（含符号/假名等 430 个表外字）；真实页面（分类/搜索/详情/目录/正文）离线回放零乱码。
- 1.0.0 新站点接入：海棠文学成人小说源，11 个分类（精品文学/都市言情/穿越/女生频道等）+ 10 个排行榜（最近更新/最新入库/点击·推荐总榜/完本等），均可翻页。
- 搜索实测必须 GBK 编码（UTF-8 关键词返回 0 条），插件内置 Unicode→GBK 编码表。
- 详情与全部章节目录同页解析（旧→新，避开顶部「最新章节」倒序重复）；正文段落化并过滤导航文字；封面按 `img.haitang30.com/image/{id/1000}/{id}/{id}s.jpg` 拼图。
- 章节页标题带 `(1/2)`，实测 `_2.html` 与 `page=2` 均无第二页，正文按页面实际内容返回。
- 离线冒烟（首页/分类/排行榜/搜索/详情/目录/正文）与宿主体检通过；1.0.0 真机发现乱码，1.0.1 已修，待真机复验。

## 耽美小说网（m.blxsw.cc） · 1.0.0

- 插件 id：`com.idj.blxsw`
- 类型：`novel`（小说）
- 文件：`blxsw-novel-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/blxsw-novel-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/blxsw-novel-subscription.json

### 更新记录

**1.0.0**
- 新站点接入：`m.blxsw.cc` 耽美小说网，BL/GL 完本文库（EmpireCMS 模板，与福书网同构）。
- 分类分两组：**频道**（现代都市 / 古代架空 / 穿越重生 / 玄幻灵异 / 推理悬疑 / 网游竞技 / BL同人 / GL百合 / 无CP向）＋ **精选·排行**（本站推荐 / 最新更新 / 热门总榜 / 周排行 / 月排行）。
- 搜索走站点 `POST /e/search/index.php`，拿 `searchid` 后按 `result/index.php?page=N` 翻页；实测「快穿」1536 条、77 页。
- 书页是「整本按字符分页」的全本阅读：第一页同时是详情页和正文开头，第 N 页 = `/{频道}/{id}_(N-1).html`，每页约 8.7 千字，页内用「第 N 章」小标题分段，所以章节模型 = 页（第 N 页），正文标题带上该页里的章号。
- 详情解析作者 / 状态（完结·连载）/ 更新时间 / 简介（自动切掉「总书评数…文章积分」和正文），标签补频道名 + 状态 + 「内容标签」。
- 站点没有封面图，卡片走宿主默认占位；无登录、无 Cloudflare。
- 本地实测：首页 36 条、频道首页 30 条 / 共 125 页（BL同人 3721 本）、搜索两页各 20 条、详情 272 页、正文第 1 / 3 页均取到段落。

## 香香腐宅（boylove.cc / fuloveboy6.com） · 1.0.2

- 插件 id：`com.idj.boylove`
- 类型：`comic`（漫画）
- 文件：`boylove-comic-1.0.2.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/boylove-comic-1.0.2.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/boylove-comic-subscription.json

### 更新记录

**1.0.2**
- 分组「推荐」改名「**精选**」（仍是站点人气排序），其余分组不变。
- 切换分组提速：接口结果按 URL 缓存 2 分钟、同一请求并发合并；首页/分组加载后空闲 1.2s 起逐个预热其余分组。
  - 实测（本地直连站点）：切回看过的分组 400ms → 0ms；空闲几秒后所有分组都是 0ms；首次切换仍约 360ms（站点单次接口耗时，无法再压）。

**1.0.1**
- 「分组」按需求收敛为 4 个：**推荐 / 连载中 / 已完结 / 全部漫画**（推荐=站点人气排序）。
- 没有最新话标题的条目兜底显示「连载中」，卡片不再出现空白的第二行。

**1.0.1**
- 分类改成三组 tab：**BL 卡通 / BL 欧美 / BL 华人**，组内按站点自己的标签铺子分类。
- 站点标签参数是 `s_type=tag&s_tid={tagid}`（只传 `s_tid` 服务端会忽略），并且每个频道各有一套标签，所以子分类按频道分别取。
- 子分类只保留真有内容、且确实能筛出差异的：BL卡通 → 成人动画 / 成人卡通 / 720p；BL欧美 → 成人动画 / 成人卡通 / 中文字幕；BL华人 → 韩国 / 日本 / 720p。
- 12 个分类全部真站跑通（BL卡通 227 部、BL欧美 433 部、BL华人 1591 部，子分类 10~1591 部不等）。

**1.0.0**
- 新站点接入：耽美 BL 条漫站，入口 `boylove.cc`，`fuloveboy6.com` 为主域，`takufu.net` / `l04lov.com` 做自动回退（入口域名在部分网络被污染）。
- 4 个分组：推荐 / 连载中 / 已完结 / 全部漫画（站点「地区」筛选参数自身失效，未纳入）。
- 搜索、详情（作者/简介/题材标签/完整话目录）、整话读图全通；VIP 锁章给明确提示而不是空图。
- 卡片竖版海报，文案「更新至第 N 话」/「完结」。

## 腐漫画（fumanhua.net） · 1.0.2

- 插件 id：`com.idj.fumanhua`
- 类型：`comic`（漫画）
- 文件：`fumanhua-comic-1.0.2.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/fumanhua-comic-1.0.2.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/fumanhua-comic-subscription.json
- 站点：https://www.fumanhua.net/list/danmei/

### 更新记录

**1.0.2**
- App 顶部第 1 个「推荐」是宿主自己的首页，插件不再重复出「推荐」，分组改为 **今日更新 / 今日热门 / 近期更新 / 阅读排行**（共 5 个 chip）。
  - 今日更新 / 近期更新 = `/update/` 最新更新页（按日期切两档）；今日热门 = 首页「今日热门」；阅读排行 = `/rank/`（日漫榜等 96 部）。

**1.0.1**
- 分组按站点栏目重排为 **推荐 / 今日更新 / 今日热门 / 近期更新**：
  - 推荐 = 首页「站长推荐」（30 部），今日热门 = 首页「今日热门」（12 部）
  - 今日更新 = `/update/` 最新更新页里「最新那一天」的作品（约 40 部）
  - 近期更新 = `/update/` 整页最近更新的作品（60 部）
- 切换分组提速：HTML 按路径缓存 2 分钟 + 同请求并发合并，卡片解析结果另行缓存；首页/分组加载后空闲 1.2s 起预热首页板块。
  - 实测（本地直连）：切回看过的分组 80~130ms → 0ms；首次切到「推荐」104ms（首页需下载一次，慢网下由预热兜住）。
- 修掉一处误判：首页 `<title>` 本身含「腐女最喜欢的漫画网站」口号，原来的兜底页判断会把正常首页当兜底页，导致板块为空。

**1.0.0**
- 新站点接入：耽美 BL 条漫，服务端渲染站，无 App 接口，全部按 HTML 解析。
- 4 个分组：推荐（最新更新，100 部）/ 连载中 / 已完结 / 全部漫画（各 60 部一页）。
- 搜索、详情（作者/类别/状态/完整话目录）、整话下拉读图全通；话目录已从站点的倒序改成 第01话 → 最新。
- 站点 https 在部分网络会被 volcengine 边缘返回 503（http 正常），插件自动在 https / http 之间回退并记住能通的一套。
- 站点对不存在页面返回 200 + 一张 87 部的大杂烩页，插件按标题识别并当作不存在。

## 港剧网 · 1.0.2

- 插件 id：`com.idj.gangjuwang`
- 文件：`gangjuwang-1.0.2.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/gangjuwang-1.0.2.idjplugin
- 站点：https://www.gangjuwang.tv

### 更新记录

**1.0.2**
- 修复搜索：站点搜索页字段位是「关键词 + 13 个短横线」，前面不带 `-`；1.0.1 多写了一个前导短横线，站点返回 200 但结果区为空，等于搜不到东西。
- 翻页同步修正为 `/search/{关键词}----------{页码}---.html`。

**1.0.1**
- 修复部分作品封面空白：豆瓣代理图按图床给 Referer，封面兜底取 `data-original`。

**1.0.0**
- 首个版本：首页、分类（39 项）、搜索、详情、多线路播放、筛选面板。


## 泰剧TV · 3.2.3

- 插件 id：`com.idj.tjtv`
- 文件：`taijutv-3.2.3.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/taijutv-3.2.3.idjplugin
- 卡片口径：封面下一行只有剧集写 `remarks`（更新至N集 / 全N集），电影与单集整行留空，不发 tags、不给 episodeCount
- 3.2.3 只做加载提速，卡片与字段口径同 3.2.2：
  - 列表补集数的详情请求并发 3 → 12，整盘预算 5s → 1.5s（慢站点不再拖整页）
  - 页面内存缓存：首页/列表 60s、详情页 3min，同 URL 并发请求合并
  - 集数缓存整盘只读一次、补完写回一次（原来每条都全量重写）
  - 播放页 m3u8 清单缓存 5min；实测首页 2.2s→1.6s、频道/筛选/搜索 1.3s→0.5s、列表点详情 ≈0.01s

## TIBIU漫画在线（comic.tibiu.net） · 1.1.0

- 插件 id：`com.idj.tibiu`
- 类型：`comic`（漫画）
- 文件：`tibiu.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/tibiu.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/tibiu-subscription.json
- 状态：从 1.0.1 重新开始，**1.1.0 只改分组**：推荐（今日精选 / 最近更新 / 飙升榜）+ 榜单（人气 / 月票 / 收藏 / 今日 / 本周 / 本月 / 上升），其余逻辑（详情、搜索、读图、筛选面板）与 1.0.1 一致。

## 看剧AI（kanju2.ai） · 1.0.0

- 插件 id：`com.kanju2.video`
- 文件：`kanju2-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/kanju2-1.0.0.idjplugin
- 站点：https://www.kanju2.ai

### 更新记录

**1.0.2**
- App 顶部第 1 个「推荐」是宿主自己的首页，插件不再重复出「推荐」，分组改为 **今日更新 / 今日热门 / 近期更新 / 阅读排行**（共 5 个 chip）。
  - 今日更新 / 近期更新 = `/update/` 最新更新页（按日期切两档）；今日热门 = 首页「今日热门」；阅读排行 = `/rank/`（日漫榜等 96 部）。

**1.0.1**
- 分组按站点栏目重排为 **推荐 / 今日更新 / 今日热门 / 近期更新**：
  - 推荐 = 首页「站长推荐」（30 部），今日热门 = 首页「今日热门」（12 部）
  - 今日更新 = `/update/` 最新更新页里「最新那一天」的作品（约 40 部）
  - 近期更新 = `/update/` 整页最近更新的作品（60 部）
- 切换分组提速：HTML 按路径缓存 2 分钟 + 同请求并发合并，卡片解析结果另行缓存；首页/分组加载后空闲 1.2s 起预热首页板块。
  - 实测（本地直连）：切回看过的分组 80~130ms → 0ms；首次切到「推荐」104ms（首页需下载一次，慢网下由预热兜住）。
- 修掉一处误判：首页 `<title>` 本身含「腐女最喜欢的漫画网站」口号，原来的兜底页判断会把正常首页当兜底页，导致板块为空。

**1.0.0**
- 新站点接入：站点 SPA 的 `/v1` 签名接口（HMAC 头）全部打通。
- 9 组 60 分类：推荐 12 片单、本周追剧 4 类、7 个频道细分。
- 卡片走竖版海报 + 一行更新状态；登录后收藏/历史双向同步。

## 懂片帝 · 1.6.0

- 插件 id：`com.dongpian.video`
- 文件：`dongpiandi-1.6.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/dongpiandi-1.6.0.idjplugin
- 站点：https://dongpian15.com

### 更新记录

**1.6.0**
- 新增「推荐」分组：热门影片、大家都在看、国产新剧、韩剧在追、日剧上新、美剧续看、高分电影、电影热播、院线热映、即将上映、冷门好片、动画连载。
- 电视剧加「古装剧」「悬疑剧」，电影加「动画电影」「剧情片」，纪录片精简为国产/英国。
- 分类总数 60（宿主上限），实测每个分类都有数据且能翻页。

**1.5.0**
- 收藏与观看进度改成双向同步：登录后站点收藏/历史自动拉进 App；App 里点收藏、看剧进度会写回站点（/v1/users/me/library/sync 操作队列）。
- 详情页会把卡片信息（标题/封面/类型/地区/年份）缓存到本地存储，回写时不必再拉一次详情。

**1.4.0**
- 卡片呈现对齐「泰剧TV 3.2.2」：竖版海报卡，标题下只留一行更新状态。
- 文案规则：连载「更新至N集」、完结「全N集」、综艺「第N期」；电影等无集数条目整行留空。
- 不再拼年份/地区进副标题，不再下发 tags / subtitle / episodeCount；分组、筛选、搜索、播放与 1.3.0 一致。

**1.3.0**
- 列表卡片改横版 16:9 大卡（Netflix 式观感），每行两列、卡片更宽。
- 封面优先取站点横版剧照（1280×720 / 1920×1080），无横图的条目退回竖版海报居中裁切。
- 分组、筛选、搜索、详情、播放逻辑与 1.2.0 完全一致。

**1.2.0**
- 分组调整为：本周追剧、电视剧、电影、短剧、动漫、综艺、纪录片、体育；筛选面板保持上一版不变。
- 「本周追剧」四个子类：电视剧、电影、动漫、综艺，按站点最新更新排序，可翻页。
- 其余分组保留题材/地区细分，合计 49 个子分类，全部实测有数据。

**1.1.0**
- 「推荐」分组拆成 12 个片单：热门影片、大家都在看、韩剧在追、日剧上新、美剧续看、国产新剧、高分电影、电影热播、院线热映、即将上映、冷门好片、动画连载；每个片单都接站点 `browse` 参数，可继续翻页（每页 20 条）。
- 其他分组补细分：电视剧（国产/韩/日/美/港/台/泰/英）、电影（动作/喜剧/爱情/科幻/悬疑/犯罪/恐怖/战争）、短剧（逆袭/重生/战神/甜宠/古装/都市/穿越）、动漫（日漫/国漫/欧美/热血/恋爱）、综艺（真人秀/选秀/脱口秀/竞技/情感）、纪录片（国产/英国/美国）、体育（足球/篮球）。
- 分类总数 57（宿主上限 60），全部子类实测均能出 20 条并支持下一页。

**1.0.0**
- 首个版本：推荐流、频道分类、六行筛选、搜索与联想词、详情（长剧自动补页）、多线路播放（4K/官方票据/直连 m3u8 排序）、弹幕。
- 登录：`loginUrl` 网页登录 + 粘贴 Cookie 两条路；登录后读取云端观看历史与收藏，匿名会话不覆盖账号。
- 接口走站点 `x-ai-movie-*` HMAC 签名，密钥取自当前前端 bundle。

## TIBIU小说在线（comic.tibiu.net/book） · 1.0.0

- 插件 id：`com.idj.tibiu.novel`
- 类型：`novel`（小说）
- 文件：`tibiu-novel-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/tibiu-novel-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/tibiu-novel-subscription.json
- 站点：https://comic.tibiu.net/book（TIBIU 的小说分区，与「TIBIU漫画在线」同站不同区）

### 更新记录

**1.0.2**
- App 顶部第 1 个「推荐」是宿主自己的首页，插件不再重复出「推荐」，分组改为 **今日更新 / 今日热门 / 近期更新 / 阅读排行**（共 5 个 chip）。
  - 今日更新 / 近期更新 = `/update/` 最新更新页（按日期切两档）；今日热门 = 首页「今日热门」；阅读排行 = `/rank/`（日漫榜等 96 部）。

**1.0.1**
- 分组按站点栏目重排为 **推荐 / 今日更新 / 今日热门 / 近期更新**：
  - 推荐 = 首页「站长推荐」（30 部），今日热门 = 首页「今日热门」（12 部）
  - 今日更新 = `/update/` 最新更新页里「最新那一天」的作品（约 40 部）
  - 近期更新 = `/update/` 整页最近更新的作品（60 部）
- 切换分组提速：HTML 按路径缓存 2 分钟 + 同请求并发合并，卡片解析结果另行缓存；首页/分组加载后空闲 1.2s 起预热首页板块。
  - 实测（本地直连）：切回看过的分组 80~130ms → 0ms；首次切到「推荐」104ms（首页需下载一次，慢网下由预热兜住）。
- 修掉一处误判：首页 `<title>` 本身含「腐女最喜欢的漫画网站」口号，原来的兜底页判断会把正常首页当兜底页，导致板块为空。

**1.0.0**
- 首个版本：推荐（最近更新 / 完结精选）、榜单（人气 / 收藏 / 月票 / 打赏）、分类（BL / BG / GL / GG / 福书），共 11 个分类。
- 搜索、详情（含全量目录）、正文阅读全部走站点 `index.php/api/book/*` JSON 接口。
- 筛选面板：排序（最新 / 热门 / 收藏 / 评分）、进度、分类；站点的题材/字数/资费筛选接口不支持，未做。

## 福书网（m.fushuw.org） · 1.0.0

- 插件 id：`com.idj.fushuw`
- 类型：`novel`（小说）
- 文件：`fushuw-novel-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/fushuw-novel-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/fushuw-novel-subscription.json
- 站点：https://m.fushuw.org（福书网手机版，桌面同源 https://www.fushuw.org，封面图在这个域）

### 更新记录

**1.0.2**
- App 顶部第 1 个「推荐」是宿主自己的首页，插件不再重复出「推荐」，分组改为 **今日更新 / 今日热门 / 近期更新 / 阅读排行**（共 5 个 chip）。
  - 今日更新 / 近期更新 = `/update/` 最新更新页（按日期切两档）；今日热门 = 首页「今日热门」；阅读排行 = `/rank/`（日漫榜等 96 部）。

**1.0.1**
- 分组按站点栏目重排为 **推荐 / 今日更新 / 今日热门 / 近期更新**：
  - 推荐 = 首页「站长推荐」（30 部），今日热门 = 首页「今日热门」（12 部）
  - 今日更新 = `/update/` 最新更新页里「最新那一天」的作品（约 40 部）
  - 近期更新 = `/update/` 整页最近更新的作品（60 部）
- 切换分组提速：HTML 按路径缓存 2 分钟 + 同请求并发合并，卡片解析结果另行缓存；首页/分组加载后空闲 1.2s 起预热首页板块。
  - 实测（本地直连）：切回看过的分组 80~130ms → 0ms；首次切到「推荐」104ms（首页需下载一次，慢网下由预热兜住）。
- 修掉一处误判：首页 `<title>` 本身含「腐女最喜欢的漫画网站」口号，原来的兜底页判断会把正常首页当兜底页，导致板块为空。

**1.0.0**
- 新站点接入：耽美/BL 完本文库，9 个频道（现代都市/古代架空/穿越重生/玄幻灵异/推理悬疑/网游竞技/BL同人/GL百合/无CP向）+ 精选（本站推荐/最新更新）+ 排行（总/周/月）+ 年度（2023/2024/2025），共 17 个分类。
- 搜索走站点 EmpireCMS 表单（只能 POST，302 带 searchid），结果 10 条/页、可翻页。
- 站点没有章节目录：书页是整本按字符分页的全本阅读，章节按「第 N 页」呈现，正文连续、广告与页选择器已剔除。
- 列表页无封面，卡片为纯文字卡；详情页有封面的书才下发封面。

## 香香腐宅小说（boylove.cc / fuloveboy6.com） · 1.0.0

- 插件 id：`com.idj.boylove.novel`
- 类型：`novel`（小说）
- 文件：`boylove-novel-1.0.0.idjplugin`
- 直链：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/boylove-novel-1.0.0.idjplugin
- 单插件订阅：https://raw.githubusercontent.com/Xg-ju/iduanju-plugins/main/AidenK/boylove-novel-subscription.json

### 更新记录

**1.0.0**
- 新站点接入：香香腐宅小说频道，与漫画插件同一套 JSON 接口，只把「类型固定位」从 1 换成 2。
- 8 个分组：全部小说 / 连载中 / 已完结 / 人气榜 / 耽美 / 甜文 / 娱乐圈 / 穿越快穿。
- 搜索（`type=2`）、详情（作者 / 狀態 / 简介 / 封面）、目录（一次拉全并按 `sort` 排序）、整章正文直读。
- 正文按 `<br>` 还原段落，剔除「下方广告 / 每月运营成本」行，单段超 2 万字按句号切。
- 入口 `boylove.cc`，`fuloveboy6.com` 主域，`takufu.net` / `l04lov.com` 自动回退；四个入口已在真站跑通首页、8 个分组、搜索、两本书详情/目录/正文。

## 索引

`index.json` 记录各插件当前版本与下载直链，可用于 App 内的版本比对。
