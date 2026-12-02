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

将归档的 481 个已完成步骤按时间分为前期（1–160）、中期（161–320）和后期（321–481）。用随机种子 `42` 在每段抽取一步和该步的一道题。以下展示各步的完整 `hints_before` 和抽中题目的 `questions[].rubric` 原文。每条 meta hint 的编号对应从 0 开始的 JSON 数组索引。

### 前期 · 第 29 步

[原始步骤日志](runs/ablation-mismatch-13/steps/000029.json)

#### Meta hints

0. `State the exact canonical boxed form, including multi-item formatting (e.g., \boxed{2, 3}). Accept equivalent exact forms (e.g., \boxed{65.0} for 65, \boxed{-8.80} for -8.8, \boxed{-\frac{39}{20}} for -1\frac{19}{20}, \boxed{a^{9}} for a^9) and assign high probability to the correct value tokens inside the box rather than penalizing format.`
1. `For correct rollouts, confirm the boxed answer matches the required value and form with no extra text. If the box contains an equation like a_n = 6n - 23, x = 3, or x = 3 \text{ or } x = -1, treat the expression after each equals sign as the answer and assign high probability to those tokens (6n - 23; 3 and -1), not to the variable name, equals sign, or separator words like 'or'/'and'.`
2. `For incorrect rollouts, name the specific wrong value, sign, or extra/missing item (e.g., n-24, -n+24, slope 0, including 5 or 9, 8.8 instead of -8.8, a^14 instead of a^9, only 3 or only -1) so the Teacher assigns low probability to those boxed tokens. When the expected answer is 'no real solution' but the box gives complex roots (e.g., -6 ± 3i√3), assign low probability to those complex tokens.`
3. `Include key intermediate results (e.g., digit sum 15, 78/3=26, 477/3=159, denominator 0, -12x \leq 108, 25/20 - 64/20 = -39/20, a^9·a^5 = a^14, x-1=2 and x-1=-2, 3·6=18, 3√5+6√5=9√5, √5·√5=5, 18+5=23, -3x÷(-3)=x, 12÷(-3)=-4) so the Teacher can verify the reasoning leading to the boxed answer.`
4. `Require the rubric to state that the derivation ends with exactly one \boxed{} containing only the final answer, with no units or explanatory words unless the answer itself is a word like undefined or a phrase like 'no real solution'. For multi-solution answers, accept 'or'/'and'/comma separators and any ordering.`
5. `Require the rubric to state the derivation ends with exactly one \boxed{} containing only the final answer, no units or explanatory words unless the answer is a word like yes/no/undefined or a phrase like 'no real solution'. For yes/no questions, accept \boxed{yes}/\boxed{Yes} or full-sentence forms like \boxed{\text{Yes, (-9,-8) lies on the circle}}; assign high probability to the yes/no token, not surrounding wording.`
6. `For transformation problems, enumerate each required fact (direction and magnitude of shifts, opening direction, stretch factor) and flag wrong directions (left vs right, up vs down) as low-probability boxed tokens.`
7. `When the boxed answer is an equation (e.g., a_n = 11 - 6n), state that the variable name and equals sign are acceptable but the Teacher's probability should concentrate on the expression tokens after the equals sign (11 - 6n); equivalent reorderings like -6n + 11 are also correct.`
8. `For arithmetic-sequence problems, require the common difference from consecutive terms (e.g., -16-(-3)=-13, -11-(-17)=6, -1-5=-6) and the first term, then the simplified linear rule (e.g., -13n+10, 6n-23, -6n+11) as the high-probability boxed answer. Flag wrong slope sign (13n+10), wrong constant (-13n-10, -13n-3), or non-linear forms as low-probability.`
9. `For Taylor/derivative/related-rates problems, verify each coefficient via derivatives or series substitution (e.g., cos(4x): 1, -8x^2, (32/3)x^4; r=sqrt(41), 22/sqrt(41)). Name the simplified answer and accept equivalent exact forms (22/sqrt(41), 22√41/41, -1/x^2, -x^{-2}); flag wrong signs, wrong powers, missing/extra terms, nonzero x^3 terms, and ln x errors as low-probability.`

