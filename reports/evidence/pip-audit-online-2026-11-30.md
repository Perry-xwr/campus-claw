# 依赖漏洞在线比对原始输出（2026-11-30）

本文件是 `pip-audit` 在线漏洞库比对的原始输出归档，用于支撑报告 5.3 节「依赖检查支持在线比对与离线登记两条路径」的说明。历史离线证据 `reports/evidence/pip-audit-osv.log`（2026-11-12）原样保留，未被本次结果覆盖。

## 执行环境

| 项 | 值 |
| --- | --- |
| 执行日期 | 2026-11-30 |
| Python | 3.13.14（项目 `requirements.txt` 目标版本） |
| pip-audit | 2.10.1（非项目声明依赖，复跑需另行安装） |
| 扫描范围 | `requirements.txt`，10 项声明依赖 |
| 代码版本 | `8667d0a` |

## 执行命令

```powershell
& $python -m pip_audit -r requirements.txt --format columns --progress-spinner off
```

## 原始输出

```
No known vulnerabilities found
```

退出码：`0`

## 与历史离线记录的关系

| 记录 | 日期 | 方式 | 结果 |
| --- | --- | --- | --- |
| [pip-audit-osv.log](pip-audit-osv.log) | 2026-11-12 | 对当时环境的 OSV 比对 | **4 条**：`flask 3.1.1` 与 `werkzeug 3.1.8` 各 2 条（`PYSEC-2026-2151`、`PYSEC-2026-4312`），退出码 1 |
| 本文件 | 2026-11-30 | `-r requirements.txt` 在线比对 | **0 条**，退出码 0 |

两条记录指向不同的依赖版本，不构成互相否证：历史记录中的 `flask 3.1.1`、`werkzeug 3.1.8` 已在依赖清单中升到 `3.1.3`、`3.1.9`，即历史记录中给出的修复版本。

## 局限

- 扫描对象是**声明依赖**（`requirements.txt` 的 10 项），不是运行环境的全部已安装包；不含传递依赖的完整锁文件，因此不能理解为「整个环境零漏洞」。
- 结果为在线查询漏洞库的时点快照，随漏洞库更新会变化；复跑时间不同，结论可能不同。
- `pip-audit` 不是项目声明依赖，评委复跑环境若未安装，`scripts/check_security.py` 会自动降级为离线清单基线并置 `downgraded`，输出中如实写「未完成在线漏洞库比对」，不把降级当作通过。
