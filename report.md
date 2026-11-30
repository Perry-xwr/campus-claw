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
| 方明洋（fangm0137） | 自动化测试、质量门禁、缺陷排查与性能验收 · [apitest/](apitest/) / [reports/](reports/) / [scripts/](scripts/) · `c07e39f`、`550f56a`、`7635b5e` |

## 1. 一句话介绍（10 分）

CampusClaw 面向教师和学生，解决教学资料分散、班级知识难以检索及重复答疑的问题，提供教学材料管理、可追溯知识检索、智能解题助手、班级答疑和 FAQ 知识沉淀功能。

## 2. AI 写了什么（20 分）

本组使用 OpenAI Codex 作为 Harness，辅助生成代码与规约。代码和规约之外的 AI 产出包括：

| AI 产出 | 内容与仓库位置 |
| --- | --- |
| 开发规则与核查清单 | 开发规范、七类核查问题及审核合入要求：[AGENTS.md](AGENTS.md)、[docs/AI代码审核核查清单.md](docs/AI代码审核核查清单.md) |
| 测试用例与验收脚本 | 接口注入、安全反例、异步任务、审计及运行观测检查：[apitest/cases/](apitest/cases/)、[scripts/](scripts/) |
| 审核记录 | 缺陷发现、审核判据、修复与复核结果：[评审表](docs/AI代码审核评审表.md)、[reports/](reports/) 下六份 review 记录 |
| 高风险三查与复现记录 | 并发、事务、权限的验证方法与结果：[reports/](reports/) 下三份 risk 记录，以及 [异步任务专项复现报告](reports/async-verify.md) |
| 压测脚本与报告 | 并发查询、吞吐量、P95 及缓存前后对比：[scripts/bench.py](scripts/bench.py)、[reports/bench.md](reports/bench.md) |
| 门禁与持续集成 | 自动化检查编排、退出码判定和 CI 工作流：[scripts/check_all.py](scripts/check_all.py)、[Makefile](Makefile)、[.github/workflows/check.yml](.github/workflows/check.yml) |
| 项目文档 | 项目介绍、环境配置、启动与验收说明：[README.md](README.md) |

七类核查清单见 [docs/AI代码审核核查清单.md](docs/AI代码审核核查清单.md)，实际检查方法如下：

| 核查类别 | 核查问题、检查手段与证据 |
| --- | --- |
| 接口入口 | 参数、认证和状态码是否符合契约；通过隔离 HTTP 用例检查非法请求及正常对照。[接口结果](reports/evidence/apitest-result.json) |
| 业务逻辑 | 状态流转与重复执行是否正确；通过异步验收检查 202 入队、任务完成与幂等性。[异步复现报告](reports/async-verify.md) |
| 数据库操作 | 事务边界与唯一约束是否可靠；走查代码并通过消费者停启、重复投递验证任务恢复与结果唯一性。[事务记录](reports/risk-transaction.md) |
| 公共函数 | 授权复用、错误返回及写入约束是否正确；通过静态评审发现早期队列设计缺少数据库唯一约束的问题。[评审表](docs/AI代码审核评审表.md) |
| 错误处理 | 异常状态与降级路径是否正确；检查审计、观测及门禁脚本，区分通过、跳过和失败，并检查外部服务未配置时的检索及解题助手降级机制。[干净目录记录](reports/evidence/gate-clean-dir.md)、[检索降级审核](reports/review-03.md)、[解题助手降级审核](reports/review-06.md) |
| 安全与隐私 | 是否存在越权、注入及密钥泄漏；通过隔离安全用例、密钥扫描和依赖基线检查验证。[安全记录](reports/security-precheck.md) |
| 性能 | 并发查询下吞吐、延迟与错误率是否改善；通过 20 并发、60 秒的重复查询压测比较缓存前后表现。[压测报告](reports/bench.md) |

