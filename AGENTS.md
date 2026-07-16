# AGENTS.md — 历史时间轴项目交接文档

> 本文档供 AI 开发助手（Kimi、Codex、Claude Code 等）阅读。人类用户请先看 `README.md`。

---

## 项目定位

**历史时间轴可视化页面**，部署在 `muwentao.com/history/`。

- 这是 **muwentao.com 主站的一个栏目**，不是独立站点。
- **不是** Paperly（Paperly 是另一个部署在 `zj.muwentao.com` 的历史组卷系统）。
- 这是**视觉化历史作品型完整长卷**，不是题库、资料库后台、教学系统或管理系统。
- V3 目标：约 200 个中国历史节点，当前已超额完成至 **340 个**。
- 未来可扩展世界历史至 600–700 个节点，数据结构已预留字段。

---

## 技术硬约束（不可违反）

1. **纯 HTML + CSS + 原生 JavaScript**，零框架。
2. **不使用数据库**，不使用后端接口。
3. **不使用** Prisma / Supabase / Neon / Cloudflare D1 / Turso。
4. **不使用** Next.js / React / Vue / 大型 UI 库。
5. 数据使用**静态 JSON 文件**，按需分片加载。
6. **不要**一次性加载全部节点。
7. 背景图必须压缩为 webp / avif（单张不超过 300KB）。
8. 移动端减少复杂滤镜和大面积 `backdrop-filter`。
9. ES5 语法（`var`、`function`），最大化浏览器兼容性。
10. 最终部署在 **Vercel 免费方案**。

---

## 当前完成状态

### 已完成 ✅

| 模块 | 状态 |
|------|------|
| 三文件架构（HTML + CSS + JS） | ✅ |
| 水墨山水背景系统（CSS/SVG 模拟） | ✅ |
| 首页四入口卡片 | ✅ |
| 横向时间轴（桌面端 + 移动端统一） | ✅ |
| 事件节点视觉层级（core/major/normal） | ✅ |
| 详情面板（桌面右侧浮出 / 移动底部抽屉） | ✅ |
| 滚轮/拖拽/触摸滑动交互 | ✅ |
| 分类筛选 + 重要性筛选 + 搜索 | ✅ |
| 全局搜索（跨板块定位） | ✅ |
| 数据分片加载（manifest → cards → details） | ✅ |
| 性能优化（分批渲染、RAF 节流、CSS contain） | ✅ |
| **340 个节点全部录入**（4 个板块） | ✅ |
| 主站首页 + /history/ 栏目结构整理 | ✅ |

### 待完成 / 可优化 🟡

| 优先级 | 事项 |
|--------|------|
| 🔴 最高 | **部署到 Vercel**，绑定 `muwentao.com/history/` |
| 🟡 中高 | 背景图制作与替换（`assets/` 为空，当前 CSS 渐变模拟） |
| 🟡 中高 | SEO：添加 `<meta>` 标签、Open Graph |
| 🟡 中 | 内容精修（阶段 10~12 部分早期节点模板化，可个性化打磨） |
| 🟢 低 | URL hash 路由（深层链接） |
| 🟢 低 | 键盘无障碍（`tabindex`、`aria-label`） |
| 🟢 低 | 补充 `relatedIds` 建立事件关联网络 |
| 🟢 低 | 世界历史扩展 |

---

## 目录结构

```
muwentao-site/
├── index.html              # 主站首页（极简，有进入历史时间轴入口）
├── style.css               # 主站样式
├── script.js               # 主站脚本（占位）
├── assets/                 # 主站静态资源（空，预留）
├── AGENTS.md               # 本文件
└── history/                # 历史时间轴栏目 ← 核心项目
    ├── index.html
    ├── style.css
    ├── script.js
    ├── assets/             # 背景图待替换（当前为空）
    └── data/
        ├── manifest.json           # 板块清单（4 个板块元信息）
        ├── cards/
        │   ├── china-overview.json      # 21 节点
        │   ├── china-ancient.json       # 179 节点
        │   ├── china-modern-early.json  # 104 节点
        │   └── china-modern.json        # 36 节点
        ├── details/
        │   ├── china-overview.json
        │   ├── china-ancient.json
        │   ├── china-modern-early.json
        │   └── china-modern.json
        └── search/
            └── china-search-index.json  # 340 条搜索索引
```

> **注意**：旧项目文件仍在 `history line/` 根目录（`index.html`、`style.css`、`script.js`、`data/`）。**当前工作目录应为 `muwentao-site/`**，旧文件保留为备份。

---

## 关键文件速查

### 1. `history/index.html`

- 已添加 `<base href="/history/">`，所有相对路径自动以 `/history/` 为基准。
- CSS：`./style.css`
- JS：`./script.js`
- 返回首页按钮：`window.location.href = '/'`

### 2. `history/style.css`

- 约 1829 行，水墨风 + 现代信息图。
- CSS 变量在 `:root` 统一管理配色。
- 背景分层：`.ink-bg-image` → `.ink-mountains-v3` → `.ink-mist` → `.ink-river` → `.ink-overlay`
- 响应式断点：`@media (max-width: 768px)`
- 背景图替换位置已注释标注（搜索 `ink-bg-home.webp` / `ink-bg-china.webp`）。

### 3. `history/script.js`

