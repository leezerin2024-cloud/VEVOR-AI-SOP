# Amazon 好差评洞察

使用 Codex 对 Amazon 竞品评论进行结构化标注，并输出产品经理可直接使用的评论洞察报告。

## 使用方法

1. 将实际 Excel 保留在本机工作目录，不要放入本仓库。
2. 在 Codex 打开本仓库或本机工作目录。
3. 向 Codex 输入：`请读取 workflows/amazon-review-insights/WORKFLOW.md，按该工作流分析我的本地评论文件。`
4. 必须先完成“规则草案 → 人工审核”后，才可开始全量分析。

## 交付物

- 已标注评论明细 Excel
- 各产品类型的评论分析报告 Sheet
- 分类规则 Markdown

详见 [WORKFLOW.md](WORKFLOW.md)。
