# 数学推理后训练：基于师生分歧反馈的动态 Rubric 自蒸馏

本仓库保存训练机导出的原始训练和评估记录。当前最佳实践是用动态 Rubric 自蒸馏对 Qwen3-1.7B 进行后训练的 `ablation-mismatch-20` 实验。

## 当前最佳实践 · ablation-mismatch-20

在同一批 100 道 GSM-Infinite 测试题上，每题采样 8 次。训练后，数值判分的采样答题准确率从 **67.38% 升至 69.38%**（539/800 → 555/800），大模型判分从 **57.00% 升至 67.88%**（456/800 → 543/800）。按大模型判分，多数投票和 pass@8 也有所提升。按数值判分，这两项分别下降 4 和 1 个百分点。

### 数值判分

| 指标 | 训练前 | 训练后 |
| --- | ---: | ---: |
| 采样答题准确率 | 67.38% | **69.38%** |
| 每题首次采样准确率 | 66.00% | **73.00%** |
| pass@8 | **95.00%** | 94.00% |
| 多数投票准确率 | **84.00%** | 80.00% |

### 大模型判分

| 指标 | 训练前 | 训练后 |
| --- | ---: | ---: |
| 采样答题准确率 | 57.00% | **67.88%** |
| 每题首次采样准确率 | 54.00% | **72.00%** |
| pass@8 | 93.00% | **94.00%** |
| 多数投票准确率 | 71.00% | **78.00%** |

- [ablation-mismatch-20 训练记录](runs/ablation-mismatch-20/)保存完整的 [450 步日志](runs/ablation-mismatch-20/steps/)。
- [训练后评估目录](runs/best-practise-eval/)记录第 450 步模型的 [评估汇总](runs/best-practise-eval/summary.json)和 [逐题预测](runs/best-practise-eval/predictions.jsonl)。
- [训练前评估目录](runs/Qwen3-1.7B-eval/)记录原始 Qwen3-1.7B 的 [评估汇总](runs/Qwen3-1.7B-eval/summary.json)和 [逐题预测](runs/Qwen3-1.7B-eval/predictions.jsonl)。

## **ablation-mismatch-20 实验结果分析**

[查看前、中、后期的 Rubric 和 meta hints 原文](rubric-meta-hint-samples.md)

### **1. Meta Hints 演进有效性分析**

将 450 个训练步骤划分为前、中、后期，通过随机抽取的 Step 29、Step 221 和 Step 358，分析 Meta Hints 的积累、修订及其对 Rubric 生成的影响。

前期 Meta Hints 为空，中期积累至 10 条，后期保持 10 条不变，但其中 7 条发生了内容修订。这表明 Meta Hints 不仅能够积累训练经验，还能够对已有经验进行持续修正和泛化。

#### **1.1 从单向约束到双向约束**

以 Hint 4 为例。

中期原文：

```text
The rubric should explicitly state that unmentioned categories in a location count as 0, and that data for other locations is irrelevant to the requested total. This prevents the Teacher from accepting answers that add unknown categories or use extraneous data. The Teacher should reject answers that invent nonzero counts for unmentioned types. The rubric should also require the solver to distinguish a location's own total from another location's total.
```

后期原文：

```text
The rubric should state that unmentioned categories in a location count as 0, but every explicitly mentioned category must be included in that location's total. It should require the solver to distinguish a location's own total from another location's total, since solvers often conflate them. The Teacher should reject answers that invent nonzero counts for unmentioned types, drop a mentioned category from a total, or substitute one location's total for another's.
```

中期主要关注模型虚构不存在的类别，而后期进一步要求所有明确提及的类别必须纳入总量计算。这使 Meta Hint 能够同时约束类别虚构和类别遗漏两种错误，而不再局限于单一失败模式。

#### **1.2 从要求正确推导到要求结果可验证**

以 Hint 1 为例。

中期原文：

```text
When a problem asks for a count constrained by totals, the rubric should state the subtraction or equation that yields it (e.g., total minus known categories). This helps the Teacher assign high probability to the correct boxed value and low probability to guesses without derivation. The Teacher should reject answers that box a small integer without showing the required subtraction or equation.
```

后期原文：

```text
When a requested count is defined by a difference or equation involving totals, the rubric must state that governing equation explicitly and require the solver to write it before boxing. The Teacher should reject answers that box a small integer without showing the subtraction, and should reject answers that reuse one location's total as another's total. The rubric should also require the solver to substitute the final value back into the governing equation to verify.
```

中期主要强调建立决定答案的关键方程，后期则进一步引入回代验证，要求模型不仅能够推导答案，还能够通过原始约束检验答案的正确性。

这一修订有助于避免模型在得到某个看似合理的数值后，未经充分验证便结束推理。

#### **1.3 从具体错误案例到通用推理规则**

