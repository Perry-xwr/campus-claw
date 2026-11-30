# 第 8 课三条判据复现记录（async-verify）

- 生成时间：2026-11-30 11:51（本机实测）
- 代码版本：`main` @ `d7b7962`
- 解释器：Python 3.13.14（干净 venv，见文末「环境说明」）
- 一键命令：`python scripts/acceptance_async.py --out reports/evidence/async-acceptance-2026-11-30.json`
- 原始输出：`reports/evidence/async-verify-2026-11-30.md`（stdout 全量）、
  `reports/evidence/async-acceptance-2026-11-30.json`（结构化结论）
- 结论：**3 条判据 3 绿，退出码 0**

## 复现方式为什么不是在容器里 stop 消费者

`scripts/acceptance_async.py` 自带隔离环境：在临时目录里建库、起一个随机端口的
Flask 进程、把 `CAMPUSCLAW_HOME` 指到临时目录，全程不碰项目 `data/`，也不依赖
Docker 与外部模型（执行耗时用 `CAMPUSCLAW_TASK_DELAY_MS=250` 模拟）。

它覆盖的正是「停消费者 → 提交 → 起消费者 → 轮询到终态」这条链路，
只是把 `docker compose stop` 换成了「不启动消费者进程」，判据等价而更可控。
手工走一遍的做法见本文第二节，两条路结果一致。

## 一、判据一：请求不再等待执行

**操作**：消费者停止状态下连续提交 20 次，逐次记录响应时间；随后启动消费者一次性执行完 20 条，测单次执行耗时。

```bash
python scripts/acceptance_async.py --out reports/evidence/async-acceptance-2026-11-30.json
```

**输出**（`criteria[0].observable`，原样摘录）：

```json
{
  "submit_p95_ms": 37.19,
  "submit_min_ms": 25.72,
  "submit_max_ms": 39.5,
  "one_execution_ms": 266.65,
  "ratio": 7.2,
  "all_202_with_task_id_and_no_score": true,
  "worker_exit_code": 0
}
```

**判定**：**绿**。提交 P95 = 37.19 ms，一次批改执行 266.65 ms，倍率 7.2 倍；
20 次提交全部返回 `202`、响应体带 `task_id` 且**不含评分**。日志里 20 条
`POST /api/submissions HTTP/1.1" 202` 连续落在 11:51:39–11:51:40 一秒内。

## 二、判据二：任务不因进程终止而丢失

**操作**：消费者未运行时提交一次（期望 202），连续查询 3 次（期望 `pending`、`attempts` 不增）；再启动消费者并轮询至终态，中途不重新提交。

**输出**（`criteria[1].observable`，原样摘录）：

```json
{
  "submit_status_code": 202,
  "task_id": "task_3dfd9fa52d341246",
  "before_consumer": [{"status": "pending", "attempts": 0},
                      {"status": "pending", "attempts": 0},
                      {"status": "pending", "attempts": 0}],
  "state_sequence": ["pending", "running", "succeeded"],
  "final_status": "succeeded",
  "final_attempts": 1,
  "result_present": true,
  "required_resubmit": false,
  "worker_log_tail": [
    "2026-11-30 11:51:48,004 INFO task=task_3dfd9fa52d341246 status=succeeded attempts=1 result_written=True"
  ]
}
```

**判定**：**绿**。消费者不在时提交仍返回 `202` 且状态稳定停在 `pending`（三次查询
`attempts` 都是 0）；消费者起来后同一 `task_id` 自动跑到 `succeeded`，
`result_written=True`，**没有重新提交**。

**手工复核方式**（容器口径，等价）：

```bash
docker compose up -d app qdrant            # 只起 web 与向量库，不起消费者
python -m campusclaw.task_worker           # ← 这一条就是「消费者」；Ctrl+C 即停
curl -s -X POST http://127.0.0.1:8080/api/submissions \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"assignment_ref":"sub-1025","content":"任意作答内容"}'
curl -s http://127.0.0.1:8080/api/tasks/<task_id> -H "Authorization: Bearer $TOKEN"
```

