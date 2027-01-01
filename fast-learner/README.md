Working paper · Sample-efficient learning and small language models

# Fast Learner: Passing a Hidden Exam After Fewer Lessons, From 2,585,600 to 1,689,600

The same lessons for every student, in the same order, and one number: how many lessons a small brain had seen when it first passed

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 11 and 12, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:54):** [![Fast Learner explained](https://img.youtube.com/vi/cXawr7NcHig/hqdefault.jpg)](https://youtu.be/cXawr7NcHig)

## Abstract

A child can learn a new game from a handful of examples. Today's AI often needs millions. Fast Learner is a test of that gap. Every student reads the same stream of lessons, in the same order. Each lesson is a short program in Tock, a tiny calculator language we made up, with its true answer. From time to time the student sits a hidden exam. The score is the number of lessons it had seen when it first passed. Fewer is better.

The test has three pass marks: 50%, 70% and 90% on the hidden exam. Our first marks, on December 11, 2026, were **537,600**, **819,200** and **2,585,600** lessons. One day later the records stood at **243,200**, **537,600** and **1,689,600**. That is 55% fewer lessons to reach 50%, and about 35% fewer to reach 70% and 90%. Every record from December 12 is the middle of five or more runs, and each pass was confirmed on 1,000 fresh programs.

The first tests also showed three plain things: letting the same small brain think longer scored 5 points higher after the same number of lessons, extra blank memory made learning slower, and a program handed the shape of a calculator needed about 25 questions where a plain learning brain needs millions. The limits are real too: two days of work, one small made-up language, and a test still marked version 0.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** sample-efficient learning, data-efficient AI training, learning from few examples, sample efficiency benchmark, small language models, training efficiency, lessons to pass an exam, hidden test sets, LLM training cost, AI learning benchmark, efficient AI, AI efficiency benchmarks

![Two small robots read the same ribbon of lesson cards. One has a tall pile of used cards, and the other has a short pile and already holds a passed exam envelope. Labels read: Same lessons, Fewer needed, Hidden exam.](hero.jpg)

## 1. Introduction

Show a child three rounds of a new card game and they can play. Show a language model the same three rounds and it has barely begun. Modern AI learns from huge numbers of examples, and every example costs computing time and money. Good examples are also running short: there is only so much careful human writing in the world [1, 2].

So it matters how many examples a learner needs. A student that reaches the same skill from fewer lessons is cheaper to train, and it can keep learning in places where data is scarce. Researchers call this sample efficiency.

It is hard to measure fairly. If two teams use different data, different exams and different computers, nobody can say which student really learned faster. Fast Learner removes those differences. The lessons are fixed, the exam is hidden, and the score does not depend on the computer. Its sister test, The Good Teacher, turns the question around: there the student is fixed and the lessons are free. This paper does not retell it.

This paper makes three contributions:

- A fixed test of sample-efficient learning: the same lesson stream for every student, a hidden exam, three pass marks, and one number, the lessons seen at the first pass.

- A dated record line at all three pass marks, from the first marks of December 11, 2026 to the records of December 12, each record the middle of several runs and confirmed on fresh programs.

- A plain report of what the first tests showed and what is still missing.

## 2. The test

Table 1 gives the test in short form.

**Table 1. The Fast Learner test at a glance.**

| Part | What it is |
|---|---|
| The subject | Tock, a tiny made-up calculator language: digits and six words. A program is a short list of moves, and the answer is the number left at the end. No AI has seen it before. |
| The lessons | One endless stream, the same for every student, in the same order (seed 1). Each lesson is a Tock program of 1 to 12 steps, all lengths equally likely, with its true answer. |
| The student | A small brain and its way of learning. It may look at each lesson as long as it likes, keep notes and go back over old lessons. |
| The hidden exam | Tock programs of 10 to 12 steps that the student never sees in its lessons. The exam is given every 25,600 lessons. |
| Three levels | Level 1 is the first exam at 50% or more, Level 2 at 70% or more, Level 3 at 90% or more. |
| The score | The number of lessons the student had seen when it first passed. Fewer is better. |
| The limit | In this first test, one graphics card and 58 minutes per run. |
| A record | At least 10% fewer lessons than the old record, confirmed on several runs, with the middle run counting, and on 1,000 fresh programs. |

![A small robot student reads lesson cards under a brass counter with rolling wheels, while the wall clock is covered with a cloth. Labels read: Lessons counted, Clock ignored, One student.](counter.jpg)

*Illustration. The score counts lessons, not hours. A faster computer does not change how many lessons a student needed.*

**Why lessons and not hours.** A clock rewards whoever has the bigger computer. A count of lessons does not. Two students that read the same stream can be compared lesson for lesson, on any machine. The time limit is there only to keep a run practical.

**Why a hidden exam.** The lessons run from 1 to 12 steps, but the exam uses only the long programs, 10 to 12 steps, and none of them appear in the lessons. A student cannot pass by remembering lessons. It has to learn what the six words do.

**Why the middle run.** Learning has luck in it. The same student, started from different random numbers, can pass a little earlier or later. So a record is not the best run. It is the middle run of five or more, and every pass is checked again on 1,000 fresh programs. How the hidden exams behind these tests are kept honest is told in The Exam You Can't Cheat.

![Five small robots stand in a row holding stacks of lesson cards from shortest to tallest, and the middle robot holds a flag. A sealed box of new cards waits beside them. Labels read: Five runs, Middle one counts, Fresh check.](middle.jpg)

*Illustration. No lucky run. A record is the middle of several runs, and each pass is checked again on 1,000 fresh programs.*

**What a student may not do.** It may not hold any exam program, or anything copied from the hidden exam. It may not have the rules or answers of the subject written into it by hand. And it may not start from a model that was already trained on the subject.

## 3. Results

### 3.1 Three levels, two days

Table 2 and Figure 1 show the first mark and the record at each level. The first marks were set on December 11, 2026. All three records were set on December 12, 2026.

**Table 2. First mark and record at each level, in lessons seen at the first pass. Fewer is better.**

| Level | Pass mark on the hidden exam | First mark, December 11 | Record, December 12 | Change | How the record was checked |
|---|---|---|---|---|---|
| 1 | 50% | 537,600 | **243,200** | 55% fewer | Middle of 8 runs, confirmed on 1,000 fresh programs |
| 2 | 70% | 819,200 | **537,600** | 34% fewer | Middle of 5 runs, confirmed on 1,000 fresh programs |
| 3 | 90% | 2,585,600 | **1,689,600** | 35% fewer | Middle of 5 runs, confirmed on 1,000 fresh programs |

![Grouped bar chart of lessons seen at the first pass, first mark against record: Level 1 at 50 percent, 537,600 against 243,200; Level 2 at 70 percent, 819,200 against 537,600; Level 3 at 90 percent, 2,585,600 against 1,689,600.](chart1.png)

*Figure 1. Lessons seen when the student first passed each level of the hidden exam, December 11 and 12, 2026. Each dark bar is the middle of five or more runs.*

The largest gain was at the easiest level. Reaching half marks fell from 537,600 lessons to 243,200, in three steps on one day. The two harder levels each fell by about a third. Reaching 90% still takes about seven times as many lessons as reaching 50%: the last points are the expensive ones.

![A small robot climbs three wooden steps of rising height, each holding a sealed exam envelope. Labels read: Half right, Seven in ten, Nine in ten.](levels.jpg)

*Illustration. Three levels, one exam. A student is scored at the lesson count where it first reaches 50%, 70% and 90% on the hidden exam.*

### 3.2 What the first tests showed

Before the record line began, on December 11, 2026, three plain findings came out of the first tests.

- **Thinking longer helps.** Running the same small brain's layers three times, with no new adjustable numbers, scored 5 points higher after the same number of questions.

- **Extra blank memory did not help.** Giving the brain 16 empty notepad slots made it slower to learn.

- **Structure is the big lever.** A program that was handed the shape of a calculator needed about 25 questions. A plain learning brain needs millions. The record line sits between those two ends.

The third finding is why the test bans rules written in by hand. A student that is given the shape of the subject is not learning it. A hand-built calculator is kept in a separate, labelled class and does not count as a record.

## 4. Record history

From December 11 to December 12, 2026, the result got better at every level. Table 3 lists every mark, oldest first. The score is the number of lessons the student had seen when it first passed that level's mark on the hidden exam.

**Table 3. Record history. Every Fast Learner mark, oldest first, in lessons seen at the first pass.**

| Date | Level | Score | How it was checked |
|---|---|---|---|
| December 11, 2026 | 1 (50%) | 537,600 | First mark |
| December 11, 2026 | 2 (70%) | 819,200 | First mark |
| December 11, 2026 | 3 (90%) | 2,585,600 | First mark |
| December 12, 2026 | 1 (50%) | 358,400 | Middle of 5 runs, confirmed on 1,000 fresh programs |
| December 12, 2026 | 2 (70%) | 537,600 | Middle of 5 runs, confirmed on 1,000 fresh programs |
| December 12, 2026 | 1 (50%) | 281,600 | Middle of 6 runs, confirmed on 1,000 fresh programs |
| December 12, 2026 | 1 (50%) | 243,200 | Middle of 8 runs, confirmed on 1,000 fresh programs |
| December 12, 2026 | 3 (90%) | 2,201,600 | Middle of 5 runs, confirmed on 1,000 fresh programs |
| December 12, 2026 | 3 (90%) | 1,689,600 | Middle of 5 runs, confirmed on 1,000 fresh programs |

The record steps at Level 1 were each larger than the 10% a new record needs: 537,600 to 358,400, then 281,600, then 243,200. At Level 3 the two steps were 15% and 23%.

**The test, in short.** Test version 0. The numbers may still be adjusted while the test is in testing. The size limit for a student was still to be set. The planned rules bar any exam program or anything copied from the hidden exam, rules or answers for the subject written into the student by hand, and a start from a model already trained on the subject.

**How it differs from the other tests.** Fastest Brain measures how fast a finished brain answers. Speed-training races measure clock time. Fast Learner measures how few examples a brain needs.

## 5. What did not hold up, and limits

- **Extra blank memory.** Sixteen empty notepad slots made the brain slower to learn, not faster.

- **Two days of work.** Every number here comes from December 11 and 12, 2026. The record line is short, and the test is marked version 0.

- **The first marks were not checked like the records.** The December 11 marks were posted as first marks. The rule of several runs and 1,000 fresh programs applies to every record from December 12.

- **The last points cost the most.** The record needs 243,200 lessons to reach 50% and 1,689,600 to reach 90%. Nothing here shows how many lessons the last ten points would take.

- **One small language.** Tock has digits and six words. A student that learns Tock from few lessons has not been shown to learn English, code or any large subject from few lessons.

- **A time limit shapes the result.** Students were limited to one graphics card and 58 minutes. A student that needs fewer lessons but more time per lesson could run out of clock.

- **Size is not yet scored.** The size limit for a student was still to be set, so these records do not say how small a fast learner can be.

- **Our own test, our own students.** We built the lesson stream, the exam and every student so far. No outside student has yet been measured.

- **Results, not the recipe.** This paper reports what each record scored and how it was checked. It does not describe how the students are built.

## 6. Related work

Lake and colleagues set out how far machine learning is from the way people learn from a few examples [1]. Chollet argued that a fair measure of intelligence must count how much experience a system needed, not only the skill it reached [2]. Fast Learner is a small, concrete version of that idea: one subject, one stream, one count.

The BabyLM Challenge asks teams to train language models on a small, fixed amount of text, about what a child hears [3]. Fast Learner fixes the data in the same spirit, and adds a hidden exam and a count of lessons at the first pass. DAWNBench timed training to a fixed accuracy from end to end [4]; we count lessons where it counted seconds, so the computer drops out of the score.

Two of our early findings touch well-known lines of work. Running the same layers again is the idea behind Universal Transformers [5]. Giving a network extra memory to read and write goes back to Neural Turing Machines [6]; in our first test, blank memory slots did not help. Lesson order, the subject of our sister paper, goes back to curriculum learning [7].

## 7. What comes next

- **Set the size limit.** A fast learner should also be a small one. The limit has to be fixed before the test leaves version 0.

- **A second subject.** The same stream-and-exam design on a second made-up language would show whether a fast learner of Tock is a fast learner in general.

- **Past 90%.** Add a level above 90% to measure the cost of the last points.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 8. Conclusion

Fast Learner gives every student the same lessons in the same order and counts how many it needed to pass a hidden exam. In two days of December 2026 the count fell at every level: from 537,600 to 243,200 lessons to reach 50%, from 819,200 to 537,600 to reach 70%, and from 2,585,600 to **1,689,600** to reach 90%. Each record is the middle of five or more runs and was confirmed on 1,000 fresh programs.

The lesson we would pass on is about the measure. If you want to know whether a learner is efficient, fix the lessons, hide the exam, count the lessons and not the hours, and take the middle run. Then the number means the same thing on any computer.

## 9. About Benny Labs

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

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and test what a change really costs in right answers. The full method behind this paper is open for licensing, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. B. M. Lake, T. D. Ullman, J. B. Tenenbaum, S. J. Gershman, "Building Machines That Learn and Think Like People," arXiv:1604.00289, 2016. [arxiv.org/abs/1604.00289](https://arxiv.org/abs/1604.00289)
2. F. Chollet, "On the Measure of Intelligence," arXiv:1911.01547, 2019. [arxiv.org/abs/1911.01547](https://arxiv.org/abs/1911.01547)
3. A. Warstadt, L. Choshen, A. Mueller, and others, "Call for Papers: The BabyLM Challenge: Sample-Efficient Pretraining on a Developmentally Plausible Corpus," arXiv:2301.11796, 2023. [arxiv.org/abs/2301.11796](https://arxiv.org/abs/2301.11796)
4. C. Coleman, D. Narayanan, D. Kang, T. Zhao, J. Zhang, L. Nardi, P. Bailis, K. Olukotun, C. Ré, M. Zaharia, "DAWNBench: An End-to-End Deep Learning Benchmark and Competition," NIPS ML Systems Workshop, 2017.
5. M. Dehghani, S. Gouws, O. Vinyals, J. Uszkoreit, Ł. Kaiser, "Universal Transformers," arXiv:1807.03819, 2018. [arxiv.org/abs/1807.03819](https://arxiv.org/abs/1807.03819)
6. A. Graves, G. Wayne, I. Danihelka, "Neural Turing Machines," arXiv:1410.5401, 2014. [arxiv.org/abs/1410.5401](https://arxiv.org/abs/1410.5401)
7. Y. Bengio, J. Louradour, R. Collobert, J. Weston, "Curriculum Learning," Proceedings of the 26th International Conference on Machine Learning (ICML), 2009.

## How to cite

B. Goldstein, "Fast Learner: Passing a Hidden Exam After Fewer Lessons, From 2,585,600 to 1,689,600," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #SampleEfficientLearning #DataEfficientAITraining #LearningFromFewExamples #SampleEfficiencyBenchmark #SmallLanguageModels #TrainingEfficiency #LessonsToPassAnExam #HiddenTestSets #LLMTrainingCost #AILearningBenchmark #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [fast-learner.pdf](fast-learner.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
