![A small friendly robot sits at a wooden school desk and holds a tiny glowing brain in its open hand. A stack of books lies beside it and large machines fade into the background.](hero.jpg)

Working paper · Model compression and small language models

# Grow, Shrink, Check: Model Compression to 33 KB for a Small Language Model That Passes Hidden Exams

A small language model that starts from random numbers, learns four school subjects and passes hidden exams, in a file smaller than a single phone photo

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 16, 2026 · The main ideas are given in brief; the full recipe is available for license

## Abstract

How small can a language model be and still pass a school exam? This paper brings the answer down to about **33 kilobytes**, smaller than a single phone photo. We built a practice school with four subjects: words, numbers, facts and puzzles. A brain passes only if it scores 95% or more in every subject on a hidden exam, and again on two fresh editions of that exam.

Our small language model starts from random numbers, gets more room when its learning stalls, and then compresses itself, checking after every step that it has not forgotten anything. The record counts the largest of three runs from scratch: **33,620 bytes**. That is 38% smaller than our first mark of 54,412 bytes. Across six runs, the finished brains took 24,428 to 38,004 bytes. Five of the six passed all three exams, and the sixth missed one subject on one exam by two questions out of 300.

Twelve more brains then showed which stage does the work. Six brains that had all their room from the first step did just as well as the grown ones: five of the six passed, at 22,588 to 32,216 bytes. So **the saving comes from the compression, not from the growing**. In a second school with new words and new facts, two of three brains passed all three exams, and the third missed one by a single question.

Every number here was tested and measured by Benny Labs in December 2026. Section 5 gives the main ideas behind each stage. The full recipe is available for license.

**Keywords:** small language models, model compression, LLM quantization, efficient AI, growing neural networks, AI efficiency benchmarks

## 1. Introduction

Most work on artificial intelligence makes models larger. This paper goes the other way. We fix what a brain must know, then ask how few bytes it needs to know it.

The question is practical. A model of a few tens of kilobytes could sit beside a sensor, a toy or a household device, with no internet line and nothing sent to a server. It is also a clean scientific question, because size in bytes is easy to measure and hard to argue with.

There are two simple ways to get a small model. One is to start small and hope it learns. The other is to start large and cut. We tried a third way, closer to how a child's brain develops: start small, add room where it is needed, then trim what is not used. The last part of the title matters most. Every cut is followed by a check, and the final brain has to pass exams that it never saw while it was being made.

### 1.1 Model compression, quantization and small language models

Model compression and LLM quantization usually begin with a large, finished model and make it lighter. Here the brain learns and then compresses itself in one process, and every step has to pass a test. These are the fields Benny Labs specializes in, because every byte saved is memory, money and waiting time saved.

This paper makes three contributions:

- A strict, fixed way to say that a tiny brain "passed": four subjects, one fixed mark, a hidden exam and two fresh editions.

- A result of 33,620 bytes under that rule, with all six runs shown, including the one that missed.

- A twelve-run comparison of what each stage adds, with the rules written before the results (Section 4.3).

## 2. The school and the exams

The school is made by a computer program, so every brain gets the same books. The library has 30,000 lines for each subject: 120,000 lines, about 435,000 words. Many of the words are invented, so a brain cannot lean on anything learned elsewhere. Every brain starts from random numbers and sees only this library.

**Table 1. The four subjects. A pass needs 95% or more in each one.**

| Subject | What is asked | Example | Questions per exam |
|---|---|---|---|
| Words | Plural or past form of an invented word | past glep = gleped | 300 |
| Numbers | Add two numbers, or pick the larger | add 36 56 = 92 | 300 |
| Facts | Recall one of 150 invented facts | capital pirumdop = tun | 150 |
| Puzzles | Spell letters backwards, or continue a number pattern | seq 21 32 43 54 = 65 | 300 |

Each brain sits three exams: the hidden exam and two fresh editions, 1,050 questions each. None of the questions in words, numbers and puzzles appears in the library. Facts are different. An invented fact cannot be worked out, only remembered, so all 150 fact questions are in the library on purpose, and the same 150 facts come back in every edition. The facts exam tests memory. The other three test whether the brain learned the rule. A few questions repeat inside an exam (6 to 30 of 300).

The brain also has its own practice check, separate from the exams and with a stricter mark. Only that check decides which version of a brain is kept. The exams never choose; they only judge.

For a record, we run the whole process from scratch several times and count the largest brain, not the luckiest one.

## 3. How the brain is made

This section says what happens at each stage. Section 5 gives the main idea behind each one. The full recipe is available for license.

