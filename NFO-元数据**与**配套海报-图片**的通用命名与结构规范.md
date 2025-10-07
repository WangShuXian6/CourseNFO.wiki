下面这份是面向 **Kodi / Emby / Jellyfin / Plex** 等常见媒体库的**NFO 元数据**与**配套海报/图片**的通用命名与结构规范（实践友好版）。你可以直接套用到课程/培训视频的“按电视剧展示”方案里。

# 1) NFO 是什么

* 纯文本 **XML**，为视频或剧集提供标题、剧情简介、季/集编号、演员、首播日期、评分、唯一ID等元数据。
* **编码**：用 **UTF-8（无 BOM）** 最稳妥。
* 放置位置：与视频文件同目录（**电影**：与单个影片同目录；**电视剧**：剧集同目录 + 剧集根目录一个 `tvshow.nfo`）。

---

# 2) 目录与命名总览

## 2.1 电影（单片）

```
Movies/
  Inception (2010)/
    Inception (2010).mkv
    Inception (2010).nfo         ← 或者 movie.nfo（两者常见，二选一保持一致）
    poster.jpg                    ← 竖版2:3海报（最常用）
    fanart.jpg                    ← 横版16:9背景/剧照
    clearlogo.png                 ← 透明片名Logo（可选）
    clearart.png                  ← 透明角色剪影（可选）
    banner.jpg                    ← 横幅（可选，~1000×185）
    landscape.jpg                 ← 横向缩略（可选）
    discart.png                   ← 光盘图（可选，正方形）
    extrafanart/                  ← 额外背景（可选）
      fanart1.jpg
      fanart2.jpg
```

## 2.2 电视剧（推荐给“课程→按剧集展示”）

```
TV/
  Show Name/                      ← 剧集根目录（课程名）
    tvshow.nfo                    ← 整部剧/整门课的NFO
    poster.jpg                    ← 剧级海报（竖版）
    fanart.jpg                    ← 剧级背景（横版）
    clearlogo.png                 ← 透明Logo（可选）
    banner.jpg                    ← 横幅（可选）
    landscape.jpg                 ← 横向缩略（可选）
    season01-poster.jpg           ← 第1季海报（可选）
    season-all-poster.jpg         ← 统一季海报（可选）
    Season 01/                    ← 用“Season 01 / Season 02 …”最兼容；花絮/导学用 Season 00
      Show Name S01E01.mkv
      Show Name S01E01.nfo        ← 与剧集同名的NFO（强烈推荐）
      Show Name S01E01.jpg        ← 该集缩略图（或：Show Name S01E01-thumb.jpg）
      Show Name S01E02.mkv
      Show Name S01E02.nfo
      Show Name S01E02.jpg
    Season 00/
      Show Name S00E01.mkv
      Show Name S00E01.nfo
```

> **多版本同一集（1080p/4K）**：最省心做法是**为每个版本各放一份同名 NFO 与同名 JPG**（复制即可），避免解析器只匹配到其中一个。

---

# 3) 图片类型与建议尺寸（通用）

| 类型     | 文件名（常见）                 | 比例 / 常用尺寸（建议）                   | 说明       |
| ------ | ----------------------- | ------------------------------- | -------- |
| 海报     | `poster.jpg`            | **2:3**（如 1000×1500, 2000×3000） | 列表主图，最重要 |
| 背景/剧照  | `fanart.jpg`            | **16:9**（1920×1080，或 3840×2160） | 详情背景     |
| 横幅     | `banner.jpg`            | ~**1000×185**（约 5.4:1）          | 可选       |
| 横向缩略   | `landscape.jpg`         | **16:9**（1280×720 / 1920×1080）  | 可选       |
| 透明Logo | `clearlogo.png`         | 视UI而定，**透明PNG**                 | 可选       |
| 透明角色图  | `clearart.png`          | 视UI而定，**透明PNG**                 | 可选       |
| 光盘图    | `discart.png`           | **正方形**（1000×1000 或 1500×1500）  | 可选       |
| 季海报    | `season01-poster.jpg`   | 同海报 2:3                         | 可选       |
| 集缩略图   | `同名.jpg` / `-thumb.jpg` | 16:9 或 2:3，随主题                  | 建议与视频同名  |

