# 检索链路实测记录（正式库，2026-11-30）

## 一、运行信息

| 项 | 值 |
| --- | --- |
| 日期 | 2026-11-30 |
| 代码基线 | `8667d0a` |
| 部署方式 | `docker compose`（`campusclaw-app` / `campusclaw-worker-1` / `campusclaw-qdrant-1`） |
| Chat 模型 | `course-chat`（课程网关） |
| Embedding 模型 | `course-embedding`（2048 维，课程网关） |
| Qdrant | 容器内 `http://qdrant:6333`，宿主机映射 `127.0.0.1:6333` |
| 集合 | `campusclaw_chunks`，size 2048 / Cosine |
| 数据 | 正式库 `./data/app.db`（5 个活跃材料），未使用隔离副本 |

## 二、为什么要做这一步

前面几次验收都在「未配置 Embedding」的条件下进行：`acceptance_security.py` 会主动剔除 `CHAT_*` / `EMBEDDING_*` 以保证可复跑，检索判据走 `mode=keyword`；11-14 建的容器里 `CHAT_MODEL` 等变量为空。

结果是：**配置写了，但没生效**。`_retrieve_for_answer` 在 `embedding_ready=False` 时直接走关键词，向量集合从未创建。这一步把配置真正接进运行中的服务，并留下可复核的链路证据。

## 三、让配置生效

容器创建于 2026-11-14，`.env` 于 2026-11-30 13:22 才写入，环境变量在容器创建时就已固定，因此必须重建而不是重启：

```
docker compose up -d --force-recreate --pull never app worker
```

重建后容器内可见：

```
EMBEDDING_MODEL=course-embedding
EMBEDDING_BASE_URL=https://ai-gateway.devops.hello1023.com/v1
QDRANT_COLLECTION=campusclaw_chunks
CHAT_MODEL=course-chat
```

数据通过 `./data:/app/data`、`./uploads:/app/uploads` 绑定挂载，Qdrant 用命名卷，重建不丢数据。

## 四、存量材料重建索引

配置生效后，存量切片只在 SQLite FTS 里，Qdrant 集合不存在。按界面同一条路径（`retrieval_db.enqueue()`，即 `POST /api/materials/<id>/reindex` 的核心动作）对 5 个活跃材料入队，策略沿用各材料 `material_index.strategy_json` 的原值：

| job | material | 标题 | 结果 |
| --- | --- | --- | --- |
| 11 | 1 | A 班示例讲义 | done |
| 12 | 2 | B 班示例讲义 | done |
| 13 | 6 | 本班 FAQ 汇总（自动生成） | done |
| 14 | 7 | 第三章 二元一次方程组讲义 | done |
| 15 | 8 | 英语写作课讲义（B 班） | done |

worker 日志（建集合、入库、清理旧 generation）：

```
POST https://ai-gateway.devops.hello1023.com/v1/embeddings        200
GET  http://qdrant:6333/collections/campusclaw_chunks/exists       200
PUT  http://qdrant:6333/collections/campusclaw_chunks/points       200
POST http://qdrant:6333/collections/campusclaw_chunks/points/delete 200
```

历史遗留的 job 8/9/10 状态为 `failed`、`last_error=ModelUnavailable`，是 11-14 未配置 Embedding 时的记录，本次未修改。

## 五、集合与向量

```
GET /collections/campusclaw_chunks
{"status":"green","points_count":5,
 "config":{"params":{"vectors":{"size":2048,"distance":"Cosine"}}}}
```

payload 的 `class_id` 分布：A 班 3 个（material 1、6、7），B 班 2 个（material 2、8）。

## 六、三种检索模式

同一问题「代入消元法 解方程组」，班级 `class_id=1`：

| 模式 | 命中 | 首条 material | score | 分数来源 |
| --- | --- | --- | --- | --- |
| `vector` | 2 | 7 | 0.5536 | Qdrant 余弦相似度 |
| `keyword` | 2 | 7 | 4.3117 | SQLite FTS（bm25） |
| `hybrid` | 2 | 7 | 0.0328 | 融合后分数 |

三套量纲互不相同。若向量路不可用而静默回退，`hybrid` 的分数会与 `keyword` 同源，本次没有出现。

## 七、跨班隔离

`hybrid` 模式下按班级检索，结果只落在本班材料：

| 提问班级 | 问题 | 命中 material | 说明 |
| --- | --- | --- | --- |
| A 班（id=1） | 代入消元法 | 6、7 | 均为 A 班材料 |
| B 班（id=2） | 代入消元法 | 无 | B 班没有数学材料 |
| B 班（id=2） | 议论文 论点 论据 | 8 | B 班写作讲义 |
| A 班（id=1） | 议论文 论点 论据 | 无 | A 班没有写作材料 |

双向都为空说明过滤来自 Qdrant payload 的 `class_id`，不是「对方班没材料」的假象——B 班的 material 2、8 在库中确实是 `active` 且已在集合内。

## 八、边界（不外推）

1. 本次只验证「配置接入 + 索引重建 + 检索链路 + 跨班过滤」，**没有**在正式库上重跑聊天问答；`course-chat` 的真实回答见 `reports/sec08-materials/real-embedding-experiment-2026-11-30.md`（隔离实例）。
2. 每个材料只有 1 个 chunk（正文都在 800 字以内），检索命中集中，不能代表长文档的分片与召回质量。
3. 上面的检索调用直接走 `campusclaw.retrieval.search()`，未经过 HTTP 会话；接口层的权限判据仍以 `acceptance_security.py` 为准。
4. 重建索引沿用了各材料原有策略，未做切分参数对比实验。
