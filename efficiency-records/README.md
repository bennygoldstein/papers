Working paper · AI efficiency benchmarks and leaderboards

# AI Efficiency Records: Eleven Benchmarks, One Number Each

Eleven public tests of efficient AI, each boiled down to one number, each checked on questions the entry never saw

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 16, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:58):** [![Efficiency Records explained](https://img.youtube.com/vi/-HPjoaykz9I/hqdefault.jpg)](https://youtu.be/-HPjoaykz9I)

## Abstract

Claims about efficient AI are hard to compare: "twice as fast" on whose machine, "smaller" as a file or in memory? Benny Labs ran eleven public tests that each turned one kind of efficiency into one number: tokens per right answer, seconds per 1,000 questions, bytes of memory, lessons to pass, hurts while learning, and more. Every number is measured on questions the entry has never seen. This paper puts all eleven records side by side.

Between December 9 and 16, 2026, every one of the eleven records moved past its starting number, by between **1.3 and 16.5 times**. Tokens per right answer fell from **16,077 to 1,163** (93% less). Checker questions for an empty brain to teach itself a small language fell from **13.2 million to 0.80 million**. Peak memory for a model that passes a school test fell from **2.02 GB to 0.632 GB**. A small model learning new facts in its own weights rose from **8.5 to 40.5**, and a reader of a million-word book rose from **37.0 to 78.4**.

The tests share four rules: one number that does not depend on the entrant's computer, hidden tests, a set step a new record must clear, and results that are public while methods stay private. Four scores had to be rewritten after our own tests or a review of the rules showed that a shortcut could win, and we list them, along with the results that did not hold up.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** AI efficiency records, AI leaderboard, LLM benchmark results, reduce LLM token usage, faster LLM inference, model compression, LLM long memory, continual learning, sample-efficient learning, benchmark gaming, efficient AI, AI efficiency benchmarks

![A small friendly robot walks along a workbench of simple measuring tools, a stopwatch, a balance scale, a measuring tape, a book and a sealed envelope, writing one mark beside each. It stands for eleven tests that each end in one number. Labels read: one number each, hidden tests, a set step.](hero.jpg)

## 1. Introduction

"Faster", "smaller" and "cheaper" are easy words to write and hard ones to check. Faster on which computer? Smaller as a file, or in memory while the model answers?

Benny Labs set up eleven public tests to pin these words down. Each turns one kind of efficiency into a single number, fixes the rules and keeps the questions hidden. Our own entries set the first numbers and every record in this paper between December 9 and 16, 2026. Several tests have their own paper. This one does not retell them: it puts the eleven records on one page and looks at what the tests share.

This paper makes three contributions:

- One table and one chart of all eleven records: starting number, record, date and change.

- A short account of each test: what it measures, the one number, and how its record was checked.

- A plain list of the scores rewritten because a shortcut could win, and of the results that did not hold up.

As in the papers themselves, the methods behind the records stay private. This paper reports what was measured, not how any record was reached.

## 2. The test

The records page lists four rules that every test follows. **One number:** a single score that does not depend on how fast the entrant's own computer is. **Hidden tests:** entries run on our standard machine against questions they have never seen, and many records are checked again on fresh question sets. **A real margin:** a new record must clear the old one by a set step. **Results public, methods private:** every score, date and test is published; the method may stay secret.

**The starting number** is the starting point each test's own page names: our first entry or first record, or, for Short Road, the plain model "as it comes". For Learn from Hurt we use the first learner that mastered every world, because our very first one did not. **The change** is the record minus the starting number, as a share of the starting number. **Times better** is the starting number over the record when lower wins, and the record over the starting number when higher wins. It puts all eleven on one scale.

![One small robot holds an open practice workbook while another hands it a wax-sealed envelope, and a little machine prints a fresh stack of question sheets behind them. The practice is public, the exam is new. Labels read: practice set, sealed exam, fresh questions.](sealed.jpg)

*Illustration. Practice in public, records in private. Every board checks a record on questions the entry has never seen, and many check it again on a second fresh set.*

## 3. Results

### 3.1 All eleven records

Table 1 is the whole set. Every record was set by Benny Labs and is shown in its research paper.

**Table 1. Starting number, record, date and change for all eleven tests, December 2026, with the step a new record must clear.**

| Test | Starting number | Record | Record date | Change | Times better | Record step |
|---|---|---|---|---|---|---|
| Long Memory | 37.0 (Dec 11) | **78.4** | Dec 16 | +112% | 2.1 | 3 points |
| Never Forget | 8.5 (Dec 10) | **40.5** | Dec 16 | +376% | 4.8 | 1 point |
| Short Road | 16,077 (plain model) | **1,163** | Dec 14 | -92.8% | 13.8 | 1% |
| Tiny Brain (Grade School) | 2.02 GB (Dec 9) | **0.632 GB** | Dec 15 | -68.8% | 3.2 | 5% |
| Fastest Brain (Grade School) | 210 s (Dec 10) | **110 s** | Dec 14 | -47.6% | 1.9 | 5% |
| Learn from Hurt | 51.5 (Dec 12) | **17** | Dec 15 | -67.0% | 3.0 | not set |
| Good Teacher (Level 3) | 5,171,200 (Dec 11) | **2,521,600** | Dec 14 | -51.2% | 2.1 | 10% |
| Growing Brain (Grade School) | 54,412 bytes (Dec 9) | **33,620 bytes** | Dec 14 | -38.2% | 1.6 | 1% |
| Self-Teacher (From Zero) | 13.2 million (Dec 10) | **0.80 million** | Dec 15 | -93.9% | 16.5 | not stated |
| Fast Learner (Level 3) | 2,201,600 (earlier record) | **1,689,600** | Dec 12 | -23.3% | 1.3 | 10% |
| Brain Splitting (two machines) | 81.5 s (Dec 10) | **50.1 s** | Dec 10 | -38.5% | 1.6 | 5% |

![Horizontal bar chart of how many times better each record is than its test's starting number: Self-Teacher From Zero 16.5, Short Road 13.8, Never Forget 4.8, Tiny Brain 3.2, Learn from Hurt 3.0, Long Memory 2.1, Good Teacher 2.1, Fastest Brain 1.9, Brain Splitting 1.6, Growing Brain 1.6 and Fast Learner 1.3.](chart1.png)

*Figure 1. How far each record moved from its test's starting number, December 9 to 16, 2026. The dashed line marks no change. The units differ from board to board, so this is a picture of progress, not a ranking of difficulty.*

The largest moves came where the start was a plain or blank system: a thinking model run as it comes (Short Road) and a brain that starts empty (Self-Teacher). The smallest came where the start was already a record of ours, as in Fast Learner and Brain Splitting.

### 3.2 Long Memory

A reader sees a made-up book of about a million words once, keeps at most 256 KB of notes, and answers 200 questions from the notes alone. Right is +1, "unknown" 0, wrong -1; a perfect reader scores about 85. Record 0 scored **37.0** on December 11. Record 6 scored **78.4** on December 16 on 20 hidden test books, and the gain held on 20 brand-new books (78.6 against 70.9). See the Long Memory paper.

### 3.3 Never Forget

A model of 135 million weights (SmolLM2-135M) learns 10 lessons of 1,000 made-up facts with nothing kept outside its weights. The score is memory of all ten lessons times the share of everyday knowledge kept. Our first entry scored **8.5** on December 10. The record of **40.5** on December 16 is the lower of two official worlds (40.5 and 41.1), and two fresh check worlds gave 42.1 and 44.3. See the Never Forget paper.

### 3.4 Short Road

The open model Qwen3.5-9B, weights unchanged, answers a sealed set of number problems three times each, 600 answers in all. The score is every token written, plus 8,192 for each miss, per right answer. The plain model is the starting line at **16,077**. The record of **1,163** on December 14 got 563 of 600 right (93.8%) and scored 1,141 on a fresh hidden set. See the Short Road paper.

### 3.5 Tiny Brain

The score is the most memory a model uses while it answers the Grade School test (pass marks: reading 75, facts 69, math 54, puzzles 40). Record 0 used **2.02 GB** on December 9. Record 9 used **0.632 GB** on December 15, nine records later, and passed every section on all three hidden tests (averages 78.0, 78.7, 59.3 and 42.8). See the Tiny Brain paper.

### 3.6 Fastest Brain

The same school test, on an ordinary computer with no graphics chip, timed by one stopwatch from start-up to the last answer, in seconds per 1,000 questions. Record 0 took **210 seconds** on December 10. Record 5 took **110** on December 14: side by side with Record 4 on the same machine, 16% faster on two hidden tests, two runs each, every section passed. See the Fastest Brain paper.

### 3.7 Learn from Hurt

An AI is dropped into game worlds it has never seen and gets only a "hurt" and a "good" signal. The score is hurts before it masters all 24 worlds. The first learner to master every world, on December 12, took **51.5**. The record of **17** on December 15 took 17 hurts on each of two unseen world sets and mastered all 24 worlds in 288 of 288 runs. See the Learn from Hurt paper.

### 3.8 Good Teacher

The student is fixed for everyone, a small transformer of about 1.8 million numbers; only the lessons change. The score is lessons until the student first reaches 90% on a hidden exam in Tock, a tiny made-up calculator language. The first record needed **5,171,200**; lessons in random order would need 16.4 million. The record of **2,521,600** on December 14 is the middle of 12 runs, all of which reached 90% on 1,000 fresh programs. See the Good Teacher paper.

### 3.9 Growing Brain

A brain starts as random numbers and must pass four school stages at 95% on a hidden exam. The score is its final size in bytes; every run from scratch must pass, and the largest counts. The first mark, a fixed-size brain, was **54,412 bytes** on December 9. The record of **33,620 bytes** on December 14 came from three runs (24,428, 25,696 and 33,620), all passing the hidden exam and two fresh editions. See the Grow, Shrink, Check paper.

### 3.10 Self-Teacher (From Zero)

A tiny empty brain gets no lessons, only a checker that says "yes", "no" or "broken program". The score is checker questions until it first reaches 75% on a hidden Tock exam, and a copy fed coin flips must stay at 0%. The first brain needed **13.2 million** on December 10. The record of **0.80 million** on December 15 is the middle of 14 runs on fresh seeds; all 14 passed, each confirmed on 2,000 fresh programs. See the Self-Teacher paper.

### 3.11 Fast Learner

Here the lessons are fixed and the student is free. The score is Tock lessons seen before the student first reaches 90% on the hidden exam. The earlier record was **2,201,600**. The record of **1,689,600** on December 12 is the middle of 5 runs, confirmed on 1,000 fresh programs. See the Fast Learner paper.

### 3.12 Brain Splitting

A 32B open model is split across two machines. Each message is charged 50 milliseconds plus its size at 10 megabits a second, and the score is line seconds per 1,000 words of the uncut model's answers. The school test must still pass. A plain split scores 159 seconds. Record 0 scored **81.5** and Record 1 **50.1**, both on December 10. See the Brain Splitting paper.

## 4. What the tests share, and where a score had to change

### 4.1 The same shape, eleven times

- **Count work, not the clock.** Long Memory counts AI work, Brain Splitting counts messages, and three boards count lessons or questions. Fastest Brain, the one board that times, runs the entry and the old record side by side on one machine, because times on the same machine swing by up to a fifth.

- **Hidden first, fresh second.** Every record is scored on unseen questions, and eight of the eleven were checked again on fresh books, worlds, seeds or programs.

- **A step above the noise.** Steps run from 1% to 10%, or 1 to 3 points. In the Self-Teacher Head Start track, honest runs wobbled by about 2.8 points, so the step was set at 8.

- **No lucky run.** Never Forget takes the lower of two worlds, Growing Brain the largest run, and three boards the middle run.

![A small robot holds a ruler beside a balance scale with two stacks of blocks, one only a little taller than the other, and points at a notch a short way above the lower stack. A new record must clear that notch, not just edge past. Labels read: old record, new entry, the set step.](margin.jpg)

*Illustration. A real margin. Each board asks a new record to clear the old one by a set step, from 1% to 10% or 1 to 3 points, so a lucky run cannot take it.*

### 4.2 Scores that had to be rewritten

Four scores changed after a test or a review showed that a shortcut could win, and three boards added a check for the same reason (Table 2).

**Table 2. Rules changed or added because a score could be gamed.**

| Test | The shortcut | The fix | What it showed |
|---|---|---|---|
| Short Road | Answer only the easiest questions | A miss charge of 8,192 tokens (December 11) | An entry at 456 tokens per right answer missed 4 in 10 |
| Tiny Brain | A small file that grows in memory, or weights read from disk | Peak memory (December 10); no disk reads after loading (December 11) | Record 0 remeasured at 2,023,378,944 bytes |
| Never Forget | Subtracting lost knowledge put learning nothing first | Memory multiplied by knowledge kept (December 10) | The same entry went from -7.7 to 8.5 |
| Brain Splitting | Longer answers, batched questions, free broadcasting, big helpers | Words counted from the uncut model; one question at a time; helpers capped | Found in a review of the draft rules |
| Growing Brain | Answers built into the brain | A sealed twin school | A 1,757-byte program passed the public exams and scored 0 on the twin |
| Self-Teacher | Answers hidden in the program | A limit on the information a program carries | It caught 20 of 20 cheat programs and flagged no honest one |
| Long Memory | Learning our exact sentences | Secret wordings in hidden books | Our example reader: 56.5 on practice books, 12.3 hidden |

The Growing Brain and Self-Teacher checks are told in full in The Exam You Can't Cheat.

![A small robot nails a new plank across a gap in a fence that offered a short cut across a field, while a second robot walks the winding road up the hill to a flag. It stands for a score rule rewritten to close a shortcut. Labels read: the shortcut, a new plank, the honest road.](loophole.jpg)

*Illustration. When a shortcut could win, the score changed. Short Road, Tiny Brain, Never Forget and Brain Splitting each rewrote a rule after a test or a review showed how it could be gamed.*

## 5. What did not hold up, and limits

- **The short road that dropped answers.** Short Road's lowest token count, 456 per right answer, missed 4 answers in 10 and fails under the miss charge.

- **Our first Never Forget score** put every real entry below zero and was replaced.

- **A near miss.** A 1.25 GB Tiny Brain model scored 53.2 in math on one of three hidden tests, under the mark of 54.

- **Fewer checks than the rule.** Fastest Brain records were checked on two hidden tests where the rule asks for three in a row, and some sections sit just above a pass mark.

- **Learn from Hurt is in draft.** Our very first learner, at 71 hurts, failed to master every world in 28 of 48 runs, and no record step is set yet.

- **More time was not enough.** Early Self-Teacher brains given 3.5 hours stalled at 83% and 84.5%. Math was dropped because the coin-flip copy gained up to 9 points in it.

- **Test version 0.** Good Teacher and Fast Learner are still in testing, on one small made-up language.

- **Single checks.** Many fresh checks are one pass over one fresh set.

- **Our own entries, our own tests.** Every record in this paper is ours, on tests we built. Since then one outside entry has been judged: on December 23, 2026, Dhruv Walia scored 84.6 on Long Memory, above our 78.4.

- **Starting numbers differ.** Some are a plain model and some our own first try, so "times better" shows how far each board moved, not how hard it was.

## 6. Related work

Goodhart observed that a number used as a target stops measuring what it once measured [1]; in AI the same failure is called reward hacking [2]. Table 2 is a small, dated record of that effect in efficiency scores. Blum and Hardt showed that public leaderboards can be overfit, and proposed accepting a new best only when it clears the old one by a margin [3]; our set steps follow the same idea. Fresh test sets for ImageNet [4] and for grade-school math [5] showed scores dropping on new questions drawn the same way, which is why our records are scored on unseen questions. DAWNBench [6] and MLPerf Inference [7] fixed the rules for timing AI systems end to end; our boards add a pass mark on hidden questions to every speed, size or token count. Dynabench [8] argued for benchmarks that keep changing; ours change their questions for every record, and their rules when a shortcut is found.

## 7. What comes next

- **Three hidden tests.** Fastest Brain records should be checked on three hidden tests, as the page's rule asks.

- **Outside entries.** One outside entry has now been judged the same way as ours. More of them would be the real test of the rules.

- **Fixed steps everywhere.** Learn from Hurt and the Self-Teacher From Zero track still need a stated record step.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 8. Conclusion

Eleven kinds of efficiency, one shape: a single number, hidden tests, a set step and public results. In one week of December 2026 every record moved past its starting number, from 1.3 times for Fast Learner to 16.5 times for Self-Teacher, with tokens per right answer down from 16,077 to 1,163 and peak memory down from 2.02 GB to 0.632 GB.

The lesson we would pass on is about the scores, not the records. Four of the first scores could be won by a shortcut: skip the hard questions, hide the model on disk, learn nothing at all, or pad the answers. Each was found before any outside entry was judged, by our own tests or by a review of the rules. An efficiency number is only worth publishing once it charges for every miss, counts what the machine really uses, and is checked on questions nobody has seen.

## 9. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

**Table 3. Benny Labs results by field, as of December 16, 2026. Each was measured by Benny Labs.**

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

1. C. A. E. Goodhart, "Problems of Monetary Management: The U.K. Experience," Papers in Monetary Economics, Reserve Bank of Australia, 1975.
2. D. Amodei, C. Olah, J. Steinhardt, P. Christiano, J. Schulman, D. Mané, "Concrete Problems in AI Safety," arXiv:1606.06565, 2016. [arxiv.org/abs/1606.06565](https://arxiv.org/abs/1606.06565)
3. A. Blum, M. Hardt, "The Ladder: A Reliable Leaderboard for Machine Learning Competitions," arXiv:1502.04585, 2015. [arxiv.org/abs/1502.04585](https://arxiv.org/abs/1502.04585)
4. B. Recht, R. Roelofs, L. Schmidt, V. Shankar, "Do ImageNet Classifiers Generalize to ImageNet?," arXiv:1902.10811, 2019. [arxiv.org/abs/1902.10811](https://arxiv.org/abs/1902.10811)
5. H. Zhang, J. Da, D. Lee, and others, "A Careful Examination of Large Language Model Performance on Grade School Arithmetic," arXiv:2405.00332, 2024. [arxiv.org/abs/2405.00332](https://arxiv.org/abs/2405.00332)
6. C. Coleman, D. Narayanan, D. Kang, T. Zhao, J. Zhang, L. Nardi, P. Bailis, K. Olukotun, C. Ré, M. Zaharia, "DAWNBench: An End-to-End Deep Learning Benchmark and Competition," NIPS ML Systems Workshop, 2017.
7. V. J. Reddi, C. Cheng, D. Kanter, and others, "MLPerf Inference Benchmark," arXiv:1911.02549, 2019. [arxiv.org/abs/1911.02549](https://arxiv.org/abs/1911.02549)
8. D. Kiela, M. Bartolo, Y. Nie, and others, "Dynabench: Rethinking Benchmarking in NLP," arXiv:2104.14337, 2021. [arxiv.org/abs/2104.14337](https://arxiv.org/abs/2104.14337)

## How to cite

B. Goldstein, "AI Efficiency Records: Eleven Benchmarks, One Number Each," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #AIEfficiencyRecords #AILeaderboard #LLMBenchmarkResults #ReduceLLMTokenUsage #FasterLLMInference #ModelCompression #LLMLongMemory #ContinualLearning #SampleEfficientLearning #BenchmarkGaming #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [efficiency-records.pdf](efficiency-records.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