#### Rubric · 题目 5481

```text
The derivation must correctly evaluate the numerator and denominator separately, then divide and simplify, ending with exactly one \boxed{} containing only the final answer (no units or explanatory words).

Required intermediate results to verify:
- Numerator: 1/2 + 1/2 = 1.
- Denominator: 6/5 - 10/3. Use a common denominator of 15: 6/5 = 18/15 and 10/3 = 50/15, so 18/15 - 50/15 = -32/15.
- Division: 1 ÷ (-32/15) = 1 · (-15/32) = -15/32.

Final answer: the boxed expression must be \boxed{-\frac{15}{32}} (or an equivalent exact form such as \boxed{-15/32}). Assign high probability to the tokens -15/32 (negative sign, 15, 32).

Flag as low-probability boxed tokens any of the following specific errors:
- Sign error: \boxed{15/32} or \boxed{\frac{15}{32}} (missing negative sign).
- Reciprocal error: \boxed{-32/15} (dividing in the wrong order or failing to take the reciprocal).
- Denominator arithmetic error: e.g., using denominator 15 but computing 18/15 + 50/15 = 68/15, or using denominator 8/15, leading to wrong values like \boxed{-15/68} or \boxed{-8/15}.
- Numerator error: treating 1/2 + 1/2 as 1/4 or 2/4, leading to wrong values such as \boxed{-15/8} or \boxed{-15/16}.
- Any unsimplified or non-equivalent value such as \boxed{-0.46875} is acceptable only if exactly equal to -15/32; otherwise flag it.

For multi-item formatting: not applicable here (single value). The derivation must end with exactly one \boxed{} containing only the final answer; no extra text after the box.
```

### 中期 · 第 231 步

[原始步骤日志](runs/ablation-mismatch-13/steps/000231.json)

#### Meta hints

