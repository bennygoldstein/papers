![Two schoolhouses that look alike, one open and one closed with a wax seal. A small robot with a pencil walks to the sealed one while a wind-up toy with a long answer list is stuck outside.](hero.jpg)

Working paper · AI evaluation and benchmark integrity

# The Exam You Can't Cheat: A Sealed Twin School for Testing What an AI Really Learned

Three checks that tell a model that learned the rule from a program that carries the answers, each one tried against a real cheat

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 8 to 15, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:53):** [![The Exam You Can't Cheat explained](https://img.youtube.com/vi/0nURotmNDPc/hqdefault.jpg)](https://youtu.be/0nURotmNDPc)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

A test score says that an AI gave the right answers. It does not say how. A program with the answers built in, a model that memorized the practice questions and a model that learned the rule can all hand in the same paper. This paper reports three checks that tell them apart. Each was tried against a real cheat in December 2026.

**The sealed twin school.** We wrote a program of **1,757 bytes** by hand, with adding and counting built in. It answered all 1,050 questions of our public practice exams and was smaller than any brain that had learned them. We then ran it in a secret twin of the same school, where the digits mean different things, the tasks have new names and the word endings are changed. It scored **0 on words, 0 on numbers and 0 on puzzles**. A brain that learned the twin from random numbers scored 91.3% on puzzles and 97 to 100% on the other subjects.

**The lookup probe.** A fake student that only looks answers up in a table of the practice lines scored 3 to 24 out of 100 on fair fresh exams. On one older exam it scored about 90, which showed that the exam was too easy to trust. A second exam, written by a writer who had never seen the practice wordings, held the probe to 20.9 and 19.8.

**The coin-flip copy.** When a model teaches itself, we count only the gain above a copy that practised with every "right" or "wrong" replaced by a coin flip. That copy gained nothing in code. It gained up to 9 points in math, so math was taken out of the test.

Every number here was tested and measured by Benny Labs. Section 6 gives the main ideas behind each check. The full recipe is available for license.

**Keywords:** AI evaluation, benchmark integrity, data contamination, hidden test sets, benchmark overfitting, LLM benchmarks, shortcut learning, test set leakage, held-out evaluation, AI leaderboards, small language models, trustworthy AI

## 1. Introduction

Benchmarks are how the field decides which AI is better. That only works if a high score means the model can do the task. Often it means something weaker. The test questions may have leaked into the training text, which is called data contamination. The model may have found a shortcut that fits this test and nothing else. Or the method may have been tuned on the test so many times that the test has stopped measuring anything.

We ran into the bluntest form of the problem while building our own tests. Benny Labs keeps public records for small language models, where the smallest brain that passes a school exam wins. In a size contest, the cheapest way to win is not to learn at all. A few lines of ordinary code can add two numbers perfectly, and code that adds is far smaller than a network that has learned to add.

So we wrote that program ourselves and used it to test our exams. It passed. This paper is about what we changed until it failed, and how we checked that an honest learner did not fail with it.

This paper makes three contributions:

- A **sealed twin school** that a program with built-in rules fails completely, and that a real learner learns about as well as the public school (Section 3).

- A **lookup probe** and an **independent second exam** that measure how much of an exam can be passed from memory alone (Section 4).

- A **coin-flip copy** that removes the part of a self-taught gain that did not come from real checking (Section 5).

All three follow one rule. Do not only ask whether the student passed. Build a cheat that should fail, and show that it does.

## 2. Three ways to pass without learning

The three checks answer three different cheats. A test that stops one can be wide open to another.

**Table 1. Three ways to get a good mark without learning, and the check for each.**

| The cheat | How it passes | The check |
|---|---|---|
| Built-in rules | A person writes the skill into the program, so nothing has to be learned | Sealed twin school (Section 3) |
| Memory | The student stores the practice lines and matches exam questions to them | Fresh exams, lookup probe, independent second exam (Section 4) |
| Empty practice | The score rises for reasons that have nothing to do with the feedback the student was given | Coin-flip copy (Section 5) |

## 3. The sealed twin school

### 3.1 The setup

Our practice school is written by a computer program. It has four subjects: words, numbers, facts and puzzles. A line looks like *add 36 56 = 92* or *past glep = gleped*. The brain sees everything before the equals sign and must give what comes after it. A full exam has 1,050 questions. The school and its exams are described in Grow, Shrink, Check.

The rules say that an entry may hold ways to learn, but no knowledge. A rule on paper is not a test, so we needed a way to catch a program that breaks it.

The twin school is made by the same public program with secret changes. The tasks get new names. The meaning of each digit is shuffled, so the mark that stands for "3" in the public school stands for some other number in the twin. Invented words get new endings. The rules underneath stay the same: adding is still adding, and a pattern is still a pattern. Only the surface is new, and nobody outside sees it.

![Two exam desks under one chalkboard of unfamiliar symbols. A wind-up toy holding a card of ready-made answers has a sheet of red crosses. A small robot with a glowing brain has a sheet of green check marks.](twin.jpg)

*Illustration. In the twin, the symbols are new and the rules are the same. A learner can learn them again. A program that carries the old answers cannot.*

### 3.2 The result

The hand-written program was 1,757 bytes, with adding and counting built in. On the public practice exams it answered all 1,050 questions. Every learned brain we had at the time was more than ten times larger. On the exams alone, it would have held the record.

We then ran the same program on the sealed twin. Table 2 shows both runs, next to a brain that learned the twin from random numbers.

**Table 2. A hand-written program and a learned brain, in the public school and in the sealed twin. Measured December 8 to 9, 2026.**

| Who | Size | School | Words | Numbers | Puzzles | Facts |
|---|---|---|---|---|---|---|
| Hand-written program | 1,757 bytes | Public |
| Hand-written program | 1,757 bytes | Sealed twin | 0 | 0 | 0 | 150 of 150 |
| Learned brain, trained on the twin | 29,192 bytes | Sealed twin | 91.3% | 97 to 100% |

The program kept its mark only in facts. That is expected. Facts are the one subject that is memory by design: an invented fact cannot be worked out, only remembered, so the facts are in the library on purpose. In every subject that needs a rule, the program scored nothing.

The learned brain is the other half of the test. A twin that everybody fails proves nothing. A brain of fixed size, trained on the twin from random numbers, scored 97 to 100% on words, numbers and facts and 91.3% on puzzles. That was the level our brains had reached in the public school at the time: a fixed brain of 28,856 bytes scored 94% on puzzles there in the same set of runs. Neither had reached the 95% pass mark on puzzles yet. What matters here is that the twin was no harder for an honest learner than the public school.

Since then the twin has been part of the rules for the Growing Brain record. Later work points the same way. In Grow, Shrink, Check, the same recipe was run in a second school with different words, signs and facts. Two of three brains passed all three exams there, at 24,072 and 33,220 bytes, and the third missed by a single question.

## 4. Fresh exams and the lookup probe

### 4.1 The setup

The twin stops rules that a person wrote in. It does not stop memory. A network can learn the practice lines by heart and match exam questions to them without understanding either. The next checks were built for a second, harder school of eleven lessons.

Every lesson in that school now has three things.

- **A sealed fresh exam.** The questions are asked in wordings that practice never used. The exam is frozen and sealed with a fingerprint, and the pass rule is written down before any brain is scored.

- **A lookup probe.** This is a fake student with no model inside. It answers only from a table of the practice lines. A fair exam must give it a low score.

- **An independent second exam.** A second set of questions comes from a writer who never saw the grammar that produces the practice wordings. It cannot share the habits of the first exam, because its writer did not know them.

![A boxy robot built from a filing cabinet searches its drawers of index cards at an exam desk. A dial on the desk points low and a sealed envelope lies beside it.](probe.jpg)

*Illustration. The lookup probe has a drawer for every practice line and nothing else. On a fair exam it should find very little.*

### 4.2 The result

**Table 3. What the lookup probe scored, out of 100. Measured December 14 to 15, 2026. Lower is better for the exam.**

| Exam | Lookup probe score | What it shows |
|---|---|---|
| Older Lesson 7 exam | about 90 | Too easy: memory alone nearly passes it |
| Fair fresh exams | 3 to 24 | Memory alone gets almost nowhere |
| Lesson 7, independent second exam | 20.9 and 19.8 | The repaired lesson now holds |
| Memory lessons (facts, tables), second exam | 32 at most | Even where recall is the skill, the table is not enough |

![Bar chart of the lookup probe score out of 100. Older Lesson 7 exam about 90. Fair fresh exams 3 to 24. Lesson 7 independent second exam 20.9 and 19.8. Memory lessons second exam at most 32.](chart1.png)

*Figure 1. The lookup probe on four kinds of exam. The amber bar is the exam that memory nearly passed. The blue bars are exams written so that memory is not enough.*

The probe did its job the first time it ran. The older Lesson 7 exam had looked fine. The probe scored about 90 on it with no model at all, so a pass on that exam was worth very little. The lesson's second exam asks the questions in reverse and uses invented names, and the probe scores about 20.

The lessons that test recall needed more care. In a facts lesson, remembering is the skill, so a table of the practice lines should do well. The second exams for those lessons ask about made-up names in new wordings. The probe reaches 32 at most.

New wordings are only new if they are checked. Before a wording goes into an exam or into practice, an audit compares it with the other side and drops close copies. The audits removed a large share: 1,744 of 11,003 candidate wordings in one pass, and 3,786 of 16,603 in another. Without the audit, each of those would have gone in as a "new" wording.

## 5. The coin-flip copy

### 5.1 The setup

The third cheat is the quietest, and nobody has to intend it. In our Self-Teacher test, a small open model (OLMo-2 1B) gets no data. It writes its own practice problems, tries them, and a checker says which answers are right. It studies its own right answers and repeats. Afterwards it scores higher on a hidden exam.

But was it the checking that taught it? Practising almost anything can lift a score a little. So the whole program is run a second time, exactly the same, except that every "right" or "wrong" from the checker is replaced by a coin flip. Whatever that copy gains did not come from real feedback. The score for each subject is the practised model's mark minus the better of two marks: the untouched model's, and the coin-flip copy's.

![Two identical robots practise at two desks. An owl teacher marks the first robot's homework with green check marks and it has a tall stack of stars. A spinning coin marks the second robot's homework and it has a short stack. A ruler measures the difference.](coin.jpg)

*Illustration. Same student, same practice, same hours. One gets real marking and the other gets a coin. Only the difference is counted.*

### 5.2 The result

**Table 4. What the coin-flip copy and the other Self-Teacher checks found. Measured December 2026.**

| Question | What happened |
|---|---|
| Does real checking teach code? | Yes. The practised model gained about 34 to 40 points in code. The coin-flip copy never gained. |
| Does it teach a made-up language? | Yes, less. It gained 8 to 13 points. The coin-flip copy never gained. |
| Is math a fair subject? | Not yet. The coin-flip copy gained up to 9 points in math, so a math gain could not prove learning. Math was removed. |
| Can the code checker be fooled? | No. Strong tests caught 59 of 59 secret wrong programs and accepted 81 of 81 correct ones written another way. Weak tests caught only 17%. |
| Can answers hide inside the entry? | A first checker caught 18 of 20 cheat programs and wrongly flagged 5 of 8 honest ones. A limit on the information an entry carries caught all 20 and flagged none. |

The first record on this test is a score of **24.1**: code rose by 40.1 points and the made-up language by 8.0, both counted above the coin-flip copy, over two fresh exam editions and two runs each.

The math row matters most. Without the coin-flip copy we would have reported a math gain, and part of it would not have been real.

## 6. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **Change the surface, keep the rule.** The twin comes from the same program as the public school, so it is exactly as hard. Only the things a person could write down beforehand are changed: what each digit stands for, what each task is called, how words end.

- **Keep the changes sealed.** The twin is never published. An entrant can practise on the public school as much as they like, and still cannot know which digit will mean "3" on the day.

- **Train in the twin as well as testing in it.** The entry learns the twin from scratch with its own program. A real learning method works again. Knowledge that was carried in is now wrong.

- **Build the dumbest cheat for every exam.** A table of the practice lines takes minutes to make. Its score is how much of the exam is memory, and a fair exam keeps it low.

- **Let a stranger write the second exam.** An exam writer who knows the practice grammar repeats its habits without noticing. One who never saw it cannot.

- **Seal first, score second.** The exam is frozen with a fingerprint, and the pass rule is written before any brain sits it. The audit programs print counts only, so running one does not show anyone the questions.

- **Subtract the coin.** For anything a model teaches itself, run the same practice with random feedback and count only what is left over.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. On the live record pages

These checks are in daily use on the Benny Labs record pages.

- **Hidden exam and fresh editions.** A Growing Brain record must score 95% or more on the hidden exam of every stage. The current mark, 33,620 bytes, comes from three runs from scratch that all passed the hidden exam and two fresh exam editions.

- **The largest run counts.** Each entry is run from scratch twice. Both runs must pass and the larger size is used, so one lucky run cannot take a record.

- **The twin at every growth.** When a brain adds a new part, it is tested on the twin just before and just after. If the public score rises and the twin score does not, the new part is memorizing word shapes.

- **Exams judge, they do not choose.** A brain picks its own best version with a separate practice check. The hidden exams are used only to judge what that check picked.

- **Fresh hidden sets elsewhere.** The other record pages follow the same habit: a memory record is checked on three hidden tests, and a token record is checked again on a fresh set of hidden questions.

## 8. What did not work, and limits

- **One of our own exams was too easy.** The older Lesson 7 exam gave about 90 to a lookup table. We found it only because the probe exists. Any exam that has not met a probe should be treated as unproven.

- **Two small leaks.** About 30 fresh exam questions were seen in a score file while the sealed exams were being built. We disclose it here. Sealing an exam is a matter of care, and it can fail in small ways.

- **The twin needed repair.** Its first build had 77 lines that came out too long and had to be fixed. A twin has to be checked as carefully as the school it copies.

- **Few puzzle kinds so far.** The practice runs in Section 3 used two kinds of puzzle. The full school has five. The twin result is measured on the smaller set.

- **One cheat, one learner.** The twin was tried against one hand-written program and one learned brain. A cleverer cheat could carry a way to work out the secret changes from the library. That is a kind of learning, but a narrow one, and the twin alone would not catch it. Reading the code of a record-breaking entry stays part of the rules.

- **Reworded leaks are hard to catch.** Searching a practice log for an exam question word for word is easy. Searching for the same question in new words gave false alarms 45% of the time. A stronger matching key cut that to 3% and is still being tested.

- **Our own schools.** Everything here was measured on small schools that we wrote. The checks are simple enough to carry to larger benchmarks, but we have not done that.

## 9. Related work

The worry that benchmark scores overstate ability is well documented. Recht and others [1] rebuilt the ImageNet test set with the original method and saw accuracy fall across models. Geirhos and others [2] gave the name shortcut learning to models that solve a test by a route that does not carry over. Zhang and others [3] showed that deep networks can fit labels that are pure noise, so a good fit alone proves little. Our coin-flip copy uses the same idea as a control. Dwork and others [4] showed how reusing one held-out set to make choices wears it out. That is the reason our exams only judge and never choose.

Several groups have built tests that resist memory. Contrast sets [5] and CheckList [6] change test items by hand in small ways that should change the answer. Dynabench [7] keeps collecting new items against the current models. For language models, GSM1k [8] wrote fresh grade-school math problems to measure contamination, and GSM-Symbolic [9] changed the names and numbers in existing problems and saw scores drop. Chollet [10] argued that skill should be measured on tasks the developer could not prepare for.

Our twin is closest to GSM-Symbolic, with two differences. It changes the meaning of the symbols themselves, not only the values in a question. And the student is retrained inside the twin, so what is tested is the method of learning. A fixed set of answers has no way to pass. We do not claim that hidden test sets or perturbed items are new. What we add is three small controls, each shown working against a cheat that had already passed.

## 10. Conclusion

A program of 1,757 bytes with the answers built in passed every public exam we had, and it scored zero on words, numbers and puzzles in a sealed twin of the same school. A brain that really learned did about as well in the twin as in the public school. A student made of nothing but a lookup table scored about 90 on an exam we had trusted, and 3 to 24 on exams written properly. A model that practised against coin flips gained up to 9 points in math, so we stopped counting math.

In each case the finding came from the cheat, not from the student. That is our advice to anyone who keeps a benchmark: for every exam, build the thing that should fail it, and publish its score beside the real ones.

## 11. About Benny Labs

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

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams build tests that cannot be gamed, shrink models, cut token costs, speed up inference and test what quantization really costs in right answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. B. Recht, R. Roelofs, L. Schmidt, V. Shankar, "Do ImageNet Classifiers Generalize to ImageNet?" arXiv:1902.10811, 2019. [arxiv.org/abs/1902.10811](https://arxiv.org/abs/1902.10811)
2. R. Geirhos, J.-H. Jacobsen, C. Michaelis, R. Zemel, and others, "Shortcut Learning in Deep Neural Networks," arXiv:2004.07780, 2020. [arxiv.org/abs/2004.07780](https://arxiv.org/abs/2004.07780)
3. C. Zhang, S. Bengio, M. Hardt, B. Recht, O. Vinyals, "Understanding Deep Learning Requires Rethinking Generalization," arXiv:1611.03530, 2016. [arxiv.org/abs/1611.03530](https://arxiv.org/abs/1611.03530)
4. C. Dwork, V. Feldman, M. Hardt, T. Pitassi, O. Reingold, A. Roth, "The Reusable Holdout: Preserving Validity in Adaptive Data Analysis," Science, vol. 349, no. 6248, 2015.
5. M. Gardner, Y. Artzi, V. Basmova, J. Berant, and others, "Evaluating Models' Local Decision Boundaries via Contrast Sets," arXiv:2004.02709, 2020. [arxiv.org/abs/2004.02709](https://arxiv.org/abs/2004.02709)
6. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," arXiv:2005.04118, 2020. [arxiv.org/abs/2005.04118](https://arxiv.org/abs/2005.04118)
7. D. Kiela, M. Bartolo, Y. Nie, D. Kaushik, and others, "Dynabench: Rethinking Benchmarking in NLP," arXiv:2104.14337, 2021. [arxiv.org/abs/2104.14337](https://arxiv.org/abs/2104.14337)
8. H. Zhang, J. Da, D. Lee, V. Robinson, and others, "A Careful Examination of Large Language Model Performance on Grade School Arithmetic," arXiv:2405.00332, 2024. [arxiv.org/abs/2405.00332](https://arxiv.org/abs/2405.00332)
9. I. Mirzadeh, K. Alizadeh, H. Shahrokhi, O. Tuzel, S. Bengio, M. Farajtabar, "GSM-Symbolic: Understanding the Limitations of Mathematical Reasoning in Large Language Models," arXiv:2410.05229, 2024. [arxiv.org/abs/2410.05229](https://arxiv.org/abs/2410.05229)
10. F. Chollet, "On the Measure of Intelligence," arXiv:1911.01547, 2019. [arxiv.org/abs/1911.01547](https://arxiv.org/abs/1911.01547)

## How to cite

B. Goldstein, "The Exam You Can't Cheat: A Sealed Twin School for Testing What an AI Really Learned," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on machines owned or rented by Benny Labs. No model publisher or other party supported this work. We wrote the schools, the exams and the cheats ourselves, and the recipe is given only in outline, as stated in Section 8.

Keywords: #AIEvaluation #BenchmarkIntegrity #DataContamination #HiddenTestSets #BenchmarkOverfitting #LLMBenchmarks #ShortcutLearning #TestSetLeakage #HeldOutEvaluation #AILeaderboards #SmallLanguageModels #TrustworthyAI

---

PDF: [sealed-exam.pdf](sealed-exam.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