- **Start.** The brain is a small transformer that reads one character at a time. It starts as random numbers, with about two thirds of the room it may ever use.

- **Grow.** It studies one subject at a time. It gets more room only when its learning stalls.

- **Shrink.** After the last subject it becomes smaller, step by step.

- **Check.** After each step it takes its own practice check. A smaller version is kept only if it still passes.

![The small robot kneels in a garden and moves a plant shaped like a brain from a small clay pot into a bigger one.](grow.jpg)

*Illustration. Growing. The brain gets a bigger pot when it needs one.*

One full run took 4.2 to 5.8 hours on a rented computer with no graphics card, using four processor threads.

## 4. Results

### 4.1 The record

Figure 1 shows the mark over time. The first mark came from a brain that did not grow and was shrunk with a simpler method: 54,412 bytes. Three rounds of growing and shrinking brought it to **33,620 bytes**, 38% smaller. The three runs behind that record finished at 24,428, 25,696 and 33,620 bytes, and all three passed all three exams.

![Bar chart of the finished brain file size: 54,412 bytes on December 9 with no growing, then 46,576, 39,532 and 33,620 bytes for three grown versions.](fig1.png)

*Figure 1. Our mark over time. Each bar is the largest finished brain of its group of runs from scratch. The methods changed between bars in more than one way, so this figure does not show the effect of growing alone.*

### 4.2 Six runs, every one shown

Three runs are few, so we repeated the same recipe with three new random starts. Table 2 and Figure 2 show all six.

**Table 2. All six runs of the same recipe, sizes in bytes. Runs 1, 4 and 5 are the record.**

| Run | Fully grown | Finished | Lowest mark on any exam | Result |
|---|---|---|---|---|
| 1 | 89,932 | 24,428 | 97.3% (puzzles) | Pass |
| 2 | 93,100 | 32,220 | 96.3% (puzzles) | Pass |
| 3 | 92,968 | 38,004 | 96.3% (puzzles) | Pass |
| 4 | 93,736 | 33,620 | 95.3% (puzzles) | Pass |
| 5 | 94,776 | 25,696 | 96.7% (puzzles) | Pass |
| 6 | 93,108 | 25,196 | 94.3% (puzzles) | Miss by two questions |

![For each of six runs, a line from the fully grown size (about 90,000 to 95,000 bytes) down to the finished size (24,428 to 38,004 bytes).](fig2.png)

*Figure 2. Size when fully grown, with each number stored in one byte, and size when finished. The hollow dot is run 6, which missed the pass mark.*

Run 6 scored 283 of 300 on puzzles in the hidden exam; a pass needs 285. It passed every other subject and both fresh editions. The version of that brain from just before the last shrinking step, 27,584 bytes, passed everything. We count the run as a miss, because the rule was to judge the brain that its own check picked.

So the recipe gives a passing brain of 24 to 38 KB about five times in six. The record rests on the three runs entered for it. A record that counted all six would not have passed, because of that one miss.

Figure 3 shows that the risk sits in one subject. Words, numbers and facts are nearly perfect. Puzzles are close to the line, and within puzzles the loss is in number patterns: before the last shrinking step, all six brains spelled every letter string backwards correctly on the hidden exam, and got 91% to 97% of the number patterns right.

![Dot chart of every exam mark by subject. Words, numbers and facts sit between 98% and 100%. Puzzles sit between 94% and 99%, with one mark below the 95% pass line.](fig3.png)

*Figure 3. Every mark of every finished brain on every exam. One of the 72 marks is below the line.*

### 4.3 What each stage adds

![The small robot trims a little tree shaped like a brain with scissors. A balance scale and a magnifying glass stand on the table beside it.](shrink.jpg)

*Illustration. Shrinking. Trim a little, then check.*

Five of the six grown brains used all the room they were allowed before shrinking began, and the sixth used most of it. So is it the growing that matters, or only the shrinking? We ran twelve more brains on December 16, 2026, to find out, and wrote the rules before any result.

**The saving comes from compression, not from growing** (Table 3 and Figure 4). Our rule said growing helps only if the middle grown brain is at least 10% smaller. It was 15% larger. With six runs of each kind, a gap that size could still be luck (exact rank test, p = 0.18), so we do not say that growing hurts. We say it did not help here.

**The simpler recipe did just as well.** Five of the six brains with full room passed all three exams, the same count as the grown ones. The sixth missed puzzles on one fresh edition by two questions. The largest of the six, 32,216 bytes, passed everything and is smaller than our record. It does not replace the record, because the Growing Brain record is kept for brains that start small and grow.

