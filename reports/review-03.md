# 审核记录 03：DEF-11 无向量配置时关键词入口与 Worker 降级受阻

**审核对象**：知识检索页默认模式、索引 Worker 的无 Embedding 启动分支
**历史发现背景**：准备真实用户试用时的场景走查；修复提交日期为 2026-11-13 22:15（提交元数据）
**本记录整理日期**：2026-11-19
**代码修复提交**：`5b321bb04b73058dccb22c12980e9cc32761295f`
**证据来源**：`reports/验收与测试流程报告-2026-11-12.md` 的 DEF-11 小节、`git show 5b321bb`、现存 `campusclaw/views/page_views.py`、`campusclaw/templates/knowledge.html`、`campusclaw/index_worker.py`、`scripts/check_ui_index.py`。

> 原始发现是试用准备阶段的人工场景走查，不是脚本自动发现。本记录是 AI 对历史材料和修复提交的后验审核，没有在本日重新启动 Worker 或重跑当时的在线试用；不把当前相关脚本冒称为原始缺陷的完整复现。

## 审核手段与范围

- **手段**：核对验收报告中的人工走查描述和红绿结果；检查修复提交；对照当前路由、模板与 Worker 的能力判断分支；辨别 `--once` 降级验证与常驻 Worker 等待缺陷之间的差异。
- **检查内容**：未配置 `EMBEDDING_*` 时，`/knowledge` 默认检索模式；关键词与混合/向量 API 的差异；常驻 Worker 是否仍等待 Qdrant；`--once` 下的既有关键词回退行为。
- **判据**：
  1. 无 Embedding 时，用户默认得到可用的关键词检索入口；向量/混合选项明确不可用，不得把 503 当成可用功能。
  2. 常驻 Worker 在无 Embedding 配置时应继续认领任务，并能完成纯关键词索引；不能无限等 Qdrant。
  3. 修复结果必须有历史操作、状态或日志证据；没有保存的原始记录要列为证据限制。

## 发现

验收报告记录了两个入口问题：

1. `/knowledge` 把 `hybrid` 放在首项。无 `EMBEDDING_*` 配置时，用户按页面默认选项检索会得到 503；同一环境下显式 `mode=keyword` 返回 HTTP 200 并命中。
2. 常驻 `index_worker` 在无向量配置时仍先等待 Qdrant，日志反复为 `Waiting for Qdrant before claiming index tasks`，任务持续 queued/pending，原有失败后的关键词回退逻辑因此没有机会执行。

报告同时指出边界：`--once` 会跳过常驻等待，已能触发 `ModelUnavailable → Keyword fallback rebuilt → ready → keyword 命中`；因此 `--once` 的成功只证明回退函数本身工作，不足以证明常驻 Worker 问题已解决。

## 修复与历史验证

提交 `5b321bb` 修改三个文件：

- `campusclaw/views/page_views.py` 向模板提供 `embedding_ready` / `chat_ready`。
- `campusclaw/templates/knowledge.html` 在无 Embedding 时默认选中关键词，禁用并说明向量与混合选项不可用；简短回答按钮按服务能力禁用。
- `campusclaw/index_worker.py` 仅在 `embedding_ready` 时等待 Qdrant；未配置时记录降级日志并直接开始认领任务。

历史验收报告记录的同环境修复后结果（本轮未重跑）：

| 验证项 | 修复前 | 修复后历史结果 |
| --- | --- | --- |
| 页面默认模式 | hybrid | keyword；向量、混合选项 disabled |
| 上传后索引状态 | pending 持续不变 | 约 2 秒为 pending，约 6 秒为 ready |
| 学生关键词检索 | 页面默认路径为 503；显式 keyword 可用 | HTTP 200，命中 1 条且为该材料 |
| 常驻 Worker 日志 | 持续等待 Qdrant | `Embedding not configured; claiming tasks without waiting for Qdrant`，之后认领任务 |
| 全门禁 | 修复前未给该行结果 | 六项通过，退出码 0 |

## 可复核入口、提交与证据边界

```powershell
# 当前仓库的隔离 UI/Worker 相关回归脚本；使用临时数据目录。
python scripts/check_ui_index.py

# 专项隔离切片、关键词与 Worker 测试（以脚本当前说明为准）。
python scripts/test_retrieval_chunk_rebuild.py

# 查看 DEF-11 的原始实现改动
git show --stat --oneline 5b321bb
git show 5b321bb -- campusclaw/views/page_views.py campusclaw/templates/knowledge.html campusclaw/index_worker.py
```

注意：`scripts/check_ui_index.py` 内部用的是 `index_worker --once`，它可以覆盖关键词回退与材料状态页面，但**不能单独复现修复前常驻 Worker 的无限等待**。当前报告未附 DEF-11 当时的逐条命令、独立 Worker 原始 stdout 文件或 HTTP 响应归档；上述“约 2 秒/6 秒”、HTTP 200 与命中数来自验收报告文字记录，属于可引用的历史结果，原始机器输出待补档。`scripts/test_retrieval_chunk_rebuild.py` 是仓库现有的隔离回归入口，不将其测试结果冒充为 2026-11-13 的历史结果。

## 审核结论与待补项

历史验收报告与修复提交 `5b321bb` 相互印证，支持默认关键词入口和常驻 Worker 无向量降级路径已修复；当前代码分支与修复目标一致。本记录基于报告、提交和代码核查整理，没有在本日重跑实验、启动服务或调用模型 API。原始完整 Worker 日志及部分 HTTP 响应未单独归档，运行结果应理解为历史报告摘要，不是原始机器输出。
