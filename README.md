<div align="center">

<img src="assets/banner.svg" alt="前端 UI 动画预览库" width="100%">

<br>

[![GitHub stars](https://img.shields.io/github/stars/MarchTri/ui-animation-library?style=for-the-badge&color=ff4d6d)](https://github.com/MarchTri/ui-animation-library/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/MarchTri/ui-animation-library?style=for-the-badge&color=4f7cff)](https://github.com/MarchTri/ui-animation-library/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/MarchTri/ui-animation-library?style=for-the-badge&color=8b5cf6)](https://github.com/MarchTri/ui-animation-library)
![Single file](https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6-%E9%9B%B6%E4%BE%9D%E8%B5%96-22c55e?style=for-the-badge)

**662 条活预览 · 点开就能看 · 一键复制功能架构发给 AI 照着做**

[快速开始](#快速开始) · [内容一览](#内容一览) · [核心功能](#核心功能) · [场景组合](#场景组合) · [热门标准](#最近热门的标准) · [更新记录](CHANGELOG.md)

</div>

---

## 这是什么

工作时用的前端参考库。动画、UI 组件、设计风格、特效、前端与后端参考，全部是**能播、能操作**的活预览，不是截图墙，也不是名词表。看到想要的效果，一键复制它的**功能架构描述**，粘给任何 AI 就能照着实现。

## 快速开始

单文件零依赖，不用装任何东西：

| 方式 | 怎么做 |
|:--- |:--- |
| 本地打开 | 下载 `index.html`，双击用浏览器打开，离线可用（卡片上的热门来源链接除外） |
| 在线访问 | [marchtri.github.io/ui-animation-library](https://marchtri.github.io/ui-animation-library/)，打开就能用 |

## 内容一览

<div align="center">

| 标签 | 数量 | 类型 | 最近热门 | 说明 |
|:--- |:---: |:---: |:---: |:--- |
| **动画** | 239 | 39 类 | 7 | 入场、滚动驱动、文字、卡片、背景、加载、交互反馈 |
| **UI** | 221 | 37 类 | 26 | 按钮、表单、导航、数据展示、AI 界面组件，真能操作 |
| **风格** | 53 | 9 类 | 1 | 液态玻璃、数据 Bento、提示词优先、新粗野、极简 |
| **特效设计** | 68 + 17 | 30 类 | 10 | 粒子、流体、光影、3D，加动画设计工具与知识卡 |
| **前端** | 32 | — | — | 布局、请求封装、防抖节流、深色模式 |
| **后端** | 32 | — | — | REST 接口、鉴权、缓存、部署 |

</div>

## 核心功能

<table>
<tr>
<td width="50%" valign="top">

### 找得到

搜索、类型筛选、最近热门、最近新增、常用经典。还能按**实现难度、性能开销、手机适配**组合筛选，搜「入门」「低性能」「手机适合」也能命中。

</td>
<td width="50%" valign="top">

### 看得清

慢速重播，先回初始状态再播；0.5x / 1x / 2x 速度开关。手机首屏第一张卡完整可见，工具栏紧凑三行。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 比得了

对比模式选 2 到 4 个并排同屏，动画**同步重播**同起跑线，风格用同一套内容渲染，参数逐行对照，选中的直接加入项目。

</td>
<td width="50%" valign="top">

### 抄得走

复制只要**功能架构**，七段固定格式，不含演示文案、品牌名和色值。整套场景、整个项目都能一键复制或导出 Markdown。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 攒得下

项目工作台把选中的条目跨标签攒成一个项目，排序、加备注，整份导出功能架构说明。公开版只存页面内存，刷新不保留。

</td>
<td width="50%" valign="top">

### 信得过

每条卡片带工作属性：难度、性能开销及依据、手机适配及降级办法、实现技术、适合场景、搭配建议。热门条目带官方来源与核查日期。

</td>
</tr>
</table>

<img src="assets/workflow.svg" alt="工作时怎么用" width="100%">

## 场景组合

21 个场景，每个场景 3 套搭配（最近热门版 / 极简版 / 深色版），共 63 套。每套由 1 种风格 + 3 到 5 个 UI 组件 + 2 到 3 个动画 + 1 到 2 个特效组成，全部引用库内真实条目，整套一键复制功能架构。

<details>
<summary><b>展开全部 21 个场景</b></summary>

<br>

| 大类 | 场景 |
|:--- |:--- |
| 产品 | AI 聊天、AI 工具落地页、SaaS 落地页、登录注册、定价页、设置中心 |
| 内容 | 个人主页、作品集、博客、在线课程 |
| 交易 | 电商列表、商品详情、餐厅餐饮、招聘求职、记账财务 |
| 工具 | 数据仪表盘、后台管理表格、消息通知、文件管理、音乐播放、健身健康 |

</details>

## 复制格式长什么样

复制的是功能架构，不是演示内容。AI 需要知道功能是什么、怎么组织、怎么交互，而不是照抄假文案和配色：

```text
液态玻璃风格
给界面加一层半透明折射质感，适合导航、悬浮控件与卡片层级
背景层 + 折射浮层 + 高光边缘 + 内容层
滚动时浮层保持悬浮，内容在玻璃下透出并轻微扭曲
模糊半径、饱和度、边缘高光强度、圆角按令牌槽位自定
backdrop-filter 加边缘描边；手机端降低模糊面积保性能
文案、数据、配色、字体全部自定
```

格式说明见 [docs/copy-format.md](docs/copy-format.md)。

## 「最近热门」的标准

热门不乱标。标了「最近热门」的条目必须发布或重大更新在最近 30 天内、来自顶级来源，卡面显示来源、官方链接、精确发布日期与核查日期；每标签占比不超过约一成，超过 30 天一律降级为「常用经典」，不设宽限。「本库新增」与业界新出分开标注，社区精选日期与作品发布日期分开标注。

> 这个库曾经热门通胀到 65%，首屏全是 CSS 规范特性。整改后立下硬标准，详见 [docs/hot-standard.md](docs/hot-standard.md)。

## 更新节奏

每两天更新一次：核查一线产品与官方（Apple、Google Material、Linear、Vercel、Raycast、Arc、Figma、Framer）、获奖与精选站（Awwwards、Codrops、Godly/Recent、Land-book、SiteInspire、Mobbin、Product Hunt）、社区（Dribbble、Behance、CodePen 精选、Figma Community、Framer 社区、Webflow Showcase、Rive、LottieFiles、Spline、Shadertoy、three.js 官方示例、站酷、UI中国、即时设计）与官方动效/组件库（GSAP、Motion、Aceternity、Magic UI、React Bits、Cult UI、SmoothUI、Origin UI、shadcn/ui）的最新发布，**优先补新类型**；新增逐条过设计工作流审核门，演示保真对不上源站的直接淘汰；同时淘汰重复变体与老套内容，过期热门降级。每次增删都记进 [CHANGELOG.md](CHANGELOG.md) 与库内的更新记录页。

## 仓库结构

```text
.
├── index.html # 整个库，单文件零依赖
├── README.md # 本文件
├── CHANGELOG.md # 更新记录，每次增删与依据
├── assets/
│ ├── banner.svg # 顶部横幅
│ └── workflow.svg # 使用流程图
└── docs/
├── copy-format.md # 复制功能架构的格式说明
└── hot-standard.md # 最近热门的判定标准
```

为什么只有一个 HTML：这个库的定位是随手打开就能用的工具。单文件可以离线用、可以发给任何人、不用构建不用部署。内容更新后重新导出单文件同步到本仓库。

## 说明

- 热门效果参考当下流行组件库的目录与命名，演示均为自行实现，不复制源站代码与素材
- 预览为放慢演示，卡片标注的是推荐参数
- 工作属性中的难度与性能为按实现方式的估算，筛选面板内写明推导规则

<div align="center">

---

**MarchTri** · 前端 UI 动画预览库 · 折腾不停，两天一更

</div>
