# SaaS Demo

参考企业级 CRM / SaaS 仪表盘界面复刻的前端 Demo，重点展示低饱和、高信息密度、轻边框的后台设计语言。

## 技术栈

- Vue 3（`<script setup>`）
- Vite
- Lucide Icons
- 原生 CSS，不使用 TailwindCSS
- SVG / CSS 图表，无额外图表库

## 本地运行

需要 Node.js 18 或更高版本。

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
npm run preview
```

## 已实现

- 桌面端固定侧栏与顶部操作区
- 可折叠侧栏与移动端抽屉导航
- KPI 指标卡片
- 收入趋势图、商机流转图、销售管道表格
- 活动列表与状态标签
- 明暗主题切换
- 响应式布局

## 无构建预览

直接打开 [`standalone.html`](./standalone.html) 可以查看静态版本，不依赖 npm 安装。

完整设计提取说明见 [`DESIGN_SYSTEM.md`](./DESIGN_SYSTEM.md)。
