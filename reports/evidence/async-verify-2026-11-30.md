# 第 8 课三条判据 · 实跑 stdout（2026-11-30）

> 原样输出，未做删改。命令与结论见对应报告。

```text
127.0.0.1 - - [30/Nov/2026 11:51:38] "POST /api/login HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/login HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/login HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:39] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:40] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:46] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:47] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:48] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:48] "GET /api/tasks/task_3dfd9fa52d341246 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:48] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:48] "POST /api/submissions HTTP/1.1" 202 -
127.0.0.1 - - [30/Nov/2026 11:51:49] "GET /api/tasks/task_9cae9bf93b548944 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:50] "GET /api/tasks/task_9cae9bf93b548944 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:50] "GET /api/tasks/task_9cae9bf93b548944 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:50] "GET /api/tasks/task_9cae9bf93b548944 HTTP/1.1" 200 -
127.0.0.1 - - [30/Nov/2026 11:51:50] "GET /api/tasks/task_9cae9bf93b548944 HTTP/1.1" 404 -
127.0.0.1 - - [30/Nov/2026 11:51:50] "GET /api/tasks/observations HTTP/1.1" 200 -
{
  "generated_at": "2026-11-30T03:51:38+00:00",
  "environment": {
    "python": "3.13.14",
    "home": "<隔离临时目录，运行后清理>",
    "task_delay_ms": 250,
    "consumer": "python -m campusclaw.task_worker --once",
    "broker": "SQLite 任务表 + 独立消费者进程（课件 queue.html 允许的实现）"
  },
  "criteria": [
    {
      "id": "判据一",
      "name": "请求不再等待执行",
      "operation": "消费者停止状态下连续提交 20 次，逐次记录提交响应时间；随后启动消费者一次性执行完 20 条任务测单次执行耗时",
      "observable": {
        "submit_p95_ms": 37.19,
        "submit_min_ms": 25.72,
        "submit_max_ms": 39.5,
        "one_execution_ms": 266.65,
        "ratio": 7.2,
        "all_202_with_task_id_and_no_score": true,
        "worker_exit_code": 0
      },
      "expected": "提交 P95 显著小于一次批改执行时间，且响应体不含评分结果",
      "verdict": "绿"
    },
    {
      "id": "判据二",
      "name": "任务不因进程终止而丢失",
      "operation": "消费者未运行时提交并连续查询 3 次；随后启动消费者，轮询直至终态",
      "observable": {
        "submit_status_code": 202,
        "task_id": "task_3dfd9fa52d341246",
        "before_consumer": [
          {
            "status": "pending",
            "attempts": 0
          },
          {
            "status": "pending",
            "attempts": 0
          },
          {
            "status": "pending",
            "attempts": 0
          }
        ],
        "state_sequence": [
          "pending",
          "running",
          "succeeded"
        ],
        "final_status": "succeeded",
        "final_attempts": 1,
        "result_present": true,
        "required_resubmit": false,
        "worker_log_tail": [
          "2026-11-30 11:51:48,004 INFO task=task_3dfd9fa52d341246 status=succeeded attempts=1 result_written=True"
        ]
      },
      "expected": "提交返回成功、状态停留 pending 且 attempts 不增；消费者启动后自动执行，无需重新提交",
      "verdict": "绿"
    },
    {
      "id": "判据三",
      "name": "重复不产生重复结果",
      "operation": "同一份提交连发两次；任务完成后把状态放回 pending 模拟代理重复投递，再执行一次消费者",
      "observable": {
        "first_task_id": "task_9cae9bf93b548944",
        "second_task_id": "task_9cae9bf93b548944",
        "same_task_id": true,
        "result_rows_for_submission": 1,
        "attempts_after_redelivery": 2,
        "score_before": 74,
        "score_after": 74
      },
      "expected": "结果表中该提交只有一条生效记录，attempts 增加而评分不变",
      "verdict": "绿"
    }
  ],
  "checks": {
    "status_api_readonly": true,
    "cross_class_returns": 404,
    "cross_class_expected": 404,
    "observations": {
      "avg_duration_ms": 267.45,
      "dead": 0,
      "failed": 0,
      "pending": 0,
      "results": 22,
      "running": 0,
      "succeeded": 22,
      "total_attempts": 23
    }
  },
  "summary": {
    "total": 3,
    "green": 3,
    "red": 0
  }
}

[归档] reports\evidence\async-acceptance-2026-11-30.json
```