> **最小化可用组合**：`poster.jpg` + `fanart.jpg` 就能很好工作；其余为加分项。

---

# 4) NFO 内容模板（可直接粘贴改）

## 4.1 电影 `*.nfo`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movie>
  <title>盗梦空间</title>
  <originaltitle>Inception</originaltitle>
  <sorttitle>Inception</sorttitle>
  <year>2010</year>
  <premiered>2010-07-16</premiered>
  <plot>在梦境与现实之间潜行的盗梦团队，执行一场“植入”任务……</plot>
  <genre>科幻</genre>
  <genre>动作</genre>
  <studio>Warner Bros.</studio>
  <country>US</country>
  <mpaa>PG-13</mpaa>

  <!-- 唯一ID：任选其一为 default，也可多放几个 -->
  <uniqueid type="imdb" default="true">tt1375666</uniqueid>
  <uniqueid type="tmdb">27205</uniqueid>

  <!-- 可选：评分/票数 -->
  <rating>8.8</rating>
  <votes>2000000</votes>

  <!-- 可选：演职员 -->
  <director>Christopher Nolan</director>
  <credits>Christopher Nolan</credits>
  <actor>
    <name>Leonardo DiCaprio</name>
    <role>Cobb</role>
  </actor>

  <!-- 可选：流信息（抓取器可忽略，但本地更准确）-->
  <fileinfo>
    <streamdetails>
      <video>
        <codec>h264</codec><height>1080</height><width>1920</width>
      </video>
      <audio>
        <codec>aac</codec><channels>6</channels><language>en</language>
      </audio>
      <subtitle>
        <language>zh</language>
      </subtitle>
    </streamdetails>
  </fileinfo>

  <!-- 可选：本地图关联 -->
  <thumb aspect="poster">poster.jpg</thumb>
  <fanart><thumb>fanart.jpg</thumb></fanart>

  <!-- 可选：合集/套装 -->
  <set>
    <name>诺兰作品集</name>
  </set>
</movie>
```

## 4.2 剧集根 `tvshow.nfo`（课程=整部剧）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<tvshow>
  <title>Next.js 15 全栈开发课（普通话）</title>
  <sorttitle>Nextjs 15 Course ZH</sorttitle>
  <premiered>2025-09-01</premiered>
  <plot>从零到上线，包含会话、支付、国际化、Shadcn 表单等完整实战。</plot>

  <!-- 多个 genre 可多行写 -->
  <genre>开发</genre>
  <genre>Web</genre>
  <studio>你的品牌/机构</studio>
  <mpaa>G</mpaa>

  <!-- 你自己的主键最稳： -->
  <uniqueid type="local" default="true">course-nextjs15-zh-2025</uniqueid>

  <!-- 可选：评分 -->
  <rating>9.6</rating>

  <!-- 可选：主创 -->
  <actor><name>讲师A</name><role>Instructor</role></actor>

  <!-- 可选：本地图 -->
  <thumb aspect="poster">poster.jpg</thumb>
  <fanart><thumb>fanart.jpg</thumb></fanart>
</tvshow>
```

## 4.3 单集 `Show Name S01E01.nfo`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<episodedetails>
  <title>W1｜项目初始化与目录结构</title>
  <season>1</season>
  <episode>1</episode>
  <showtitle>Next.js 15 全栈开发课（普通话）</showtitle>
  <aired>2025-09-01</aired>
  <plot>安装 Node/PNPM、创建 Next.js 15 项目，配置 shadcn form 与基础 layout。</plot>
  <runtime>42</runtime>

  <uniqueid type="local" default="true">course-nextjs15-zh-2025:S01E01</uniqueid>

  <!-- 可选：该集封面/缩略 -->
  <thumb>Show Name S01E01.jpg</thumb>

  <!-- 可选：流信息 -->
  <fileinfo>
    <streamdetails>
      <video><codec>h264</codec><width>1920</width><height>1080</height></video>
      <audio><codec>aac</codec><channels>2</channels><language>zh</language></audio>
    </streamdetails>
  </fileinfo>
