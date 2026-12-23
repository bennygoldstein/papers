![A small friendly robot at a little wooden gate at the end of a looping garden path, with footprints circling behind it and a finished answer waiting beyond the gate.](hero.jpg)

Working paper · Language models and efficient inference

# Stop the Second-Guessing

A serving-time close rule that ends reasoning loops in small models, so the model stops second-guessing and answers

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026

## Abstract

Small reasoning models often get stuck after they already have the answer. They write "Wait", "let me double-check" or "Actually", re-do the work, and do it again, until they hit the output limit and never answer at all. This paper reports a close rule that stops this without changing the model. It runs in the serving engine, closes the reasoning when the model is circling, and lets the model write its answer. The answer itself is never watched or cut. **How the rule decides when to close is kept confidential;** this paper reports what it achieves.

On a model of about 9 billion parameters, with 120 grade-school maths problems and three seeds, the rule raised right answers from 69.4% to 93.6% and cut tokens per run from 4,385 to 2,543 (42%). Rows that hit the output limit fell from 107 to 17. Of the paired runs, 89 went from wrong to right and 1 from right to wrong. On code tasks tokens fell by 40%. On long sums the rule raised right answers from 9% to 23%, and on short facts and code from 93.0% to 95.7% with 26% fewer tokens. On a model of about 27 billion parameters it lost no right answer in about 1,250 runs, but it did not help either: that model is rarely stuck. The rule is a repair for small models that get stuck, not a general boost.

**Keywords:** reasoning models, overthinking, reasoning loops, stopping rules, inference efficiency, small language models, repetition, reasoning efficiency, reduce LLM token usage, token cost, faster LLM inference, efficient AI, AI efficiency benchmark