**Table 3. Eighteen brains, four ways to start, sizes in bytes. The middle size is the median.**

| How the brain starts | Runs | Passed all three exams | Finished size | Middle size | Study steps before shrinking (middle) |
|---|---|---|---|---|---|
| Full room from the start | 6 | 5 | 22,588 to 32,216 | 25,178 | 18,000 |
| Grows when stuck (Table 2) | 6 | 5 | 24,428 to 38,004 | 28,958 | 59,250 |
| Stays small | 3 | 3 | 28,676 to 62,372 | 28,956 | 73,500 |
| Grows when stuck, new school | 3 | 2 | 22,180 to 33,220 | 24,072 | 59,000 |

![Dot chart of the finished size of eighteen brains in four groups, with a line at the middle size of each group: 25,178, 28,958, 28,956 and 24,072 bytes.](fig4.png)

*Figure 4. The finished size of all eighteen brains. A line marks the middle size of each group. Hollow dots missed the pass mark.*

**Room makes learning faster.** We noticed this afterwards; it was not one of the questions we set. Brains with full room learned all four subjects in 13,500 to 33,000 steps. Grown brains needed 41,500 to 69,500. Of the three brains that stayed small, two finished at about 29 KB. The third took 134,500 steps and could not be shrunk at all, so a small start can work but is less dependable.

**The recipe carried over to a new school.** Two of the three brains passed all three exams, at 24,072 and 33,220 bytes, which meets the mark we had set. The third scored 284 of 300 on puzzles in the hidden exam, one question short.

In four of the twelve runs (two with full room, two others) the last shrinking step left no version that kept the brain's own check. On the two with full room, the step itself broke down with a calculation error. In all four we count the brain from just before that step, as the rules said. One machine reached its time limit during that step, so we finished its four brains on a second machine with the same program.

### 4.4 On a harder school, grown brains kept up

We also used a harder school with 11 lessons and larger brains, with two runs of each kind. Growing brains averaged 83.2 and 84.5 over the lessons. Brains that had the full size from the start averaged 85.0 and 84.8. The gap is about one point, no bigger than the difference between two runs of the same kind. Growing did not make a brain smarter, and Section 4.3 shows that it did not make one smaller. What it can still offer is not having to guess the right size beforehand.

## 5. How it works, in brief

The full recipe is available for license. These are the main ideas, one for each stage.

- **Room that waits.** The brain is born with spare units that are asleep: they are there, but switched off. When its practice score on a subject stops rising, some of them are woken, so room is added only where learning has stalled.

- **Folding.** After the last subject, many units do nearly the same job. Units that are alike are folded together into one, so the brain gets smaller before anything is cut away.

- **Fewer bits.** The numbers in the brain are then stored with fewer bits. The brain keeps small shared tables of values, and each number points to an entry in a table instead of being written out in full.

- **Back to sleep.** Units that the brain no longer uses are put back to sleep and are not stored in the file.

- **Healing.** Every cut does a little harm. After each one the brain studies for a short while with its own earlier answers as the teacher. A copy saved before the cut shows what it used to say, and the smaller brain learns to say the same.

- **The check.** Then the brain sits its own practice check in all four subjects. A cut is kept only if every subject still passes. If one fails, the brain goes back to the copy from before the cut.

## 6. Related work

Growing and cutting networks are both old ideas. Net2Net [1] makes a trained network wider or deeper without losing what it knows. Dynamically expandable networks [2] add units when new tasks arrive. GradMax [3] chooses new units by looking at the training signal. On the cutting side, Han and others [4] removed most of the connections of large networks with little loss, and the lottery ticket work [5] showed that small parts of a network can often learn alone. RigL [6] drops and adds connections during training while the total stays fixed. NeST [7] is the closest in spirit: it grows a network and then prunes it. Growing followed by shrinking is therefore not new, and we do not claim it as such.

Others have asked how small a useful model can be. TinyStories [8] showed that models far smaller than usual can write simple, coherent English. MCUNet [9] fits image models onto microcontrollers. Our models are smaller still, and what they know is far narrower.

What we add is a fixed, strict definition of passing, a record in bytes under that definition, and a full report of the runs.

## 7. Scope and limits

- **The school is small on purpose.** It has short questions, invented words and four narrow subjects. A brain that passes it cannot hold a conversation or read a story.

- **Facts are memory.** The fact questions are in the library by design (Section 2).

- **Exams have luck in them.** A brain whose true level is 96% would still fall below the 95% line on about 15% of 300-question exams. Near the line, one pass or one miss says little.

