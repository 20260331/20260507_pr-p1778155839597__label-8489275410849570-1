# 优化文章浏览量统计

> **Workspace:** d:\code\trae\gsb\20260507_pr\label-00825-main-bug修复-1\TestM_2

---

## User
每次打开编辑表单，文章的浏览量就自动加一，编辑操作不该被计入阅读统计。浏览数增量应该只在读者真正查看文章详情时触发，管理后台的编辑预览不影响这个计数。使用现有 Node.js 和 Express 框架，SQLite 数据库，保持前后端分离架构不变。

## Assistant
现在我已经完全理解了问题的根源。让我总结一下发现：

**Bug 分析：**
- 后端路由 `GET /api/posts/:id`（`routes-posts.js:46-56`）在每次获取单篇文章时都会无条件执行 `view_count = view_count + 1`
- 前端有两个地方调用了 `api.getPost(id)`：
  1. `blog.js:117` — `viewArticle(id)` — 读者查看文章详情，**应该**增加浏览量 ✅
  2. `posts.js:153` — `openPostForm(id)` — 管理员编辑文章，**不应该**增加浏览量 ❌

**修复方案：** 将浏览量自增从 `GET /:id` 中剥离，创建独立的 `POST /:id/view` 端点，只在读者真正查看文章详情时由前端主动调用。这是最干净的架构方式——关注点分离。

现在更新前端 API 层，添加 `incrementView` 方法：

现在更新 `blog.js` 中的 `viewArticle` 函数，只在真正的读者查看文章详情时才调用 `incrementView`：

现在更新文章详情模板中的浏览量显示元素，给它加上 `id="articleViewCount"` 以便异步更新：

现在让我验证修改后的文件内容是否正确：

修复完成。以下是本次改动的详细说明：

## Bug 原因

`GET /api/posts/:id` 路由（`routes-posts.js:46-56`）在每次获取单篇文章时都无条件执行 `view_count = view_count + 1`，但该接口同时被两个场景调用：

| 调用位置 | 场景 | 是否应计数 |
|---|---|---|
| `blog.js:117` — `viewArticle(id)` | 读者查看文章详情 | ✅ 应该 |
| `posts.js:153` — `openPostForm(id)` | 管理员打开编辑表单 | ❌ 不应该 |

因为两者都调用 `api.getPost(id)`，导致每次编辑文章浏览量都 +1。

## 修复方案（关注点分离）

将浏览量自增从 `GET /:id` 中剥离为独立的 `POST /:id/view` 端点，只在读者真正查看文章详情时由前端主动调用。

### 修改的文件

1. **`server/routes-posts.js`** — `GET /:id` 移除浏览量自增逻辑，新增 `POST /:id/view` 专用端点
2. **`js/api.js`** — 新增 `incrementView(id)` 方法调用 `POST /:id/view`
3. **`js/blog.js`** — `viewArticle()` 中在加载文章数据后异步调用 `api.incrementView(id)`，并实时更新页面上的浏览数显示

### 行为变化

- **编辑文章**：`openPostForm(id)` 只调用 `api.getPost(id)`，**不再触发浏览量增加**
- **读者查看详情**：`viewArticle(id)` 调用 `api.getPost(id)` 获取数据后，额外调用 `api.incrementView(id)` 记录浏览，并通过 DOM 更新实时显示最新计数

## User
把后台里点开文章查看内容这件事和前台读者看详情分开，后台怎么预览都不能涨阅读数，只有博客浏览里的文章详情才计入阅读。

## Assistant
现在完全理清了。问题的核心在于：后台的两个地方（仪表盘最近文章、文章管理列表）点击文章卡片都调用了 `viewArticle(id)`，而 `viewArticle` 里面包含了 `api.incrementView(id)` 调用。`viewArticle` 应该只服务于博客浏览页的读者行为，后台需要独立的预览功能，不触发阅读计数。

在 `blog.js` 中，紧跟 `viewArticle` 函数后面新增 `previewArticle` 函数——复用同样的渲染模板，但不调用 `incrementView`：

等等，我需要保留 `viewArticle` 中的 `incrementView` 调用——那是博客浏览页读者查看时该有的。我刚才把那段删掉了，需要恢复：

好，`viewArticle` 已恢复完整。现在把后台的两个调用点从 `viewArticle` 改为 `previewArticle`：

验证结果完全符合预期：

- **`viewArticle`** 只出现在 `blog.js`——博客浏览页卡片点击 (58行) 和函数定义 (111行)，这是唯一触发阅读计数的地方
- **`previewArticle`** 出现在 `dashboard.js` (仪表盘)、`posts.js` (文章管理) 和 `blog.js` 函数定义 (159行)，这些是后台预览，不触发计数

修复完成。以下是本次改动总结：

## 问题

后台管理的三个入口都会调用 `viewArticle(id)`，而该函数内部调用了 `api.incrementView(id)` 导致浏览量增加：
- 仪表盘最近文章点击 → `viewArticle` → 浏览量 +1 ❌
- 文章管理列表卡片点击 → `viewArticle` → 浏览量 +1 ❌
- 博客浏览页卡片点击 → `viewArticle` → 浏览量 +1 ✅

## 修改内容

| 文件 | 改动 |
|---|---|
| `js/blog.js` | 新增 `previewArticle(id)` 函数——渲染同样的文章详情页，但**不调用** `incrementView`，仅供后台使用 |
| `js/posts.js:88` | 卡片点击从 `viewArticle` → `previewArticle` |
| `js/dashboard.js:100` | 最近文章点击从 `viewArticle` → `previewArticle` |

## 调用关系（修复后）

```
博客浏览页 → viewArticle(id) → api.getPost(id) + api.incrementView(id)  → 浏览量 +1 ✅
仪表盘     → previewArticle(id) → api.getPost(id)（仅读取）             → 浏览量不变 ✅
文章管理   → previewArticle(id) → api.getPost(id)（仅读取）             → 浏览量不变 ✅
编辑表单   → openPostForm(id) → api.getPost(id)（仅读取）               → 浏览量不变 ✅
```