</episodedetails>
```

---

# 5) 课程（多语言/“普通话”目录）落地建议

你的需求是“只分析 `普通话` 目录并按电视剧展示”。建议两种稳妥结构，二选一：

### 方案 A｜每种语言单独一个“剧”

```
TV/
  Next.js 15 全栈开发课（普通话）/
    tvshow.nfo
    poster.jpg / fanart.jpg
    Season 01/
      Next.js 15 全栈开发课（普通话） S01E01.mkv
      Next.js 15 全栈开发课（普通话） S01E01.nfo
      …
  Next.js 15 Full-Stack Course (English)/
    tvshow.nfo
    …
```

**优点**：最简单直观，不会混流；**缺点**：多语言分散到不同“剧”。

### 方案 B｜同一剧，不同“季”区分语言

```
TV/Next.js 15 全栈开发课/
  tvshow.nfo                      ← 总介绍
  season01-poster.jpg             ← 第1季=普通话
  season02-poster.jpg             ← 第2季=英文
  Season 01/  ← 普通话
  Season 02/  ← English
```

**优点**：一处集合；**缺点**：筛选语言时要靠季名或 NFO 的剧情/标签说明。

> 结合你“只分析 `普通话` 目录”的既有脚本：**方案 A**更顺手，批量生成更简洁。

---

# 6) 命名速查表（最常用）

### 电影

* 影片：`片名 (年).mkv`
* NFO：`片名 (年).nfo` **或** `movie.nfo`
* 海报：`poster.jpg`
* 背景：`fanart.jpg`
* 其他（可选）：`clearlogo.png` / `banner.jpg` / `landscape.jpg` / `discart.png` / `extrafanart/*`

### 电视剧（课程）

* 剧级 NFO：`tvshow.nfo`（放在剧根目录）
* 季目录：`Season 01/ Season 02/ …`（花絮/导学：`Season 00`）
* 剧集视频：`Show Name S01E01.mkv`
* 剧集 NFO：`Show Name S01E01.nfo`
* 剧集缩略：`Show Name S01E01.jpg`（或 `-thumb.jpg`）
* 剧级海报/背景：`poster.jpg` / `fanart.jpg`
* 季海报：`season01-poster.jpg`（可选）

---

# 7) 常见坑与避错

* **SxxEyy 模式必用**：`S01E01`、`S00E01`（特别篇/花絮）。不建议中文“第01集”作为文件名关键位。
* **同名匹配**：剧集 NFO/缩略 **与视频同名** 最稳妥。
* **多版本同集**：各自一份同名 NFO/JPG，避免只识别到其中一个。
* **字符与分隔**：尽量用英文/数字/空格/点/中划线，避免奇异符号（如冒号、问号）导致跨平台路径问题。
* **图片尺寸**：过小会糊；建议按上表“海报2:3 / 背景16:9”导出。
* **编码**：XML 声明与 UTF-8 无 BOM，避免中文乱码。

---

# 8) 给你的自动化脚本的字段映射建议

* **课程目录名** → `<title>` / `<sorttitle>`
* **父级分类标签文件**（你提到的自定义扩展名）→ 拆分后写入多行 `<genre>`，并支持多层继承。
* **目录创建时间/自定义日期** → `<premiered>` / `<aired>`
* **语言**（普通话）→ 写入 `<plot>` 开头标注或放 `<uniqueid type="lang">zh-Hans</uniqueid>`（自定义类型不影响解析）。
* **UUID/数据库主键** → `<uniqueid type="local" default="true">…</uniqueid>`（确保全局唯一，后期重扫也不乱）。

---

需要我把以上模板替换成你某门具体课程（目录树→NFO 实体→图片清单）的**即用版成品**吗？我可以直接按你的真实文件名批量生成示例。