- [1. Introduction](#s1)
- [2. Background](#s2)
- [3. The rule](#s3)
- [4. How it was tested](#s4)
- [5. Results](#s5)
- [6. Related work](#s6)
- [7. Limits](#s7)
- [8. Conclusion](#s8)
- [References](#refs)
- [How to cite](#cite)

**🔒 Parts of this method are kept confidential.** This version reports the problem, the test setup and the results in full. The triggers, thresholds and settings of the rule are not published.

**There's more to this work.** This paper covers the core idea. The full work goes much deeper, with more versions, design details and results, and Benny Goldstein is glad to share it with anyone interested in a licensing agreement. You are welcome to try these ideas for personal, non-commercial use; commercial use needs a license. Contact [b@bennylabs.org](mailto:b@bennylabs.org).

## 1. Introduction

A model that reasons before it answers pays for every token it thinks. Most of that thinking is useful. Some of it is not. A common pattern in small models looks like this: the model works out a result, writes it down, and then writes "Wait, let me double-check", works it out again, gets the same result, and writes "Actually, let me re-check" once more. Each pass costs tokens and brings nothing new. On a bad day the model never stops. It runs into the output limit with its reasoning still open, and the user gets no answer, even though the right answer was written down many times along the way.

![A small robot walking round and round a circular track, leaving footprints and paper slips, while a finished answer card sits unnoticed in the middle of the circle.](fig1.jpg)

**Figure 1.** The loop. The model has stated its result, then walks the same ground again and again. The tokens pile up, the answer card in the middle is never picked up, and the run ends at the output limit.

This is not a rare event on small models. In the tests below, a plain 9B model hit the output limit on 107 rows of the grade-school maths test. On the rows that never hit the limit, the plain model was right 97.9% of the time. The loss comes from the runs that do not close.

The usual cures all have a price. A fixed token budget cuts thinking that was still useful. A repeat penalty, which makes a repeated word less likely, acts on every token, and in code almost every token repeats something that has to repeat: a variable name, a bracket, a keyword. Training the model to think less needs data and a training run.

This paper tests a smaller idea. Do not touch the model, and do not punish repetition in general. Instead, a short rule in the serving engine recognises when the model is circling and closes the reasoning so it can answer. A token budget is kept only as a last backstop.

## 2. Background

### 2.1 Reasoning spans

A reasoning model first writes a span of thinking, which ends with a special end-of-reasoning marker, and then writes its answer. Whoever runs the model can see the span as it is produced, token by token, and can insert the marker early. When the marker is inserted, the model carries on as if it had closed its thinking itself: it writes the answer from the reasoning it already has. The weights are not changed.

## 3. The rule

### 3.1 What it does

The rule runs on the reasoning span, in the serving engine, while the model writes. When it judges that the model is circling instead of making progress, it closes the span by inserting the end-of-reasoning marker, and the model writes its answer from the reasoning it already has. The triggers, thresholds and settings that decide this moment are kept confidential.

### 3.2 What the rule never does

- **It never cuts the answer.** It is armed only while the reasoning span is open, and it is switched off when the model writes its own end-of-reasoning marker. The final answer is neither read nor stopped by the rule.
- **It never changes the model.** No weight changes, and no token before the closing point is changed.
- **It never acts on single tokens.** A repeat penalty reaches into every step of the writing. This rule does nothing until the model circles, and then it acts once.

The rule also keeps a token budget as a backstop. A budget on its own is a blunt tool, because it ends thinking whether or not the thinking was finished. Here it is only the last resort, for the rare run the rule itself does not catch.

### 3.3 Why it suits code

Repeat penalties are known to hurt code, because code legitimately repeats names, brackets and keywords, and a penalty on repeated tokens pushes the model off the correct token. The close rule never touches the choice of the next token. It looks at whole stretches of reasoning, and its only effect is to end the thinking sooner. In the tests below it cut code tokens by about 40% on a 9B model.

## 4. How it was tested

The first test used one reasoning model of about 9 billion parameters at 16-bit precision, served with an open-source serving engine. The output limit was 8,192 tokens, and every arm used three sampling seeds. The test sets were 120 grade-school maths problems (GSM8K [1]) and 48 code tasks. For comparison, the same model with a published weight edit that reduces doubt was run in the same way, and the rule was also run on top of it.

Further tests used the same 9B model on 60 long-arithmetic questions with three seeds, and on 208 short-answer and code tasks with three seeds. A larger model of about 27 billion parameters was tested on grade-school maths, competition maths, long arithmetic, short answers and code, about 1,250 graded runs in all.

"Right" means the final stated answer equals the known answer. A run whose reasoning never closes counts as wrong. "Tokens" is the mean number of tokens generated per run. "Rows at the limit" counts runs that reached the output limit before an answer. Each question was run with and without the rule, so wrong-to-right and right-to-wrong changes can be counted question by question.

## 5. Results

### 5.1 The 9B model on maths and code

**Table 1.** Close rule on a 9B model, 16-bit weights, output limit 8,192 tokens. Maths: 120 GSM8K problems by three seeds (360 runs per arm). Code: 48 tasks.

| Arm | Maths right | Maths tokens per row | Rows at the limit | Code tokens per row |
| --- | --- | --- | --- | --- |
| Plain model | 69.4% | 4,385 | 107 | 1,283 |
| **Plain model with the close rule** | **93.6%** | **2,543** | **17** | **769** |
| Published weight edit | 91.7% | 2,526 | 26 | 969 |
| Weight edit with the close rule | 94.7% | 2,264 | 13 | 770 |

With no change to the model, the rule raised right answers on maths by 24.2 points and cut maths tokens by 42%. Code tokens fell by 40%. Rows that ran to the limit fell from 107 to 17. The rule matched the weight edit on accuracy (93.6% against 91.7%) and used about the same number of maths tokens, while using fewer code tokens (769 against 969). On top of the weight edit it added a further 3 points and fewer tokens, but the two overlap, because both mainly remove the loops.

![A balance scale with a tall stack of paper slips on the plain pan and a much shorter stack on the close-rule pan, with a meter of right answers rising.](fig4.jpg)

**Figure 2.** The 9B result. With the close rule the same model uses far fewer tokens, runs reach their answer instead of the output limit, and the share of right answers rises.

### 5.2 Safe on the paired runs

Across the 396 paired runs (360 maths and 36 code runs that were graded), the rule produced 88 additional correct answers. Counted in the other direction, 89 answers went from wrong to right and 1 from right to wrong. The rule fired on 208 of 504 generated runs (41%).

### 5.3 Where the gain comes from

On the rows where the plain model never hits the limit, every arm in this test scored 97.9%. The whole gain is in the runs that the plain model never closes. The rule does not make a correct run more correct. It closes the runs that would otherwise run out of tokens with the answer already in hand. That is also why the harm is so small: a run that was going to finish by itself is rarely cut, because the rule waits until the model is clearly circling.

### 5.4 Other tasks on the 9B model

**Table 2.** The close rule on other tasks, same 9B model, three seeds.

| Task | Plain | With the close rule | Notes |
| --- | --- | --- | --- |
| 60 long-arithmetic questions | 9.4% right | 22.8% right | 24 additional correct answers, none lost |
| 208 short-answer and code tasks (516 graded runs) | 93.0% right | 95.7% right | Tokens per run across all 624 runs fell by 26.4% |

The long sums are the hardest case for this model: it is wrong in most runs, and most of the failures are runs that never close. Closing helped, but a model at 22.8% is still mostly wrong. The rule rescues the runs that were lost to looping. It cannot rescue runs that were wrong to begin with.

### 5.5 The 27B model

On the model of about 27 billion parameters, across about 1,250 runs of grade-school maths, competition maths, long arithmetic, short answers and code, every graded answer that was correct at baseline remained correct with the rule. It was safe. It did not help. That model is stuck on only about 2% of rows, and on the hardest set a gain was seen but was inside the noise of the test.

![A small robot stuck in a puddle of loops being helped by a gate, while a large robot walks straight to its answer.](fig5.jpg)

**Figure 3.** Who it helps. A small model that gets stuck is rescued by the gate. A larger model that rarely loops walks to its answer and does not need it. The rule did no harm there, and no good either.

## 6. Related work

**Budget forcing.** Muennighoff and colleagues [2] control how long a model thinks by cutting the reasoning at a token budget, or by appending "Wait" to make it think longer. A budget treats every span alike. The close rule takes the opposite side of the same dial: it ends the thinking, but only when the model is going nowhere.

**Repetition penalties.** Repeat penalties and related training methods reduce repeated text by lowering the odds of tokens that have already appeared [3, 4, 5]. They act on every token, so they also act on the tokens that must repeat, which is why they are known to hurt code. The close rule leaves the choice of each token alone, and acts only when the model circles.

**Overthinking.** Chen and colleagues [6] showed that reasoning models spend a large share of their tokens re-checking answers they already have. The close rule is one way of cutting that share without retraining.

**Early exit.** Work on dynamic early exit in reasoning models [7] looks for the point in a chain of thought where the model could already answer, and stops there. The close rule is a plain version of this idea, with a fixed, readable test in place of a learned or probed one. It needs no extra model and no probe.

**Training-based cures.** Reasoning models trained with reinforcement learning on long chains of thought [8] show the loops this paper tries to stop, especially in smaller sizes. Training for shorter thinking is a separate way to attack the same problem, and it needs data and a training run. The close rule can be run on a model that is already trained, and removed by switching it off.

## 7. Limits

- **It only helps small models that get stuck.** On the 9B model the gain comes from the runs that never close. On the 27B model, which is stuck on only about 2% of rows, the rule did no harm but gave no real gain. It is a repair, not a general boost to reasoning, and it does not make a model smarter.
- **Mostly maths.** The main test is grade-school maths. The long-sum, fact and code results are real but smaller sets, and code was 36 graded runs in the paired count. We do not know how the rule behaves on open-ended writing, planning or tool use.
- **Few models.** The tests used one 9B model and one 27B model. We say nothing about other sizes or families.
- **Correct thinking can be cut.** A model may find a real mistake just after the rule has closed its reasoning. In the paired runs this cost 1 right answer against 89 gained, but on other tasks the balance could be worse, and the rule's settings should be re-tested for each kind of task.
- **Seeds and sizes.** Three seeds is enough to see a large effect, not to measure small ones. The test sets are small, and the intervals around the figures are wide on the smaller tasks.
- **Tokens, not time or energy.** We measured tokens. A shorter output does not always mean a proportionally shorter or cheaper batch.
- **Overlap with other fixes.** Weight edits that reduce doubt and a prompt line asking the model not to re-check act on the same loops. Used together they overlap, and the gain of stacking is smaller than the sum.

## 8. Conclusion

Many of the wasted tokens in a small reasoning model come from one habit: doubting a result it already has. A short rule in the serving engine can end that habit at the right moment and let the model write its answer, which the rule never touches.

On a 9B model this took grade-school maths from 69.4% to 93.6% right and cut tokens by 42%, with 1 answer lost for 89 gained, and no change to the model. Because it acts only when the model circles, it does not carry the cost that repeat penalties carry for code. A token budget stays in place only as a backstop.

The rule is a repair for small models that get stuck. It is not a way to make a good model better. If you serve a small reasoning model and see runs that end at the output limit with the answer already written, the rule is cheap to try, and easy to switch off.

## References

1. K. Cobbe et al., "Training Verifiers to Solve Math Word Problems" (GSM8K), arXiv:2110.14168, 2021. [arxiv.org/abs/2110.14168](https://arxiv.org/abs/2110.14168)
2. N. Muennighoff et al., "s1: Simple test-time scaling," arXiv:2501.19393, 2025. [arxiv.org/abs/2501.19393](https://arxiv.org/abs/2501.19393)
3. A. Holtzman et al., "The Curious Case of Neural Text Degeneration," ICLR 2020. [arxiv.org/abs/1904.09751](https://arxiv.org/abs/1904.09751)
4. N. S. Keskar et al., "CTRL: A Conditional Transformer Language Model for Controllable Generation," arXiv:1909.05858, 2019. [arxiv.org/abs/1909.05858](https://arxiv.org/abs/1909.05858)
5. S. Welleck et al., "Neural Text Generation with Unlikelihood Training," ICLR 2020. [arxiv.org/abs/1908.04319](https://arxiv.org/abs/1908.04319)
6. X. Chen et al., "Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs," arXiv:2412.21187, 2024. [arxiv.org/abs/2412.21187](https://arxiv.org/abs/2412.21187)
7. C. Yang et al., "Dynamic Early Exit in Reasoning Models," arXiv:2504.15895, 2025. [arxiv.org/abs/2504.15895](https://arxiv.org/abs/2504.15895)
8. DeepSeek-AI, "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning," arXiv:2501.12948, 2025. [arxiv.org/abs/2501.12948](https://arxiv.org/abs/2501.12948)

## How to cite

B. Goldstein, "Stop the Second-Guessing: A Simple Close Rule That Ends Reasoning Loops in Small Models," Benny Labs Foundation working paper, December 2026.

**Disclosure.** The tests used open models under their publishers' licences, with no affiliation with or support from their publishers. Tests ran on rented cloud hardware paid for by the author.

© 2026 Benny Goldstein. Published by Benny Labs Foundation Inc., a 501(c)(3) nonprofit public charity. · [bennylabs.org](../../)

---

Also on the web: https://bennylabs.org/close-rule/paper/

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein. More: https://bennylabs.org/guides/

Keywords: #ReasoningModels #Overthinking #ReasoningLoops #StoppingRules #InferenceEfficiency #SmallLanguageModels #Repetition #ReasoningEfficiency #TokenReduction #TokenCost #FasterInference #EfficientAI
