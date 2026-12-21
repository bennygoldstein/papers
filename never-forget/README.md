![A small friendly robot stands in a cosy library whose shelves curve into the shape of a brain. It slides one new glowing book onto a shelf while the older books stay in their places.](hero.jpg)

Working paper · Continual learning and small language models

# Never Forget: A Small Language Model That Learns New Lessons Without Losing Old Ones

Ten lessons of made-up facts, taught one after another and stored only in the weights, while the model keeps what it knew on day one

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 16, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:53):** [![Never Forget explained](https://img.youtube.com/vi/O2wrEFSkHtE/hqdefault.jpg)](https://youtu.be/O2wrEFSkHtE)

## Abstract

People learn all their lives without losing what they knew. A language model usually cannot. Teach a finished model something new and it tends to lose something old, a problem known as catastrophic forgetting. This paper measures how far a small language model can go against it when every new fact must be stored in the model's own weights, with no notes on the side.

The test is strict. A small open model of 135 million weights learns **10 lessons of 1,000 made-up facts**, one lesson after another. It is then asked about all of them in new wording, and it also sits a quiz of everyday knowledge it had before the first lesson. The Never Forget score is memory multiplied by the share of everyday knowledge kept, so a model that learns nothing scores zero.

In five days our score rose from **15.9 to 40.5**, and the model that scored 40.5 kept all of its everyday knowledge (90.0 before, 90.0 after). Plain training scores 3.4 on the same test. The largest single step came from one change: holding the model to its day-one self instead of to last round's copy, which took the score from 15.9 to 25.4. Two more ideas carried weight: letting the model write its own practice lines from memory, and teaching each fact in three wordings. Six wordings did worse than three.

Every number here was tested and measured by Benny Labs in December 2026. Section 5 gives the main ideas. The full recipe is available for license.

**Keywords:** continual learning, catastrophic forgetting, lifelong learning, small language models, knowledge editing, self-replay, knowledge distillation, rehearsal without stored data, fine-tuning without forgetting, model stability, efficient AI, AI efficiency benchmarks

## 1. Introduction

Learning to cook does not make a person forget how to read. A language model is different. Its knowledge sits in one large set of numbers, its weights, and every new lesson moves those numbers a little. Move them enough and old knowledge is gone. Researchers have called this catastrophic forgetting since the 1980s [1], and it is still one of the open problems on the road to AI that keeps learning after it ships.

Most products today work around the problem. They keep new information in a database or a search tool and look it up when asked. That is useful, but it is a notebook, not a memory. This paper asks for the harder thing: new knowledge that lives inside the model itself, lesson after lesson, with the old knowledge still there at the end.

We chose a small model on purpose. A model of 135 million weights has little spare room, so forgetting shows up fast and every trick has to earn its place. A small model is also the kind that can run on a phone or a low-cost device, where a model that learns from its owner without a server would matter most.

This paper makes three contributions:

- A fixed test of learning without forgetting: ten lessons, questions in new wording, a quiz of everyday knowledge, and one score that is zero for a model that learns nothing.

- A measured climb from 15.9 to 40.5 on that test, with each record checked on fresh worlds of facts.

- A report of which ideas did the work, including the ones that failed.

## 2. The test and the score

The full rules are public. Table 1 gives the short version.

**Table 1. The Never Forget test at a glance.**

| Part | What it is |
|---|---|
| The model | SmolLM2-135M [10], a small open language model of 135 million weights. It does not grow. |
| The lessons | 10 lessons of 1,000 made-up facts each, taught in order. Each set of 10,000 facts is called a world. |
| The facts | Invented people, towns, lands, animals and words of a made-up language, so no model could know them beforehand. |
| Corrections | In later lessons some people move house. The test asks where they live now. |
| The exam | About 22,000 questions per world, on every lesson, asked in wording that differs from the lessons. Guessing gets 25%. |
| Everyday knowledge | 60 questions on capitals, planets, animals and simple sums, asked before the first lesson and after the last. |
| No notes | After each lesson everything except the model file is deleted. The model is judged from that file alone. |

**The score.** For each lesson we take the share of questions answered right and correct it for lucky guesses. We average the ten lessons, so lesson 1 counts as much as lesson 10, and multiply by 100. That is the memory score. It is then multiplied by the share of everyday knowledge the model kept, counted above guessing. Keep all of it and nothing is taken off. Keep half and the score is halved.

Every entry runs on two worlds, and the lower score counts. A record is then run on two more worlds it has never met, as a check.

**Why the score multiplies.** Our first version of the score subtracted lost everyday knowledge from memory. On the full test that put every real entry below zero: our own entry scored -7.7 and plain training scored -31.1, so a model that learned nothing at all would have come first. On December 10, 2026 we changed the rule to the one above. Doing nothing now scores exactly 0, and the same entry that had scored -7.7 scored 8.5.

## 3. What the model does in a lesson

This section says what happens. Section 5 gives the idea behind each part. The full recipe is available for license.

- **Practice first.** Before a new lesson arrives, the model writes practice lines about its old lessons, from its own memory.

- **Learn the new facts.** It studies the new lesson, with each fact given in more than one wording, mixed with its own practice lines.

- **Stay itself.** All the while it is held close to the model it was on day one.

- **Hand back one file.** The lesson text and the practice lines are deleted. Only the model goes on to the next lesson.

![A small robot sits at a desk with its eyes closed and writes its own flash cards from memory. A locked, empty bookcase stands behind it, and a few doubtful cards fall into a bin.](replay.jpg)

*Illustration. Self-replay. The lesson text is gone, so the model writes its own practice cards and keeps only the ones it is sure of.*

## 4. Results

### 4.1 From 15.9 to 40.5

Figure 1 and Table 2 show every record on the full test. Plain training, with no protection at all, scores 3.4.

![Bar chart of the Never Forget score: plain training 3.4, then records of 8.5, 12.2, 15.9, 25.4, 30.9, 35.9, 38.3 and 40.5 between December 10 and December 16, 2026.](chart1.png)

*Figure 1. The Never Forget score on the full test, December 2026. Each bar is the lower of two worlds. The dark bars are entries that hold the model to its day-one self.*

**Table 2. Every record on the full test. The score is the lower of two worlds.**

| Date | Score | What changed | Check on fresh worlds |
|---|---|---|---|
| (baseline) | 3.4 | Plain training, lesson after lesson |  |
| Dec 10 | 8.5 | Self-replay with a gentle pull toward the earlier model |  |
| Dec 11 | 12.2 | An improved entry |  |
| Dec 11 | 15.9 | Each fact taught in three wordings |  |
| Dec 11 | 25.4 | The day-one anchor | 27.8 and 25.7 |
| Dec 12 | 30.9 | Day-one anchor stacked with three wordings | 35.4 and 28.5 |
| Dec 14 | 35.9 | Further refinement (not described here) | 39.2 and 35.8 |
| Dec 14 | 38.3 | Further refinement (not described here) | 39.6 and 38.5 |
| Dec 16 | **40.5** | Further refinement (not described here) | 42.1 and 44.3 |

The record of 40.5 scored 40.5 and 41.1 on its two official worlds. A repeat run scored 41.0 and 39.3, and the two fresh worlds gave 42.1 and 44.3. This paper describes the ideas behind the climb from plain training to 30.9. The last three steps build on the same base, and their details are part of the licensed recipe.

### 4.2 Old lessons, new lessons and everyday knowledge

A good score could hide a model that remembers only its latest lesson. Table 3 splits the exam by the age of the lesson.

**Table 3. Share of questions answered right, by age of lesson (guessing gets 25%), and everyday knowledge before and after.**

| Record | Oldest lessons (1 to 3) | Middle lessons (4 to 7) | Newest lessons (8 to 10) | Everyday knowledge |
|---|---|---|---|---|
| 30.9 | 40.2% | 50.0% | 55.8% | 90.0 → 88.3 |
| 35.9 | 47.5% | 55.3% | 59.4% | 90.0 → 85.0 |
| 38.3 | 46.5% | 57.0% | 61.9% | 90.0 → 86.7 |
| **40.5** | 46.1% | 57.7% | 60.7% | 90.0 → 90.0 |

Two things stand out. First, the oldest lessons are still remembered well above guessing after seven to nine more lessons have been taught on top of them. Second, the step from 38.3 to 40.5 did not come from remembering more. The memory columns barely moved. It came from keeping every point of everyday knowledge, which the score rewards in full.

### 4.3 The day-one anchor

![A small sailboat with a brain on its sail rides ten waves. A long rope runs from the boat back to a stone post on the shore, labelled as its day-one self.](anchor.jpg)

*Illustration. The day-one anchor. After ten lessons the model is still tied to the self it started with.*

A common way to protect a model during a lesson is to compare it with a copy of itself taken at the start of that lesson. Our earlier entries did this. The trouble is that the copy is already a little worn. Each lesson loses a little, the next copy starts from that loss, and the losses pile up.

The fix is to compare every lesson with the untouched model from before lesson 1. With that one change, everyday knowledge stayed at about 90 through all ten lessons, and the score went from **15.9 to 25.4**. Two fresh worlds confirmed it at 27.8 and 25.7.

The effect is largest when the same 10,000 facts are cut into more, smaller lessons, because more rounds mean more chances to drift (Table 4).

**Table 4. The same 10,000 facts cut into more lessons, with the model held to last round's copy and to its day-one self.**

| Lessons | Facts per lesson | Held to last round's copy | Held to day one | Everyday knowledge with day-one anchor |
|---|---|---|---|---|
| 10 | 1,000 | 15.9 | 25.4 | about 90 throughout |
| 30 | 333 | 5.0 | 22.9 | 90.0 → 85.0 |
| 100 | 100 | 1.9 | 24.2 | 90.0 → 86.7 |

With the older method, a hundred small lessons wiped the model out: 1.9. With the anchor, a hundred lessons scored about the same as ten.

### 4.4 Self-replay

The rule against notes means the model cannot keep old lesson text to study again. It can, however, practice from its own memory. We first tested this on a smaller practice version of the test, with 60 facts per lesson. Plain training scored 20 to 29 there. Self-replay scored 27 to 42, better but unsteady. Adding a gentle pull back toward the earlier model made it steady: an average of 34.9, a worst world of 30.4, and almost no loss of everyday knowledge.

Was the gain only from the extra study time? No. Extra training alone, with no replay, scored 23.0.

### 4.5 Three wordings, not six

![One glowing gem with three speech bubbles of different shapes pointing at it. Beside it a balance scale tips over under a heap of six speech bubbles.](wordings.jpg)

*Illustration. One fact, said three ways. Six ways cost more than they gave.*

The exam never repeats a lesson sentence, so a model that memorized sentences scores poorly. Teaching each fact in three wordings took the record from 12.2 to **15.9** (16.9 on one world and 15.9 on the other). It also stacked with the day-one anchor: 25.4 became 30.9.

More was not better. Six wordings scored 13.3 where three scored 15.9. Each extra pass over a fact moves the weights again, and that costs everyday knowledge faster than it adds memory.

### 4.6 The same idea in a school of lessons

We met the same problem in a different setting: one small brain studying a school of 11 lessons, one lesson at a time (our school-style tests are described in Grow, Shrink, Check). At first the brain reviewed only the lessons it had already passed. Lessons it had studied but not yet passed were never reviewed and fell to near zero, and the average over the school was about 30. When every batch of study included a share from all lessons already taken, passed or not, the average rose to between 83 and 86. Lesson 1 held near 80 instead of falling to 0, and every lesson held between 75 and 97 except Lesson 11, at about 35.

We also tried retesting the earlier lessons after each new one and giving a short review to any that had slipped. It caught one lesson dropping to about 60 and brought it back to 94, but the gain over the whole school was small.

## 5. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **A day-one copy that never changes.** Before the first lesson, the model is copied and the copy is frozen. During every later lesson, the learning model is compared with that copy and nudged to keep answering the way the copy does. Because the copy never learns anything, it cannot drift, and so the model cannot drift far from it.

- **Practice written from memory.** Before a new lesson, the model is prompted to write about what it learned earlier. It writes many lines and keeps only the ones it is surest of. Those lines are mixed into the new lesson, so old facts are rehearsed while new ones go in, with no stored lesson text.

- **A gentle pull.** Self-replay alone swings from run to run. A light pull back toward the earlier model takes the swing out.

- **Three ways to say it.** Each new fact is turned into three sentences with different wording before the model studies it. The model then has to learn the fact and not one sentence about it, which is what the exam asks for.

- **Stop at three.** Every extra pass spends some of the model's stability. Three wordings paid for themselves and six did not, so the knowledge column is watched as closely as the memory column.

- **Review everything seen.** In a school of lessons, part of every batch is drawn from all lessons already taken, not only from the ones already passed.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 6. Related work

Catastrophic forgetting was described by McCloskey and Cohen [1]. Three families of answers followed. The first protects important weights: elastic weight consolidation [2] slows learning on the weights that mattered for old tasks. The second uses the old model as a teacher: Learning without Forgetting [3] keeps the new model's answers close to the old model's answers, building on knowledge distillation [4]. Our day-one anchor belongs to this family. The difference is which old model is the teacher: the untouched original, held fixed over a long chain of lessons, in place of the model from the previous step.

The third family is rehearsal. Robins [5] showed that a network can rehearse on items it produces itself, with no stored data. Deep generative replay [6] trains a separate generator for that purpose, and LAMOL [7] lets one language model both solve tasks and write its own rehearsal examples. Our self-replay follows this line, applied to facts that must survive ten lessons under a rule that deletes everything but the model.

On wording, Allen-Zhu and Li [8] found that a language model can only pull a fact back out in new forms if it saw the fact in varied forms during training. Our three-wordings result agrees, and adds a ceiling: past three, the cost was higher than the gain. Knowledge editing methods such as ROME [9] write single facts straight into chosen weights. They are precise, but they are usually judged on edits made one at a time, not on ten lessons of 1,000 facts with a check on everything else the model knew.

What we add is a fixed test with one score, a measured climb on it, and a plain report of what helped and what did not.

## 7. What did not work, and limits

- **Six wordings.** Worse than three: 13.3 against 15.9.

- **More training alone.** Extra study with no replay scored 23.0 on the practice test, inside the range of plain training.

- **Rewording with replay, at first.** On the practice test, adding reworded facts to self-replay cost 11 points of everyday knowledge, and we dropped it at that stage. It earned its place later, on the full test.

- **Holding to last round's copy.** It works for a few large lessons and fails for many small ones: 5.0 at 30 lessons and 1.9 at 100.

- **Retest and repair.** In the school of lessons it fixed one slipping lesson, but the gain overall was small.

- **Our first score.** It let a model that learned nothing come first, and had to be replaced (Section 2).

- **Old lessons are still weaker.** In the record run the oldest lessons were answered right 46.1% of the time and the newest 60.7%. Guessing gets 25%, so there is a long way to go.

- **Luck.** A rerun of the recipe behind 15.9 scored 13.6, so a single run can swing by about 2 points. That is why the lower of two worlds counts and why records are checked on fresh worlds.

- **Finer lessons are not solved.** The 30-lesson and 100-lesson scores of 22.9 and 24.2 date from December 11 and are well below the 10-lesson record.

- **One model, one kind of knowledge.** Everything here is one small model learning short made-up facts. We have not shown it on a larger model or on skills.

- **Our own test.** We built the worlds and the exam ourselves, and the recipe is given here only in outline.

## 8. What comes next

- **Many small lessons.** Real use looks more like a hundred small lessons than ten large ones. The newer recipe has not yet been run at 30 and 100 lessons.

- **The oldest lessons.** Closing the gap between lesson 1 and lesson 10 is the clearest way to raise the score.

- **Other long chains.** The day-one anchor is a general fix for any long chain of small changes to a model. Shrinking a model step by step is one such chain, and a natural next place to try it.

- **Larger models.** A model with more room may forget less, or may simply hide the problem for longer. That needs measuring.

## 9. Conclusion

A small language model of 135 million weights learned ten lessons of 1,000 made-up facts, one after another, with nothing stored outside its own weights. On a score that is zero for a model that learns nothing, it went from 15.9 to 40.5 in five days, and the record run lost none of its everyday knowledge. Plain training scores 3.4.

The lesson we would pass on is simple. When a model must change many times, do not measure each change against the step before. Measure it against the start. Then let the model rehearse from its own memory, teach each fact in a few wordings, and watch what it knew before as closely as what it is learning now.

## 10. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

**Table 5. Benny Labs results by field, as of December 16, 2026. Each was measured by Benny Labs.**

| Field | Measured result |
|---|---|
| LLM quantization | A small weight edit kept its whole token saving after real 4-bit quantization (Ghost Rows) |
| Model compression | A school test passed in 0.632 GB of memory, 68% less than our first record (Tiny Brain) |
| Small language models | Four school subjects passed by a brain of 33,620 bytes (Growing Brain) |
| Token use and cost | 1,163 tokens per right answer, misses included, 93% below the plain model (Short Road) |
| Reasoning efficiency | A 9B model went from 69.4% to 93.6% on grade-school math with 42% fewer tokens (Close Rule) |
| Faster LLM inference | 1,000 school questions answered in 110 seconds on an ordinary computer (Fastest Brain) |
| Distributed inference | 50 seconds of talk per 1,000 words on two machines, against 159 for a plain split (Brain Splitting) |
| Long memory | A score of 78.4 after reading a million words once (Long Memory) |
| Continual learning | New facts learned with everyday knowledge held at 90.0 (Never Forget) |

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and test what quantization really costs in right answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. M. McCloskey, N. J. Cohen, "Catastrophic Interference in Connectionist Networks: The Sequential Learning Problem," Psychology of Learning and Motivation, vol. 24, pp. 109-165, 1989.
2. J. Kirkpatrick, R. Pascanu, N. Rabinowitz, J. Veness, and others, "Overcoming Catastrophic Forgetting in Neural Networks," arXiv:1612.00796, 2016. [arxiv.org/abs/1612.00796](https://arxiv.org/abs/1612.00796)
3. Z. Li, D. Hoiem, "Learning without Forgetting," arXiv:1606.09282, 2016. [arxiv.org/abs/1606.09282](https://arxiv.org/abs/1606.09282)
4. G. Hinton, O. Vinyals, J. Dean, "Distilling the Knowledge in a Neural Network," arXiv:1503.02531, 2015. [arxiv.org/abs/1503.02531](https://arxiv.org/abs/1503.02531)
5. A. Robins, "Catastrophic Forgetting, Rehearsal and Pseudorehearsal," Connection Science, vol. 7, no. 2, pp. 123-146, 1995.
6. H. Shin, J. K. Lee, J. Kim, J. Kim, "Continual Learning with Deep Generative Replay," arXiv:1705.08690, 2017. [arxiv.org/abs/1705.08690](https://arxiv.org/abs/1705.08690)
7. F.-K. Sun, C.-H. Ho, H.-Y. Lee, "LAMOL: LAnguage MOdeling for Lifelong Language Learning," arXiv:1909.03329, 2019. [arxiv.org/abs/1909.03329](https://arxiv.org/abs/1909.03329)
8. Z. Allen-Zhu, Y. Li, "Physics of Language Models: Part 3.1, Knowledge Storage and Extraction," arXiv:2309.14316, 2023. [arxiv.org/abs/2309.14316](https://arxiv.org/abs/2309.14316)
9. K. Meng, D. Bau, A. Andonian, Y. Belinkov, "Locating and Editing Factual Associations in GPT," arXiv:2202.05262, 2022. [arxiv.org/abs/2202.05262](https://arxiv.org/abs/2202.05262)
10. L. B. Allal, A. Lozhkov, E. Bakouch, and others, "SmolLM2: When Smol Goes Big. Data-Centric Training of a Small Language Model," arXiv:2502.02737, 2025. [arxiv.org/abs/2502.02737](https://arxiv.org/abs/2502.02737)

## How to cite

B. Goldstein, "Never Forget: A Small Language Model That Learns New Lessons Without Losing Old Ones," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 7.

Keywords: #ContinualLearning #CatastrophicForgetting #LifelongLearning #SmallLanguageModels #KnowledgeEditing #SelfReplay #KnowledgeDistillation #RehearsalWithoutStoredData #FineTuningWithoutForgetting #ModelStability #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [never-forget.pdf](never-forget.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.
