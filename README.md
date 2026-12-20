<div align="center">

# 墨韵 · Moyun

**Offline-First Multi-Paradigm Editorial Reader & Pure-Vector AI E-Book Publishing Pipeline**

**离线优先的多范式编辑部阅读器 × 纯矢量 AI 电子书出版流水线**





[License](https://www.google.com/search?q=.%2FLICENSE)

[简体中文](#-简体中文) · [English](#-english)

</div>

## 🇨🇳 简体中文

### 项目简介

**墨韵（Moyun）** 是一套完全离线、零服务器依赖的深度非虚构阅读与出版系统，由上下游两部分构成：

1. **上游 AI 出版流水线（`moyun-ebook-publisher` v9.5）**：将任意 TXT、Markdown、EPUB 或 PDF 电子书加工为单个自包含的 `.moyun.json` 精读包（`schemaVersion: moyun-v7.0`），内置全局定权防失真预算、双门禁校验脚本与 100% 纯离线矢量空间翻译图表引擎。

2. **下游单文件离线阅读器（`v8_3.html`）**：零安装、双击即开的本地 PWA 阅读器。导入 `.moyun.json` 后，以杂志编辑部级排版呈现七大认知模块，支持四种阅读范式无缝切换、四套明暗主题与基于 FSRS-4.5 的间隔复习。

> 💡 **无需后端、无需云账号**：所有电子书包、划线笔记与复习记录均保存在浏览器本地（IndexedDB / LocalStorage），同时可直接挂载至 GitHub Pages 在线体验。

### 四范式阅读器（`v8_3.html`）

针对不同体裁与阅读心境，精读主面板内置 **4 种可随时一键切换的阅读范式**，并支持按书籍体裁（`bookMeta.archetype`）自动匹配：

| 阅读范式 | 适用体裁（`auto` 自动匹配） | 核心排版体验 | 
| ----- | ----- | ----- | 
| **📰 塔夫特特刊 · 句旁眉批** (`tufte_magazine`) | 方法论 / 实战指南 (`playbook`) | 默认范式。左栏正文 + 右栏句旁物理眉批、章首跨栏提要（`CHAPTER BRIEF`）、破格全幅矢量插图，以及案例卡交互式「四格解剖 / 故事视图」切换 | 
| **🔗 经典引线工作台** (`classic_workbench`) | 任意体裁（随时切换） | 保留原版右侧独立批注栏与跨栏动态虚线引线，适合对照批注高频研读 | 
| **🎬 滚动视觉舞台** (`scrolly_stage`) | 研究专著 / 实证科学 (`research`) | 左侧正文流畅滚动，右侧固定吸附演进式图表、原书插图与案例舞台，随阅读进度自动联动 | 
| **📖 精装对开双页** (`book_spread`) | 历史叙事 / 人文社科 (`narrative` / `humanities`) | 模拟实体精装书左右双页摊开与中缝阴影，支持键盘方向键翻页，告别长文垂直滚动疲劳 | 

* **全主题暗黑适配**：内置 **Warm Paper / Crisp Light / Dark / Midnight** 4 套主题，所有纯矢量 SVG 图表均采用主题变量着色，暗黑模式下零刺眼白底。

* **双屏原文溯源**：正文每段自带 `<!-- src:Cxx:Pyy-Pzz -->` 精确坐标，点击即可与原书对应段落双向定位，拒绝“黑盒浓缩”。

* **FSRS-4.5 记忆守护**：打包器基于原书指纹生成稳定 `book.id`，后续修正或重新打包不会丢失本地笔记与间隔复习进度。

### 七模块 AI 出版流水线（`moyun-ebook-publisher` v9.5）

流水线按出版物媒介逻辑将一本书解耦为 **7 大独立编辑部模块**，并在 `>= 4` 章时默认启用三波并行 Map-Reduce 加速与双门禁自动化质检：

| 步骤 / 模块 | 呈现媒介风格（`v8_3.html`） | 核心产出与防失真机制 | 
| ----- | ----- | ----- | 
| **Step 0 & 0.5** | 预处理与定权预算 | 5 轨格式路由（TXT / MD / EPUB / 文本 PDF / 扫描版 PDF 图像清洗）；按 Tier A/B/C 动态分配每章字数与配图预算，消灭“头重脚轻” | 
| **模块 1 · 读前调查** | LRB 杂志书评页 | 六维背调 + `<!-- PREREAD_VERDICT_START -->` 盲读防剧透腰封（1–3 维纯事实，4–6 维默认折叠）+ 严格五星定级 + 同架竞品横评表 | 
| **模块 2 · 架构脑图** | 专著拉页架构图 | 全书逻辑骨架与分支脉络一目了然（`architectureMap`） | 
| **模块 3 · 沉浸精读** | 四范式精读正文 | 1:1 保留原书实质章节；先切片再改写逐段溯源；4 句节奏深度案例卡（`情境 → 冲突 → 规律 → 启示`）；每章开放式费曼追问；1:1 `<mark>`/`<aside>` 七轨眉批；**100% 纯矢量空间翻译 SVG** + 原书珍贵图表无损回嵌（`orig_verbatim`）+ 声明式互动实验室（`lab`） | 
| **模块 4 · 核心论点** | 法庭证据卷宗 | 按章归集核心命题、关键论据与原文坐标（`arguments`） | 
| **模块 5 · 五维拆书** | 冷静独立书评 | 前置「作者最强辩护」防稻草人谬误，叠加五档事实核查分级与二阶推理链审计 | 
| **模块 6 · 破界思辨** | 大报辩论专栏 | 内置主动站队门禁（`stancePrompt`），先表态再展开正反钢人辩论与三方跨学科圆桌 | 
| **模块 7 · 行动手册** | 现场 SOP 手册 | 行动原则、场景处方、可勾选自检清单与 **7 天最小验证实验**（`minExperiments`）打卡追踪 | 

### 推荐仓库结构

```
moyun/
├── reader/
│   ├── index.html                   # 墨韵 v8.3 单文件离线阅读器（由 v8_3.html 重命名）
│   └── demo/                        # （可选）仅放置公版书或原创演示用 .moyun.json
├── skill/
│   └── moyun-ebook-publisher/       # v9.5 完整技能包（15 个文件）
│       ├── SKILL.md
│       ├── references/              # preread_spec.md / stage1_spec.md / stage2_spec.md
│       └── scripts/                 # 11 个离线预处理、定权、绘图、双门禁校验与打包脚本
├── LICENSE                          # MIT 开源协议
└── README.md

```

### 快速上手

#### 1. 直接体验阅读器（零安装）

* **本地运行**：下载 `reader/index.html`，用任意现代浏览器（Chrome / Edge / Safari / Firefox）双击打开，拖入 `.moyun.json` 即可开始阅读。

* **在线托管**：在仓库 Settings → Pages 中将部署目录指向 `reader/`，即可零成本拥有个人专属的在线离线双用 PWA 阅读器。

#### 2. 使用 Skill 加工自己的电子书

1. 从本仓库 `Releases` 下载 `moyun-ebook-publisher-v9.5.zip`（或直接使用 `skill/moyun-ebook-publisher/` 目录），导入支持 Agent Skills 的 AI 平台。

2. 若在本地环境运行解析与打包脚本，建议安装以下 Python 3 依赖（按需）：

   ```
   pip install pillow pymupdf ebooklib beautifulsoup4 lxml opencv-python-headless numpy
   
   ```

   *(扫描版英文 PDF 可选安装 Tesseract OCR)*

3. 向 AI 上传你的 TXT / Markdown / EPUB / PDF 电子书，流水线将自动完成预处理、分章精读、纯矢量配图与双门禁校验，最终交付单个 `《书名》.moyun.json` 文件，直接拖入 `reader/index.html` 即可阅读。

### 版权与合规说明

* 本仓库仅提供开源阅读器代码、AI 出版技能规范与自动化处理脚本，**不包含任何受版权保护的商业电子书内容**。

* 请仅将本工具用于你合法拥有版权或已进入公有领域的电子书个人学习与研究；如需在公开仓库或 GitHub Pages 中附带演示 `.moyun.json`，请务必使用公版书或原创文本。

## 🇺🇸 English

### Overview

**Moyun (墨韵)** is a 100% offline, zero-backend deep-reading and publishing system composed of two tightly aligned halves:

1. **Upstream AI Publishing Pipeline (`moyun-ebook-publisher` v9.5)**: Transforms any uploaded TXT, Markdown, EPUB, or PDF e-book into a single self-contained `.moyun.json` package (`schemaVersion: moyun-v7.0`), powered by weighted per-chapter budgeting, deterministic two-gate validation, and a pure-vector Spatial-Translation visual engine (zero AI raster images).

2. **Downstream Single-File PWA Reader (`v8_3.html`)**: A zero-install local HTML reader. Drop in any `.moyun.json` to explore 7 publication-grade editorial modules across 4 switchable reading paradigms, 4 light/dark themes, and built-in FSRS-4.5 spaced repetition.

> 💡 **No servers, no accounts**: All books, highlights, margin notes, and FSRS review schedules stay strictly in your browser (IndexedDB / LocalStorage). You can also host `reader/index.html` directly on GitHub Pages.

### 4 Switchable Reading Paradigms (`v8_3.html`)

Switch paradigms anytime—or choose **`auto`** to let Moyun match the book's `bookMeta.archetype`:

| Paradigm | `auto` Archetype Match | Reading Experience | 
| ----- | ----- | ----- | 
| **📰 Tufte Magazine** (`tufte_magazine`) | `playbook` (Default) | Asymmetric prose + physical margin sidenotes, magazine Chapter Opener spread (`CHAPTER BRIEF`), full-bleed vector breakouts, and interactive **4-Quadrant Case Anatomy** (`Context → Tension → Mechanism → Outcome`) | 
| **🔗 Classic Workbench** (`classic_workbench`) | Any archetype | Dedicated right-hand annotation pane with live SVG dashed leader lines for intensive cross-referencing | 
| **🎬 Scrolly Stage** (`scrolly_stage`) | `research` | Scrolling narrative column on the left paired with a sticky visual & case stage on the right that updates automatically as you read | 
| **📖 Hardcover Book Spread** (`book_spread`) | `narrative` / `humanities` | Two-page physical book spread with center spine shading and keyboard arrow pagination—no endless vertical scrolling | 

* **4 Adaptive Themes**: Warm Paper, Crisp Light, Dark, and Midnight—every generated SVG uses semantic CSS variables (`var(--ed-ink)`) so diagrams stay crisp in Dark & Midnight modes.

* **Paragraph-Level Source Traceability**: Every essence paragraph carries sequential `<!-- src:Cxx:Pyy-Pzz -->` coordinates linking directly back to the original manuscript.

* **FSRS-Safe Book Identity**: `pack_moyun_json.py` derives a stable `book.id` from the original manuscript fingerprint so re-packing never orphans user notes or review history.

### 7-Module AI Publishing Pipeline (`moyun-ebook-publisher` v9.5)

For books with `>= 4` substantive chapters, the pipeline defaults to a **3-Wave Parallel Map-Reduce** workflow with strict Gate 1 (word-budget anti-distortion) and Gate 2 (schema, anchor, SVG collision & hygiene) validation:

| Stage / Module | Editorial Medium (`v8_3.html`) | Highlights | 
| ----- | ----- | ----- | 
| **Step 0 & 0.5** | Ingestion & Budgeting | 5-track parser (TXT / MD / EPUB / text PDF / scanned PDF OpenCV cleaner); Tier A/B/C per-chapter word & visual budgets (`plan_budget.py`) | 
| **Module 1 · Pre-Read Audit** | LRB Magazine Review | 6-dimension audit with blind-read spoiler seal (`PREREAD_VERDICT_START`), strict 5-star verdict, and peer comparison table | 
| **Module 2 · Architecture Map** | Monograph Foldout | Structured whole-book argument tree (`architectureMap`) | 
| **Module 3 · Immersive Essence** | Multi-Paradigm Reader | 1:1 chapter preservation, slice-first `src` alignment, 4-sentence Deep Case Cards, per-chapter open-ended `feynman_prompt`, 1:1 `<mark>`/`<aside>` sidenotes, **100% pure-vector Spatial-Translation SVGs**, verbatim original figures (`orig_verbatim`), and declarative `lab` widgets | 
| **Module 4 · Arguments** | Evidence Dossier | Chapter-indexed claims, evidence, and source links (`arguments`) | 
| **Module 5 · 5-Dim Critique** | Critical Review | Leads with *Author's Best Defense* to prevent strawmanning, followed by 5-tier fact-check labels and reasoning audits | 
| **Module 6 · Dialectics** | Broadsheet Debate Column | Active stance gate (`stancePrompt`) before revealing steelman pro/con debates and a 3-way interdisciplinary roundtable | 
| **Module 7 · Action Playbook** | Field SOP Manual | Actionable principles, scenario playbooks, checklists, and **7-day minimum viable experiments** (`minExperiments`) | 

### Quick Start

1. **Open the Reader**: Download `reader/index.html`, double-click to open in any modern browser (or enable GitHub Pages on `reader/`), and drop in a `.moyun.json` file.

2. **Install the Skill**: Grab `moyun-ebook-publisher-v9.5.zip` from GitHub Releases (or use `skill/moyun-ebook-publisher/`) and import it into your Agent Skills-compatible AI environment.

3. **Optional Local Python Dependencies** (for running preprocessing/packing scripts locally):

   ```
   pip install pillow pymupdf ebooklib beautifulsoup4 lxml opencv-python-headless numpy
   
   ```

4. **Distill a Book**: Upload a TXT, Markdown, EPUB, or PDF e-book—the pipeline outputs a verified `<BookTitle>.moyun.json` ready for the reader.

### Copyright & License

* This repository contains only the open-source reader, skill specifications, and processing scripts—**no copyrighted commercial books are included**. Please use it only with public-domain works or e-books you legally own.

* Released under the [**MIT License**](https://www.google.com/search?q=.%2FLICENSE).