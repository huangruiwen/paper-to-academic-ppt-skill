# 使用示例（示意，不是正式案例结果）

**输入**：平台提供的 `/input/case.json`、对应 `task.md`、原始论文 PDF、实际起始演示/模板与 `environment/resources.yaml`。

**调用**：加载本目录 `SKILL.md`，让 Agent 按其中 Evidence-first workflow 阅读实际文件并执行；不要将示意内容当成答案。

**示意输出**：

- `/app/output/result.json`：原始输出契约字段 + `case_id`、运行状态、产物路径、来源和不确定性。
- `/app/output/slides.pptx`（以实际模板格式为准）：可编辑幻灯片及逐页讲解备注。
- `/app/output/slides.pdf`、`/app/output/previews/slide-01.png`：仅在实际渲染器成功执行时生成。
- `/app/output/slide-evidence.csv`：示例列为 `slide_number,slide_claim,source_file,source_location,figure_table_equation,evidence_kind,values_and_units,caveat,confidence`。
- `/app/output/render-and-change-log.md`：记录真实渲染工具、版本、模板、字体、检查和修改；不可填写未运行的版本或结果。

文件名为示意，必须遵从实际任务和环境工具。缺失文件应如实记录，不可生成假论文、假图表或假预览。
