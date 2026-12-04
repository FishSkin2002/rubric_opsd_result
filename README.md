# 数学推理后训练：基于师生分歧反馈的动态 Rubric 自蒸馏

本仓库保存训练机导出的原始训练和评估记录。当前最佳实践是用动态 Rubric 自蒸馏对 Qwen3-1.7B 进行后训练的 `ablation-mismatch-20` 实验。

## 当前最佳实践 · ablation-mismatch-20

在同一批 100 道 GSM-Infinite 测试题上，每题采样 8 次。训练后，数值判分的采样答题准确率从 **67.38% 升至 69.38%**（539/800 → 555/800），大模型判分从 **57.00% 升至 67.88%**（456/800 → 543/800）。按大模型判分，多数投票和 pass@8 也有所提升。按数值判分，这两项分别下降 4 和 1 个百分点。

| 判分口径 | 指标 | 训练前 Qwen3-1.7B | 训练后 ablation-mismatch-20 |
| --- | --- | ---: | ---: |
| 数值判分 | 采样答题准确率 | 67.38% | 69.38% |
| 数值判分 | 每题首次采样准确率 | 66.00% | 73.00% |
| 数值判分 | pass@8 | 95.00% | 94.00% |
| 数值判分 | 多数投票准确率 | 84.00% | 80.00% |
| 大模型判分 | 采样答题准确率 | 57.00% | 67.88% |
| 大模型判分 | 每题首次采样准确率 | 54.00% | 72.00% |
| 大模型判分 | pass@8 | 93.00% | 94.00% |
| 大模型判分 | 多数投票准确率 | 71.00% | 78.00% |

- [ablation-mismatch-20 训练记录](runs/ablation-mismatch-20/)保存完整的 [450 步日志](runs/ablation-mismatch-20/steps/)。
- [训练后评估目录](runs/best-practise-eval/)记录第 450 步模型的 [评估汇总](runs/best-practise-eval/summary.json)和 [逐题预测](runs/best-practise-eval/predictions.jsonl)。
- [训练前评估目录](runs/Qwen3-1.7B-eval/)记录原始 Qwen3-1.7B 的 [评估汇总](runs/Qwen3-1.7B-eval/summary.json)和 [逐题预测](runs/Qwen3-1.7B-eval/predictions.jsonl)。

## 前、中、后期的 Rubric 和 meta hints

将 450 个已完成步骤按顺序三等分，用随机种子 `42` 在前期（1–150）、中期（151–300）和后期（301–450）各抽取一步及该步的一道题。以下展示各步的完整 `hints_before` 和抽中题目的 `questions[].rubric` 原文。提示编号对应从 0 开始的 JSON 数组索引。

### 前期 · 第 29 步

[原始步骤日志](runs/ablation-mismatch-20/steps/000029.json)

#### Meta hints

`[]`

#### Rubric · 题目 842

```text
<text>
Goal: Determine the number of culinarian schools in Clearwater Bay. The final answer must be a single number in \boxed{}.

Rubric (award points for each correct element):

1. (1 point) Correctly identify the known quantity: public highschool in Shoreline City = 4.
2. (1 point) Correctly infer total schools in Shoreline City = 4 (since only public highschool is mentioned there).
3. (1 point) Correctly compute public highschool in Clearwater Bay = 2 + total schools in Shoreline City = 2 + 4 = 6.
4. (1 point) Introduce a variable for the unknown: let x = number of culinarian schools in Clearwater Bay.
5. (1 point) Correctly express total schools in Clearwater Bay = public highschool + culinarian = 6 + x.
6. (1 point) Correctly express regional medical schools in Ruby Bay = 3 × (total schools in Clearwater Bay) = 3(x + 6).
7. (1 point) Correctly express public highschool in Ruby Bay = 4 × (total schools in Clearwater Bay) = 4(x + 6).
8. (1 point) Correctly compute culinarian schools in Ruby Bay = 4 × (public highschool in Clearwater Bay) = 4 × 6 = 24.
9. (1 point) Correctly express total schools in Ruby Bay as sum of its three school types: 3(x+6) + 4(x+6) + 24 = 7x + 66.
10. (1 point) Set up equation using total schools in Ruby Bay = 73: 7x + 66 = 73.
11. (1 point) Solve correctly: 7x = 7, so x = 1.
12. (1 point) Final answer is presented as \boxed{1} (or equivalent single boxed expression).

Deductions:
- If the solver assumes any unmentioned school type exists in a location (violating the “inexistence” rule), deduct 1 point.
- If the solver uses quantities from previous problems instead of recalculating, deduct 1 point.
- If the final answer is not in a single \boxed{} expression, deduct 1 point.

Total possible: 12 points. A fully correct solution earns all 12 points and ends with \boxed{1}.
</text>
```

