# 数学推理后训练：基于师生分歧反馈的动态 Rubric 自蒸馏

本仓库保存训练机导出的原始训练记录。原始文件位于 [`runs/`](runs/)，每组训练的配置、会话记录和逐步记录分别见 `train.yaml`、`sessions/` 和 `steps/`。

目前记录的每次训练均在后期出现模型能力退化，暂未找到最佳实现。

## 训练记录

- [ablation-mismatch-1](runs/ablation-mismatch-1/)
- [ablation-mismatch-2](runs/ablation-mismatch-2/)
- [ablation-mismatch-3](runs/ablation-mismatch-3/)
- [ablation-mismatch-4](runs/ablation-mismatch-4/)
- [ablation-mismatch-5](runs/ablation-mismatch-5/)
- [ablation-mismatch-6](runs/ablation-mismatch-6/)
- [ablation-mismatch-7](runs/ablation-mismatch-7/)

## 查看 meta hints 和 Rubric

打开任一训练目录下的 `steps/*.json`，可查看以下字段。例如 [ablation-mismatch-2 的第 4 步](runs/ablation-mismatch-2/steps/000004.json)。

- `hints_before` 保存本步开始时使用的 meta hints 列表。
- `meta.edits` 保存本步提出的 hints 修订操作，新增或替换的提示文本在 `meta.edits[].hint`。
- `questions[].rubric` 保存每道题的 Rubric。同一条记录中的 `question_index` 对应题目索引。