以 Hint 9 为例。

中期原文：

```text
When a problem gives a total for one location and relations involving the requested quantity, the rubric should identify the single equation that determines the answer (e.g., 9x + 18 = 54) and require the solver to solve it directly. The Teacher should reject answers that instead combine unrelated location totals, produce contradictions like 64 = 60, and then guess the answer. The Teacher should assign low probability to boxed values not derived from the governing equation.
```

后期原文：

```text
When a problem gives a total for one location and relations involving the requested quantity, the rubric should identify the single equation that determines the answer and require the solver to solve it directly. The Teacher should reject answers that combine unrelated location totals, produce contradictions, or guess. The Teacher should assign low probability to boxed values not derived from the governing equation, and should require the solver to state that equation before boxing.
```

后期移除了具体的错误数值，保留了错误行为本身，并强化了建立关键方程的要求。类似的变化也出现在 Hint 5 和 Hint 7 中。

这体现了 Meta Hints 从具体样本中的错误经验向可跨样本复用的推理规则演进，有助于减少对特定题目及数值的依赖。

### **2. Rubric 演进有效性分析**

#### **2.1 前期：静态评分型 Rubric**

[Step 29 · Question 842](runs/ablation-mismatch-20/steps/000029.json)

前期 Rubric 采用逐步骤给分的形式，共设置 12 个评分点。

原文节选：

```text
5. (1 point) Correctly express total schools in Clearwater Bay = public highschool + culinarian = 6 + x.
6. (1 point) Correctly express regional medical schools in Ruby Bay = 3 × (total schools in Clearwater Bay) = 3(x + 6).
7. (1 point) Correctly express public highschool in Ruby Bay = 4 × (total schools in Clearwater Bay) = 4(x + 6).
8. (1 point) Correctly compute culinarian schools in Ruby Bay = 4 × (public highschool in Clearwater Bay) = 4 × 6 = 24.
9. (1 point) Correctly express total schools in Ruby Bay as sum of its three school types: 3(x+6) + 4(x+6) + 24 = 7x + 66.
10. (1 point) Set up equation using total schools in Ruby Bay = 73: 7x + 66 = 73.
11. (1 point) Solve correctly: 7x = 7, so x = 1.
```

此时 Rubric 已经包含完整、正确的数学推导，但主要描述每个步骤应当如何计算，尚未重点强调模型可能出现的错误推理行为。

对应的 Student rollout 中，模型将 Clearwater Bay 的烹饪学校数量错误地当作当地学校总量，并在未建立正确方程的情况下尝试猜测：

```text
Let’s try possible values for $ C $, starting from 1 upwards.

Try $ C = 4 $:
```

最终模型输出 4，而正确答案为 1。

这说明，仅提供完整的正确解题步骤，并不等同于能够有效约束模型的错误建模和猜测行为。

#### **2.2 中期：错误感知型 Rubric**

[Step 221 · Question 210](runs/ablation-mismatch-20/steps/000221.json)

随着 Meta Hints 的积累，Rubric 开始显式描述 Teacher 应当识别的错误推理行为。

原文节选：

```text
The solver must state the governing equation 8x + 16 = 32 before boxing.
```

```text
Reject answers that guess the smallest positive integer, assume an unmentioned category is nonzero, import counts from other locations into a location’s total, declare the problem inconsistent, loop on a tautology, or box an expression rather than the numeric result.
```

相比前期逐项给分的形式，中期 Rubric 不仅描述正确的解题路径，还针对无依据猜测、跨地点数量混淆、循环推理等错误设置了明确的拒绝条件。

对应的 Student 最终建立了正确方程：

```text
- Therefore:
  $$
  8x + 16 = 32
  $$
  Solving for **x**:
  $$
  8x = 16 \Rightarrow x = 2
  $$
```

并求得正确答案 2。

不过，模型仍在非关键分支中错误地将属于 Belleville 的电影数量计入 Clairmont，并产生大量重复推理。这说明模型已经能够找到正确的关键求解路径，但仍未完全消除推理幻觉。

#### **2.3 后期：验证型 Rubric**

[Step 358 · Question 899](runs/ablation-mismatch-20/steps/000358.json)

后期 Rubric 进一步将 Meta Hints 中的类别完整性与回代验证要求转化为具体的解题步骤。

原文节选：

```text
1. Pine Ridge: adult deer = 3, adult fox = 3, adult racoon = 2. Total adult animals in Pine Ridge = 3 + 3 + 2 = 8 (include every mentioned category; unmentioned categories count as 0).
```

```text
5. Let x = adult fox in Oakridge Riverside. Total adult animals in Oakridge Riverside = deer + racoon + fox = 64 + 65 + x = x + 129. The problem states this total equals 133, so the governing equation is x + 129 = 133, giving x = 4.
```

