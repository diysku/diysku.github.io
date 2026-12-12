<div align="center">

# DIYSKU Studio

**面向 Web 的按需印制商城与产品设计工作台。**

Vue 3 · TypeScript · Tailwind CSS · Fabric.js · vue-i18n · jsPDF · MSW Mock API

[![Vue](https://img.shields.io/badge/Vue-3.5-42b883?logo=vue.js&logoColor=white)](https://vuejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06b6d4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-8.4-646cff?logo=vite&logoColor=white)](https://vite.dev)
[![License](https://img.shields.io/badge/license-Apache--2.0-ff4d00)](./LICENSE)

[功能](#功能) · [快速开始](#快速开始) · [项目结构](#项目结构) · [设计工作台](#设计工作台) · [国际化](#国际化) · [文档](#文档)

</div>

![DIYSKU Studio 首页](./docs/screenshots/home.jpg)

## 这是什么？

`diysku-ui` 是一个前端优先的按需印制商城与产品定制应用。客户可以挑选空白商品，在
浏览器里的设计工作台完成图案设计，然后走完购物车与结算流程。店主则拥有一个轻量的
管理后台，用来处理订单、商品、设计素材和店铺设置。

本项目**不依赖真实后端**。服务层调用真实的 `/api/*` HTTP 接口，开发环境由 **MSW**
（Mock Service Worker）在浏览器内拦截并返回类型化 Mock 数据，克隆仓库后无需服务器、
数据库或账号配置即可完整体验。生产环境关闭 Mock、配置 `VITE_API_BASE_URL` 即可切换到
真实后端，页面和服务调用不需要改动。

## 功能

### 商城

- 编辑风格首页：精选分类、商品、模板和用户评价
- 商品列表：分类、搜索、排序、分页状态与 URL 同步
- 商品详情：多设计面、尺寸/材质选项、印花方式和实时价格
- 关联商品、规格参数、护理说明与配送退换折叠面板
- 购物袋抽屉与完整购物车页，支持改数量、优惠码和免邮进度
- 带完整校验的结算流程：配送方式、模拟银行卡/PayPal 支付、订单确认
- 订单历史、订单详情和 30 天配送进度时间线
- 登录、注册、个人资料和默认地址管理
- 已保存设计支持名称搜索、商品/状态筛选和排序
- 中英双语界面（**English / 简体中文**），头部、移动端菜单、页脚、设计工作台和
  管理后台都提供持久化语言切换入口

### 设计工作台

- 基于 Fabric.js 的画布，支持**多设计面**产品（正面 / 背面等）
- 商品样机、归一化打印区域、拖动边界限制
- 模板（追加/替换画布）、文字预设、曲线/桥接/斜切文字、二维码、字体、图片上传/URL 添加、矢量素材和 10 种基础图形
- 图层面板：选择、排序、手动重命名、显示/隐藏、锁定、删除
- 多选、组合 / 取消组合，以及打印区域自动吸附开关
- 属性面板：文案、字体、字号、对齐、字距、行高、颜色、不透明度和旋转
- 图片编辑：替换、亮度/饱和度/对比度、裁剪预设、圆形/圆角/星形蒙版、PPI 质量提示
- 独立图片轮廓工具：上传透明 PNG/WebP，提取轮廓，支持孔洞、旋转、原始尺寸、Web Worker 和 ZIP 打包下载
- 自由绘制：画笔颜色和粗细可调
- 导出打印：PNG / SVG / PDF，支持物理宽度、DPI、出血、裁切线和全部设计面；普通设计导出矢量 PDF
- 设计文件导入、另存为 `.diys.json`、清空当前设计面
- 分享设计：生成本地链接，重新打开后恢复设计
- 撤销 / 重做（⌘Z / ⇧⌘Z）、复制（⌘D）、删除、方向键微调
- 商品选项、变体价格、数量阶梯价、套餐价、多印花方式组合和设计附加费的实时单价计算
- 设计保存到 IndexedDB，可再次打开，并将合成缩略图带入购物车
- 画布缩放、适应屏幕、帮助面板和快捷键说明
- 响应式工作台：工具抽屉 + 移动端属性侧边面板

### 管理后台

- 数据看板：营收、订单、客户和设计数量
- 订单管理：搜索、状态筛选、详情抽屉、状态更新
- 商品 CRUD：新建、编辑、复制、删除、上下架
- 模板与素材库管理
- 店铺设置、税率与免邮门槛、演示数据重置
- 基于 Mock 登录态的角色路由保护

### 工程化

- 严格 TypeScript，所有领域概念都有枚举和明确的数据结构
- TanStack Query 管理异步商品/订单状态，Pinia 管理客户端状态
- 所有表单使用 Zod 校验
- Reka UI 无障碍基础组件 + Tailwind 样式，不绑定重型 UI 套件
- 覆盖价格、购物车、分页、状态标签和 UI 基础组件的单元测试
- ESLint + Prettier + Tailwind 类名排序 + GitHub Actions CI

## 快速开始

环境要求：**Node.js 26.4.0**，**pnpm 12.16.1**。

```bash
pnpm install
pnpm dev
```

打开 <http://127.0.0.1:5173>。开发环境默认启用 MSW，无需启动单独 Mock 服务器。

切换真实 API：

```bash
cp .env.example .env.local
# VITE_ENABLE_MOCKS=false
# VITE_API_BASE_URL=https://api.example.com
```

### 演示账号

| 角色   | 邮箱               | 密码        |
| ------ | ------------------ | ----------- |
| 客户   | `demo@diysku.dev`  | `demo1234`  |
| 管理员 | `admin@diysku.dev` | `admin1234` |

> 域名、邮箱和演示账号统一定义在 `src/constants/app.ts`（`SITE_DOMAIN` 等），修改域名时只需改这一处。

登录页提供一键填充按钮。你也可以注册新的客户账号，账号只保存在浏览器
`localStorage` 中。

### 常用命令

| 命令                 | 说明                                |
| -------------------- | ----------------------------------- |
| `pnpm dev`           | 启动 Vite + MSW 开发环境            |
| `pnpm build`         | 类型检查并构建生产包                |
| `pnpm preview`       | 预览生产构建                        |
| `pnpm typecheck`     | 执行 `vue-tsc --noEmit`             |
| `pnpm lint`          | 对全仓库执行 ESLint                 |
| `pnpm format`        | Prettier 格式化并排序 Tailwind 类名 |
| `pnpm test`          | 运行单元测试                        |
| `pnpm test:coverage` | 运行单元测试并生成 V8 覆盖率        |

## E2E 测试

关键流程使用 Playwright 覆盖：

- 设计导出 PNG
- 保存 `.diys.json` → 清空 → 重新导入
- 创建分享链接并重新打开
- 导出矢量 PDF
- 调整文字路径强度并切换商品
- 打开帮助面板并缩放画布
- 搜索和筛选已保存设计
- 商品变体价格、不可售状态和加入购物车

本地运行需要安装 Google Chrome；CI 会安装 Playwright Chromium。

## 界面截图

| 设计工作台                                   | 管理后台                                  |
| -------------------------------------------- | ----------------------------------------- |
| ![设计工作台](./docs/screenshots/studio.png) | ![管理后台](./docs/screenshots/admin.png) |

## 项目结构

```text
src/
├─ assets/styles/        Tailwind v4 主题、设计变量和基础样式
├─ components/
│  ├─ layout/            头部、页脚、购物袋抽屉、搜索、移动端菜单
│  ├─ shop/              商品卡片、分类卡片、用户评价
│  ├─ studio/            Fabric 画布、工具面板、属性面板、模板预览
│  ├─ order/             订单状态徽章
│  └─ ui/                按钮、输入框、选择器、弹窗、抽屉、滑块等
├─ composables/          共享组合式函数（标签、商品文案）
├─ constants/            导航、国家、店铺常量
├─ i18n/                 语言包、运行时、商品目录翻译
├─ layouts/              商城、账户、管理后台布局
├─ mocks/
│  ├─ api/               可复用的 Mock API 实现（商品、订单、用户、设计等）
│  ├─ database.ts        响应式 Mock 数据库 + localStorage 持久化
│  ├─ handlers.ts        MSW HTTP handlers（/api/*）
│  ├─ browser.ts         MSW 浏览器 worker
│  └─ seed/              商品、分类、模板、素材、订单、用户种子数据
├─ pages/                路由页面（商城、工作台、账户、后台）
├─ router/               路由、守卫、滚动行为、页面标题
├─ services/             HTTP 客户端与类型化 API 封装
├─ stores/               登录态、购物车、店铺设置和 UI 状态
├─ types/                枚举、领域模型、设计文档类型
└─ utils/                金额、价格、日期、ID、校验、状态工具
```

页面通过 TanStack Query、Service 和 Pinia 交互，不直接访问 Mock 数据库。Service 只依赖
`src/utils/http.ts` 中的 `HttpClient`；开发环境的 HTTP 请求由 MSW 拦截，生产环境关闭 MSW 后指向真实
API。切换方式见 [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md#6-切换真实-api)。

## 设计工作台

设计工作台是本项目最核心的部分：

- **产品设计面**使用归一化打印区域（`x`、`y`、`width`、`height` 都是 `0–1` 的比例），
  叠加在商品样机图上。每个设计面各自保存一份 Fabric 画布快照。
- **画布对象**带有 `layerId`、`layerKind`、`displayName`、`locked` 等自定义属性，
  这些属性会随画布 JSON 一起序列化。
- **历史记录**在编辑后保存画布 JSON 快照，支持撤销/重做。切换设计面和调整画布尺寸时
  会安全地重置历史基线。
- **缩略图**通过离屏 Canvas 合成：商品样机 → 裁剪后的设计 → JPEG，随后保存到
  IndexedDB，并带入购物车。
- **字体**通过 Fontsource 自托管，恢复设计时会先通过 `document.fonts` 预加载，
  避免文字闪烁或错位。

对象模型、坐标系统、快捷键和扩展方式见 [docs/STUDIO.md](./docs/STUDIO.md)。
独立轮廓工具见 [docs/OUTLINE.md](./docs/OUTLINE.md)。

## 国际化

界面默认支持 **English / 简体中文**：

- 首次访问根据浏览器语言自动判断
- 切换后保存到 `localStorage`（`diysku:locale`），刷新和跳转都保持
- 同步更新 `<html lang>`、日期格式、表单校验、Toast、订单/支付状态、工作台和后台文案
- 商品名称、卖点、描述、规格、选项值、印花方式、模板、素材、用户评价和帮助中心
  都已提供中文内容
- 切换入口：商城头部地球图标、移动端菜单、页脚、设计工作台顶部、管理后台顶部

![中文首页](./docs/screenshots/home-zh.jpg)

## Mock 数据与存储

| 存储                 | 用途                       | Key / 数据库                 |
| -------------------- | -------------------------- | ---------------------------- |
| MSW + `localStorage` | 商品目录、用户、订单、设置 | `diysku:mock-db`             |
| `localStorage`       | 登录态、购物车             | `diysku:auth`、`diysku:cart` |
| `IndexedDB`          | 已保存的设计文档和缩略图   | `diysku-studio` / `designs`  |
| `IndexedDB`          | 本地分享的设计快照         | `diysku-shares` / `shares`   |

种子数据库会在第一次修改时写入。使用**管理后台 → 设置 → 重置演示数据**可以恢复
原始商品、订单和设置。清除站点数据也会重置全部内容。IndexedDB 中的设计默认不会被
重置操作删除。

## 设计决策

- **使用最新版本，但有一个必要的类型工具链锁定。** TypeScript 固定在 `6.0.3`，
  因为 `vue-tsc` 3.4.1 目前无法加载 TypeScript 7 的包导出结构，`typescript-eslint`
  的 peer 范围也限制在 `<6.1`。其余依赖均使用当前稳定版。
- **没有真实后端，但不是假页面。** Service 调用标准 HTTP；MSW 只在开发/演示环境
  提供接口实现，切换真实后端时页面代码基本不需要改动。
- **画布使用 Fabric.js。** 对象选择、变换、分组、序列化和导出都交给成熟库处理。
- **基础组件使用 Reka UI。** Dialog、Select、Tooltip、Switch、Slider 等无障碍交互
  不重复造轮子，只用 Tailwind 做视觉样式。
- **商品列表状态放进 URL。** 搜索、筛选、排序和分页可分享，刷新后也能恢复。

## 限制与路线图

- Mock 登录和支付只存在于浏览器，不构成真实安全边界。
- 文字路径使用 Fabric 的 Text path；带路径文字的 SVG 会退化为高分辨率栅格 SVG，PDF 仍为高质量栅格输出。
- 后台新建商品会复用种子商品的阶段/选项模板；完整的设计面和变体编辑器在路线图中。
- 目前只有英文和简体中文。
- 后续计划：真实 API 适配层、素材上传服务、PDF 印刷文件、无障碍审计、
  Playwright 端到端测试。

## 素材说明

仓库中的商品样机和演示图片仅用于展示。商业使用前请替换为你拥有使用权的素材，或
确认原始文件的授权。界面图标来自 [Lucide](https://lucide.dev)（ISC），字体通过
[Fontsource](https://fontsource.org) 自托管，并保留各自的上游许可。
