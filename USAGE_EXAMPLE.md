# 使用示例（示意，不是正式案例结果）

**输入**：平台在 `/input` 提供的 `case.json`、`material.json`、`artifacts/slide-workorder.json`、实际来源材料、`target-template.pptx`；需要编辑或适配时还会提供 `starting-deck.pptx`。运行环境清单位于 `/app/environment/resources.yaml`。

**调用**：加载本目录的 `SKILL.md`，要求 Agent 按真实任务单和输出契约执行。先检查来源与模板，再建立来源账本、页序计划和时间计划，然后编辑实际 PPTX、添加备注、导出和检查。此示例只说明接口，不包含真实论文、页数、听众、模板或答案。

**示意输出**：

- `/app/output/presentation.pptx`：可编辑演示稿，使用案例提供的母版/起始稿。
- `/app/output/presentation.pdf`：实际生成的 PDF 导出。
- `/app/output/previews/`：实际渲染的逐页 PNG（仅在环境支持时）。
- `/app/output/presentation-plan.md`：页序、每页主张和叙事角色。
- `/app/output/slide-evidence.csv`：逐页主张到原文/图表/数据位置的映射。
- `/app/output/timing-plan.csv`：逐页演讲时长与总时长核对。
- `/app/output/render-and-change-log.md`：真实工具版本、模板/字体、渲染检查、修改和未解决问题。
- `/app/output/result.json`：保留案例要求的根字段，填写 `case_id`、`status`、`editable_source`、`export_artifact`、`content_map`、`compliance_checks`、`exceptions` 等字段。

所有文件名均为示例；运行时须服从实际案例契约。没有执行的渲染、来源检查或合规检查不得报告为通过。
