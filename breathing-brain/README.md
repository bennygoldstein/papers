![A small glowing brain in a glass chest, drawn twice: breathing in, larger with many lit cells, and breathing out, smaller and tidy](hero.jpg)

Working paper · Continual learning and model compression

# Breathing Brain: One Model That Grows and Shrinks Through Every Lesson

Eleven measured AI efficiency records, rolled into one small model that is born compressed, grows only where it is stuck, shrinks after every lesson, and keeps a change only if nothing it learned before is lost

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 10 to 16, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:57):** [![Breathing Brain explained](https://img.youtube.com/vi/OP9j8b_UdzE/hqdefault.jpg)](https://youtu.be/OP9j8b_UdzE)

## Abstract

Most AI models are trained once at a fixed size and compressed once at the end. Breathing Brain is a design for a model that never holds more than its lessons need. It is born already compressed, with every weight stored as a short code into a small shared table of values and most of its units asleep. When learning stalls it breathes in: it wakes the units its own mistakes point to, or adds precision to the weights whose rounding holds it back. At the end of every lesson it breathes out: it puts unused units back to sleep, lowers precision, heals itself by copying its own answers from just before the breath, and keeps the breath only if every lesson learned so far still passes. Otherwise it restores the saved copy.

The design gathers the winning methods of eleven public Benny Labs challenges into one model: smaller files (Growing Brain, 33,620 bytes; Tiny Brain, 0.632 GB peak memory), faster answers (Fastest Brain, 110 s per 1,000 questions), less talk between machines (Brain Splitting, 50.1 s of line time per 1,000 words on two machines), memory that lasts (Never Forget 40.5, Long Memory 78.4) and faster learning (Fast Learner, Good Teacher, Self-Teacher, Learn from Hurt, Short Road). Inside the breathing design itself, folding alike units before cutting brought a passing brain from 46,576 to 32,020 bytes, a narrow internal channel cut the data passed between layer groups from 128 to 42 bytes per letter, and a 3-bit shadow copy of missing layers kept a 32B model at its intact score. We also report what did not work: no growth move raised the ceiling of a stuck brain, and small brains that never grew matched a growing one in a fair-looking race. Breathing is therefore a working design with strong parts and an unproven whole.

Every number here was tested and measured by Benny Labs in December 2026. The methods are described in brief; the full recipe is available for license.

**Keywords:** continual learning, model compression, LLM quantization, growing neural networks, small language models, catastrophic forgetting, distributed LLM inference, fault-tolerant AI, mixed-precision quantization, neural network pruning, efficient AI, AI efficiency benchmarks

> **Companion papers.** This paper builds on three earlier Benny Labs papers and links to them instead of repeating them: Brain Splitting (one model split across machines over a slow line), One Brain, Many Machines (a split model that keeps answering when machines are lost) and Grow, Shrink, Check (a 33 KB brain that passes hidden exams).

## 1. Introduction

Today a model is usually made in two separate steps. First it is trained, large, for as long as the budget allows. Then, if it must run on a phone or a cheap server, it is compressed: its numbers are rounded to fewer bits (LLM quantization) and its least useful parts are cut (pruning). Training and compression rarely talk to each other, and the model is at its largest exactly when it is learning.

Living brains do not work that way. They grow connections where they are needed and prune the rest, again and again, all through life. Breathing Brain asks whether a model can do the same: hold only as much room and precision as its lessons need at each moment, and prove after every change that it has not forgotten anything.

Over December 2026, Benny Labs ran eleven public challenges, each scoring one kind of efficiency with a hidden exam: file size, peak memory, speed, network talk, long memory, not forgetting, and how few lessons or questions a model needs to learn. Each challenge produced a record and a method behind it. Breathing Brain is the plan to put those methods into a single model. This paper describes the design, reports every measured result that bears on it, and says plainly which combinations are still to be run.

Our contributions are: (1) a model life cycle in which growth and compression alternate at every lesson, each step kept only if every earlier lesson still passes; (2) measured results for the parts of that cycle, on small models trained from random numbers and on a 32B model split across machines; and (3) two negative results that limit what growth alone can be expected to do.

## 2. What breathes

A breathing model changes along four axes. Each one can grow and each one can shrink.

**Table 1. The four things that breathe.**

| Axis | Breathing in (grow) | Breathing out (shrink) |
|---|---|---|
| Units | Wake sleeping units | Put little-used units back to sleep; fold alike units together |
| Precision | Add a bit to a weight matrix, or a value to its shared table | Remove a bit; merge the two closest table values |
| Channels between layer groups | Widen a narrow internal channel, or give it more bits | Narrow the channel again at the end of a lesson |
| Machines | Rebuild a lost part from a cheap copy | Run a missing part on a low-bit shadow while it is away |

Every change, in either direction, goes through the same gate: the model is tested on held-back questions from every lesson learned so far, and the change is kept only if all of them still pass. A rejected change is undone by restoring a saved copy.

![The breathing cycle drawn as a loop of stepping stones around a robot student: born small, learn a lesson, grow when stuck, shrink after, check every lesson](fig1.jpg)

*Figure 1. The breathing cycle. The model grows only when a lesson stalls, shrinks at the end of every lesson, and keeps each change only if every earlier lesson still passes.*

### 2.1 Born compressed

The model starts life already compressed. Its weights are stored as short codes that point into small shared tables of values, and most of its units start asleep: they are there, but they change no answer until they are needed. Room for later growth is set aside from the very start.

### 2.2 The gate: keep a change only if every lesson still passes

Before each change the model saves a copy of itself. After the change it heals for a short while by copying its own earlier answers, then sits a check on held-back questions from every lesson so far. If any lesson slips, the saved copy comes back in full. A finished model must also pass a fresh edition of the exam that it has never seen.

## 3. Breathing in: growth

### 3.1 Sleeping units, woken by their own mistakes

When a lesson stops improving, the model wakes the sleeping units that its own mistakes point to: the ones that would help most if they were switched on. A woken unit fades in gently from zero, so no answer changes at the moment it wakes.

**Measured.** In a first test of the idea (December 10, 2026), brains born big with most parts asleep passed the four-subject Growing Brain exam at about 40 KB. Four repeat runs of the 3-layer version all passed, at 51.8 to 58.4 KB; growth worked every time, and the weak point was shrinking, since 3 of the 4 never put a unit back to sleep. In a larger test with five growth moves on stuck brains, every move was confirmed to change no answer at the moment of growth (measured drift 0).

### 3.2 Growing bits

Growth can add precision instead of units. A bit is added in a way that keeps every value a weight could hold before, the way 0.3 becomes 0.30 rather than something new, and the new digit starts at zero, so no answer changes when it is added. The model measures how much of its error comes from rounding, and uses that to decide whether it needs more units or more bits. Bits can be taken away again later, under the same check.

**Measured.** A test brain with a zero-start added digit learned all four Growing Brain subjects and stood at about 24,700 bytes before final shrinking. A brain with bits fixed at 3, 4 and 6 from birth also learned all subjects and entered shrinking at about 34,000 bytes. Removing a digit by simply chopping it off failed a hidden puzzles mark (39.6), while re-rounding the weight to the coarser grid passed. The rule that follows: never truncate, always re-round.

### 3.3 Reading deeper only when needed

Because a breathing model's weights carry their precision as leading digits and later digits, they can be stored digit by digit. The model answers with the leading digits and reads deeper only where the choice of the next word is too close to call.

**Measured.** With the word table stored this way and the next word picked from 3 digits, all 48 test answers matched the full-precision answers. The first cut-off for "too close to call" was too cautious: it read deeper on more than half the words, and peak memory rose to 2.19 GB. A tighter cut-off is still to be built.

## 4. Breathing out: shrinking

### 4.1 Shrinking after every lesson

The central difference from ordinary compression is timing. A breathing model shrinks at the end of *every* lesson, not once at the end of training, so it never carries more room than it has used.

**Measured.** A brain that breathed in and out with no other method finished at 41,068 bytes and passed all four fresh exams (words 100, numbers 99.7, facts 100, puzzles 96), against the Growing Brain record of the time, 46,576 bytes.

### 4.2 Folding twins before cutting

After growth, many units end up doing nearly the same job. Before anything is cut, the model folds the most alike units together, so that one merged unit carries the work of both. Each fold is healed and kept only if every lesson still passes; ordinary cutting starts only after folding is done.

**Measured.** Without folding, three runs of the same recipe finished at 27,192, 36,988 and 46,576 bytes. With folding, two runs finished at 24,732 and 32,020 bytes, both passing their hidden exam. Units per layer fell from 128 to as few as 11 to 17 before the final cuts (the full Growing Brain study is in Grow, Shrink, Check). On fresh editions, the 32,020-byte brain passed both, and the 24,732-byte brain passed one and missed the other by a hair (puzzles 94 against a mark of 95). Folding cut the larger-of-two size by 31%, but the smallest brains need a wider safety margin.

![Two nearly identical paper lanterns being pressed together into one brighter lantern](fig2.jpg)

*Figure 2. Folding alike units. After growth, units that do nearly the same job are folded into one before anything is cut.*

**Table 2. Effect of breathing parts on a small brain trained from random numbers (Growing Brain exam: words, numbers, facts, puzzles; pass = 95% in every subject).**

| Configuration | Final size (bytes) | Result |
|---|---|---|
| Earlier recipe, no folding (three runs) | 27,192 / 36,988 / 46,576 | Record of the time: 46,576 |
| Breathing only | 41,068 | Passed all four fresh exams |
| With folding (two runs) | 24,732 / 32,020 | 32,020 passed both fresh editions; 24,732 missed one by a hair |
| Narrow internal channel, first full pass | 29,996 | Passed two fresh exams |
| Current Growing Brain record (December 14, 2026) | 33,620 | Every stage of the hidden exam passed at 95% |

## 5. Splitting and self-healing

### 5.1 Born splittable: narrow channels inside one model

The Brain Splitting challenge showed that when a model is spread across machines, the talk between the pieces, not the computing, sets the speed [see the Brain Splitting paper]. Breathing Brain brings that lesson inside a single model.

The model is built as groups of layers joined by narrow, low-bit channels. These channels breathe like everything else: they widen or get finer when learning stalls and narrow again at the end of each lesson, under the same check. A model built this way is born ready to be split across machines at its narrow channels, which are already the cheapest places to cut, with no retraining.

**Measured.** In a small model with a waist after its first block, born at 32 channels of 4 bits (16 bytes per letter), the waist breathed out at the end of the first lesson to 24 channels of 3 bits (9 bytes per letter) with that lesson still at 100%. The first full pass produced a 29,996-byte brain that sent 42 bytes per letter across its waist instead of 128 and passed two fresh exams. Two practical rules came out of the side tests: freezing the upper side of a waist nearly stopped learning (19% against 95%), while freezing the lower side was slow but still moved (65%).

![A tower of three layer blocks joined by two narrow hourglass necks, with dotted cut lines at each neck](fig3.jpg)

*Figure 3. Born splittable. Layer groups talk through narrow channels that breathe. The same channels are the natural places to split the model across machines later.*

### 5.2 Self-healing when a machine is lost

A split model has a second weakness: when one machine drops out, a hole opens in the middle of the model. On Qwen2.5-32B-Instruct split by layers, losing 7 of 64 layers scattered through the model dropped the exam score from 72.2 to 57.8 when the missing layers were simply skipped.

Each machine keeps a low-bit shadow copy of the layers of a neighbour it backs up. Making a shadow needs no extra training. If the neighbour drops out, the shadow runs in its place, and because a shadow is simply a breathed-out copy of the real layer, it follows the same precision rules as the rest of the model.

**Measured.** With 7 scattered layers missing, 3-bit shadows scored 73.3, the same as the intact model (72.2 to 73.3 across runs) and above the best fitted linear stand-in (67.8). With one third of the model on 4-bit shadows the score was 73.3; with half of it, 71.1. Making the *whole* model 3-bit instead scored only 63.3: the gain comes from keeping full precision everywhere except where a part is missing. The full study is in the companion paper, One Brain, Many Machines.

![A row of five computers passing a glowing thread; the middle one is dark and a faint sketched shadow copy carries the thread in its place](fig4.jpg)

*Figure 4. Self-healing. When a machine is lost, a low-bit shadow copy of its layers, kept by a neighbour, runs in its place.*

## 6. Memory

A model that changes shape after every lesson must not lose what it already knows. Breathing Brain uses three layers of protection.

**The healing target.** After each breath the model heals by copying its own answers from just before the breath. This holds it close to what it already knew without slowing the learning of a new lesson.

**Protected units.** The units that matter most to earlier lessons are marked and left alone by every shrinking step, and a small fingerprint proves after each lesson and each shrink that they are unchanged.

**Review of every lesson seen.** Part of each batch revisits earlier lessons, with more time on the ones the model gets wrong most.

**Measured.** In a 12-hour run of an 11-lesson school, lessons that had not yet passed fell to near zero after the next lesson, because only passed lessons were reviewed. Reviewing every lesson seen kept lesson 1 at 80 to 82 after lessons 2 and 3. The Never Forget challenge record (see the Never Forget paper), which measures new facts learned in the weights with no side notes while everyday knowledge is kept, stands at 40.5 (December 16, 2026), up from 38.3, with everyday knowledge held at 90.0.

## 7. The eleven records it builds on

Each Benny Labs challenge scores one kind of efficiency on hidden tests, and each record was set by a Benny Labs method. Table 3 lists the records and the role each method plays in a breathing model. The record numbers are public on the records page.

**Table 3. Public records (as of December 16, 2026) and their place in Breathing Brain.**

| Challenge | Record (previous) | Date | Role in Breathing Brain |
|---|---|---|---|
| Growing Brain | 33,620 bytes (39,532) | Dec 14 | Growth when stuck and shrinking with a check: the core breath |
| Tiny Brain | 0.632 GB peak memory (0.720) | Dec 15 | Precision by matrix role; memory-lean running |
| Fastest Brain | 110 s per 1,000 questions (131) | Dec 14 | Fast answering of the finished model |
| Brain Splitting | 50.1 s line time per 1,000 words, 2 machines (81.5) | Dec 10 | Waists; split across machines |
| Never Forget | 40.5 (38.3) | Dec 16 | Memory protection during every breath |
| Long Memory | 78.4 (71.9) | Dec 16 | Reading and keeping a million words |
| Fast Learner | 1,689,600 lessons to 90% (2,201,600) | Dec 12 | When and how often new facts are shown |
| Good Teacher | 2,521,600 lessons to 90% (2,892,800) | Dec 14 | Which lessons to show next |
| Self-Teacher | 0.80 million checker questions to 75% (0.88 million) | Dec 15 | Learning from a yes/no checker only |
| Learn from Hurt | 17 hurts across 24 new worlds (20) | Dec 15 | Learning safely from mistakes |
| Short Road | 1,163 tokens plus misses per right answer (1,397) | Dec 14 | Spending as few words as possible per answer |

**How the methods map onto a breath.** Each record method enters at the stage where it first matters: the teacher from Good Teacher picks which lesson comes next, the memory methods guard every breath, the precision rules from Tiny Brain and Fastest Brain set how many bits each part keeps, and the Short Road method keeps answers short. The exact settings for each stage are part of the full recipe, which is available for license.

Most of these methods have been measured inside their own challenge, not yet inside one breathing model. Section 10 says exactly which combinations are untested.

## 8. What did not work

Breathing has strong parts. Its central bet, that growing while learning beats simply being the right size, is not yet proven, and two tests point the other way.

### 8.1 Growth sped learning but did not raise the ceiling

We took brains that were stuck on a lesson and tried every growth move we had: waking 32 or 128 units, adding a layer, running a block one more time, adding a parallel expert, adding an attention head, and stronger weight decay (195 tries over two rounds, three seeds each). Every move was confirmed to change no answer at the moment of growth. No move made a stuck lesson pass. The only large jump, an expert that lifted lesson 11 from 59.1 to 69.9, faded when the plain copy was simply given three times as long to practise: it reached 68.8. A new layer never helped (−0.5 to +0.5). The lesson: growth should be judged against a "wait twin" given equal training, and judged by the ceiling it reaches, not by how fast it gets there.

### 8.2 Small brains that never grew kept up

In a 12-hour race through an 11-lesson school (three seeds), the breathing baby passed 2, 2 and 2 lessons; a plain full-size brain passed 1, 1 and 1; and plain small brains fixed at the baby's final size passed 2, 3 and 1. The baby's mean score over all lessons (31.2, 28.7, 27.7) beat the full-size brain (16.3, 15.0, 24.1) at about half its final size (1.54 to 1.97 million numbers against 3.28 million). But the small fixed twins matched the baby, and the race was uneven in other ways. So far, being small seems to help more than growing. A fairer rematch with equal lessons, review and time was running at the time of writing.

For context, plain non-growing brains on the same school pass 6 of 11 lessons, and their failures come from carrying a rule to new cases, not from running out of room: on fresh questions from families they had practised they were near perfect, and they failed only on families they had never seen.

![Bar chart: lessons passed out of 11 in the 12-hour race. Breathing baby 2, 2, 2; plain full-size 1, 1, 1; small never-growing twin 2, 3, 1.](fig5.png)

*Figure 5. The 12-hour race. The breathing model beat a full-size plain model at half its size, but small models that never grew kept up with it.*

## 9. Related work

**Growing networks.** Net2Net [1] widens or deepens a trained network without changing its outputs. GradMax [2] and Firefly [3] choose new units from the training signal. Dynamically expandable networks [4] and progressive networks [5] add capacity as new tasks arrive. NeST [6] grows and then prunes. Stacking methods grow transformers during pre-training to save compute [7]. These works aim to save training time or add capacity; we use growth as one half of a repeated cycle and judge it by the final size and by what is kept.

**Pruning and sparse training.** Han et al. [8] and Deep Compression [9] cut most connections of trained networks. The lottery ticket work [10] showed that small sub-networks can learn on their own, which is part of why "big, then trimmed" beats "small from the start". RigL [11] drops and regrows connections at a fixed budget. Merging alike units before removal has been studied as neuron merging and model folding [12].

**Quantization and precision that changes.** Low-bit training from scratch [13], learned weight tables [14], Bayesian Bits [15] and adaptive-precision training [16] change or learn precision during training. Matryoshka Quantization [17] and Any-Precision LLM [18] store one model usable at several bit widths. Our use of nested grids differs in that precision is added and removed in both directions over a model's life, under a keep-or-restore check.

**Continual learning.** Learning without Forgetting [19] holds a model to its earlier outputs; elastic weight consolidation [20] protects important weights. PackNet-style and piggyback methods reserve parts of a network per task; CPG [21] compacts, picks and grows across tasks, which is the closest prior cycle we know of.

**Distributed inference and fault tolerance.** Petals [22] runs large models across volunteer machines and reroutes around failures. Studies of layer removal show that many middle layers of an LLM can be skipped with modest loss [23, 24]. Bamboo [25] keeps redundant layers on neighbours for training on preemptible machines. Our shadows apply that idea to inference with low-bit copies.

Most building blocks above are public. What we have not found published is the combination: a model born compressed that alternates growth and shrinking at every lesson, chooses between units and bits by a measured rounding share, and keeps each change only if every earlier lesson still passes.

## 10. Limits

- **The whole has not been run.** The full plan, all eleven record methods in one model across a full school, has not been trained end to end. Results in this paper come from the parts, measured separately.

- **Growth is unproven.** Section 8 reports that growth moves did not raise the ceiling of stuck brains, and that small fixed brains kept up with a growing one. A fair rematch was still running. Growth from birth, as opposed to growth on an already-stuck brain, is the next test.

- **Small schools.** The breathing tests use small models on generated schools with invented words. A brain that passes them cannot hold a conversation. Whether the savings hold on real text and larger models is open.

- **Short exams.** Pass marks are close to the measured scores in several results (for example, puzzles 94 against 95). Near the line, one pass or one miss says little.

- **Shadows tested one way.** In the 32B shadow tests, shadows were in place from the start of each answer. Switching a machine off in the middle of an answer with shadows in place is the next test.

- **Deeper reading too cautious.** The digit-plane reader kept answers exact but read too deep and raised memory; a better cut-off is needed.

- **Our own exams.** Benny Labs made the schools and exams. The exams are public, so the same claims can be checked by anyone.

## 11. Conclusion

Breathing Brain treats size and precision as things a model should earn, lesson by lesson, and give back when it no longer needs them. Its parts are measured: folding alike units cut a passing brain by 31%; a narrow internal channel cut internal traffic from 128 to 42 bytes per letter; a zero-start added bit changes no answer when it is added; and low-bit shadows let a 32B model lose a third of its layers with no loss on our exam. Its central promise is not yet proven: in our tests, growing did not beat simply being small. The next step is the fair rematch and a full run of the combined model, judged on the same hidden exams as the eleven records it is built from.

## References

1. T. Chen, I. Goodfellow and J. Shlens, "Net2Net: Accelerating Learning via Knowledge Transfer," ICLR 2016. [arxiv.org/abs/1511.05641](https://arxiv.org/abs/1511.05641)
2. U. Evci et al., "GradMax: Growing Neural Networks using Gradient Information," ICLR 2022. [arxiv.org/abs/2201.05125](https://arxiv.org/abs/2201.05125)
3. L. Wu et al., "Firefly Neural Architecture Descent: a General Approach for Growing Neural Networks," NeurIPS 2020. [arxiv.org/abs/2102.08574](https://arxiv.org/abs/2102.08574)
4. J. Yoon et al., "Lifelong Learning with Dynamically Expandable Networks," ICLR 2018. [arxiv.org/abs/1708.01547](https://arxiv.org/abs/1708.01547)
5. A. Rusu et al., "Progressive Neural Networks," arXiv:1606.04671, 2016. [arxiv.org/abs/1606.04671](https://arxiv.org/abs/1606.04671)
6. X. Dai, H. Yin and N. K. Jha, "NeST: A Neural Network Synthesis Tool Based on a Grow-and-Prune Paradigm," arXiv:1711.02017, 2017. [arxiv.org/abs/1711.02017](https://arxiv.org/abs/1711.02017)
7. W. Du et al., "Stacking Your Transformers: A Closer Look at Model Growth for Efficient LLM Pre-Training," NeurIPS 2024. [arxiv.org/abs/2405.15319](https://arxiv.org/abs/2405.15319)
8. S. Han, J. Pool, J. Tran and W. J. Dally, "Learning both Weights and Connections for Efficient Neural Networks," NeurIPS 2015. [arxiv.org/abs/1506.02626](https://arxiv.org/abs/1506.02626)
9. S. Han, H. Mao and W. J. Dally, "Deep Compression," ICLR 2016. [arxiv.org/abs/1510.00149](https://arxiv.org/abs/1510.00149)
10. J. Frankle and M. Carbin, "The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks," ICLR 2019. [arxiv.org/abs/1803.03635](https://arxiv.org/abs/1803.03635)
11. U. Evci et al., "Rigging the Lottery: Making All Tickets Winners," ICML 2020. [arxiv.org/abs/1911.11134](https://arxiv.org/abs/1911.11134)
12. W. Kim et al., "Neuron Merging: Compensating for Pruned Neurons," NeurIPS 2020. [arxiv.org/abs/2010.13160](https://arxiv.org/abs/2010.13160)
13. S. Ma et al., "The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits," arXiv:2402.17764, 2024. [arxiv.org/abs/2402.17764](https://arxiv.org/abs/2402.17764)
14. M. Cho et al., "DKM: Differentiable K-Means Clustering Layer for Neural Network Compression," ICLR 2022. [arxiv.org/abs/2108.12659](https://arxiv.org/abs/2108.12659)
15. M. van Baalen et al., "Bayesian Bits: Unifying Quantization and Pruning," NeurIPS 2020. [arxiv.org/abs/2005.07093](https://arxiv.org/abs/2005.07093)
16. T. Huang et al., "Adaptive Precision Training for Resource Constrained Devices," arXiv:2012.12775, 2020. [arxiv.org/abs/2012.12775](https://arxiv.org/abs/2012.12775)
17. P. Nair et al., "Matryoshka Quantization," arXiv:2502.06786, 2025. [arxiv.org/abs/2502.06786](https://arxiv.org/abs/2502.06786)
18. Y. Park et al., "Any-Precision LLM: Low-Cost Deployment of Multiple, Different-Sized LLMs," ICML 2024. [arxiv.org/abs/2402.10517](https://arxiv.org/abs/2402.10517)
19. Z. Li and D. Hoiem, "Learning without Forgetting," ECCV 2016. [arxiv.org/abs/1606.09282](https://arxiv.org/abs/1606.09282)
20. J. Kirkpatrick et al., "Overcoming Catastrophic Forgetting in Neural Networks," PNAS 2017. [arxiv.org/abs/1612.00796](https://arxiv.org/abs/1612.00796)
21. C.-Y. Hung et al., "Compacting, Picking and Growing for Unforgetting Continual Learning," NeurIPS 2019. [arxiv.org/abs/1910.06562](https://arxiv.org/abs/1910.06562)
22. A. Borzunov et al., "Petals: Collaborative Inference and Fine-tuning of Large Models," ACL 2023 (demo). [arxiv.org/abs/2209.01188](https://arxiv.org/abs/2209.01188)
23. X. Men et al., "ShortGPT: Layers in Large Language Models are More Redundant Than You Expect," arXiv:2403.03853, 2024. [arxiv.org/abs/2403.03853](https://arxiv.org/abs/2403.03853)
24. A. Gromov et al., "The Unreasonable Ineffectiveness of the Deeper Layers," arXiv:2403.17887, 2024. [arxiv.org/abs/2403.17887](https://arxiv.org/abs/2403.17887)
25. J. Thorpe et al., "Bamboo: Making Preemptible Instances Resilient for Affordable Training of Large DNNs," NSDI 2023. [arxiv.org/abs/2204.12013](https://arxiv.org/abs/2204.12013)

## How to cite

B. Goldstein, "Breathing Brain: One Model That Grows and Shrinks Through Every Lesson," Benny Labs Foundation working paper, December 2026.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and test what quantization really costs in right answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The main ideas are described in brief; the full recipe is available for license.

Keywords: #ContinualLearning #ModelCompression #LLMQuantization #GrowingNeuralNetworks #SmallLanguageModels #CatastrophicForgetting #DistributedLLMInference #FaultTolerantAI #MixedPrecisionQuantization #NeuralNetworkPruning #EfficientAI #AIEfficiencyBenchmarks

<!--find-us-->

## Find Benny Labs

Hugging Face · Hugging Face forum · Kaggle · GitHub papers · YouTube · LinkedIn · Benny Goldstein on LinkedIn · Zenodo · Google Scholar · Medium · dev.to · Hashnode · Bluesky · X

<!--/find-us-->

---

PDF: [breathing-brain.pdf](breathing-brain.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.
