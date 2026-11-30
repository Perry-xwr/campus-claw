# 依赖漏洞比对历史记录（2026-11-12）

原始输出为 `pip-audit-osv.log`（312 字节）。仓库 `.gitignore` 忽略 `*.log`，该文件不入库，故在此原样归档一份可打开的同内容记录；本地日志文件本身未做任何修改。

## 原始输出

```
Found 4 known vulnerabilities in 2 packages
Name     Version ID              Fix Versions
-------- ------- --------------- ------------
flask    3.1.1   PYSEC-2026-2151 3.1.3
flask    3.1.1   PYSEC-2026-2151 3.1.3
werkzeug 3.1.8   PYSEC-2026-4312 3.1.9
werkzeug 3.1.8   PYSEC-2026-4312 3.1.9
AUDIT_EXIT=1
```

退出码：`1`

## 说明

- 该次比对针对当时环境的 `flask 3.1.1` 与 `werkzeug 3.1.8`，命中 4 条（同一漏洞在输出中重复计行）。
- 输出中 `Fix Versions` 给出的修复版本即 `flask 3.1.3`、`werkzeug 3.1.9`，与当前 `requirements.txt` 的固定版本一致。
- 2026-11-30 的在线复测见 [pip-audit-online-2026-11-30.md](pip-audit-online-2026-11-30.md)，结论为 `No known vulnerabilities found`、退出码 0。两条记录指向不同版本，不构成互相否证，历史记录按原样保留。