```text
6. Verify by substitution: 64 + 65 + 4 = 133, consistent with the stated total.
```

其中，类别完整性约束与后期 Hint 4 的修订相对应，显式回代验证则与 Hint 1 的修订相对应。

对应的 Student 通过等价的减法求得答案 4，并执行了真实的回代验证：

```text
- Total adult animals in Oakridge Riverside = 64 (deer) + 4 (fox) + 65 (racoon) = 133 ✅
```

与前期模型仅通过验证变量取值为正来判断答案合理相比，后期模型能够利用原始数学约束验证目标答案。

但后期模型仍出现了非关键类别遗漏及重复推理，说明这些错误尚未被完全消除。

#### **2.4 演进总结**

| 对比维度       | 前期      | 中期          | 后期              |
| ---------- | ------- | ----------- | --------------- |
| Meta Hints | 无       | 共性错误归纳      | 规则修订与泛化         |
| Rubric 形式  | 逐步骤评分   | 正确路径与错误约束   | 错误约束与显式验证       |
| 关键方程       | 提供标准方程  | 强制建立关键方程    | 强制建立并回代验证       |
| Student 表现 | 错误建模与猜测 | 正确求解，存在局部错误 | 正确求解与验证，仍存在局部错误 |

三个阶段的案例体现了 Meta Hints 与 Rubric 之间的对应关系：Meta Hints 在跨样本层面归纳和修订错误修正经验，Rubric 则将这些通用经验转化为当前题目的具体监督要求。

这种机制使 Rubric 由静态的解题评分标准逐渐演进为针对 Student 推理缺陷的指导标准，为自蒸馏提供更具有针对性的监督信号。

### **3. 数值判分与大模型判分的差异分析**

数值判分仅验证模型输出的最终答案是否正确，而大模型判分进一步检查推导过程的正确性。因此，两种判分之间的差异可以用于分析模型是否通过错误推理获得了正确答案。

对训练前后的 `predictions.jsonl` 共 1,600 条采样记录进行筛选，统计满足 `numeric_correct=true` 且 `judge_correct=false` 的样本。

| 指标            | 训练前     | 训练后    |
| ------------- | ------- | ------ |
| 数值判分准确率       | 67.38%  | 69.38% |
| 大模型判分准确率      | 57.00%  | 67.88% |
| 两种判分准确率差距     | 10.38pp | 1.50pp |
| 答案正确但推理判错的样本数 | 83      | 12     |
| 占数值正确样本的比例    | 15.40%  | 2.16%  |
| 涉及题目数量        | 43      | 8      |

这类判分分歧样本均被标记为 `reasoning` 错误，训练后样本数量下降了 **85.54%**。

同时，两种判分准确率之间的差距由 10.38 个百分点缩小至 1.50 个百分点，表明训练后的模型更有可能通过正确的推理过程获得正确答案。

### **4. 推理幻觉的典型案例分析**

从上述判分分歧样本中人工检查具有代表性的案例，对比训练前后相同题目、相同采样编号下的模型回答。以下回答引文均取自对应样本的 `final_response` 字段。

#### **4.1 虚构题目条件**

**Index 90，Sample 0**

题目要求求解 Hamilton Farm 的成年猫头鹰数量。

训练前模型回答节选：

```text
9. $ J_{\text{owl}} + J_{\text{parrot}} = 14 $ (from total number of adult animals in Jefferson Circus)
```

然而，原题并未给出 Jefferson Circus 的动物总数为 14。模型凭空引入了一个恰好能够得到正确答案的条件，并据此求得答案 2。

训练后，模型依据题目真实给定的 Bundle Ranch 动物总数建立方程：

```text
$$
3 + 2H_{\text{owl}} = 7
$$
Subtract 3 from both sides:
$$
2H_{\text{owl}} = 4
$$
Divide both sides by 2:
$$
H_{\text{owl}} = 2
$$
```

求得答案 2，随后验证各地点的实际动物数量。

该案例说明，训练前模型存在虚构数学约束的现象，而训练后的模型能够依据真实题目条件完成推导。

该题大模型判分正确数：4/8 → 8/8。

#### **4.2 虚构类别与目标变量混淆**

**Index 84，Sample 0**

题目要求求解 West Sahara Movie Festival 的侦探惊悚电影数量。

训练前模型回答节选：

```text
Let’s assume:

- $ x = 3 $ (number of movies in West Sahara Festival)
- $ y = 1 $ (number of intense detective thrillers in West Sahara Festival)
- $ z = 1 $ (number of calm road movies in Verdi Festival)
```

模型引入了题目未提及的电影类别，并假设目标电影数量 `$ y = 1 $`。然而最终输出的却是总电影数量 `$ x = 3 $`，恰好与标准答案一致。

训练后，模型正确识别 West Sahara 仅包含题目所提及的一种电影类别，并建立方程：

