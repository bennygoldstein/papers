![A tall friendly robot teacher at a chalkboard hands a row of lesson cards, sorted from small to large, to one small robot student at a wooden school desk. A sealed exam envelope lies beside the desk. Labels read: Same student, Same hidden exam, Better lessons.](hero.jpg)

Working paper · Curriculum learning and data-efficient training

# The Good Teacher: Lesson Order That Trains a Language Model with 9 to 12 Times Fewer Lessons

The student never changes and the exam never changes. Only the lessons, and the order they come in, decide how fast it learns

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 11 to 14, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:56):** [![The Good Teacher explained](https://img.youtube.com/vi/Og70wW0FrWM/hqdefault.jpg)](https://youtu.be/Og70wW0FrWM)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

"If the pupil doesn't learn well, it's the teacher's fault." We turned that saying into a measurement. One small language model, the student, is fixed: the same brain, the same starting numbers, the same training recipe. One hidden exam is fixed. The only thing that may change is the teaching: which lessons the student is shown and in what order. The score is the number of lessons it takes to reach 90% on the hidden exam. Fewer is better.

Lessons in random order needed 16.4 million. Short lessons first, then longer ones, needed **5.17 million**, about 3 times fewer. A teacher that lets a private twin of the student try the lessons first, and passes on the hard ones, needed **2.89 million**, and a later version **2.52 million** (the middle of 12 runs, all 12 passing on fresh questions).

In a second set of tests we stacked three ideas: a lesson plan, four rival brains that learn side by side, and a notebook of recent mistakes. Together they reached 90% in **691,200 lessons**, against 6.1 to 8.1 million for the same plan with one ordinary brain: **9 to 12 times fewer**. On a real language model of 360 million parameters, the lesson plan alone cut the lessons to the 70% mark by about half. And in a one-hour training run, moving new facts to the end of the hour lifted the score from 71.6 to 83.4.

Every number here was tested and measured by Benny Labs in December 2026. Section 5 gives the main ideas. Section 6 lists what did not work. The full recipe is available for license.

**Keywords:** curriculum learning, data-efficient training, machine teaching, sample efficiency, small language models, hard example mining, lesson order, training efficiency, active learning, LLM training cost, efficient AI, AI efficiency benchmarks

## 1. Introduction

Training an AI model costs months of rented machines, and much of that time goes to lessons that teach little. Most research answers with a better brain or more data. This paper holds the brain still and asks a teacher's question: with the same student, how much does the teaching alone matter?

The answer turned out to be large. Between the worst and the best teaching we measured, the same student needed several times fewer lessons to reach the same mark on the same exam. Nothing about the student changed.

Most AI contests fix the data and let people change the model. Our Good Teacher benchmark does the opposite. The research field called machine teaching studies this question mostly on paper; here it is measured, with a fixed student, a hidden exam and repeat runs.

This paper makes four contributions:

- A strict way to score teaching: one fixed student, one hidden exam, lessons counted with repeats (Section 2).

- Three steps of better teaching on that student, from 16.4 million lessons down to 2.52 million (Sections 4.1 and 4.2).

- A stack of plan, rivals and mistake notebook that reaches 90% in 691,200 lessons, 9 to 12 times fewer than the plan with one brain, with a check on a real 360-million-parameter model (Sections 4.3 and 4.4).

- An honest list of the teaching tricks that did not help (Section 6).

## 2. The student, the subject and the exam

**The student.** A small transformer of about 1.8 million numbers. It starts from random numbers and knows nothing. Its training recipe is fixed: 512 lessons per step, the AdamW optimizer, learning rate 0.0003. Nobody may change the student, its starting numbers or the recipe.

**The subject.** Tock is a tiny made-up calculator language: digits and six words (add, mul, sub, dup, swap, drop). A lesson is one Tock program with its true answer, the number left at the end. Because Tock is invented, the student cannot lean on anything learned elsewhere.

**The exam.** The hidden exam is made of programs 10 to 12 steps long. No exam program, and nothing copied from the exam, may appear in a lesson. There are three pass marks: 50%, 70% and 90%. This paper reports mostly the hardest one, 90%.

**Table 1. How teaching is scored.**

| Rule | What it means |
|---|---|
| Score | Lessons the student has seen when it first reaches the pass mark. Repeats count. |
| Checks | The exam is given every 25,600 lessons, so every score is a multiple of 25,600. |
| Repeat runs | Each teacher is run several times. The middle run counts, not the best. |
| Fresh questions | A record is confirmed on 1,000 fresh programs the teacher never saw. |
| Record step | A new record must be at least 10% under the old one. |

## 3. What the teacher may change

A teacher hands in a lesson plan: lessons in an order. It may repeat lessons, mix easy and hard, or come back to old ones. We tested four kinds of teaching, each building on the one before.

- **Random order.** Programs of all lengths, shuffled. This is the plain baseline.

- **Short to long.** Short programs first, then longer ones, ending on the hard step.

- **Shadow Teacher.** A private twin of the student tries candidate lessons first, and the teacher passes on the ones the twin finds hard.

- **The stack.** A lesson plan, four rival brains that learn side by side, and a notebook that brings back recent mistakes.

![A small robot climbs a staircase made of paper lesson strips. Each step is a little longer than the one before. At the top waits a sealed exam envelope. Labels read: Short lessons first, Then longer, Hidden exam.](order.jpg)

*Illustration. Short to long. Each lesson is a small step up from the last.*

## 4. Results

### 4.1 Order: short lessons first

With lessons in random order, the student needed 16.4 million lessons to reach 90%. With short programs first and longer ones after, it needed **5,171,200**, about 3 times fewer. The first marks on the three levels were 537,600 lessons for 50%, 1,587,200 for 70% and 5,171,200 for 90%.

A second finding mattered as much as the order. **What you show matters more than when you show it.** Our first lesson maker wasted many lessons on programs whose answer is simply their last digit. When it stopped making those, the student scored 66.5% instead of 53% with the same effort. Clever reordering on top of that changed little (Section 6).

### 4.2 Picking: let a twin find the hard lessons

The next step came from a teacher that chooses lessons by how hard they are for this student, right now. It cannot ask the judged student, so it keeps a twin (Section 5). Table 2 and Figure 1 show the path of the 90% record.

**Table 2. Lessons to reach 90% on the hidden exam. Same student, same exam, four teachers.**

| Teacher | Lessons to 90% | Against random order | How it was confirmed |
|---|---|---|---|
| Random order | 16.4 million | 1 time | Baseline |
| Short to long | 5,171,200 | about 3 times fewer | First record |
| Shadow Teacher | 2,892,800 | about 5.7 times fewer | Middle of 3 runs, 1,000 fresh programs |
| Shadow Teacher, twin picks every lesson | 2,521,600 | about 6.5 times fewer | Middle of 12 runs; all 12 reached 90% on 1,000 fresh programs |

![Bar chart of lessons needed to reach 90 percent on the hidden exam: random order 16.4 million, short to long 5.17 million, Shadow Teacher 2.89 million, Shadow Teacher where the twin picks every lesson 2.52 million.](chart1.png)

*Figure 1. The same student and the same hidden exam under four teachers. Only the lessons and their order differ.*

The Shadow Teacher also set the marks on the easier levels: 256,000 lessons for 50% and 665,600 for 70%, each the middle of 3 runs and confirmed on fresh programs.

![Behind a folding screen a small robot, the twin, tries a pile of lesson cards and sorts them into trays. A tall robot teacher carries one tray to an identical small robot at a school desk. Labels read: Twin tries first, Hard ones chosen, Real student learns.](shadow.jpg)

*Illustration. The Shadow Teacher. A twin tries the lessons first, so the real student gets the ones worth its time.*

**How hard should a lesson be?** One test compared three aims on three runs each (Table 3). Aiming at easy lessons started fast and then took about twice as long to finish, because easy lessons stop teaching. Aiming at lessons the twin gets right only some of the time was fastest early, with 47% fewer lessons to the first mark, 16% fewer to the second, and about level at the finish.

**Table 3. How hard should the chosen lessons be? Lessons to each pass mark, middle of 3 runs.**

| The teacher aims at | To 50% | To 70% | To 90% |
|---|---|---|---|
| The hardest lessons | 486,400 | 819,200 | 2,995,200 |
| Easy lessons | 384,000 | 1,254,400 | 6,144,000 |
| Hard but doable lessons | 256,000 | 691,200 | 2,918,400 |

### 4.3 The stack: plan, rivals and a mistake notebook

A second set of tests asked whether three separate ideas add up. These tests have their own baselines, so the numbers in Table 4 should be compared with each other, not with Table 2.

**Table 4. Stacking tests. Lessons to reach 90% on the hidden exam.**

| What was used | Lessons to 90% |
|---|---|
| Lesson plan, one ordinary brain | 6.1 to 8.1 million |
| Four rival brains, no plan | 2.2 million |
| Simple short-to-long plan + four rivals | 1.8 million |
| Lesson plan + four rivals | 870,400 (a second run: 1,254,400) |
| **Lesson plan + four rivals + mistake notebook** | **691,200** |

The full stack reached 90% in **691,200 lessons**. The same plan with one ordinary brain needed 6.1 to 8.1 million, so the stack used **9 to 12 times fewer lessons**. The plan is the key part: the same four rivals with a simple short-to-long plan needed 1.8 million, about twice as many as with the better plan.

The notebook brings back mistakes the student made recently. Adding it cut the count from 870,400 to 691,200, which is 21% fewer lessons. Of those, 518,784 were new lessons, 40% fewer new lessons than without the notebook. The rest were repeats of what had gone wrong.

![A tall robot teacher feeds one stream of lesson cards to four small robot students sitting at four desks. On the front desk lies an open notebook with entries circled in red. Labels read: Lesson plan, Four rivals, Mistake notebook.](stack.jpg)

*Illustration. The stack. One plan, four rivals, and a notebook of what went wrong.*

### 4.4 A real language model

Tock is a toy subject, so we tried the lesson plan on a real language model of 360 million parameters. With lessons in random order it reached 70% after 1.05 to 1.24 million lessons. With the lesson plan it got there after 550,000 to 576,000, **about half**.

The other two parts did not carry over. Plan plus notebook needed 627,000 to 781,000 lessons, more than the plan alone. Adding rivals cost four times the computing and was no better. On the larger model, the plan is the part that pays.

### 4.5 Order inside a one-hour run

Lesson order also matters when the limit is time. In our Fast Learning test a brain is trained from scratch for one hour on one rented H100 graphics card, then sits an exam whose score subtracts what guessing alone would get. The first mark was 71.6 (words 91, sense 68, newly taught facts 56).

The exam includes made-up facts that are created when the timer starts, so the brain can only know them from that hour. When these facts were shown 30 times late in training, the brain got 35% of them right, against 1.7% for facts it was never taught. A few showings early in the hour were not learned at all.

So we moved all the new facts into the last tenth of the hour. The score rose from **71.6 to 83.4**. A repeat run scored 87.6, and the mark counts the lower of the two. The price is visible: taught facts rose from about 69 to 89, but the words score fell to 70. Late lessons are remembered best, and they push a little of the earlier learning aside.

## 5. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **Do not waste lessons.** Before any ordering, the lesson maker stops producing problems the student can answer by a shortcut, such as programs whose answer is just their last digit. Every lesson has to need the skill.

- **Short first, long last.** The plan starts with short programs and moves to longer ones, and it ends on the hard step. Lessons are made the same way the exam makes its questions, so nothing the student practises is off target.

- **A twin behind a screen.** The teacher trains its own copy of the student from a different random start. The judged student never shapes the plan; only the twin does. Whatever the twin finds hard, the real student probably will too.

- **Draw many, hand over some.** For each step the teacher draws more candidate lessons than it needs. The twin tries them, and the teacher hands over mostly the hard ones, plus some chosen at random so the student keeps seeing the whole range.

- **Hard but doable.** The best lessons are the ones the twin gets right only some of the time. Too easy teaches nothing new, and Table 3 shows how much that slows the finish.

- **Rivals.** Four brains learn the same lessons side by side, and the first to pass counts. The plan and the rivals multiply: each alone is far behind the two together.

- **The mistake notebook.** Part of every step is set aside to re-teach what the student got wrong lately, an idea carried over from our Learn from Hurt work. We call it the hurt notebook.

- **New facts go last.** In a run with a fixed clock, facts that must be remembered are packed near the end, where they are least likely to be overwritten.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 6. What did not work

Most of what we tried failed. These results matter as much as the wins, because they say where not to spend lessons.

- **Reordering tricks on the first teacher.** Spaced review boxes cost 5 points. Stitching short programs together cost 5.5. Short review items, and moving up only when the student is ready, both tied. None passed our bar of 3 points.

- **A ladder of program beginnings.** Teaching the first part of a program, then a longer part, needed 8.6 to 9.7 million lessons. The short beginnings crowded out practice on full-length programs.

- **Warming up on plain lessons** before the twin starts picking was 6% worse. Bigger piles of candidates, hardest-first with no aim, wrong-answers-first and plain replay of old lessons also lost; replay was about twice as slow.

- **Showing part of the answer** and then less of it over time was 65% worse than the plan with rivals (1,433,600 lessons).

- **More on top of the stack.** Rivals that copy the leader (1,075,200), rivals plus picking the hard ones (1,459,200) and all three add-ons together (972,800) were worse than plan and rivals alone.

- **In the one-hour run,** blending saved copies of the brain, a longer slow-down at the end, far more repeats of each fact and bigger batches did not help.

- **Short to long has a ceiling of its own.** After the 5.17 million mark, new tries with order alone landed between 4.6 and 5.8 million. The next gain needed a different idea, the twin.

## 7. Related work

Starting small is an old idea. Elman [1] showed that a network can learn grammar better when it begins with simple input, and Bengio and others [2] named the field curriculum learning. Self-paced learning [3] lets the learner choose easy examples first. Graves and others [4] built teachers that pick the next task automatically. The saying "hard but doable" goes back to Vygotsky's zone of proximal development [5].

Choosing lessons by difficulty is also well studied. Online batch selection [6] and online hard example mining [7] train on the examples with the highest loss. Prioritized experience replay [8] brings back the experiences a learner got most wrong, the same instinct as our mistake notebook. The closest to our twin is the work of Mindermann and others [9], who use a second small model to choose points that are learnable and not yet learnt. Running several learners side by side is related to population based training [10].

Machine teaching [11] and learning to teach [12] study the teacher as the thing to design. BabyLM [13] fixes the data and lets entrants change the model; dataset distillation [14] shrinks the data itself, mostly for images. None of these ideas is new here and we do not claim them as such. What we add is a fixed student, a hidden exam, a count of lessons as the single score, and a full report of which combinations helped and which did not.

## 8. Scope and limits

- **The main subject is a toy.** Tock is a tiny made-up language and the student has about 1.8 million numbers. The 9 to 12 times saving was measured there, not on a large model.

- **The real-model check is partial.** On the 360-million-parameter model the plan alone halved the lessons to 70%. The notebook and the rivals did not help there, and we did not measure the 90% mark.

- **Lessons are not computing.** The score counts lessons. The twin has to be trained too, and four rivals use about four times the computing per lesson. Where data is scarce and computing is cheap this is a good trade; elsewhere it may not be.

- **Few runs.** Most marks are the middle of 3 runs. Only the 2,521,600 mark rests on 12. The stacking tests rest on fewer runs, and the 5.17 million mark was not re-checked on fresh programs.

- **Two sets of tests.** Tables 2 and 4 come from different test benches with different baselines. We do not multiply their savings together.

- **The one-hour result has a cost.** It raised the total and the facts score and lowered the words score, and its exam is noisy enough that we count the lower of two runs.

- **Our own tests.** We built the student, the subject and the exams, and the recipe is given here only in outline.

## 9. Conclusion

The same small language model, facing the same hidden exam, needed 16.4 million lessons under a careless teacher and 2.52 million under a careful one. With a lesson plan, four rivals and a mistake notebook, it reached 90% in 691,200 lessons, 9 to 12 times fewer than the same plan with one brain. On a real 360-million-parameter model the plan alone cut the lessons by about half.

The advice from these tests is short. First stop wasting lessons. Then go from short to long. Then let a twin find what is hard but doable, and bring back recent mistakes. A student can only learn as well as the teacher teaches, and here the teaching alone was worth several times the lessons.

Related Benny Labs papers: Grow, Shrink, Check, Brain Splitting and One Brain, Many Machines. All papers are on the research page.

## 10. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and train with fewer lessons. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. J. L. Elman, "Learning and development in neural networks: the importance of starting small," Cognition, vol. 48, no. 1, pp. 71-99, 1993.
2. Y. Bengio, J. Louradour, R. Collobert, J. Weston, "Curriculum Learning," Proceedings of the 26th International Conference on Machine Learning (ICML), 2009.
3. M. P. Kumar, B. Packer, D. Koller, "Self-Paced Learning for Latent Variable Models," Advances in Neural Information Processing Systems (NeurIPS), 2010.
4. A. Graves, M. G. Bellemare, J. Menick, R. Munos, K. Kavukcuoglu, "Automated Curriculum Learning for Neural Networks," arXiv:1704.03003, 2017. [arxiv.org/abs/1704.03003](https://arxiv.org/abs/1704.03003)
5. L. S. Vygotsky, "Mind in Society: The Development of Higher Psychological Processes," Harvard University Press, 1978.
6. I. Loshchilov, F. Hutter, "Online Batch Selection for Faster Training of Neural Networks," arXiv:1511.06343, 2015. [arxiv.org/abs/1511.06343](https://arxiv.org/abs/1511.06343)
7. A. Shrivastava, A. Gupta, R. Girshick, "Training Region-based Object Detectors with Online Hard Example Mining," arXiv:1604.03540, 2016. [arxiv.org/abs/1604.03540](https://arxiv.org/abs/1604.03540)
8. T. Schaul, J. Quan, I. Antonoglou, D. Silver, "Prioritized Experience Replay," arXiv:1511.05952, 2015. [arxiv.org/abs/1511.05952](https://arxiv.org/abs/1511.05952)
9. S. Mindermann, J. Brauner, M. Razzak, and others, "Prioritized Training on Points that are Learnable, Worth Learning, and Not Yet Learnt," arXiv:2206.07137, 2022. [arxiv.org/abs/2206.07137](https://arxiv.org/abs/2206.07137)
10. M. Jaderberg, V. Dalibard, S. Osindero, and others, "Population Based Training of Neural Networks," arXiv:1711.09846, 2017. [arxiv.org/abs/1711.09846](https://arxiv.org/abs/1711.09846)
11. X. Zhu, "Machine Teaching: An Inverse Problem to Machine Learning and an Approach Toward Optimal Education," Proceedings of the AAAI Conference on Artificial Intelligence, 2015.
12. Y. Fan, F. Tian, T. Qin, X.-Y. Li, T.-Y. Liu, "Learning to Teach," arXiv:1805.03643, 2018. [arxiv.org/abs/1805.03643](https://arxiv.org/abs/1805.03643)
13. A. Warstadt, L. Choshen, A. Mueller, and others, "Call for Papers - The BabyLM Challenge: Sample-efficient pretraining on a developmentally plausible corpus," arXiv:2301.11796, 2023. [arxiv.org/abs/2301.11796](https://arxiv.org/abs/2301.11796)
14. T. Wang, J.-Y. Zhu, A. Torralba, A. A. Efros, "Dataset Distillation," arXiv:1811.10959, 2018. [arxiv.org/abs/1811.10959](https://arxiv.org/abs/1811.10959)

## How to cite

B. Goldstein, "The Good Teacher: Lesson Order That Trains a Language Model with 9 to 12 Times Fewer Lessons," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 8.

Keywords: #CurriculumLearning #DataEfficientTraining #MachineTeaching #SampleEfficiency #SmallLanguageModels #HardExampleMining #LessonOrder #TrainingEfficiency #ActiveLearning #LLMTrainingCost #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [good-teacher.pdf](good-teacher.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
