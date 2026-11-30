# 主分支保护规则集记录（2026-11-30）

> 目的：为「直推 main 会被拒」提供**服务端可核验**的证据。
> 仅凭一条 `GH013` 终端输出无法证明规则真的生效，规则集配置才是判据。

## 读取方式（任何人可复现）

```bash
curl -s -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/Perry-xwr/campus-claw/rulesets

# 返回 id 后读详情
curl -s -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/Perry-xwr/campus-claw/rulesets/27289599
```

公开仓库读取无需令牌。也可以在 GitHub 网页 **Settings → Rules → Rulesets** 直接查看同名规则。

## 配置原文（节选）

```json
{
  "id": 27289599,
  "name": "main-protection",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "allowed_merge_methods": ["merge", "squash", "rebase"]
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [
          { "context": "门禁（安全 / 异步 / 注入 / 审计 / 观测 / 容器）", "integration_id": 15368 }
        ]
      }
    }
  ]
}
```

## 这条配置意味着什么

| 字段 | 含义 |
| --- | --- |
| `enforcement: active` | 规则处于生效状态，不是仅评估或已停用 |
| `conditions.ref_name.include: ~DEFAULT_BRANCH` | 作用于默认分支 `main` |
| `rules[].type: pull_request` | 所有改动必须经 PR 合入，直推被拒 |
| `rules[].type: required_status_checks` | 合并前必须出现名为「门禁（安全 / 异步 / 注入 / 审计 / 观测 / 容器）」的成功检查 |
| `rules[].type: non_fast_forward` | 禁止强推覆盖历史 |
| `rules[].type: deletion` | 禁止删除 `main` |
| `bypass_actors: []` | **无任何账号或团队可绕过**，包括管理员 |

## 与 `GH013` 的关系

组员直接向 `main` 推送时收到：

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
```

这是 `pull_request` 规则在客户端的报错，与上面的配置一致。**本报告以规则集配置作为判据**，`GH013` 只作为一致性旁证，原因是它是一次性终端输出、无法被第三方独立核验。

## 边界

- 本记录只证明**规则已配置且生效**，不证明某次具体合并被阻断；实际拦截效果由 PR #14、#15、#16 全部经 PR 合入这一事实体现。
- `required_approving_review_count` 为 `0`：本项目为课程小组协作，未强制他人审批，强制项是 PR 流程与 CI 状态检查。