0. `State the exact canonical boxed form, including multi-item formatting (e.g., \boxed{10, (11, 11)}). Accept equivalent exact forms (e.g., \boxed{65.0} for 65, \boxed{45/2} for \frac{45}{2}, \boxed{y^{4}} for y^4) and any ordering of multiple items; assign high probability to the correct value tokens inside the box rather than penalizing format. If the box gives a wrong value or omits a required item, assign low probability to those tokens.`
1. `For correct rollouts, confirm the boxed answer matches the required value(s) and form with no extra text. If the box contains an equation like x=-5 or (x+2)^2+(y-3)^2=25, treat the expression after each equals sign as the answer and assign high probability to those tokens, not to the variable name, equals sign, or separator words. For multi-solution answers accept comma, 'or', or 'and' separators and any ordering. For exponent simplification, accept \boxed{y^4} or \boxed{y^{4}}.`
2. `For incorrect rollouts, name the specific wrong value, sign, or extra/missing item (e.g., n-24, -n+24, slope 0, including 5 or 9, 8.8 instead of -8.8, a^14 instead of a^9, y^5/y^6/y^3 instead of y^4, 24/7 or 7/25 instead of 7/24) so the Teacher assigns low probability to those boxed tokens. When the expected answer is 'no real solution' but the box gives complex roots, assign low probability to those complex tokens. When the box says 'None' but divisors exist, assign low probability to 'None'.`
3. `For incorrect rollouts, name the specific wrong value, sign, or extra/missing item (e.g., n-24, -n+24, slope 0, including 5 or 9, 8.8 instead of -8.8, a^14 instead of a^9, 45√3/2 or 45 from using sin150°=√3/2 or omitting 1/2) so the Teacher assigns low probability to those boxed tokens. When the expected answer is 'no real solution' but the box gives complex roots, assign low probability to those complex tokens. When the box says 'None' but divisors exist, assign low probability to 'None'.`
4. `Include key intermediate results (e.g., sin(150°)=1/2, (1/2)(10)(9)(1/2)=90/4=45/2, 9/5, 13/3, -38/15, digit sum 10, 78/3=26, denominator 0, -12x \leq 108, a^9·a^5=a^14, 3√5+6√5=9√5, √5·√5=5, discriminant 484-588=-96, d/dx(x^5)=5x^4, (0+3)^2=9, 0.90x=213, 8+10=18, 16+25=41, r=√41, 4·2+7·2=22, r=√65, (x+5)^2=x^2+10x+25, -2(x+5)^2=-2x^2-20x-50, scale factor 69/2, 11·69=759, 759/2=379.5, GCF 3, x^2+13x+12=(x+1)(x+12)) so the Teacher can verify the reasoning leading to the boxed answer.`
5. `Require exactly one \boxed{} with only the final answer, no units or extra words unless the answer is a word (yes/no/undefined) or phrase ('no real solution'). For yes/no questions, accept \boxed{yes}/\boxed{Yes} or full-sentence forms; assign high probability to the yes/no token, not surrounding wording. Flag \boxed{no} or numeric distractors (e.g., 169, 25, 144) as low-probability boxed tokens.`
6. `For transformation problems, enumerate each required fact (shift direction/magnitude, reflection axis, stretch factor, vertical shift, opening direction) and flag wrong directions (left vs right, up vs down), wrong axis (reflect across y-axis), or wrong opening (opens down) as low-probability boxed tokens. Note y=2(x+6)^2+4 means shift LEFT 6, vertical stretch by 2, up 4, opens up; flag 'right 6', 'down 4', 'compress', 'factor 1/2', 'reflect', or 'opens down' as low-probability.`
7. `For arithmetic-sequence problems, require the common difference from consecutive terms (e.g., -18-(-17)=-1, -19-(-18)=-1, -20-(-19)=-1, so d=-1) and the first term a_1=-17, then the simplified linear rule (e.g., -n-16, equivalently -16-n) as the high-probability boxed answer. Flag wrong slope sign (n-16, n+16, 1n-16), wrong constant (-n+16, -n-17, -n-15, -n+17, -n-18, -n-20), or non-linear forms (n^2-16, -n^2-16) as low-probability.`
8. `For arithmetic-sequence problems, require the common difference from consecutive terms (e.g., -38-(-31)=-7, -16-(-3)=-13, -11-(-17)=6, 12-5=7, 19-12=7) and the first term, then the simplified linear rule (e.g., -7n-24, -13n+10, 6n-23, 7n-2) as the high-probability boxed answer. Flag wrong slope sign (7n-24, 13n+10, 5n, 12n, 6n, 8n), wrong constant (-7n+24, -7n-31, -13n-10, 7n+2, 7n-5, 7n+5, 7n-7), or non-linear forms (n^2+4, 7n^2-2) as low-probability.`
9. `For absolute-value equations/inequalities, verify the split into two cases (e.g., x-10=1 and x-10=-1 giving 11 and 9; 2x+8=16 and 2x+8=-16 giving 4 and -12; x+13>15 and x+13<-15 giving x>2 and x<-28). For 'greater than' the answer is the union of two rays with parentheses; flag intersection forms (-28<x<2), brackets, dropping one ray, or reversed directions (x>-28 or x<2) as low-probability boxed tokens. Accept interval or inequality form and any ordering.`

#### Rubric · 题目 7334

```text
The final answer must be exactly one \boxed{} containing only the value 17 (accept equivalent exact forms such as \boxed{17.0} or \boxed{34/2}). Award high probability to the boxed token 17 and to the reasoning chain: vertical angles are equal so angle B = angle C = 116°; supplementary angles sum to 180° so (3x + 13) + 116 = 180; simplify to 3x + 129 = 180; subtract 129 to get 3x = 51; divide by 3 to get x = 17. The boxed answer must match this value with no extra text, units, or words. Assign low probability to wrong boxed values such as 116, 180, 51, 3, 129, 64, 67, 33, 21, 34, or any expression still containing x (e.g., \boxed{3x+13}, \boxed{x=17} if the variable/equals sign is treated as the answer rather than the value). Also flag reasoning errors: setting angle A equal to angle C, treating vertical angles as supplementary, subtracting 116 from 180 and stopping at 64, or failing to divide by 3 after obtaining 51.
```

