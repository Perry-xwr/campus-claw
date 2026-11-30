# 审核记录 03：DEF-11 无向量配置时关键词入口与 Worker 降级受阻

**审核对象**：知识检索页默认模式、索引 Worker 的无 Embedding 启动分支
**历史发现背景**：准备真实用户试用时的场景走查；修复提交日期为 2026-11-13 22:15（提交元数据）
**本记录整理日期**：2026-11-19
**代码修复提交**：`5b321bb04b73058dccb22c12980e9cc32761295f`（入口：页面首项与 Worker 等待条件）、`be61d2bc20692b7447d2a34838c2b861b4f4d73a`（执行路径：无向量直通关键词索引）
**证据来源**：`reports/验收与测试流程报告-2026-11-12.md` 的 DEF-11 小节、`git show 5b321bb`、`git show be61d2b`、现存 `campusclaw/views/page_views.py`、`campusclaw/templates/knowledge.html`、`campusclaw/index_worker.py`、`scripts/check_ui_index.py`。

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

### 二次修复：`be61d2b` 把降级做成正常路径（2026-11-15）

上表的「修复后」是 `5b321bb` 当时的行为，只解决了「不等待」这一半。`process_one()` 仍先按有向量处理：创建 pending generation、调用 embedding，失败后才由 `backfill_keyword_ready` 回退重建 FTS。也就是说无向量环境下每次索引都要先撞一次失败。

提交 `be61d2b` 在 `process_one()` 开头加了 `if not config.embedding_ready:` 分支，直接把切片写入 `knowledge_chunks_fts` 并把 `material_index` / `index_jobs` 标 ready，不创建 pending generation、不调用 embedding、不碰 Qdrant。源码注释写明理由：关键词索引本身是完整模式，不应先造一个必然失败的中间态。

因此：**「约 2 秒 / 6 秒」只适用于 `5b321bb` 到 `be61d2b` 之间**。当前走直通路径，`pending` 只覆盖切片写入的一瞬，不再包含「等待 embedding 超时」的时间。当前实现位置：`campusclaw/index_worker.py` 的 `process_one()`。

这条二次修复没有单独的门禁输出归档；`scripts/test_retrieval_chunk_rebuild.py`（同属 `be61d2b`）覆盖了切分策略与重建路径，但它不冒充无向量直通分支的实测。

## 可复核入口、提交与证据边界

```powershell
# 当前仓库的隔离 UI/Worker 相关回归脚本；使用临时数据目录。
python scripts/check_ui_index.py

# 专项隔离切片、关键词与 Worker 测试（以脚本当前说明为准）。
python scripts/test_retrieval_chunk_rebuild.py

# 查看 DEF-11 的原始实现改动
git show --stat --oneline 5b321bb
git show 5b321bb -- campusclaw/views/page_views.py campusclaw/templates/knowledge.html campusclaw/index_worker.py

# 查看二次修复：无向量时的关键词直通分支
git show be61d2b -- campusclaw/index_worker.py
```

注意：`scripts/check_ui_index.py` 内部用的是 `index_worker --once`，它可以覆盖关键词回退与材料状态页面，但**不能单独复现修复前常驻 Worker 的无限等待**。当前报告未附 DEF-11 当时的逐条命令、独立 Worker 原始 stdout 文件或 HTTP 响应归档；上述“约 2 秒/6 秒”、HTTP 200 与命中数来自验收报告文字记录，属于可引用的历史结果，原始机器输出待补档。`scripts/test_retrieval_chunk_rebuild.py` 是仓库现有的隔离回归入口，不将其测试结果冒充为 2026-11-13 的历史结果。

## 审核结论与待补项

历史验收报告与两次修复提交 `5b321bb`、`be61d2b` 相互印证：前者解开入口（页面默认与 Worker 等待），后者把无向量时的关键词索引改成直通路径而非失败后回退，两处合起来才支撑「默认关键词入口和 Worker 无向量路径可用」这一结论；当前代码分支与修复目标一致。本记录基于报告、提交和代码核查整理，没有在本日重跑实验、启动服务或调用模型 API。原始完整 Worker 日志及部分 HTTP 响应未单独归档，运行结果应理解为历史报告摘要，不是原始机器输出。

## 后续状态（2026-11-30）

本节只补充外部条件的变化，避免读者把本记录里的「未配置 Embedding」误当成当前状态；正文判断仍按 2026-11-13 至 11-15 的原始事实保留，不做回溯改写。

- 环境已配置课程网关的 `course-embedding`（2048 维）与 `course-chat`，`RetrievalConfig.embedding_ready` 与 `chat_ready` 均为 `True`。
- 默认检索因此走 hybrid 真实向量链路；本文描述的「无 Embedding 时降到关键词」只在配置缺失时启用，已不是常态。
- 真实链路实测（2048 维集合、三模式分数对照、跨班 payload 过滤）见 `reports/sec08-materials/real-embedding-experiment-2026-11-30.md`。
