# P4 提交材料与完成情况

本清单按你提供的 P4 作业说明和老师后续澄清整理。建议的 PDF 文件名用于方便阅卷；老师未规定必须采用这些名称。JUnit 不强制，现有自动化代码仍随包提供。

## 最终提交应覆盖的材料

| 类别 | 包内位置 | 当前情况 |
| --- | --- | --- |
| 测试用例文档 | `reports/Test_Cases.pdf`，另附可编辑 DOCX | 已整理 44 个用例，含要求的字段、预期结果、实际结果和证据位置。 |
| 测试执行报告 | `reports/Test_Execution_Report.pdf`，另附 CSV、Markdown、JSON | 已记录真实执行：24 PASS、14 assertion FAIL、1 ERROR、5 BLOCKED。 |
| 测试代码、数据和执行证据 | `baseline/`、`assessment/`、`source_manifest.json` | 原始 Java 代码、测试源码、运行脚本、样例输入、日志、JUnit XML、数据库及导出 ZIP 均已保留。 |
| Scrum 过程证据 | `process/Scrum_Process_Record.docx` / `.pdf`、四份 backlog CSV 和 `process/meeting_records/` | 已有两个产品故事、任务拆分和可填表格；真实角色、日期、参会人、会议决定和 Git 时间线尚待团队补入。 |

## 代码怎么运行

解压后在含 `baseline/` 和 `assessment/` 的同一根目录打开终端：

```bash
python assessment/run_assessment.py
```

需要 Python 3.9+ 和带编译器的 JDK。本次实际执行环境为 OpenJDK 21.0.13.1，按 Java 17 源码/目标级别编译；没有另外验证 Java 17 运行时。首次运行会下载并校验三份固定版本 JAR。依赖缓存和编译产物未打入包中。

原型含已知缺陷，因此测试脚本返回非零状态是预期的缺陷发现结果。每次重跑会生成新的带时间戳证据目录。报告对应的旧证据不因此改成新一次的结果。

需要手动操作 CLI 时，在完成上述编译后运行：

```bash
python assessment/run_cli.py --seed
```

`--seed` 仅建立测试夹具，绕过最前面的名单导入错误，以独立检查查找、核验和导出；它不修复原型。检查原始导入错误时，省略 `--seed`。完整说明见包内 `README.md`。

## 还要补什么

1. 确认真实 Product Owner、Scrum Master、testers 及 sprint 起止日期。
2. 填写真实 Sprint Planning、三次不同日期的 Daily Scrum、Sprint Review 和 Sprint Retrospective。
3. 整理 backlog 在 sprint 开始与结束时的实际状态、负责人、估时和完成标准；保存真实版本历史与 Git 提交链接或哈希。
4. 用补齐后的过程 DOCX 重新导出 PDF，替换包中的过程表格版本。当前包采用此前准备的过程模板，没有读取本轮未能加载的重新附加文件。
5. 团队复核报告中的规格解释和受阻用例。五个检查因 B01 导入错误未能执行到目标断言；B02/B03 为源码发现，运行验证仍被 B01 阻挡。

现有 44 个结果来自 2026-12-14 04:51 CST 的同一次实际运行。`reports/three_days/` 只是三个工作内容分组，不是三个不同执行日或三份已举行的会议记录。同一工作时段重建的 initial/current backlog 也不证明一周内的真实进展。

已对照老师列出的两类 Critical 和六类 Major 问题；当前材料没有宣称全部 Minor 问题均已发现，没有提交修复 bonus。

## Google Docs 和 Canvas 怎么使用

- 想继续填写：把 DOCX 上传 Google Drive，选择“用 Google 文档打开”。会议实际发生后填写记录，再导出 PDF。
- 提交时：应覆盖上表四类材料。若 Canvas 支持多个附件，可上传三份主要 PDF，并附代码与证据压缩包、backlog CSV 或包含它们的完整材料包。
- 如果只上传一个 ZIP，先解压 `ICU_P4_Submission_Materials.zip`，把真实过程证据补入对应文件，再重新压缩；按 Canvas 页面显示的文件类型要求上传。
- `specification/` 是已提交 P2 的测试依据备份，不是重新做一份 P2 作业；`reports/three_days/` 是工作辅助材料。

当前包不代表已推送团队 GitHub、已合并或已提交 Canvas。