### 中期 · 第 221 步

[原始步骤日志](runs/ablation-mismatch-20/steps/000221.json)

#### Meta hints

0. `Rubrics should specify the exact chain of arithmetic steps, including intermediate totals per location, so the Teacher can verify each step. Require the final answer in \boxed{} and penalize use of irrelevant data or assumptions about unmentioned categories. The Teacher should reject answers that stall, loop, or declare the problem inconsistent instead of completing the intended system. When a solver loops on a tautology, the rubric should point to the specific relation that resolves the value.`
1. `When a problem asks for a count constrained by totals, the rubric should state the subtraction or equation that yields it (e.g., total minus known categories). This helps the Teacher assign high probability to the correct boxed value and low probability to guesses without derivation. The Teacher should reject answers that box a small integer without showing the required subtraction or equation.`
2. `Include a warning against assuming the answer is the smallest positive integer or any unconstrained value. The Teacher should only accept a boxed answer that follows from the given totals and category counts. The Teacher should reject answers that assume an unmentioned category is zero without justification or that guess a value not derived from the relations. The rubric should require the solver to state the governing equation before boxing.`
3. `For multi-location problems, the rubric should list each location's category counts and totals in order, then the final computation. This structured chain reduces Teacher uncertainty and increases log probability for the correct boxed answer. The Teacher should reject answers that skip intermediate totals or reuse quantities from other locations. The rubric should also flag when a solver imports a count from one location into another's total.`
4. `The rubric should explicitly state that unmentioned categories in a location count as 0, and that data for other locations is irrelevant to the requested total. This prevents the Teacher from accepting answers that add unknown categories or use extraneous data. The Teacher should reject answers that invent nonzero counts for unmentioned types. The rubric should also require the solver to distinguish a location's own total from another location's total.`
5. `Require the rubric to name the final quantity and its components (e.g., South Zoo raccoons = Bundle Ranch total + Bundle Ranch fox). The Teacher should reject any boxed answer that includes an undefined count or assumes a value not derived from the given relations. The Teacher should also reject answers that box an expression rather than the numeric result. The rubric should require the solver to substitute the final value back into the governing equation.`
6. `The rubric should require the solver to resolve apparent contradictions by re-reading each relation and checking whether a stated total refers to one category or all categories combined. The Teacher should reject answers that declare the problem inconsistent, invent negative counts, or loop without reaching the intended numeric result. The Teacher should also reject answers that box a value after a contradiction without deriving it from the governing equation.`
7. `For systems with a variable x, the rubric should show the equation that determines x (e.g., 6x + 24 = 48) and require the solver to substitute back to verify. The Teacher should assign low probability to boxed answers reached by guessing or by abandoning the equation. The Teacher should reject answers that set an unmentioned variable to zero without justification. The rubric should require the solver to state the equation explicitly before solving.`
8. `The rubric should specify that the final \boxed{} contains only the numeric answer, with no units, variables, or extra text. The Teacher should penalize boxed expressions that include equations or explanations. The Teacher should also penalize answers that box the same value twice or include surrounding prose inside the box. The rubric should require the solver to present the final answer as a single numeric value.`
9. `When a problem gives a total for one location and relations involving the requested quantity, the rubric should identify the single equation that determines the answer (e.g., 9x + 18 = 54) and require the solver to solve it directly. The Teacher should reject answers that instead combine unrelated location totals, produce contradictions like 64 = 60, and then guess the answer. The Teacher should assign low probability to boxed values not derived from the governing equation.`

