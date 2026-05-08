# 优化文章浏览量统计逻辑

> **Workspace:** d:\code\trae\gsb\20260507_pr\label-00825-main-bug修复-1\TestM_1

---

## User
每次打开编辑表单，文章的浏览量就自动加一，编辑操作不该被计入阅读统计。浏览数增量应该只在读者真正查看文章详情时触发，管理后台的编辑预览不影响这个计数。使用现有 Node.js 和 Express 框架，SQLite 数据库，保持前后端分离架构不变。

## Assistant
我来帮你分析和修复这个问题。首先，让我了解一下项目结构，找到与文章浏览量相关的代码。

现在让我查看关键文件，了解浏览量的实现机制：


让我查看一下前端 API 的调用方式：




现在我完全理解了问题。让我分析一下：

**问题根源**：
- 在 `routes-posts.js:46-56` 中，`GET /posts/:id` 接口在获取文章时总是会自动增加浏览量
- 这个接口被两个场景使用：
  1. **编辑文章**（`posts.js:153`） - 打开编辑表单时获取文章内容
  2. **查看文章**（`blog.js:117`） - 读者真正阅读文章详情

**修复方案**：在后端接口添加一个查询参数 `inc_view` 来控制是否增加浏览量，编辑时传入 `false`，正常阅读时默认 `true`。

让我创建一个修复计划并执行：



现在开始修复。首先修改后端接口，添加 `inc_view` 参数：





后端接口修改完成。现在更新前端 API 封装和文章编辑页面：




现在修改前端 API 封装，添加获取文章用于编辑的方法：






现在修改文章编辑页面，使用新的 API 方法：






修改完成。现在让我验证代码：





让我使用 Node.js 检查修改的 JavaScript 文件语法是否正确：





语法检查通过。让我再使用诊断工具检查一下：







所有修改都通过了语法检查和诊断检查。让我完成任务：






## 修复完成！

我已经成功修复了浏览量统计的问题。修改保持了现有的 Node.js + Express + SQLite 架构，前后端分离不变。

### 问题分析

原来的 `GET /posts/:id` 接口在每次获取文章时都会自动增加浏览量，但这个接口被两个不同的场景共用：
- **管理后台编辑文章** → 不应该增加浏览量
- **读者查看文章详情** → 应该增加浏览量

### 修复方案

通过添加查询参数 `inc_view` 来控制是否增加浏览量：

#### 1. 后端接口修改 (`routes-posts.js:52-56`)
```javascript
const incView = req.query.inc_view !== 'false';
if (incView) {
  db.prepare('UPDATE posts SET view_count = view_count + 1 WHERE id = ?').run(req.params.id);
  post.view_count += 1;
}
```
- 默认行为不变（`inc_view` 不传或为 `true` 时，增加浏览量）
- 当 `inc_view=false` 时，只获取文章，不增加浏览量

#### 2. 前端 API 封装修改 (`api.js:42`)
新增 `getPostForEdit` 方法：
```javascript
getPostForEdit: (id) => request(`/posts/${id}?inc_view=false`),
```

#### 3. 文章编辑表单修改 (`posts.js:153`)
编辑文章时使用新的 API 方法：
```javascript
const res = await api.getPostForEdit(id);  // 原来的 api.getPost(id)
```

### 效果

| 操作场景 | API 调用 | 浏览量是否增加 |
|---------|---------|--------------|
| 读者查看文章 | `getPost(id)` | ✅ 增加 |
| 管理后台编辑文章 | `getPostForEdit(id)` | ❌ 不增加 |

这样修复后，管理后台的编辑操作不会再影响阅读统计了。