上述检查覆盖所列场景，不代表全部业务用例通过。故障注入式事务回滚尚未实测，未见覆盖率阈值、慢查询自动检测及性能阈值门禁证据。

## 3. 审核记录（25 分）

| 审核记录 | 检查手段、判据与结果 |
| --- | --- |
| [review-01.md](reports/review-01.md) · SEC-02/03 | **脚本复核：** 检查跨班访问与学生越权操作，断言分别返回 404、403 且数据不变，实际符合判据。属于既有安全检查结果的独立复核。 |
| [review-02.md](reports/review-02.md) · DEF-10 | **AI 后验自审：** 对照历史门禁记录与代码，发现早期审计脚本在无调用样本时错误判定为通过，并覆盖已有证据。提交 `550f56a` 将结果区分为通过、跳过和失败，无样本时单独记为跳过，并保留已有证据。 |
| [review-03.md](reports/review-03.md) · DEF-11 | **人工走查与复核：** 在无 Embedding 配置的环境中测试系统降级能力，发现默认混合检索返回 503，索引 Worker 持续等待 Qdrant。提交 `5b321bb` 修复降级机制，历史复测中关键词检索返回 200，索引状态恢复为 ready。部分原始日志未单独归档。 |
| [review-04.md](reports/review-04.md) · SEC-07 | **脚本发现：** 安全验收脚本检查审计表结构，发现早期版本缺少技能标识、耗时及用量等必要字段，判定不通过。提交 `b56c63a` 补充审计字段及采集逻辑，后续 JSON 验收记录显示该项转绿。 |
| [review-05.md](reports/review-05.md) | **CI 异常触发与 AI 排查：** 同一代码提交的异步验收首次失败，未修改代码重新运行后通过，不满足门禁判定应稳定一致的要求。排查认为响应时间阈值可能受到运行环境影响，已提出改进方案，尚未修改判据。[CI 运行记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43595516416) |
| [review-06.md](reports/review-06.md) · DEF-12 | **用户反馈与脚本验证：** 在无生成模型配置的降级场景中，英语写作班收到固定的数学引导措辞，不符合教师配置的班级人设。修复本地引导模板的措辞选择逻辑，并将判据固化至 `scripts/check_ui_tutor.py`。11 月 30 日复测 12 条断言全部通过，最终用户确认仍待完成。 |

六份审核记录均独立归档，涵盖 AI 后验自审、脚本发现、CI 异常排查、用户反馈及独立复核。其中 DEF-10 为 AI 后验自审案例，SEC-07 为脚本发现案例，review-05 为 CI 异常触发的 AI 排查案例，DEF-12 已将用户反馈转化为自动化回归用例。

## 4. 高风险三查（25 分）

| 核查记录 | 检查手段、判据与实际结果 |
| --- | --- |
| [risk-concurrency.md](reports/risk-concurrency.md) | **并发与幂等：** 通过数据库唯一约束防止重复写入，使用异步验收脚本模拟重复提交及重复投递，断言任务标识一致、仅产生一条生效结果。实际返回相同任务 ID，结果仅为 1 行，`attempts=2`，评分保持 74 不变。本次主要验证重复执行的幂等性。 |
| [risk-transaction.md](reports/risk-transaction.md) | **事务：** 检查提交与任务记录是否在同一数据库事务内写入，并通过消费者停启验证任务恢复。消费者停止时提交返回 202，任务保持 pending、`attempts=0`；恢复后自动完成，无需重新提交，本次 `attempts=1`。系统采用至少一次投递与幂等生效机制。“无孤儿”有历史报告文字结论，但未单独进行故障注入式回滚测试。 |
| [risk-authz.md](reports/risk-authz.md) | **权限：** 通过隔离 HTTP 测试检查跨班资源访问与检索，断言跨班访问返回 404、跨班检索为空、本班检索正常。实际跨班访问返回 404，双向跨班检索均为 0 条，本班对照为 1 条，符合班级隔离判据。 |

并发、事务及权限风险可通过第 5 节的异步验收和安全验收命令复核。