#### Rubric · 题目 210

```text
The solver must derive the requested count from the stated relations, not guess. Required chain: (1) Let x = intense detective thriller in Festival de Saint-Rivage; note x > 0. (2) Solemn period drama in Festival de Saint-Rivage = 2. (3) Calm road movie in Festival de Saint-Rivage = x + 2. (4) Total movies in Festival de Saint-Rivage = (x) + (x + 2) + 2 = 2x + 4. (5) Calm road movie in Rêves de Belleville = 3 × (2x + 4) = 6x + 12. (6) Intense detective thriller in Festival Lumière de Valmont = (6x + 12) + (2x + 4) = 8x + 16. (7) Since Festival Lumière de Valmont has only that mentioned category, its total = 8x + 16. (8) Given total for Festival Lumière de Valmont = 32, solve 8x + 16 = 32, so 8x = 16 and x = 2. The solver must state the governing equation 8x + 16 = 32 before boxing. The final answer must be a single numeric value in \boxed{} with no units, variables, or prose inside the box. The Teacher should accept \boxed{2} only when the derivation includes the equation and substitution. Reject answers that guess the smallest positive integer, assume an unmentioned category is nonzero, import counts from other locations into a location’s total, declare the problem inconsistent, loop on a tautology, or box an expression rather than the numeric result. Unmentioned categories in a location count as 0; data from other locations is irrelevant except as explicitly linked by the relations. The Teacher should verify that the solver distinguishes a location’s own total from another location’s total and does not reuse quantities from previous problems.
```

### 后期 · 第 358 步

[原始步骤日志](runs/ablation-mismatch-20/steps/000358.json)

#### Meta hints

0. `Rubrics should specify the exact chain of arithmetic steps, including intermediate totals per location, so the Teacher can verify each step. Require the final answer in \boxed{} and penalize use of irrelevant data or assumptions about unmentioned categories. The Teacher should reject answers that stall, loop, or declare the problem inconsistent instead of completing the intended system. When a solver loops on a tautology, the rubric should point to the specific relation that resolves the value.`
1. `When a requested count is defined by a difference or equation involving totals, the rubric must state that governing equation explicitly and require the solver to write it before boxing. The Teacher should reject answers that box a small integer without showing the subtraction, and should reject answers that reuse one location's total as another's total. The rubric should also require the solver to substitute the final value back into the governing equation to verify.`
2. `Include a warning against assuming the answer is the smallest positive integer or any unconstrained value. The Teacher should only accept a boxed answer that follows from the given totals and category counts. The Teacher should reject answers that assume an unmentioned category is zero without justification or that guess a value not derived from the relations. The rubric should require the solver to state the governing equation before boxing.`
3. `For multi-location problems, the rubric should list each location's category counts and totals in the order the relations require, then the final computation. It must flag the common error of reusing a location's total as another location's total. The Teacher should reject answers that skip intermediate totals or import a count into another location's total. The rubric should require the solver to name the final quantity and its components before boxing.`
4. `The rubric should state that unmentioned categories in a location count as 0, but every explicitly mentioned category must be included in that location's total. It should require the solver to distinguish a location's own total from another location's total, since solvers often conflate them. The Teacher should reject answers that invent nonzero counts for unmentioned types, drop a mentioned category from a total, or substitute one location's total for another's.`
5. `Require the rubric to name the final quantity and its components, and to require the solver to state the governing equation before boxing. The Teacher should reject any boxed answer that includes an undefined count, assumes a value not derived from the given relations, or boxes an expression rather than the numeric result. The rubric should require the solver to substitute the final value back into the governing equation to verify.`
6. `The rubric should require the solver to resolve apparent contradictions by re-reading each relation and checking whether a stated total refers to one category or all categories combined. The Teacher should reject answers that declare the problem inconsistent, invent negative counts, or loop without reaching the intended numeric result. The Teacher should also reject answers that box a value after a contradiction without deriving it from the governing equation.`
7. `For systems with a variable x, the rubric should show the equation that determines x and require the solver to substitute back to verify. The Teacher should assign low probability to boxed answers reached by guessing or by abandoning the equation. The Teacher should reject answers that set an unmentioned variable to zero without justification. The rubric should require the solver to state the equation explicitly before solving.`
8. `The rubric should specify that the final \boxed{} contains only the numeric answer, with no units, variables, or extra text. The Teacher should penalize boxed expressions that include equations or explanations. The Teacher should also penalize answers that box the same value twice or include surrounding prose inside the box. The rubric should require the solver to present the final answer as a single numeric value, and to reject answers that box a value not derived from the governing equation.`
9. `When a problem gives a total for one location and relations involving the requested quantity, the rubric should identify the single equation that determines the answer and require the solver to solve it directly. The Teacher should reject answers that combine unrelated location totals, produce contradictions, or guess. The Teacher should assign low probability to boxed values not derived from the governing equation, and should require the solver to state that equation before boxing.`

