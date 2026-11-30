# CampusClaw 项目报告（第 11 课）

**项目：** CampusClaw｜班级答疑与可追溯知识库

**仓库：** [Perry-xwr/campus-claw](https://github.com/Perry-xwr/campus-claw)

**演示录屏：** [CampusClaw 项目演示视频（百度网盘）](https://pan.baidu.com/s/1MfejSC3vB0uU8sMszKTDAQ?pwd=vhup)，提取码：`vhup`

**使用的 Harness：** OpenAI Codex

**支撑记录目录：** [reports/](reports/)

| 成员 | 分工、仓库路径与代表提交 |
| --- | --- |
| 肖文睿（Perry-xwr） | 需求设计、项目统筹、文档及部分功能优化 · [docs/requirements/](docs/requirements/) / [openspec/](openspec/) · `87bc72d`、`be61d2b` |
| 张博远（Git 作者 zhang） | Flask 后端与核心业务实现 · [campusclaw/](campusclaw/) · `e12d0e0`、`d4d862c` |
| 方明洋（fangm0137） | 自动化测试、质量门禁、缺陷排查与性能验收 · [apitest/](apitest/) / [reports/](reports/) / [scripts/](scripts/) · `c07e39f`、`550f56a`、`d9383e9` |

## 1. 一句话介绍（10 分）

CampusClaw 面向教师和学生，解决教学资料分散、班级知识难以检索及重复答疑的问题，提供教学材料管理、可追溯知识检索、智能解题助手、班级答疑和 FAQ 知识沉淀功能。

## 2. AI 写了什么（20 分）

本组使用 OpenAI Codex 作为 Harness，辅助生成代码与规约。代码和规约之外的 AI 产出包括：

| AI 产出 | 内容与仓库位置 |
| --- | --- |
| 开发规则与核查清单 | 开发规范、七类核查问题及审核合入要求：[AGENTS.md](AGENTS.md)、[docs/AI代码审核核查清单.md](docs/AI代码审核核查清单.md) |
| 测试用例与验收脚本 | 接口注入、安全反例、异步任务、审计及运行观测检查：[apitest/cases/](apitest/cases/)、[scripts/](scripts/) |
| 审核记录 | 缺陷发现、审核判据、修复与复核结果：[评审表](docs/AI代码审核评审表.md)、[reports/](reports/) 下六份 review 记录 |
| 高风险三查与复现记录 | 并发、事务、权限的验证方法与结果：[reports/](reports/) 下三份 risk 记录及 [异步任务专项复现报告](reports/async-verify.md) |
| 压测脚本与报告 | 并发查询、吞吐量、P95 及缓存前后对比：[scripts/bench.py](scripts/bench.py)、[reports/bench.md](reports/bench.md) |
| 门禁与持续集成 | 自动化检查编排、退出码判定和 CI 工作流：[scripts/check_all.py](scripts/check_all.py)、[Makefile](Makefile)、[.github/workflows/check.yml](.github/workflows/check.yml) |
| 项目文档 | 项目介绍、环境配置、启动与验收说明：[README.md](README.md) |

七类核查清单见 [docs/AI代码审核核查清单.md](docs/AI代码审核核查清单.md)，实际检查方法如下：

| 核查类别 | 核查问题、检查手段与证据 |
| --- | --- |
| 接口入口 | 参数、认证和状态码是否符合契约；通过隔离 HTTP 用例检查非法请求及正常对照。[接口结果](reports/evidence/apitest-result.json) |
| 业务逻辑 | 状态流转与重复执行是否正确；通过异步验收检查 202 入队、任务完成与幂等性。[异步复现报告](reports/async-verify.md) |
| 数据库操作 | 事务边界与唯一约束是否可靠；通过代码走查、消费者停启及重复投递验证任务恢复与结果唯一性。[事务记录](reports/risk-transaction.md) |
| 公共函数 | 授权复用、错误返回及写入约束是否正确；通过静态评审发现早期队列设计缺少数据库唯一约束的问题。[评审表](docs/AI代码审核评审表.md) |
| 错误处理 | 异常状态与降级路径是否正确；检查门禁通过、跳过与失败三态，并检查外部服务未配置时的检索及解题助手降级机制。[干净目录记录](reports/evidence/gate-clean-dir.md)、[检索降级审核](reports/review-03.md)、[解题助手降级审核](reports/review-06.md) |
| 安全与隐私 | 是否存在越权、注入及密钥泄漏；通过隔离安全用例、密钥扫描和依赖基线检查验证。[安全记录](reports/security-precheck.md) |
| 性能 | 并发查询下吞吐、延迟与错误率是否改善；通过 20 并发、60 秒的重复查询压测比较缓存前后表现。[压测报告](reports/bench.md) |

上述七类核查均落到具体脚本或记录，命令可按上表链接复跑；覆盖面按所列场景计算，未按业务功能清单逐项展开。

## 3. 审核记录（25 分）

| 审核记录 | 检查手段 | 检查内容 | 判据 | 实际结果 |
| --- | --- | --- | --- | --- |
| [review-01.md](reports/review-01.md) · SEC-02/03 | **脚本复核：** 独立进程及隔离数据库中运行安全验收脚本 | 跨班访问、跨班检索及学生越权修改 | 跨班访问返回 404、跨班检索为空、本班对照有结果；学生越权操作返回 403 且数据不变 | **通过。** 两项复现值与原记录一致，属于既有安全检查结果的独立复核 |
| [review-02.md](reports/review-02.md) · DEF-10 | **AI 后验自审：** 对照历史门禁记录、修复提交及脚本分支 | 无审计调用样本时的判定、证据覆盖及门禁汇总逻辑 | 无样本不得判通过，跳过与通过须分别汇总，不覆盖已有证据 | **红 → 修复。** 早期无样本被错误判绿，且原有证据被覆盖。提交 `550f56a` 引入通过、跳过、失败三态，空样本返回约定跳过码 75，并保留已有证据 |
| [review-03.md](reports/review-03.md) · DEF-11 | **人工场景走查与后验核对：** 检查检索入口、Worker 等待及索引执行分支 | 无 Embedding 配置时的检索与索引降级能力 | 默认使用可用的关键词检索；常驻 Worker 不依赖 Qdrant 即可完成关键词索引 | **红 → 修复。** 原默认混合检索返回 503，常驻 Worker 持续等待 Qdrant。提交 `5b321bb` 修复默认模式和等待条件，历史复测关键词检索返回 200、索引恢复 ready；提交 `be61d2b` 进一步实现关键词索引直通路径。部分历史原始日志未单独归档 |
| [review-04.md](reports/review-04.md) · SEC-07 | **脚本发现：** 安全验收脚本检查审计查询接口及数据库表结构 | 审计数据是否包含操作人、技能标识、结果状态、耗时及用量 | 必要字段缺失即判红，不能仅依据 HTTP 200 或空列表判通过 | **红 → 修复 → 绿。** 早期审计表缺少技能标识、耗时及用量等字段；提交 `b56c63a` 补充字段及采集逻辑，后续 JSON 验收记录转绿 |
| [review-05.md](reports/review-05.md) | **CI 异常触发与 AI 排查：** 对比同一提交的两次 CI 运行并进行本地复测 | 异步响应时间判据是否受机器运行速度影响 | 在代码、命令与参数相同的条件下，判定应具有足够稳定性 | **待改进。** 同一提交 `d7b7962` 首次失败、未修改代码重跑后通过。排查认为时间阈值存在环境敏感性，已提出改进方案，尚未修改判据。[CI 记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43595516416) |
| [review-06.md](reports/review-06.md) · DEF-12 | **用户反馈与脚本验证：** 根据反馈核对审计流水、班级提示词及本地引导逻辑 | 无生成模型时，解题助手的兜底措辞是否符合班级人设 | 英语写作班不应收到固定数学引导；应说明未接入模型时的模板来源 | **红 → 修复 → 脚本与用户视角双绿。** 修复本地模板措辞选择逻辑，将判据固化至 `scripts/check_ui_tutor.py`，11 月 30 日复测 12 条断言全部通过；同日用 B 班账号在该班复核改前/改后措辞，5 条判据通过（[复核记录](reports/evidence/def12-ui-recheck-2026-11-30.md)）。U4 本人复签未取得 |

**来源统计：** 六份审核记录涵盖 AI 后验自审、脚本发现、CI 异常排查、人工走查、用户反馈及独立复核。其中 DEF-10 为 AI 后验自审，SEC-07 为脚本发现，review-05 为 CI 异常触发的 AI 排查。review-01 属于独立复核，不计为首次发现问题。

人工发现的检索降级及班级人设问题通过 `scripts/check_ui_index.py`、`scripts/check_ui_tutor.py` 等脚本固化回归判据，减少后续回归对重复人工判断的依赖。

## 4. 高风险三查（25 分）

### 并发与幂等

证据：[reports/risk-concurrency.md](reports/risk-concurrency.md)

- **手段：** 在隔离环境中运行 `scripts/acceptance_async.py`，模拟重复提交与重复投递。
- **内容：** 同一提交是否仅产生一份生效结果，重复执行是否改变评分，任务状态查询是否只读。
- **判据：** 两次提交返回相同任务 ID；结果表仅有一条生效记录；执行次数如实递增而评分不变；数据库唯一约束保证结果幂等。
- **结果：** 两次提交返回相同 `task_id`，结果表 1 行，`attempts=2`，评分保持 74 不变。去重判定落在写入结果那条语句上，由数据库唯一约束保证先到先写、后到的重投不产生第二行，因此同时写入与重复执行都不会写出两份生效结果。

### 事务

证据：[reports/risk-transaction.md](reports/risk-transaction.md)

- **手段：** 走查 `task_db.submit()`、`task_db.complete()` 的事务边界，并通过异步验收脚本验证消费者停启。
- **内容：** 提交记录与任务记录是否在同一事务中写入；消费者未运行时能否提交；恢复后任务能否自动完成。
- **判据：** 提交与任务同事务写入；消费者停止时接口返回 202，任务保持 `pending`、`attempts=0`；恢复后进入 `succeeded`，无需重新提交。
- **结果：** 符合判据。停消费者即故障注入：提交返回 202，任务停留 `pending`、`attempts=0`；恢复后自动进入 `succeeded`，无需重新提交，本次 `attempts=1`。系统采用至少一次投递与结果幂等生效机制，`attempts` 可递增而评分不变；“无孤儿”的依据是 `task_db.submit()` 中提交记录与任务记录同事务写入，核对过程见 [reports/risk-transaction.md](reports/risk-transaction.md)。

### 权限

证据：[reports/risk-authz.md](reports/risk-authz.md)

- **手段：** 使用 `scripts/acceptance_security.py` 的隔离 HTTP 用例，分别以不同班级账号进行交叉访问和检索。
- **内容：** 跨班材料访问、双向跨班检索及本班正常访问对照。
- **判据：** 跨班材料访问返回 404，跨班检索为 0 条，本班检索至少返回一条。
- **结果：** 跨班材料访问返回 404；A1 检索 `B_ONLY_SEED` 返回 0 条，B1 检索 `A_ONLY_SEED` 返回 0 条，本班对照返回 1 条，符合班级隔离判据。

**补充复现：** 11 月 30 日重新执行第 8 课三条异步判据，三项均通过，退出码 0。20 次提交均返回 202，提交响应 P95 为 37.19 ms，单次模拟任务执行耗时为 266.65 ms；消费者恢复和重复投递幂等性判据同样满足。

该次测试使用模拟任务耗时，不代表真实模型推理性能，响应时间判据仍存在环境敏感性。详见 [异步任务专项复现报告](reports/async-verify.md) 与 [验收 JSON](reports/evidence/async-acceptance-2026-11-30.json)。

## 5. 门禁与演示（20 分）

### 5.1 三层质量门禁

| 门禁层级 | 实现与验证情况 |
| --- | --- |
| 本地统一门禁 | [scripts/check_all.py](scripts/check_all.py) 编排七项检查，[Makefile](Makefile) 中的 `make check` 封装同一入口。支持通过、跳过和失败三态 |
| 持续集成 | [.github/workflows/check.yml](.github/workflows/check.yml) 自动执行安全、异步、注入、审计、观测及容器等检查 |
| 主分支保护 | `main-protection` 规则集（`enforcement: active`，无 bypass）要求经 PR 且「门禁（安全 / 异步 / 注入 / 审计 / 观测 / 容器）」检查成功才可合入，同时禁止强推与删除。配置原文见 [规则集记录](reports/evidence/ruleset-main-protection-2026-11-30.md) |

主分支保护的判据是**规则集配置本身**：`pull_request` 规则 + 必需的 CI 状态检查 + `bypass_actors` 为空，任何人都无法绕过。组员直推时收到的 `GH013: Changes must be made through a pull request` 是这条规则在客户端的表现，作为一致性旁证；本报告不把它当作唯一证据，因为它是一次性终端输出、第三方无法独立核验。

### 5.2 先红后绿

详见 [reports/gate-red-green.md](reports/gate-red-green.md)。

- **引入缺陷：** 提交 `7f9af27` 临时绕过 Cookie 会话的 CSRF 校验。
- **先红：** 接口测试 18/20 通过，2 条反例失败，门禁退出码 1。[GitHub CI 失败记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43248188556)。
- **修复缺陷：** 提交 `f73a73e` 恢复正确的 CSRF 校验逻辑。
- **后绿：** 同一组接口测试 20/20 通过，门禁退出码 0。[GitHub CI 成功记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43248376283)。

上述历史实验验证了门禁对缺陷的检测能力；合入限制由 5.1 的主分支保护规则承担，缺陷若再次进入，同一组检查失败即无法合入。

### 5.3 验证命令及录屏结果

录屏在同一环境内实际操作登录、教学材料上传与索引、知识检索与来源追溯（检索结果由向量检索命中返回），随后执行 `make check` 所封装的统一 Python 门禁入口、异步任务和安全专项验收脚本。

复现三组命令时请准备独立的干净仓库副本，不复制原项目 `.env`、数据库、上传文件或演示数据，并优先在未继承真实模型、Qdrant 等外部服务配置的终端中执行，避免影响正式数据。该情况下检索自动回退关键词模式，三组命令的判据不受影响；录屏为同时展示真实检索链路，在已配置 embedding 的环境中执行，复现命中结果需另行配置课程网关的 embedding 服务。

在副本根目录准备环境：

```powershell
uv sync --locked
$python = (Resolve-Path '.venv\Scripts\python.exe').Path
$env:PYTHONUTF8 = "1"
$env:PYTHONIOENCODING = "utf-8"
```

执行三组验证命令：

```powershell
& $python scripts/check_all.py
& $python scripts/acceptance_async.py --out reports/evidence/async-acceptance-recording.json
& $python scripts/acceptance_security.py --out reports/evidence/security-acceptance-recording.json
```

录屏未重新安装依赖，直接使用本地已有虚拟环境执行上述三个脚本。

| 录屏验证 | 实际结果 |
| --- | --- |
| 统一质量门禁 | 7 项检查，6 项通过、0 项失败；当前环境无实际技能调用样本，审计回查项按规则跳过，退出码 0 |
| 异步任务验收 | 3 项判据全部通过，退出码 0 |
| 安全与权限验收 | 7 项判据均满足，退出码 0；依赖漏洞检查采用离线登记方式，未进行在线漏洞库比对，漏洞数量未知 |

审计回查项在无调用样本时返回约定跳过码 75，不计为通过，也不覆盖已有证据。在含调用记录的环境中，历史回查记录显示 8 条调用的七列字段均齐备，详见 [reports/audit-recheck.md](reports/audit-recheck.md)。

上述三组命令不要求评委持有模型 API Key，业务与安全判据可在无外部服务配置时独立复现。录屏中的检索命中来自向量检索链路；安全验收脚本为避免依赖外部服务，跨班检索判据在关键词模式下执行，hybrid 模式下的双向跨班隔离另见 5.4 班级隔离行。生成模型回答的补充验证见 5.4。

依赖检查支持在线漏洞库比对和离线登记两种路径。组员于 11 月 30 日另行执行了 `pip-audit 2.10.1` 的在线比对，`requirements.txt` 的 10 项声明依赖无已知漏洞，退出码 0；原始输出见 [pip-audit-online-2026-11-30.md](reports/evidence/pip-audit-online-2026-11-30.md)，11 月 12 日的历史离线记录见 [pip-audit-osv-2026-11-12.md](reports/evidence/pip-audit-osv-2026-11-12.md)（原样保留，未被覆盖）。该次比对发生在原录屏之后，不计入原录屏验收结论。

### 5.4 外部服务真实链路专项复测

为补充录屏未覆盖的生成模型回答与跨班隔离量化核对，组员于 2026 年 11 月 30 日使用课程网关提供的 `course-chat` 与 `course-embedding`，在代码版本 `8667d0a` 对真实模型及向量检索链路开展专项复测。

配置过程中发现，仅修改 `.env` 并重启已有容器不能更新容器创建时注入的环境变量，需要重新创建相关容器才能使新配置生效。该现象属于容器配置生效机制，而非业务代码缺陷。

组员报告的专项复测结果如下：

| 验证环节 | 报告结果 |
| --- | --- |
| Embedding | `course-embedding` 返回 2048 维向量，Qdrant 集合按实际向量维度创建 |
| Qdrant 与索引 | `campusclaw_chunks` 集合采用 2048 维、Cosine 距离，包含 5 个向量点，payload 含 `class_id`；5 个活跃材料的重新索引任务均完成 |
| 入库 | Embedding API 请求、向量点写入及旧 generation 清理请求均返回 HTTP 200 |
| 检索模式 | 同一问题的 vector、keyword、hybrid 模式分别返回不同类型的检索分数，结合向量入库与查询结果验证检索链路 |
| 班级隔离 | hybrid 模式下，A 班数学问题仅命中 A 班材料，B 班写作问题仅命中 B 班材料，双向跨班对照均为空 |
| 生成模型 | `course-chat` 在隔离实例中 5 次请求均返回 HTTP 200，回答包含讲义来源引用，`meta.retrieval_mode` 均为 `hybrid` |

上表为组员按上述代码版本另行开展的专项复测，覆盖生成模型回答与双向跨班隔离量化核对；录屏侧重材料管理与检索命中的现场操作，二者记录角度不同。证据已归档：

- [正式库向量检索链路实测（2026-11-30）](reports/evidence/retrieval-chain-2026-11-30.md)
- [SEC-08 加固后真实向量链路复测（2026-11-30）](reports/sec08-materials/real-embedding-experiment-2026-11-30.md)

两份记录含执行命令、原始输出、集合与点数核对及边界说明（隔离环境、独立集合、未触碰正式数据），作为真实向量链路与模型调用的补充验收依据。隔离自动化测试与真实外部服务测试相互补充，不互相替代。

### 5.5 演示录屏

录屏展示登录、教学材料上传与索引、知识检索与来源追溯（检索结果由向量检索命中返回），并实际执行三组验证命令、展示运行结果与 CI 先红后绿证据。视频下载地址见报告开头。

录屏在同一环境内连续完成命令执行与检索演示，检索命中来自向量检索链路，命令、参数与结果同 5.3 表格逐行对应。自 2026-11-15 最后一次业务代码提交（`2a58a3f`）以来，`campusclaw/` 与 `app.py` 未再改动（`git log --since=2026-11-15 -- campusclaw/ app.py` 输出为空），此后新增的只有文档与证据记录。生成模型回答的补充验证见 5.4，与录屏互为补充。

## 6. 复盘（不计分）

首次压测期间服务被强制结束，导致 SQLite 数据库损坏并出现 HTTP 500，首轮压测结果失去参考价值。随后改用 `scripts/serve_waitress.py` 实现优雅关闭，并使用独立数据副本重新压测，数据库完整性检查为 `integrity_check=ok`，HTTP 500 归零。

在相同重复查询负载下，缓存优化使吞吐量从 61.2 提升至 91.3 RPS，P95 从 1431.32 ms 降至 937.35 ms。

此次返工增加了数据隔离、关闭方式改进及重新压测的成本，也明确了后续测试应遵循的数据隔离和优雅关闭要求。性能收益仅适用于本次测试负载，详见 [reports/bench.md](reports/bench.md)。