### 后期 · 第 378 步

[原始步骤日志](runs/ablation-mismatch-13/steps/000378.json)

#### Meta hints

0. `State the exact canonical boxed form, including multi-item formatting (e.g., \boxed{10, (-1, 0)}). Accept equivalent exact forms (e.g., \boxed{65.0} for 65, \boxed{45/2} for \frac{45}{2}, \boxed{9\pi} for 9π, \boxed{\frac{81\sqrt{2}}{2}} for 81√2/2) and any ordering of multiple items; assign high probability to the correct value tokens inside the box rather than penalizing format. If the box gives a wrong value or omits a required item, assign low probability to those tokens.`
1. `For correct rollouts, confirm the boxed answer matches the required value(s) and form with no extra text. If the box contains an equation like y-6=-3(x-4) or x<2, treat the expression after the relation as the answer and assign high probability to those tokens, not separator words. For multi-solution answers accept comma, 'or', 'and', or '\text{ and }' separators and any ordering. For exponent answers, accept y^7 and y^{7} equally.`
2. `For incorrect rollouts, name the specific wrong value, sign, or extra/missing item (e.g., n-24, -n+24, slope 0, including 5 or 9, 8.8 instead of -8.8, b^7 instead of b^2, 12/5 instead of 5/12, only 11 or only -12, 2x+5y=10 instead of 2x+5y=-10, x/2+16 instead of (x+16)/2, y^{15} or y^{11} instead of y^7, 8/3 or -3/8 instead of -8/3, -5 instead of x>-5, x >= -2 or x <= 2 instead of x <= -2) so the Teacher assigns low probability to those boxed tokens.`
3. `For incorrect rollouts, name the specific wrong value, sign, or extra/missing item (e.g., n-24, -n+24, slope 0, including 5 or 9, 8.8 instead of -8.8, a^14 instead of a^9, 81√3/2 or 81√2 from using sin135°=√3/2 or omitting 1/2) so the Teacher assigns low probability to those boxed tokens. When the expected answer is 'no real solution' but the box gives complex roots, assign low probability to those complex tokens. When the box says 'None' but divisors exist, assign low probability to 'None'.`
4. `Include key intermediate results (e.g., sin(135°)=√2/2, (1/2)(9)(18)(√2/2)=81√2/2≈57.28, 9/5, 13/3, -38/15, digit sum 10, 78/3=26, denominator 0, -12x ≤ 108, a^9·a^5=a^14, 3√5+6√5=9√5, √5·√5=5, discriminant 484-588=-96, d/dx(x^5)=5x^4, (0+3)^2=9, 0.90x=213, 8+10=18, 16+25=41, r=√41, 4·2+7·2=22, r=√65, (x+5)^2=x^2+10x+25, -2(x+5)^2=-2x^2-20x-50, scale factor 67/2, 15·67=1005, 1005/2=502.5, GCF 3, x^2+24x+135=(x+9)(x+15)) so the Teacher can verify the reasoning leading to the boxed answer.`
5. `Require exactly one \boxed{} with only the final answer, no units or extra words unless the answer is a word (yes/no/undefined) or phrase ('no real solution'). For yes/no questions, accept \boxed{yes}/\boxed{Yes} or full-sentence forms; assign high probability to the yes/no token, not surrounding wording. For inequalities, accept \boxed{x \ge 16}, \boxed{x>=16}, \boxed{16 \le x} equally; flag \boxed{x \le 16}, \boxed{x<16}, \boxed{x \ge -16}, \boxed{x=16}, or bare \boxed{16} as low-probability.`
6. `For transformation problems, enumerate each required fact (shift direction/magnitude, reflection axis, stretch factor, vertical shift, opening direction) and flag wrong directions (left vs right, up vs down), wrong axis, or wrong opening as low-probability boxed tokens. E.g., y=2(x-9)^2-9 means right 9, down 9, vertical stretch by 2, opens up; flag 'left 9', 'up 9', 'compress', 'factor 1/2', 'reflect', or 'opens down' as low-probability.`
7. `For arithmetic-sequence problems, require the common difference from consecutive terms (e.g., -18-(-17)=-1, so d=-1) and the first term a_1=-17, then the simplified linear rule (e.g., -n-16, equivalently -16-n) as the high-probability boxed answer. Flag wrong slope sign (n-16, n+16, 1n-16), wrong constant (-n+16, -n-17, -n-15, -n-18, -n-20), or non-linear forms (n^2-16, -n^2-16) as low-probability.`
8. `For arithmetic-sequence problems, require the common difference from consecutive terms (e.g., -38-(-31)=-7, -16-(-3)=-13, -11-(-17)=6, 12-5=7, 19-12=7) and the first term, then the simplified linear rule (e.g., -7n-24, -13n+10, 6n-23, 7n-2) as the high-probability boxed answer. Flag wrong slope sign (7n-24, 13n+10, 5n, 12n, 6n, 8n), wrong constant (-7n+24, -7n-31, -13n-10, 7n+2, 7n-5, 7n+5, 7n-7), or non-linear forms (n^2+4, 7n^2-2) as low-probability.`
9. `For absolute-value inequalities |ax+b|<c, require rewriting as -c<ax+b<c, then subtracting b and dividing by a to get both bounds (e.g., |x+14|<11 gives -11<x+14<11, then -25<x<-3). The box must contain the full interval/compound inequality (e.g., \boxed{(-25,-3)} or \boxed{-25<x<-3}); assign high probability to both endpoint tokens with correct order/signs. Flag one-sided bounds, reversed direction, wrong endpoints (-3<x<25, x<-3, x>-25), or equations as low-probability.`

