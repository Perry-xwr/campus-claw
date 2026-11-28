# 审核记录 04：SEC-07 审计记录字段缺失

**审核对象**：MCP 工具调用审计记录的可追溯字段
**历史检查日期**：2026-11-04（提交 `d4d862ccc2a490436771222398dc3eca8705eb05`）
**后续修复提交**：`b56c63a5ea23fcc7006078ebda787f2646ee36ab`
**修复后记录**：`reports/security-fix-log.md`、`reports/evidence/security-recheck-lesson9.json`
**本记录整理日期**：2026-11-19

> 本记录依据已归档的脚本输出、报告和 Git 提交做后验整理，没有在本日重跑历史检查。原始材料足以证明 SEC-07 检查脚本执行了字段对照并将缺项判红；它不证明脚本是由哪位成员最先编写或发现问题，故不填写个人发现者或签名。

## 检查手段与范围

- **手段**：第 8 课安全验收脚本 `scripts/acceptance_security.py` 执行 SEC-07：请求 `GET /api/mcp/tool-calls`，读取 `PRAGMA table_info(mcp_tool_calls)`，将实际列与预期字段映射对照，并按缺失字段判定红/绿。原始归档见 `reports/evidence/security-precheck.json` 的 SEC-07 记录。
- **检查内容**：审计数据是否能追溯操作人、技能标识、结果状态、耗时和用量；同时记录查询接口响应和表结构，检查结果是否有具体字段证据。
- **判据**：上述五类信息均应有对应字段/数据出口；任一类别缺失即判红，不能因查询接口返回 200 或空列表而判通过。
- **核查清单关联**：按 [AI 代码审核核查清单](../docs/AI代码审核核查清单.md) 复核数据库操作、安全与隐私、错误处理等相关类别。这里是对已存证据的映射，不表示历史执行时逐项填写过该清单。

## 原始发现结果

归档 JSON 记载脚本操作为：`GET /api/mcp/tool-calls` 回查，并对 `mcp_tool_calls` 执行 `PRAGMA table_info`。实际接口返回 HTTP 200、0 条记录；表中列为 `id, class_id, server_id, tool_ref, status, detail, user_id, conversation_id, created_at`。检查判据确认操作人和结果状态类别存在，但技能标识、耗时、用量缺失，因此 SEC-07 判为**红**。

这是**脚本检查发现字段缺口**的证据：脚本实施了字段对照并输出了具体缺失项及红色判定。接口返回 200 本身不是发现依据，0 条调用也不能证明审计字段齐全。提交 `d4d862c` 的说明与同一历史基线记录“6 绿 1 红，审计日志字段缺口留待后续课次”一致。

## 修复及修复后证据

修复提交 `b56c63a` 增补 `mcp_tool_calls` 审计字段、采集逻辑、查询出口和 `scripts/audit_recheck.py`；修复日志记载七列审计与拒绝留痕。`reports/evidence/security-recheck-lesson9.json` 保存修复后 SEC-07 判绿的结果，`reports/security-fix-log.md` 记录修复前后字段及复测结论。

本记录未重跑修复前或修复后脚本，也未修改历史 JSON。关于发现问题的判断仅基于第 8 课脚本结果和提交说明；修复有效性的历史验证以修复日志及修复后 JSON 为据。

## 可复核入口

```powershell
# 原始历史检查命令（再次执行会产生新的运行结果，不属于本记录的历史复测）
uv run python scripts/acceptance_security.py --out reports/evidence/security-precheck.json

# 查看修复前后归档的 SEC-07 结果
# reports/evidence/security-precheck.json
# reports/evidence/security-recheck-lesson9.json

# 查看修复提交
git show --stat --oneline b56c63a
```

## 结论与待补项

**结论**：有原始脚本生成的字段对照和红色判定、对应的历史修复提交及修复后验收记录，足以作为一份真实的脚本发现案例。此结论不把后来的复现说成首次发现，也不推断个人发现者身份。