11 月 30 日补充了第 8 课三条异步判据的专项复现记录，三项均通过，退出码为 0。20 次提交均返回 202，提交响应 P95 为 37.19 ms，单次模拟任务执行耗时为 266.65 ms；消费者恢复及重复投递幂等性判据同样满足。该次测试使用模拟任务耗时，不代表真实模型推理性能，响应时间判据仍存在运行环境敏感性。详见 [reports/async-verify.md](reports/async-verify.md) 与 [本次验收 JSON](reports/evidence/async-acceptance-2026-11-30.json)。

## 5. 门禁与演示（20 分）

项目通过 [scripts/check_all.py](scripts/check_all.py) 编排统一质量门禁，[Makefile](Makefile) 中的 `make check` 封装同一入口，并接入 [.github/workflows/check.yml](.github/workflows/check.yml)。

根据 [最终验收与交接报告](reports/final-handoff-2026-11-15.md)，项目已启用 `main-protection` 主分支保护规则，要求通过 PR 和必需的 CI 状态检查后才能合入主分支。

**验证命令：** 录屏实际执行 `make check` 所封装的统一 Python 门禁入口，并运行异步任务和安全专项验收脚本。

复现时请先准备独立的干净仓库副本，不复制原项目 `.env`、数据库、上传文件或演示数据，并在未继承真实模型、Qdrant 等外部服务配置的终端中执行。不要直接在含正式数据的工作目录运行。

在隔离副本根目录准备运行环境：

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

录屏复用原项目已有虚拟环境，在系统临时目录的隔离副本中执行上述三个验证脚本，未重新安装依赖。

| 录屏验证 | 实际结果 |
| --- | --- |
| 统一质量门禁 | 7 项检查，6 项通过、0 项失败；隔离环境无实际技能调用样本，审计回查项按规则跳过。退出码 0。 |
| 异步任务验收 | 3 项判据全部通过，退出码 0。 |
| 安全与权限验收 | 7 项判据均满足，退出码 0；依赖漏洞检查采用离线登记方式，未进行在线漏洞库比对，漏洞数量未知。 |

**先红后绿证据：** 详见 [reports/gate-red-green.md](reports/gate-red-green.md)。

- **先红：** 提交 `7f9af27` 故意绕过 CSRF 校验，接口测试 18/20 通过，门禁退出码 1，对应 [GitHub CI 失败记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43248188556)。
- **后绿：** 提交 `f73a73e` 恢复正确校验，接口测试 20/20 通过，门禁退出码 0，对应 [GitHub CI 成功记录](https://github.com/Perry-xwr/campus-claw/actions/runs/43248376283)。

上述历史实验验证了门禁对缺陷的检测能力；该批次未单独验证实际合并阻断行为，后续通过主分支保护规则建立合入限制。

**演示录屏：** 展示登录、教学材料管理、知识检索与来源追溯、智能解题助手、班级答疑及 FAQ，并实际执行三组验证命令、展示运行结果与 CI 先红后绿证据。视频下载地址见报告开头。

录屏使用本地演示版本，包含部分尚未随报告提交发布的功能优化，不作为远端最终文档提交的完整复测证据。

## 6. 复盘（不计分）

首次压测期间服务被强制结束，导致 SQLite 数据库损坏并出现 HTTP 500，首轮压测结果失去参考价值。随后改用 `scripts/serve_waitress.py` 实现优雅关闭，并使用独立数据副本重新压测，数据库完整性检查为 `integrity_check=ok`，HTTP 500 归零。

在相同重复查询负载下，缓存优化使吞吐量从 61.2 提升至 91.3 RPS，P95 从 1431.32 ms 降至 937.35 ms。此次返工增加了数据隔离、关闭方式改进及重新压测的成本，也明确了后续测试应遵循的数据隔离和优雅关闭要求。性能收益仅适用于本次测试负载，详见 [reports/bench.md](reports/bench.md)。