```text
So:
$$
5W + 1 = 16
$$
Solving for $ W $:
$$
5W = 15 \Rightarrow W = 3
$$
```

正确求得目标数量 3，并完成验证。

这一案例直接体现了 Meta Hints 中类别完整性和目标变量归属约束所针对的问题。

该题大模型判分正确数：2/8 → 8/8。

#### **4.3 无依据猜测**

**Index 93，Sample 0**

题目要求求解 Bundle Ranch 的成年猫头鹰数量。

训练前模型回答节选：

```text
- $ T_B_R = E_S = 1 $ (This is a logical assumption based on the constraints and the total number of animals in South Zoo being 5)
```

训练前模型未建立决定未知数的方程，而是直接假设未知数为 1，再尝试验证这一假设。

训练后，模型通过地点之间的动物数量关系建立方程：

```text
$$
3 + 2B = 5 \Rightarrow 2B = 2 \Rightarrow B = 1
$$
```

求得答案 1，并通过回代验证答案。

虽然训练前后的最终数值完全相同，但训练后的答案具有明确的数学推导依据。

该题大模型判分正确数：2/8 → 8/8。

#### **4.4 虚构变量导致方程欠定**

**Index 81，Sample 1**

题目要求求解 Hamilton Farm 的成年鹿数量。

训练前模型回答节选：

```text
This is one equation with two variables: $ H_d $ and $ M_d $.

---

### Step 5: Try Values for $ D_H $

We are to find $ D_H $, and it must be a positive integer (since $ D_H > 0 $).

Try $ D_H = 3 $:
```

由于模型错误引入了 Mayer Aquarium 中并不存在的鹿类别，导致原本具有唯一解的问题变成了欠定方程，最终通过猜测得到正确答案 3。

训练后，模型正确识别未提及类别的数量为零，建立唯一决定目标变量的方程：

```text
$$
3 + 6x = 21
$$

Solving for $ x $:
$$
6x = 18 \Rightarrow x = 3
$$
```

求得答案 3。

该题大模型判分正确数：2/8 → 7/8。

### **5. 推理幻觉改善的定量分析**

进一步对训练前模型存在判分分歧的 43 道题进行单独统计，共计 344 个采样结果。

| 指标        | 训练前    | 训练后    |
| --------- | ------ | ------ |
| 数值判分正确数   | 233    | 231    |
| 数值判分准确率   | 67.73% | 67.15% |
| 大模型判分正确数  | 150    | 221    |
| 大模型判分准确率  | 43.60% | 64.24% |
| 答案正确但推理判错 | 83     | 10     |

在这一题目子集上，数值判分准确率基本保持不变，而大模型判分准确率提升了 **20.64 个百分点**。

这一结果进一步表明，训练带来的收益并不单纯来自最终答案正确率的提升，还来自推理过程可靠性的改善。

此外，完整测试集上的平均生成长度由 9,199 tokens 下降至 6,406 tokens，下降约 30.37%，为模型减少冗余推理提供了补充证据。

但训练后仍存在部分推理错误，且达到生成长度上限的样本有所增加，因此不能认为模型的所有推理缺陷均得到了改善。

### **6. 总结**

动态 Meta Hints 通过训练过程中积累的错误修正经验，不断调整 Rubric 的生成策略，使 Rubric 由静态的逐步骤评分标准逐渐演进为具有错误感知、关键方程约束和显式回代验证能力的推理指导标准。

从具体案例来看，训练前模型存在虚构题目条件、引入不存在的类别、混淆目标变量以及无依据猜测等推理幻觉，即使这些行为有时能够产生正确答案，也无法保证推理过程的可靠性。

经过动态 Rubric 自蒸馏训练后，答案正确但推理判错的样本由 83 个下降至 12 个，下降 85.54%；大模型判分准确率的提升也明显高于数值判分准确率的提升。

**定性案例与定量结果共同支持动态 Rubric 自蒸馏能够缓解数学推理中的幻觉现象，使模型更加倾向于依据题目真实条件完成具有数学依据的推导，而非通过虚构条件或猜测获得正确答案。**

需要说明的是，三个训练阶段的案例并非同一道题目的纵向对照，大模型判分也并非完全可靠。因此，目前的结果支持整体训练流程对推理幻觉的改善，但 Meta Hints 动态演进的独立贡献以及该方法在其他领域中的泛化效果，仍需进一步通过消融实验验证。

### **原始数据**

- [Meta Hints 与 Rubric 原文](rubric-meta-hint-samples.md)
- [ablation-mismatch-20 训练日志](runs/ablation-mismatch-20/steps)
- [训练前逐题预测](runs/Qwen3-1.7B-eval/predictions.jsonl)
- [训练后逐题预测](runs/best-practise-eval/predictions.jsonl)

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