- **Few runs.** Six runs of a kind can show a large difference, not a small one. The new school was tried three times, and it has the same four subjects with different words, signs and facts.

- **Size means the brain file.** The program that runs it is not counted, and a running brain needs more memory than its file.

- **Our own tests.** We made the school and the exams ourselves, and the recipe is given here only in outline.

## 8. What comes next

![The small robot stands in a garden beside a wooden fence post with a tiny sensor box on top of it, among flowers.](sensor.jpg)

*Illustration. A brain this small could one day sit inside a garden sensor.*

These are the next steps we are working toward.

- **Bigger schools.** High School and College levels are planned, with about 20 and 40 million more words. Does the saving hold when there is much more to know, and does growing start to pay when nobody can guess the right size?

- **School more than once.** Can a finished brain take on a new subject, grow for it, shrink again, and still pass the old exams?

- **Real text.** Everything here uses invented words. The next step up is simple real English.

- **Real devices.** A file of 24 to 38 KB is small enough to be worth trying on a low-cost chip. We have not run it on one.

## 9. Conclusion

A small language model of about 33 KB, trained from random numbers, passes four school subjects at 95% on hidden exams, with facts tested as memory. The recipe did so in five runs out of six. The big saving comes from model compression at the end, when the brain goes from about 93 KB to between 24 and 38 KB and still passes. Brains that had all their room from the start did just as well: five out of six passed, at 22,588 to 32,216 bytes. So the advice from eighteen brains is simple. Give a brain enough room to learn, then compress it and check every step.

AI does not have to be huge to be useful. Our tests show how far careful compression can go when every step has to prove itself.

## 10. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

**Table 4. Benny Labs results by field, as of December 16, 2026. Each was measured by Benny Labs.**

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

1. T. Chen, I. Goodfellow, J. Shlens, "Net2Net: Accelerating Learning via Knowledge Transfer," arXiv:1511.05641, 2015. [arxiv.org/abs/1511.05641](https://arxiv.org/abs/1511.05641)
2. J. Yoon, E. Yang, J. Lee, S. J. Hwang, "Lifelong Learning with Dynamically Expandable Networks," arXiv:1708.01547, 2017. [arxiv.org/abs/1708.01547](https://arxiv.org/abs/1708.01547)
3. U. Evci, B. van Merriënboer, T. Unterthiner, M. Vladymyrov, and others, "GradMax: Growing Neural Networks using Gradient Information," arXiv:2201.05125, 2022. [arxiv.org/abs/2201.05125](https://arxiv.org/abs/2201.05125)
4. S. Han, J. Pool, J. Tran, W. J. Dally, "Learning both Weights and Connections for Efficient Neural Networks," arXiv:1506.02626, 2015. [arxiv.org/abs/1506.02626](https://arxiv.org/abs/1506.02626)
5. J. Frankle, M. Carbin, "The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks," arXiv:1803.03635, 2018. [arxiv.org/abs/1803.03635](https://arxiv.org/abs/1803.03635)
6. U. Evci, T. Gale, J. Menick, P. S. Castro, and others, "Rigging the Lottery: Making All Tickets Winners," arXiv:1911.11134, 2019. [arxiv.org/abs/1911.11134](https://arxiv.org/abs/1911.11134)
7. X. Dai, H. Yin, N. K. Jha, "NeST: A Neural Network Synthesis Tool Based on a Grow-and-Prune Paradigm," arXiv:1711.02017, 2017. [arxiv.org/abs/1711.02017](https://arxiv.org/abs/1711.02017)
8. R. Eldan, Y. Li, "TinyStories: How Small Can Language Models Be and Still Speak Coherent English?" arXiv:2305.07759, 2023. [arxiv.org/abs/2305.07759](https://arxiv.org/abs/2305.07759)
9. J. Lin, W.-M. Chen, Y. Lin, J. Cohn, and others, "MCUNet: Tiny Deep Learning on IoT Devices," arXiv:2007.10319, 2020. [arxiv.org/abs/2007.10319](https://arxiv.org/abs/2007.10319)

## How to cite

B. Goldstein, "Grow, Shrink, Check: Model Compression to 33 KB for a Small Language Model That Passes Hidden Exams," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 7.

Keywords: #SmallLanguageModels #ModelCompression #LLMQuantization #EfficientAI #GrowingNeuralNetworks #TinyML #AIEfficiencyBenchmarks #ContinualLearning #EdgeAI #HiddenTestSets #AIEvaluation #MachineLearning

---

PDF: [grow-shrink-check.pdf](grow-shrink-check.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.
