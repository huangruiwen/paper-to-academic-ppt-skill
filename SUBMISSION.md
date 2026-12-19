# Paper to academic presentation — submission

## 好任务

科研汇报需要把论文的连续叙述改造成适合听众现场理解的页级主张，同时保证数字、图表、条件和限制仍能回到原文核查。此 Skill 将重点放在逐页证据映射与模板约束，避免段落搬运、引用错配和不实渲染声明。

## 好作品

Skill 文件：`SKILL.md`。将其作为 `paper-to-academic-ppt` Skill 加载，并给 Agent 提供实际论文、任务说明、模板/起始演示文稿及环境资源清单。Agent 先建立来源账本与讲述大纲，再编辑真实模板，生成逐页 CSV 证据映射、讲稿备注、可编辑演示和实际渲染预览；结果写入 `/app/output/result.json`，保留原始 `output_contract` 字段和 `case_id`。没有来源、工具或渲染器时必须标为不确定、部分完成或受阻，不得补造事实。

适用：有可读取研究材料及明确汇报要求的学术演示转换。限制：不替代论文精读、科学判断、科研绘图或人工审稿；无法读取的图表、公式和字体需明确披露。

## 好效果

本提交提供的是可执行的方法与交付约定，不包含预制案例答案。题目固定案例、模板和对照结果由平台 Harness 在运行时提供；本地下载包未包含案例论文或环境资源清单，因此没有进行案例运行，也没有可据以声称质量提升、耗时下降或基准分数的对照证据。平台测试应以实际案例运行和生成的结果为准。

## 提交记录与公开链接

本机通过 Playground CLI 下载题目并确认账号已认证。此提交包不含账号凭证或 API Key。GitHub 公开作品：[https://github.com/huangruiwen/paper-to-academic-ppt-skill](https://github.com/huangruiwen/paper-to-academic-ppt-skill)。作品已发布在公开仓库，GITHUB_URL.txt 第一行是仓库地址，第二行指向本次 Skill 文件。