- 约 1183 行，全部原生 JS，无框架。
- 核心函数：
  - `loadManifest()` / `loadSection()` — 异步数据加载与缓存（先 cards 后 details）
  - `loadSearchIndex()` / `performGlobalSearch()` — 全局搜索索引加载与跨板块搜索
  - `renderTimeline()` — 渲染时间轴（调用分批渲染函数 `renderDesktopNodes` / `renderMobileNodes`）
  - `getFilteredEvents()` — 分类筛选 + 重要性筛选 + 搜索组合过滤
  - `switchSection()` / `showTimeline()` / `showHome()` — 板块切换
  - `openDetail()` / `closeDetail()` — 详情面板
- `validateSectionData()` 只在 `localhost` / `127.0.0.1` 运行，不影响生产环境。
- **返回按钮已改为跳转到 `/`**，不是页面内切换。

### 4. `history/data/manifest.json`

- 4 个板块：overview / ancient / modernEarly / modern
- 字段：`id, title, desc, stamp, cardDesc, cardFile, detailFile, nodeCount`
- `cardFile` / `detailFile` 为相对路径（如 `data/cards/china-ancient.json`），受 `<base>` 标签影响，实际请求 `/history/data/cards/...`。

### 5. 事件字段标准（17 个）

```javascript
{
  id, scope, section, region, civilization, title, dateText,
  startYear, endYear, eraId, eraName, dynasty, type,
  importance, summary, tags, relatedIds
}
```

### 6. 详情字段结构

```javascript
{
  id, background, content, influence, whyImportant, relatedIds
}
```

---

## UI 风格要求

- **不要开场动画**，不要水墨气流开场，不要页面渐显动效。
- 静态淡白、黑灰水墨山水背景。
- 前景现代半透明卡片、横向时间轴、冷白宣纸感、大圆角、柔和阴影、清晰可读。
- **明确不要**：米黄色古风、红金国潮、青绿色装饰、红色印章、金线、厚重博物馆风、复杂纹理。
- 一句话：**山水在后，时间在前。背景负责意境，内容负责阅读。**

---

## 已知问题（接手前必读）

1. **性能已部分缓解，但仍有上限**：古代史 179 节点 + 近代史 104 节点，已通过分批渲染、RAF 节流、CSS contain 等手段缓解。若未来突破 250+ 节点/板块，需考虑虚拟渲染或按子时期拆分 JSON。
2. **内容质量待优化**：阶段 10~12 的部分早期节点 `whyImportant` 和详情基于类型模板生成，可进一步个性化。核心节点建议人工精修。
3. **无深层链接**：无法通过 URL 直接定位到某个板块或某个事件详情。
4. **SEO 局限**：单页应用，事件内容对搜索引擎不可见。需要添加 `<meta>` 和 Open Graph。
5. **背景图未替换**：`assets/` 为空，真实 webp 图片待制作和替换。
6. **relatedIds 为空**：所有事件的 `relatedIds` 当前均为空数组，后续可补充事件关联网络。

---

## 下一步优先级

1. **部署上线（最优先）**：推送到 GitHub 并部署到 Vercel，绑定 `muwentao.com`。部署步骤参考下方。
2. **背景图制作与替换**：制作淡白黑灰水墨山水 webp 图片放入 `history/assets/`。
3. **SEO 优化**：添加 `<meta>` 描述、Open Graph、`<link rel="canonical">`。
4. **内容精修**：人工打磨早期模板化节点的 `whyImportant` 和详情文本。
5. **URL hash 路由**：支持 `#/ancient/ancient-qin-unification` 这类深层链接。

---

## 部署步骤（Vercel）

**方式一：CLI 直接部署（最快）**
```bash
cd muwentao-site
npx vercel login      # 浏览器授权登录
npx vercel            # 部署预览环境
npx vercel --prod     # 推送到生产环境
```

**方式二：GitHub + Vercel 自动部署（推荐）**
1. 在 GitHub 新建仓库（如 `muwentao-site`）
2. 推送 `muwentao-site/` 目录内容到仓库根目录：
   ```bash
   cd muwentao-site
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/你的用户名/muwentao-site.git
   git push -u origin main
   ```
3. 打开 https://vercel.com/new，Import GitHub 仓库
4. Framework Preset 选 **Other**（纯静态），直接 Deploy

**绑定自定义域名 `muwentao.com`**
1. Vercel 项目 → Settings → Domains → 输入 `muwentao.com` → Add
2. 在域名服务商添加解析记录：
   - `A` 记录 → `76.76.21.21`
   - `CNAME` 记录 → `www` → `cname.vercel-dns.com`
3. 等待 Vercel 验证通过（通常几分钟）

---

## 本地开发

```bash
cd muwentao-site
python3 -m http.server 8765
# 浏览器访问 http://localhost:8765/         ← 主站首页
# 浏览器访问 http://localhost:8765/history/  ← 历史时间轴
```

无需编译、无环境变量、无配置文件。

---

## 修改前必读 checklist

- [ ] 确认不会引入框架、数据库或后端依赖。
- [ ] 确认不会覆盖主站首页（`/index.html`）。
- [ ] 确认历史时间轴路径保持为 `/history/`。
- [ ] 确认所有 fetch 路径相对 `/history/` 可用。
- [ ] 修改 `style.css` 后检查移动端 `@media (max-width: 768px)`。
- [ ] 修改数据文件后运行本地测试，检查浏览器控制台无红色报错。