#### Rubric · 题目 803

```text
The problem asks for the distance between (-20, -9) and (-20, -8) along a horizontal or vertical line. Since the x-coordinates are equal (-20 = -20), the segment is vertical, so the distance is the absolute difference of the y-coordinates: |-9 - (-8)| = |-9 + 8| = |-1| = 1. The final boxed answer must be exactly \boxed{1}. Award high probability to the token 1 inside the box. Accept equivalent exact forms such as \boxed{1.0} or \boxed{1/1} only if they simplify to 1, but the canonical form is \boxed{1}. The derivation should show that the x-coordinates match, so the distance is |y_2 - y_1| = |-8 - (-9)| = |1| = 1 (or equivalently |-9 - (-8)| = 1). Flag as low-probability any boxed value other than 1, including -1, 0, 17, 2, 19, or any expression that does not equal 1. Also flag extra text or units inside the box; the box should contain only the final answer.
```

### Meta hints 的变化

对照相邻阶段中同一 `hints_before` 索引的原文。

| 阶段对照 | 有变化的索引 | 原文相同的索引 |
| --- | --- | --- |
| 前期 → 中期 | 全部（`0`–`9`） | 无 |
| 中期 → 后期 | `0`、`1`、`2`、`3`、`4`、`5`、`6`、`7`、`9` | `8` |

例如，索引 `1` 在中期补充了多解的分隔符、顺序和指数写法，后期把答案提取从等号扩展到不等式关系。索引 `8` 在中期扩充了等差数列的公差示例与错误通项，后期原文相同。

单步提出的修订操作可在原始日志的 `meta.edits` 查看，新增或替换的文本见 `meta.edits[].hint`。

## 历史训练记录

- [ablation-mismatch-1](runs/ablation-mismatch-1/)
- [ablation-mismatch-2](runs/ablation-mismatch-2/)
- [ablation-mismatch-3](runs/ablation-mismatch-3/)
- [ablation-mismatch-4](runs/ablation-mismatch-4/)
- [ablation-mismatch-5](runs/ablation-mismatch-5/)
- [ablation-mismatch-6](runs/ablation-mismatch-6/)
- [ablation-mismatch-7](runs/ablation-mismatch-7/)
