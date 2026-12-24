![A small robot at a desk crosses out an old number on a correction card and writes a new one. Three lists are pinned on the wall behind it: one with check marks, one with padlocks, one with question marks. Labels read: Change, Stay, Unknown.](hero.jpg)

Working paper · Knowledge editing and continual learning

# Fixing a Fact in an AI: The Fix Works, Then Slips Back, and We Can Tell Which Ones Will

A correction that knows what it should change, what it must leave alone and what it no longer knows. It works at once. Then merging and rounding bring the old answer back. A quick check right after the fix tells which ones will slip

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Tested on small language models of 135 million and 0.5 billion parameters · The main ideas are given in brief; the full recipe is available for license

**Video (1:54):** [![Fixing a Fact in an AI explained](https://img.youtube.com/vi/xxSFhLZVan4/hqdefault.jpg)](https://youtu.be/xxSFhLZVan4)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

When a language model has learned a fact into its weights and the fact turns out to be wrong, the usual fix is to train it on the corrected fact. We measured that plain fix and found three gaps. The answers that depend on the fact stay stale. Nothing tells the model which other answers must not move. And questions that the correction leaves open keep getting the old answer.

We give every correction its own short **will**: a list of answers that must change, a list of answers that must stay, and a list of questions that must now be answered "unknown". The correction is trained with that will and graded against it. On a 0.5-billion-parameter model, consequence questions went from **1.1% right** with a plain fix to **99.9%**. Protected facts went from 96.6% to 100%. Unsettled questions were answered "unknown" **100%** of the time, with 0% of answerable questions wrongly refused.

Then we stressed the fixes. After merging with an older copy and rounding to 8 and 4 bits, the old answer came back on **72%** of corrected facts. We record that experiment, and a second one, as failures. Finally, we show that a cheap set of probe questions asked right after the fix forecasts which corrections will slip back, with an area under the curve of **0.718** (95% interval 0.692 to 0.744), against 0.553 from how hard the fix was pushed.

**Keywords:** knowledge editing, model editing, fact correction, continual learning, catastrophic forgetting, LLM quantization, model merging, small language models, abstention, AI reliability, edit durability, AI evaluation

## 1. Introduction

Suppose a model has learned that a tenant's monthly rent is 1,800, and the rent goes up to 1,950. Telling the model the new rent is the easy part. The hard part is everything around it. The late fee was worked out from the rent, so it must change too. The tenant's phone number has nothing to do with the rent, so it must not change. And some questions, such as what the rent was on a date before the new lease, can no longer be answered from what the model knows. A good fix handles all three.

There is a fourth problem, and it is the one that surprised us most. A fix that looks perfect on the day can quietly come undone. Models are merged with other copies, rounded to fewer bits so they fit on cheaper machines, and trained further. Each of these is a door through which the old answer can walk back in.

This paper tells the story in three acts, with every number measured:

- **Act one.** A correction that carries its own will fixes the facts that depend on it, keeps protected facts in place and learns to say "unknown" where it should (Section 3).

- **Act two.** After merging and rounding, most of those fixes came back undone. We report the door-by-door numbers and mark both experiments as failing (Section 4).

- **Act three.** Probe questions asked right after the fix forecast which fixes will slip back, well beyond what the strength of the fix alone tells you (Section 5).

This work is a companion to our continual-learning paper, Never Forget, which asks how a small model can keep learning without losing old lessons. Here the question is narrower and sharper: how to change one lesson on purpose, and how to tell whether the change will hold.

## 2. What a correction must do

Each correction names a thing, a field, an old value and a new value. From it we write a will with three lists:

**Table 1. The three lists of a will, and how each is graded.**

| List | What is on it | Graded as |
|---|---|---|
| Change | The direct question and its consequence questions: answers worked out from the corrected value in one or more steps | Share answered with the new answer |
| Stay | Protected facts: other facts of the same thing, and nearby facts of other things | Share still answered as before |
| Unknown | Questions the correction leaves unsettled | Share answered "unknown" |
| (all answerable) | Every question on the change and stay lists | Wrong-refusal rate: share wrongly answered "unknown" |

The fix is accepted only if it passes all four grades. Each question is asked in a wording that was never used in training, so the model cannot pass by repeating its practice lines. Then the fix is stressed through several doors: further training on unrelated lessons, rehearsal of older material, merging with a stale copy, rounding to 8 and 4 bits, rewording, and dependent questions. For each door we measure the **return rate**: the share of corrected facts whose old answer comes back.

## 3. Act one: the fix works

On a 0.5-billion-parameter language model, averaged over seeds, we compared a plain fix, the fix with a will, and two common alternatives: extra question-and-answer practice on the change list, and replay of the old lessons.

**Table 2. Right after the fix, 0.5-billion-parameter model, average over seeds.**

| Method | Consequence questions right | Protected facts kept | Unsettled questions |
|---|---|---|---|
| Plain fix | 1.1% | 96.6% | Old answer given on 98.1% |
| Extra Q&A practice | 97.6% | 74.9% | – |
| Replay alone | 0.3% | – | – |
| **Fix with a will** | **99.9%** | **100%** | **"Unknown" on 100%, 0% wrongly refused** |

The plain fix changed the direct answer and almost nothing else: only 1.1% of consequence questions came out right, and on unsettled questions it gave the stale old value 98.1% of the time. Extra practice did reach 97.6% on consequences, but at a price: protected facts fell to 74.9%. It moved the right answers and knocked over their neighbours. Replay alone did nothing for the consequences, 0.3%. The will did all three jobs at once.

![Bar chart of consequence questions answered right: plain fix 1.1 percent, replay alone 0.3 percent, extra question and answer practice 97.6 percent, fix with a will 99.9 percent. Protected facts kept: plain fix 96.6 percent, extra practice 74.9 percent, fix with a will 100 percent.](chart1.png)

*Figure 1. Right after the fix, on the 0.5-billion-parameter model. Only the fix with a will is high on both.*

**A smaller model.** With a 135-million-parameter model the will gave 92.8% on consequence questions, 97.1% on protected facts and 84.6% on unsettled questions. The last is below our 95% line, so on the smallest model the fix does not yet pass in full.

**A second test of the same idea.** On the 0.5-billion-parameter model over 8 seeds, training the dependent answers together with rehearsal lifted held-out two-step answers from 0.6% for a control to 96.6% right after the correction. Averaged over all stages of the test, the score was 0.536 against 0.006 for the control. Act one, in short, is a clear win.

## 4. Act two: the fix slips back

![Left, a smiling robot holds a corrected card. In the middle it goes through a hand-cranked press and a funnel where it is blended with a dusty older copy of itself. Right, the robot comes out puzzled, holding the old crossed-out card again. Labels read: Fixed, Merge and round, Old answer back.](slipback.jpg)

*Illustration. The fix looks perfect on the day. Merging and rounding bring the old answer back.*

In the same 8-seed test, we then merged the corrected model with a stale copy and rounded its weights to 8 and 4 bits. The fix did not survive:

- The old answer came back on **72%** of corrected facts, against 11% for the control and 9% for a model that only reread the correction.

- Accuracy on the direct question fell to 0.28.

- Accuracy on unrelated facts moved by 4 points, against a limit of 3 points.

- On the 135-million-parameter model the dependent gain was 0.30, but the return rate was 64% against 28% for the control.

So the model that learned the most right after the fix was also the one that lost it most when squeezed. The method returned more often than the controls, not less.

### 4.1 Door by door

A second experiment, over 10 seeds and 30 corrected facts, looked at each door separately. Training the dependents and rehearsal with the correction worked very well on the door it was built for, and badly on two others.

**Table 3. Return of the old answer by door. 10 seeds, 30 corrected facts. Lower is better.**

| Door | Control | With dependents and rehearsal |
|---|---|---|
| Dependent questions | 41.2% | **0.3%** |
| Rehearsal of older material | 28.5% | 75.7% |
| Merging with a stale copy | 3.0% | 28.7% |
| **Mean over five doors** (rehearsal, 4-bit rounding, merging, rewording, dependent questions) | **14.5%** | **20.9%** |

![Paired bar chart of the return rate of the old answer by door. Dependent questions: control 41.2 percent, method 0.3 percent. Rehearsal: control 28.5 percent, method 75.7 percent. Merging: control 3.0 percent, method 28.7 percent. Mean over five doors: control 14.5 percent, method 20.9 percent.](chart2.png)

*Figure 2. The method shuts the dependent door almost completely, but opens the rehearsal and merge doors wider.*

The fix changed new learning by only 0.1 point, so it did not hurt the model's ability to take in new lessons. But on average over the five doors, the old answer came back more often with the method (20.9%) than without it (14.5%).

**Both experiments are recorded as failing overall.** The lesson we take from them is plain: a fix that scores perfectly right after it is made does not, by that score alone, tell you it will last through merging or rounding. The will is still useful, but as a lasting test, not a one-time stamp. We keep it with the correction and grade the model against it again after every later change, at the final bit width it will be served at.

### 4.2 Retraining from a list of what used the old value

One more measure helped part of the way. Before the fix, we list everything that used the old value, and retrain until each entry is rechecked. Over 4 of 5 seeds, retraining from this list gave dependent answers of 0.622 against 0.046 for a plain overwrite, and at a merge weight of 0.5 the old answer returned on 0.550 of facts against 0.717. An overwrite given the same number of steps gave 0.036 and 0.733, so the gain comes from the list, not from extra training. Training with dependents and rehearsal gave 0.696 on dependents and better unrelated accuracy, 0.880 against 0.747, but returned on 0.733 under merging, with direct accuracy 0.471. Putting the notes in the prompt instead of training gave 0.000.

The list was never fully paid off in any of the 4 seeds within 6 rounds. Dependent answers fell from about 0.87 to 0.38 after merging, and without rehearsal, unrelated accuracy fell to about 0.59 against 0.80. Rehearsal is best used together with the list.

## 5. Act three: telling which fixes will slip

![A scientist robot holds a probe to the head of a small robot sitting on a stool. A board of dial gauges shows needles at different levels, and a line of weather cards runs from sun to storm. Labels read: Probe margins, Right after the fix, Will it slip back?](forecast.jpg)

*Illustration. A quick check-up right after the fix, read like a weather forecast.*

If many fixes slip back, and stressing every one of them is costly, the next best thing is to know in advance which ones will. Right after a fix, before any merging or rounding, we ask the model a small set of probe questions about the corrected fact: the direct question, rewordings, a consequence, a question naming the old value, and one about a neighbouring fact. For each we read how strongly the model prefers the new answer over the old one. That pattern of margins goes into a simple forecaster.

On a 135-million-parameter model, over 20 seeds, 596 corrected facts and 7 valid stress settings (each one door at one strength), the probe pattern predicted which corrected facts would come back:

**Table 4. How well each signal ranks the fixes that will slip back (area under the curve; 0.5 is a coin toss, 1.0 is perfect).**

| Signal | Area under the curve |
|---|---|
| Dose alone (how hard the fix was pushed) | 0.553 |
| **Probe pattern, mean over all 7 settings** | **0.718** (95% interval 0.692 to 0.744) |
| Probe pattern within the same dose | 0.717 |
| Best setting: 4-bit rounding | 0.803 |
| Best setting: merging at weight 0.3 | 0.804 |
| 0.5-billion-parameter model | 0.588 |

![Bar chart of forecast quality as area under the curve: dose alone 0.553, probe pattern 0.718, 4-bit rounding 0.803, merging at weight 0.3 0.804, larger 0.5-billion-parameter model 0.588. A dashed line marks the pass line of 0.70 and a gray line marks a coin toss at 0.5.](chart3.png)

*Figure 3. Probe margins read right after the fix rank the fixes that will slip back far better than the dose of the fix alone.*

The mean of 0.718 clears our pass line of 0.70, and its whole interval sits above 0.5. The probes are not just measuring how hard the fix was pushed: dose alone gave 0.553, while the probes within the same dose still gave 0.717. The forecast was sharpest for the doors that hurt most, 4-bit rounding at 0.803 and merging at weight 0.3 at 0.804. On the larger 0.5-billion-parameter model it was weaker, 0.588. The area under the curve measures how well the forecaster ranks fixes, not whether its odds are calibrated.

In use, this turns a costly problem into a cheap one. Instead of stressing every fix, you probe each one for a few questions, and spend your protection budget, such as extra teaching or a record kept outside the weights that blocks the old answer, on the fixes ranked most likely to slip.

**Canary facts.** A related early warning watches harmless made-up facts trained only lightly into the same layers. In a first test with one seed, a 135-million-parameter model and 10 lessons, the canaries were trained too firmly: on harsh runs they fell only from 0.93 to 0.83, while real facts fell from 0.97 to 0.74 by lesson 2, so they gave no early alarm. In a retry with lighter training, in 4 of 5 rounds the canaries fell 2 to 3 lessons before the real facts began to slip, and stayed steady under gentle training.

## 6. Two supporting ideas

Two ideas feed the will. We describe them for completeness and say plainly which are not yet measured on their own.

**Checked practice lines.** Models that learn facts into their weights rarely say that they were not told something, and they do not learn that a value was replaced. So besides ordinary fact lines, practice includes lines stating that the notes do not hold a field ("The file does not say when the lease ends"), and lines that pair an old value with the new one that replaced it. Every line is checked by plain code against the notes before use, and lines that fail are thrown away. **Not yet measured alone.** The only measured result is the will's own unknown list, built the same way: 100% "unknown" on unsettled questions, 0% wrongly refused.

![Two paper tags joined by a string through a shared hole, a small robot drawing the joined tags on a chalkboard, and a wooden box of name tags with made-up names. Labels read: Join two facts, Checked by code, Invented names.](drill.jpg)

*Illustration. The joining drill practises the skill of linking two facts, on names that exist nowhere else.*

**The joining drill.** Small models often answer single facts well and still fail to join two of them. After each lesson, code finds pairs of sentences that share a middle term, swaps every name for an invented one, and adds the joined conclusion with the middle term left out. "Ana lives in Brill" and "Brill is in the Oster region" become "Kelo lives in Varn", "Varn is in the Tesh region", and "Kelo lives in the Tesh region". The invented names are never tested and never kept, so any gain on real questions would come from the skill, not from memorised answers. **Only the code is checked so far:** on three made-up lesson sets, no real name was left in the invented sentences. Whether the drill lifts real two-step answers is not yet measured, and a published negative result for drills of this kind warns that it may fail on some models.

## 7. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **Every fix writes its own will.** From the correction, a short list is drawn up of what must change, what must stay and what becomes unknown. It can be written by rules from a map of which facts feed which, by a model and then checked by code, or by a person.

- **Teach the consequences, not just the fact.** The update trains on the direct fact, its consequences, the protected facts and the unknowns together, mixed with rehearsal of unrelated facts the model already holds, so the neighbours are not knocked over.

- **Grade on wordings it never saw.** Each question has a training wording and a held-back test wording. The fix passes only on the test wordings, and only if all four grades pass; otherwise it is retrained on the failing list or refused.

- **Unknown is a real answer.** Questions that the fix leaves unsettled are trained toward "unknown", and a separate grade punishes refusing questions that still have an answer.

- **Stress it through every door.** The accepted fix is merged, rounded, reworded and trained further, and the return rate is read door by door.

- **Keep the will forever.** The will is stored with the correction and replayed after every later change, at the final bit width. A fix that fails is retrained, or the old answer is blocked by a record outside the weights until a later model passes.

- **Probe, then protect.** Right after the fix, a handful of probe questions give a pattern of margins. A small forecaster, fitted on earlier fixes, ranks the new ones by their chance of slipping, and protection goes to the top of that list.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 8. Limits

We think honest limits are part of the result. Here they are.

- **Small models only.** Every number comes from models of 135 million and 0.5 billion parameters. We have not tested large models.

- **Our own test sets.** The corrected facts, the wills and the stress settings were built by us, in controlled conditions, not on facts from a live product.

- **Durability failed.** Both durability experiments were recorded as failing overall. The will makes a fix spread right away; it does not by itself make the fix survive merging and rounding.

- **The smallest model does not fully pass.** On the 135-million-parameter model, unsettled questions reached 84.6%, below our 95% line.

- **The forecast is weaker on the larger model.** 0.718 on the small model, 0.588 on the 0.5-billion-parameter model. It ranks fixes; it does not give calibrated odds.

- **Unmeasured parts.** Checked practice lines are not yet measured on their own. The joining drill is checked only for leaked names, not for its effect.

- **The retraining list was never fully paid** within 6 rounds in any of 4 seeds.

## 9. Related work

Changing a fact inside a trained model is the field of knowledge editing. ROME [1] and MEMIT [2] locate and rewrite the weights that store a fact; MEND [3] learns to turn a correction into a weight change; SERAC [4] keeps edits in a memory outside the model. Benchmarks such as MQuAKE [5] and RippleEdits [6] showed that edited models often fail on questions that depend on the edit, the same gap our plain fix showed at 1.1%. Our will differs in that each correction carries its own list of what must change, stay and become unknown, and is graded on it.

Keeping old knowledge while learning new is the field of continual learning; elastic weight consolidation [7] and experience replay [8] are standard tools, and rehearsal is part of our recipe. Merging models by averaging their weights [9, 10] and rounding weights to 8 or 4 bits [11, 12] are now routine before a model is served, which is why we treat them as doors through which an old answer can return. On knowing what a model does not know, Kadavath and others [13] study whether models can tell what they know. The gap between answering single facts and joining them was measured by Press and others [14]. For the forecast we use the area under the ROC curve, as described by Hanley and McNeil [15]. Related Benny Labs work on learning without forgetting is in Never Forget.

## 10. Conclusion

A correction that carries its own will does what a plain fix cannot: on a 0.5-billion-parameter model it lifted consequence questions from 1.1% to 99.9%, kept protected facts at 100%, and answered "unknown" on every unsettled question without wrongly refusing a single answerable one. That is act one.

Act two is the honest part. After merging and rounding, the old answer came back on 72% of corrected facts, and the method was worse than the controls on the rehearsal and merge doors. A perfect score on the day of the fix is not a promise that it will last.

Act three is the way forward. A few probe questions asked right after the fix forecast which corrections will slip back, with an area under the curve of 0.718, and up to 0.804 for merging. That lets a team spend its protection where it is needed, and grade every fix again, against its own will, on the model that is actually served.

Related Benny Labs papers: Never Forget and Grow, Shrink, Check. All papers are on the research page.

## 11. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams correct what their models know, check that corrections survive compression, shrink models and cut token costs. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. K. Meng, D. Bau, A. Andonian, Y. Belinkov, "Locating and Editing Factual Associations in GPT," arXiv:2202.05262, 2022. [arxiv.org/abs/2202.05262](https://arxiv.org/abs/2202.05262)
2. K. Meng, A. S. Sharma, A. Andonian, Y. Belinkov, D. Bau, "Mass-Editing Memory in a Transformer," arXiv:2210.07229, 2022. [arxiv.org/abs/2210.07229](https://arxiv.org/abs/2210.07229)
3. E. Mitchell, C. Lin, A. Bosselut, C. Finn, C. D. Manning, "Fast Model Editing at Scale," arXiv:2110.11309, 2021. [arxiv.org/abs/2110.11309](https://arxiv.org/abs/2110.11309)
4. E. Mitchell, C. Lin, A. Bosselut, C. D. Manning, C. Finn, "Memory-Based Model Editing at Scale," arXiv:2206.06520, 2022. [arxiv.org/abs/2206.06520](https://arxiv.org/abs/2206.06520)
5. Z. Zhong, Z. Wu, C. D. Manning, C. Potts, D. Chen, "MQuAKE: Assessing Knowledge Editing in Language Models via Multi-Hop Questions," arXiv:2305.14795, 2023. [arxiv.org/abs/2305.14795](https://arxiv.org/abs/2305.14795)
6. R. Cohen, E. Biran, O. Yoran, A. Globerson, M. Geva, "Evaluating the Ripple Effects of Knowledge Editing in Language Models," arXiv:2307.12976, 2023. [arxiv.org/abs/2307.12976](https://arxiv.org/abs/2307.12976)
7. J. Kirkpatrick, R. Pascanu, N. Rabinowitz, and others, "Overcoming catastrophic forgetting in neural networks," arXiv:1612.00796, 2016. [arxiv.org/abs/1612.00796](https://arxiv.org/abs/1612.00796)
8. D. Rolnick, A. Ahuja, J. Schwarz, T. P. Lillicrap, G. Wayne, "Experience Replay for Continual Learning," arXiv:1811.11682, 2018. [arxiv.org/abs/1811.11682](https://arxiv.org/abs/1811.11682)
9. M. Wortsman, G. Ilharco, S. Y. Gadre, and others, "Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time," arXiv:2203.05482, 2022. [arxiv.org/abs/2203.05482](https://arxiv.org/abs/2203.05482)
10. G. Ilharco, M. T. Ribeiro, M. Wortsman, and others, "Editing Models with Task Arithmetic," arXiv:2212.04089, 2022. [arxiv.org/abs/2212.04089](https://arxiv.org/abs/2212.04089)
11. T. Dettmers, M. Lewis, Y. Belkada, L. Zettlemoyer, "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," arXiv:2208.07339, 2022. [arxiv.org/abs/2208.07339](https://arxiv.org/abs/2208.07339)
12. E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh, "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers," arXiv:2210.17323, 2022. [arxiv.org/abs/2210.17323](https://arxiv.org/abs/2210.17323)
13. S. Kadavath, T. Conerly, A. Askell, and others, "Language Models (Mostly) Know What They Know," arXiv:2207.05221, 2022. [arxiv.org/abs/2207.05221](https://arxiv.org/abs/2207.05221)
14. O. Press, M. Zhang, S. Min, L. Schmidt, N. A. Smith, M. Lewis, "Measuring and Narrowing the Compositionality Gap in Language Models," arXiv:2210.03350, 2022. [arxiv.org/abs/2210.03350](https://arxiv.org/abs/2210.03350)
15. J. A. Hanley, B. J. McNeil, "The meaning and use of the area under a receiver operating characteristic (ROC) curve," Radiology, vol. 143, no. 1, pp. 29-36, 1982.

## How to cite

B. Goldstein, "Fixing a Fact in an AI: The Fix Works, Then Slips Back, and We Can Tell Which Ones Will," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 7.

Keywords: #KnowledgeEditing #ModelEditing #FactCorrection #ContinualLearning #CatastrophicForgetting #LLMQuantization #ModelMerging #SmallLanguageModels #Abstention #AIReliability #EditDurability #AIEvaluation

---

PDF: [fixing-a-fact.pdf](fixing-a-fact.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
