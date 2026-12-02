# 数学推理后训练：基于师生分歧反馈的动态 Rubric 自蒸馏

本仓库保存训练机导出的原始训练和评估记录。本页聚焦用动态 Rubric 自蒸馏对 Qwen3-1.7B 进行后训练的 `ablation-mismatch-13` 实验。

## ablation-mismatch-13 实验

在相同的前 160 道评估题上，每题采样 8 次。后训练模型的采样答题准确率由 **90.86% 提升到 91.72%**（1,163/1,280 → 1,174/1,280），pass@8 也有所提升，多数投票准确率略降。这是算法可能可行的初步信号。基线准确率已超过 90%，当前题目偏简单，正在考虑换用更难的题目进一步验证。

| 指标 | Qwen3-1.7B | ablation-mismatch-13 |
| --- | ---: | ---: |
| 采样答题准确率 | 90.86% | **91.72%** |
| 每题首次采样准确率 | 91.25% | 91.88% |
| pass@8 | 94.38% | **96.88%** |
| 多数投票准确率 | 91.88% | 91.25% |

- [ablation-mismatch-13 训练记录](runs/ablation-mismatch-13/)使用 Atlas Math Sets 2.5 的 level 5 数据。查看 [训练配置](runs/ablation-mismatch-13/config.json)和 [逐步日志](runs/ablation-mismatch-13/steps/)。
- [ablation-mismatch-13 评估目录](runs/ablation-mismatch-13-eval/)及其 [160 题汇总](runs/ablation-mismatch-13-eval/summary.partial.json)。
- [Qwen3-1.7B 基线评估目录](runs/Qwen3-1.7B-eval/)及其 [前 160 题汇总](runs/Qwen3-1.7B-eval/summary.first-160.json)。

## 前、中、后期的 Rubric 和 meta hints

将归档的 481 个已完成步骤按时间分为前期（1–160）、中期（161–320）和后期（321–481）。用随机种子 `42` 在每段抽取一步和该步的一道题，再随机抽取两个共享的 hint 位置。下文为日志的中文摘述，步骤链接可查看原文。

### Rubric

三道题各自的 Rubric 均要求用一个框给出答案，并允许数值等价的写法。粗体标出各题 Rubric 中不同的检查项。

- **前期** · [第 29 步，题目 5481](runs/ablation-mismatch-13/steps/000029.json)。分数运算题。要求先算分子和分母，**将分母通分得到 `-32/15`，再取倒数相乘得到 `-15/32`**。列出丢失负号、误把 `-32/15` 当答案等错误。
- **中期** · [第 231 步，题目 7334](runs/ablation-mismatch-13/steps/000231.json)。角度关系题。要求**先由对顶角确定 `B = C = 116°`，再用互补关系列方程求得 `x = 17`**。列出混淆两种角度关系、算出 `3x = 51` 就停止等错误。
- **后期** · [第 378 步，题目 803](runs/ablation-mismatch-13/steps/000378.json)。坐标距离题。要求**确认两点横坐标相同，取纵坐标差的绝对值得到 `1`**。允许 `1.0` 或 `1/1`，将 `-1`、`0` 等值列为错误。

### Meta hints

下表对照同一 hint 列表位置，粗体标出相对前一阶段的变化。索引从 0 开始。

| 阶段 | `hints_before[1]` · 答案表达 | `hints_before[8]` · 等差数列 |
| --- | --- | --- |
| [前期 · 第 29 步](runs/ablation-mismatch-13/steps/000029.json) | 盒中是方程时，重点给等号右侧的答案 token 较高概率。例如从 `x = 3 or x = -1` 识别两个值。 | 由相邻项求公差，再结合首项得到线性通项。列出斜率符号、常数项和非线性形式的错误。 |
| [中期 · 第 231 步](runs/ablation-mismatch-13/steps/000231.json) | **明确允许多解按任意顺序排列，以逗号、`or` 或 `and` 分隔，并允许 `y^4` 和 `y^{4}` 两种指数写法。** | **增加正负公差例子（如 `12 - 5 = 7`）及对应通项 `7n - 2`，扩充常数项错误和二次式反例（如 `7n² - 2`）。** |
| [后期 · 第 378 步](runs/ablation-mismatch-13/steps/000378.json) | **从等号扩展到关系符号，纳入 `x < 2` 这类不等式，并补充 LaTeX 分隔写法 `\text{ and }`。** | 与中期逐字一致。 |

在 `steps/*.json` 中，`questions[].rubric` 保存对应 `question_index` 的 Rubric，`hints_before` 保存本步开始时的提示列表，`meta.edits` 记录本步提出的修订，新增或替换的文本见 `meta.edits[].hint`。

## 历史训练记录

- [ablation-mismatch-1](runs/ablation-mismatch-1/)
- [ablation-mismatch-2](runs/ablation-mismatch-2/)
- [ablation-mismatch-3](runs/ablation-mismatch-3/)
- [ablation-mismatch-4](runs/ablation-mismatch-4/)
- [ablation-mismatch-5](runs/ablation-mismatch-5/)
- [ablation-mismatch-6](runs/ablation-mismatch-6/)
- [ablation-mismatch-7](runs/ablation-mismatch-7/)
