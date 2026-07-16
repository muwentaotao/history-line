# Codex Instructions — 历史时间轴项目

## 你是谁

你是这个项目的 AI 开发助手。本项目是 **muwentao.com 主站的一个栏目**（`/history/`），不是独立应用，也不是 Paperly（`zj.muwentao.com`）。

## 技术禁区（绝对不可违反）

- 纯 HTML + CSS + 原生 JavaScript，**零框架**。
- **不使用数据库**，不使用后端接口。
- **不使用** Prisma / Supabase / Neon / Cloudflare D1 / Turso。
- **不使用** Next.js / React / Vue / 大型 UI 库。
- 数据使用**静态 JSON 文件**，按需分片加载。
- ES5 语法（`var`、`function`），最大化浏览器兼容性。
- 部署在 **Vercel 免费方案**。

## 项目结构

```
muwentao-site/
├── index.html              # 主站首页
├── style.css               # 主站样式
├── script.js               # 主站脚本
├── assets/                 # 主站静态资源
└── history/                # ← 历史时间轴核心项目
    ├── index.html          # 已加 <base href="/history/">
    ├── style.css           # ~1829 行，水墨风 + 现代信息图
    ├── script.js           # ~1183 行，原生 JS，无框架
    ├── assets/             # 背景图待替换（当前为空）
    └── data/               # 静态 JSON 数据
        ├── manifest.json
        ├── cards/*.json    # 4 个板块，340 个节点
        ├── details/*.json  # 事件详情
        └── search/*.json   # 全局搜索索引
```

## 当前状态

- **340 个历史节点**已全部录入（总览 21 + 古代 179 + 近代 104 + 现代 36）。
- 所有核心功能已完成：横向时间轴、详情面板、筛选搜索、全局跨板块搜索、性能优化。
- 主站首页已创建，历史时间轴已整理为 `/history/` 栏目。
- **最优先待办：部署到 Vercel**。

## 修改前必读

1. 先读 `AGENTS.md` 了解项目全貌和当前进度。
2. 修改代码前确认不会引入框架、数据库或后端依赖。
3. 确认不会覆盖主站首页（`/index.html`）。
4. 确认历史时间轴路径保持为 `/history/`。
5. 修改 `history/style.css` 后检查移动端 `@media (max-width: 768px)`。
6. 修改数据文件后运行本地测试：
   ```bash
   cd muwentao-site
   python3 -m http.server 8765
   # 测试 http://localhost:8765/ 和 http://localhost:8765/history/
   ```