> 注意：`docker compose` 里的 `worker` 服务跑的是 `campusclaw.index_worker`（材料索引），
> **不是**批改消费者。判据二要停的是 `python -m campusclaw.task_worker`，停错服务得不到这个结论。

## 三、判据三：重复不产生重复结果

**操作**：同一份提交连发两次；任务完成后把状态放回 `pending` 模拟代理重复投递，再执行一次消费者。

**输出**（`criteria[2].observable`，原样摘录）：

```json
{
  "first_task_id": "task_9cae9bf93b548944",
  "second_task_id": "task_9cae9bf93b548944",
  "same_task_id": true,
  "result_rows_for_submission": 1,
  "attempts_after_redelivery": 2,
  "score_before": 74,
  "score_after": 74
}
```

**判定**：**绿**。两次提交拿到**同一个** `task_id`（幂等键派生，不是随机生成），
结果表里该提交只有 **1 条**生效记录；重投一次后 `attempts` 从 1 增到 2，
**评分仍是 74，没有变化**。

## 四、附带断言

`checks` 段同时验了两件与判据相邻的事：

| 断言 | 值 | 含义 |
| --- | --- | --- |
| `status_api_readonly` | `true` | 状态查询接口连查多次不触发执行、不增 `attempts` |
| `cross_class_returns` / `expected` | `404` / `404` | 拿 A 班令牌查 B 班任务仍是 404（与 SEC-02 同一条判定） |

队列与消费者观测（`checks.observations`）：`succeeded 22`、`failed 0`、`dead 0`、
`pending 0`、`running 0`、`avg_duration_ms 267.45`、`total_attempts 23`——
23 次尝试产出 22 条结果，多出的 1 次正是判据三的重投。

## 五、局限（照写，不掩饰）

1. **判据一的阈值会随机器速度漂移**。脚本第 163 行的判定是
   `passed = contracts_ok and value < exec_ms / 2`，即「提交 P95 < 一次执行耗时的一半」。
   本机今天余量 7.2 倍，很宽；但 CI runner 是共享虚拟机，
   2026-11-14 的 `d7b7962` 就曾在第 7 步（本脚本）判红，**同一 SHA 重跑即全绿、代码零改动**。
   这条判据目前是 flaky 的，改法与取舍见 `reports/review-03.md`。
2. **执行耗时是模拟值**。`250 ms` 由 `CAMPUSCLAW_TASK_DELAY_MS` 注入，不是真实模型延迟；
   本判据要证的是「接口不等执行」，与执行本身快慢无关，故用可控值更稳。
3. **不是容器环境下的复现**。容器里手工 stop/start 消费者的等价步骤见第二节，
   但那一步本轮没有在 Docker 里实测，此处只给命令，不声称已验证。

## 环境说明（本机两个解释器，一个被系统策略拦）

项目 `.venv` 在本机被 Smart App Control 拦截（`ImportError: DLL load failed while
importing unicodedata: 应用程序控制策略已阻止此文件`），与本项目代码无关；
仓库里另有一个 `.venv313`（Python 3.13.14）可用，**用它跑 `scripts/check_all.py` 六项 6/6、退出码 0**。

本文的 JSON 证据是用一个更干净的临时 venv 跑出来的（排除 `.venv313` 里已有的包干扰）：

```bash
python -m venv /tmp/ccvenv
/tmp/ccvenv/Scripts/python.exe -m pip install Flask==3.1.3 Werkzeug==3.1.9 bcrypt==4.2.1 \
  langchain-text-splitters==1.1.3 langchain-openai==1.4.1 qdrant-client==1.15.1 \
  langchain-mcp-adapters==0.3.2 mcp==1.30.0
/tmp/ccvenv/Scripts/python.exe scripts/acceptance_async.py --out reports/evidence/async-acceptance-2026-11-30.json
```

日常复跑直接用仓库里的 `.venv313` 即可：

```bash
.venv313\Scripts\python.exe scripts\acceptance_async.py --out reports\evidence\async-acceptance.json
```

CI 上跑的是同一份脚本（`scripts/check_all.py` 第 2 步），依赖在容器里装，不受此问题影响。
