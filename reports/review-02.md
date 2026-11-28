# 审核记录 02：DEF-10 空样本审计回查误报与证据覆盖

**审核对象**：SEC-07 审计回查与测试门禁
**历史问题日期**：2026-11-13 21:00（按验收报告记录）
**本记录整理日期**：2026-11-19
**代码修复提交**：`550f56a97192a07fc6f5f78065181ac55ec02328`
**证据来源**：`reports/验收与测试流程报告-2026-11-12.md` 的 DEF-10 小节、`reports/gate-red-green.md` 第 7.3 节、`reports/evidence/gate-clean-dir.md`、`scripts/audit_recheck.py`、`scripts/check_all.py`。

> 本记录是对仓库已保存材料的 AI 辅助后验审核，不表示本日重新运行了历史红绿实验。历史数值、输出与缺陷时间均沿用证据原文。

## 审核手段与范围

- **手段**：读取已归档门禁输出与审核报告，检查修复提交的文件清单，并对照现存 `audit_recheck.py` 和 `check_all.py` 的分支与退出码处理。
- **检查内容**：`--allow-empty` 时无技能调用记录的判定；审计报告是否被空结果覆盖；默认时间窗是否导致旧记录无法回查；总门禁是否将跳过伪装成通过。
- **判据**：
  1. 无样本不得判为“七列齐备”，应明确标为未验证/跳过；
  2. 跳过应与通过分别汇总，且按门禁约定退出码处理；
  3. 跳过时不得覆盖既有真实回查证据；
  4. 有样本与无样本两条路径均须有历史实际结果支撑。

## 发现

2026-11-13 21:00 的门禁运行显示六项全绿、退出码 0；但 `reports/audit-recheck.md` 从 229 行缩至 33 行，记录变成 0 条调用、0 条拒绝，七列全标“缺”，结论却写“绿：七列齐备”。

历史报告记载了两个具体根因：

1. `--allow-empty` 下调用列表为空时不加入失败项，旧判定只有“有失败则红，否则绿”，因此空样本落入绿分支。
2. 脚本默认只查询最近 120 分钟，导致验收所需的“事后回查”会随时间过期；每次执行又无条件覆盖输出文件，空跑销毁了原有回查证据。

另有绝对本机路径进入报告的问题，修复记录也将其纳入本次整理范围。

## 修复与历史验证

提交 `550f56a` 修改 `scripts/audit_recheck.py`、`scripts/check_all.py`、`scripts/check_observe.py` 及相关证据：

- 回查判定拆为红、绿、跳过三态；跳过明确表示“本轮未验证七列齐备”。
- `check_all.py` 将退出码 `75` 单独汇总为“跳过”，不计入通过。
- 无样本且允许跳过时不覆盖已有报告；默认时间窗改为不限，并显示最近记录年龄。
- 报告路径改为相对项目路径。

历史三分支验证（来自 `reports/gate-red-green.md` 第 7.3 节；本轮未重跑）：

| 场景 | 历史命令 | 历史结果 | 文件行为 |
| --- | --- | --- | --- |
| 无样本、门禁允许跳过 | `python scripts/audit_recheck.py --db data/app.db --allow-empty` | 历史表记为“跳过”；表中退出码 0 未注明是单项还是聚合门禁 | 不写文件 |
| 有样本 | `python scripts/audit_recheck.py --db data/app.db` | 8 条调用，七列齐备 8 条，退出码 0 | 写入报告 |
| 无样本、不允许跳过 | `python scripts/audit_recheck.py --db data/app.db --window-minutes 1` | 无调用及 `audit_events` 为空，红，退出码 1 | 写红色报告 |

独立的空目录门禁证据记载：数据库 `mcp_tool_calls` 和 `audit_events` 均为 0 条；运行后仓库原有 `reports/audit-recheck.md` 仍为 230 行、8 条调用、35 条拒绝，未被覆盖。该次门禁统计为 5 通过、1 跳过、0 未通过、总退出码 0（`reports/evidence/gate-clean-dir.md`）。

**退出码口径说明**：`gate-red-green.md` 的三态表将 A 行记为“退出码 0”，但没有说明该值是 `audit_recheck.py` 单项还是聚合门禁结果；当前代码 `scripts/audit_recheck.py` 用 `SKIP_CODE = 75` 表示单项跳过，`scripts/check_all.py` 将其单列，并在没有其他失败时以 0 结束。故本记录保留历史表述并标明口径未明确，不将历史单项退出码断言为 0。

## 可复核入口与提交

```powershell
# 空库允许跳过：核对跳过状态且不覆盖输出
python scripts/audit_recheck.py --db data/app.db --allow-empty

# 有历史数据：核对七列及拒绝记录
python scripts/audit_recheck.py --db data/app.db --out reports/audit-recheck.md

# 聚合门禁（会按脚本逻辑准备 schema；不要在正式库上为本审核运行）
python scripts/check_all.py --only audit
```

主要依据：`550f56a`（代码修复）；`b8251b7`（补记干净目录门禁证据）；`d0abef1`（CI 初始化 schema 的配套提交，历史 CI 侧背景）。历史门禁证据见 `reports/gate-red-green.md`、`reports/evidence/gate-clean-dir.md` 与 `reports/evidence/ci-first-run.md`。

## 审核结论与待补项

**结论：历史证据支持 DEF-10 已修复，判据覆盖了空样本跳过、有样本通过及无样本拒绝三种状态。**本记录没有重新执行命令，也没有改动数据库或测试证据。