#### Rubric · 题目 899

```text
The solver must compute the requested quantity (adult fox in Oakridge Riverside) from the stated relations, showing each intermediate step, and end with a single numeric answer in \boxed{}. Required chain of reasoning:

1. Pine Ridge: adult deer = 3, adult fox = 3, adult racoon = 2. Total adult animals in Pine Ridge = 3 + 3 + 2 = 8 (include every mentioned category; unmentioned categories count as 0).
2. Beverly Forest: adult fox = 4 × (total adult animals in Pine Ridge) = 4 × 8 = 32. (Do not reuse Pine Ridge's total as Beverly Forest's total.)
3. Oakridge Riverside: adult deer = 2 × (adult fox in Beverly Forest) = 2 × 32 = 64.
4. Oakridge Riverside: adult racoon = 1 + (adult deer in Oakridge Riverside) = 1 + 64 = 65.
5. Let x = adult fox in Oakridge Riverside. Total adult animals in Oakridge Riverside = deer + racoon + fox = 64 + 65 + x = x + 129. The problem states this total equals 133, so the governing equation is x + 129 = 133, giving x = 4.
6. Verify by substitution: 64 + 65 + 4 = 133, consistent with the stated total.

The solver must state the governing equation x + 129 = 133 (or equivalent) before boxing, and must not guess, assume the answer is the smallest positive integer, declare the problem inconsistent, or import another location's total. The final \boxed{} must contain only the numeric value 4, with no units, variables, or prose. The Teacher should reject any answer that skips intermediate totals, conflates one location's total with another's, drops a mentioned category from a total, or boxes a value not derived from the governing equation.
```

### Meta hints 的变化

对照相邻阶段中同一 `hints_before` 索引的原文。

| 阶段对照 | 新增的索引 | 有变化的索引 | 原文相同的索引 |
| --- | --- | --- | --- |
| 前期 → 中期 | `0`–`9` | 无 | 无 |
| 中期 → 后期 | 无 | `1`、`3`、`4`、`5`、`7`、`8`、`9` | `0`、`2`、`6` |

例如，索引 `1` 后期增加了两项检查，要求区分不同地点的总数，并将求出的值代回原方程验证。索引 `6` 关于核对总数归属与排查表面矛盾的文字保持一致。

单步提出的修订操作可在原始日志的 `meta.edits` 查看，新增或替换的文本见 `meta.edits[].hint`。

## 历史训练记录

- [ablation-mismatch-13 训练记录](runs/ablation-mismatch-13/)和 [评估记录](runs/ablation-mismatch-13-eval/)。
- [历史 Atlas 实验的 Qwen3-1.7B 基线](https://github.com/FishSkin2002/rubric_opsd_result/tree/f2cd100d6b895897766b0636f92415f51a1858df/runs/Qwen3-1.7B-eval)。
- [ablation-mismatch-1](runs/ablation-mismatch-1/)
- [ablation-mismatch-2](runs/ablation-mismatch-2/)
- [ablation-mismatch-3](runs/ablation-mismatch-3/)
- [ablation-mismatch-4](runs/ablation-mismatch-4/)
- [ablation-mismatch-5](runs/ablation-mismatch-5/)
- [ablation-mismatch-6](runs/ablation-mismatch-6/)
- [ablation-mismatch-7](runs/ablation-mismatch-7/)
