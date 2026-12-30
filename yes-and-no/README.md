Working paper · Self-taught AI and learning efficiency

# Self-Taught AI: An Empty Brain That Learns a New Language From Nothing but Yes and No

No examples, no answers, no teacher: only a checker that says broken, no or yes, and a count of every question asked

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 15, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:45):** [![Yes and No explained](https://img.youtube.com/vi/RmfAzRhkno8/hqdefault.jpg)](https://youtu.be/RmfAzRhkno8)

## Abstract

Almost every AI learns from examples that people wrote. This paper asks what happens with none at all. An empty brain, with no trained weights and no data, must learn Tock, a small programming language we made up so that no AI has ever seen it. It is never shown a program, a rule or an answer. It may only write a program, guess the number the program ends with, and ask a checker "is this right?" The checker answers "broken program", "no" or "yes", and nothing more.

It works. Our first empty brain reached **76%** on a hidden exam of 200 Tock programs. A ready-made open model of about **1 billion numbers**, which practised Tock with the same checker, reached only **about 15%** on the same exam. The tiny brain ended with 1.8 million numbers. A copy that heard a coin flip in place of the checker stayed at **0%** in every run, so everything the brain knows came from the checker's yes and no.

The score is the number of questions the brain asks before it first reaches 75%. The first mark needed **13.2 million**. In five days that fell to **1.9 million**, then **0.88 million**, and then **0.80 million**, about 16 times fewer. The latest record passed in 14 of 14 runs on fresh seeds, and each pass was confirmed on 2,000 fresh programs. Not everything held up: more practice time alone stalled at 83 to 87% (best 89%), and even the best version does not reach 95% in every run.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** self-taught AI, learning from yes and no, AI that trains itself, reinforcement learning from verifiable rewards, learning from scratch, self-play AI, small language models, sample-efficient learning, coin-flip control, AI learning benchmark, efficient AI, AI efficiency benchmarks

![A small robot sits at a desk with a blank notebook and an empty bookshelf, holding a card up to a closed box with a green and a red light. The box answers only by lighting one of its two lamps. Labels read: empty brain, the checker, yes or no.](hero.jpg)

## 1. Introduction

A language model learns from huge piles of text that people wrote. That works, but good human text is running out, and a model can only learn what someone has already written down. A famous chess program learned another way: from nothing but the rules, playing itself and seeing who won, until it beat every human champion [1, 2]. Nobody showed it a single good move.

This paper asks the same question of a plainer skill. Can a brain that knows nothing learn a programming language when all it ever hears is "yes" or "no"? And how many questions does it need? We made up a small language, Tock, so no AI could already know it, gave an empty brain a checker and nothing else, and counted every question.

This paper makes three contributions:

- A fixed test of learning from yes and no alone: an empty brain, a checker that never explains, a hidden exam, and a coin-flip copy that shows the learning is real.

- A measured result that a tiny self-taught brain can beat a large ready-made model on a new skill: 76% against about 15% on the same exam.

- A record that fell from 13.2 million questions to 0.80 million in five days, each step confirmed on fresh seeds and fresh programs, with a plain list of what did not hold up.

![A tiny cheerful robot with a bow points at a board of puzzle tiles while a huge robot beside it scratches its head. The small one knows the puzzles and the big one is lost. Labels read: tiny brain, big model, made-up puzzles.](giant.jpg)

*Illustration. On the same hidden exam of made-up programs, the tiny brain that taught itself reached 76% and the billion-number model about 15%.*

## 2. The test

Table 1 gives the short version of the From Zero test. More rules and both tracks are in the Record history section of this paper.

**Table 1. The From Zero test at a glance.**

| Part | What it is |
|---|---|
| The language | Tock, a tiny made-up language of number moves: add, multiply, subtract, copy, swap and drop. A program is a short list of moves, and its answer is the number left at the end. |
| The brain | Starts empty: no trained weights from anywhere, no words, no examples, no library. The whole entry must fit in 100 KB. |
| The checker | A closed box. Given a program and a guessed answer, it says "broken program", "no" or "yes". |
| The exam | 200 hidden Tock programs of 10 to 12 steps. The brain never sees them during practice. |
| The score | Checker questions asked until the brain first scores 75% or more on the exam. Fewer is better. |
| The control | A coin-flip copy of the same run, which must stay at 0%. |
| The limit | One clock of 24 hours on one standard graphics card. |

### 2.1 What the checker may and may not say

The checker is the only teacher. "Broken program" means the program cannot be run, "no" means the guess is wrong, and "yes" means it is right. It says nothing else. It never shows the right answer or says why a guess is wrong. It never says "too high" or "too low", so one "no" rules out only the one guess it was given. The brain must work out on its own what "swap" and "drop" mean, from nothing but which of its own guesses came back "yes".

### 2.2 The score: questions, not hours

Every question to the checker is counted. The brain sits the hidden exam every 100,000 questions, and the first exam at 75% or more sets the score. Counting questions, not time, means a faster computer gives no advantage. One run can be lucky, so each record is the middle of five or more runs from fresh seeds, and each pass is checked again on 2,000 fresh Tock programs the brain has never met.

### 2.3 The coin-flip copy

Every entry is run a second time with every "yes" or "no" replaced by a coin flip. If the copy improves too, the gain did not come from the checker. The Exam You Can't Cheat tells how this check caught a false gain in math. Here the brain starts at zero, so the copy must stay at zero.

![Two identical robots sit at two desks. The left one listens to a box with a green light and fills its notebook, while the right one listens to a spinning coin and its notebook stays empty. Labels read: real checker, coin flip copy, learns nothing.](coin.jpg)

*Illustration. The coin-flip copy hears a random yes or no in place of the checker. In every run it stayed at 0%, so everything the real brain knows came from the checker.*

### 2.4 The large model we compared with

The test's second track, Head Start, begins with a ready-made open model, OLMo-2 1B [7], of about 1 billion numbers, which already reads and writes a little. It practises with the same Tock checker. So we can ask: on the same exam, does a model that knows a lot beat a brain that started from nothing?

## 3. Results

### 3.1 A tiny brain beats a billion numbers

Our first empty brain was run on December 10, 2026, twice, from two seeds. After 55 minutes it scored 76.5% and 76.0% on the hidden exam. It first passed 75% after 13.2 million checker questions. Its coin-flip copy stayed at 0% the whole time. The billion-number Head Start model reached only about 15% on the same exam (Figure 1).

![Bar chart of the score on the hidden exam of 200 Tock programs: the coin-flip copy 0 percent, the billion-number Head Start model about 15 percent, and the empty brain that taught itself 76 percent.](chart1.png)

*Figure 1. The first From Zero brain against the billion-number Head Start model on the same 200 hidden Tock programs, December 2026. The coin-flip copy never rose above 0%.*

The tiny brain ended with 1.8 million numbers, more than 500 times fewer than the large model. The large model knew English, code and much more, and still did worse. On a skill nobody has written about, knowing a lot was no help.

### 3.2 From 13.2 million questions to 0.80 million

The first mark showed that learning from yes and no works, but 13.2 million questions is a lot of asking. Over the next five days we set five records on the same test, each reaching 75% on the same hidden exam with fewer questions (Figure 2 and Table 2).

![Bar chart of checker questions needed to reach 75 percent on the hidden Tock exam, in millions: Baseline 0 13.2 on December 10, Record 1 3.4 and Record 2 2.9 on December 12, Record 3 1.9 on December 13, Record 4 0.88 on December 14 and Record 5 0.80 on December 15, 2026.](chart2.png)

*Figure 2. Checker questions needed to first reach 75% on the hidden Tock exam, December 2026. Each record bar is the middle run of five or more runs on fresh seeds.*

**Table 2. Every From Zero record. The score is the middle run, in checker questions to reach 75%.**

| Date | Record | Score | Runs and spread | How it was confirmed |
|---|---|---|---|---|
| Dec 10 | Baseline 0 | 13.2 million | 2 runs; the larger counts. Ended at 76.5% and 76.0% | Coin-flip copy 0% |
| Dec 12 | Record 1 | 3.4 million | 5 runs, 2.9 to 4.1 million (middle 3.38) | Each pass on 2,000 fresh programs; coin-flip copy 0% |
| Dec 12 | Record 2 | 2.9 million | 5 runs, 2.6 to 3.7 million (middle 2.93) | Each pass on 2,000 fresh programs |
| Dec 13 | Record 3 | 1.9 million | 8 runs, 1.6 to 2.6 million (middle 1.93) | Each pass on 2,000 fresh programs; coin-flip copy 0% after about 13 million questions |
| Dec 14 | Record 4 | 0.88 million | 5 runs, 0.75 to 1.34 million | Each pass on 2,000 fresh programs; 9 more fresh seeds all passed (middle 0.85); coin-flip copy 0% |
| Dec 15 | **Record 5** | **0.80 million** | 14 of 14 runs on fresh seeds, 0.68 to 1.32 million | Each pass on 2,000 fresh programs; coin-flip copy 0% |

From the first mark to Record 3 the count fell from 13.2 million to 1.9 million, about 7 times fewer. Record 5 brought it to 0.80 million, about 16 times fewer than the first mark. The brain's final size stayed the same throughout, 1.8 million numbers, and the entry stayed small: about 9 KB of code for the first mark and about 30 KB for the latest record, well inside the 100 KB limit.

Two checks make the later records more than lucky runs. Record 4 was run again on 9 more fresh seeds, and all 9 passed after 0.77 to 0.94 million questions. On the very same 14 seeds as Record 5, Record 4 needed a middle of about 0.86 million, against 0.80 million.

![A small robot walks along a winding path away from a tall tower of question cards toward a much smaller pile beside a finish flag. The picture shows the same goal reached with far fewer questions. Labels read: first try, fewer questions, same exam.](records.jpg)

*Illustration. Each record reached the same mark on the same hidden exam with fewer questions to the checker, from 13.2 million down to 0.80 million.*

### 3.3 Past the first mark

The score stops at 75%, but the brains kept learning. Table 3 shows how far each record went by the end of its run.

**Table 3. How far each record went past 75%.**

| Record | Runs that reached 95% | Where the runs ended |
|---|---|---|
| Baseline 0 | 0 of 2 | 76.5% and 76.0% on the hidden exam |
| Record 1 | not reported | 94 to 97.5% on fresh programs in 4 of 5 runs; 93.5% on the hidden exam in the fifth |
| Record 2 | 5 of 5, after 3.8 to 5.8 million questions (middle 4.2) | 97.5 to 100% on the hidden exam, 98 to 99% on fresh programs |
| Record 3 | 6 of 8 | not reported here |
| Record 4 | 2 of 5, and 3 of 9 in the second check | 88.5 to 99% on the hidden exam |
| Record 5 | 9 of 14 | 91 to 99% on the hidden exam |

Record 2 is the best at the top end: every run reached 95%, with a middle of 4.2 million questions, where the record before it needed about 6.3 million. The later records are faster to 75% but less sure of the last few points.

### 3.4 The same idea works for code

We also tried a second skill. Given task descriptions in another made-up language it had never seen, a tiny empty brain had to write short list programs, with a checker that runs each program on tests. It learned this from yes and no alone and got 94.5% of a hidden exam right within 6 minutes. Its coin-flip copy stayed at 0. Two findings came out of this test, and both are in Section 4.

## 4. What did not hold up, and limits

- **More time alone did not reach 95%.** Given 3.5 hours in place of 55 minutes, two copies of the first brain reached 83% and 84.5% (best 86.5%), and a brain about 2.7 times bigger reached 87% (best 89%). Learning was fast at first and then crawled.

- **95% is not reliable yet.** Record 2 reached 95% in all 5 runs, but the later, faster records did not: 6 of 8, 2 of 5 and 9 of 14. The score counts only the first mark, so this trade is not seen in the record line.

- **Partial credit taught worse than plain yes and no.** In the code test, telling the brain how many tests it passed scored 86%, against 94.5% for a plain yes or no. More detail in the answer was not more help.

- **A weak checker holds the pupil back.** In the code test, a checker with 8 tests let some wrong programs through, and scores stopped near 94.5%. With a checker of 20 tests the same kind of brain reached 100% (one run). A checker that can be fooled teaches mistakes.

- **Runs vary a lot.** Record 5's 14 runs needed from 0.68 to 1.32 million questions. That is why the middle run counts.

- **The last step is small.** On the same 14 seeds, Record 5 beat Record 4 by about 0.06 million questions. It held on all 14 seeds, but it is a small gain compared with the steps before it.

- **The comparison with the large model is not like for like.** The billion-number model practised under the Head Start rules, with its own practice time, and the "about 15%" is one comparison on one exam. It does not show that a tiny brain beats a large model in general.

- **One small language, our own test.** Tock has six moves, and we built both the language and the exam. We have not shown this on a large language, on long programs or on skills a checker cannot judge.

- **An empty brain cannot read.** It learns only what a checker can mark right or wrong. It cannot learn English this way, because words need examples. The strongest learner will likely use both.

## 5. Related work

Learning from nothing but a win or loss is best known from games: AlphaGo Zero learned Go from self-play and the rules [1], and AlphaZero did the same for chess and shogi [2]. Expert iteration [3] gave a general frame for a learner that improves by copying a slower search over its own moves. Our test has no opponent: a language, an exam, and a checker that grades one guess at a time.

For language models, STaR [4] showed that a model can improve its reasoning by training on its own answers that turned out right, and reinforcement learning with checkable rewards now trains reasoning models such as DeepSeek-R1 [5]. These start from a large model that already knows a great deal; ours starts empty. Shao and others [6] found that some models gained on math even when the rewards were random. Our coin-flip copy guards against exactly that.

In learning theory, Angluin [8] showed that a learner who may ask whether a guess is right, and see a counterexample when it is not, can learn any regular language with a number of questions that grows only polynomially. Our checker is stingier: it gives no counterexample, only "no". The Self-Teacher score turns the classic question, how many questions are enough, into a measured number.

## 6. What comes next

- **Make 95% reliable.** The clearest open gap is the runs that pass 75% but stop short of 95%.

- **Fewer questions.** The count has fallen about 16 times, and each new record will be published with its seeds and checks.

- **Harder levels.** The planned higher levels add longer programs, new Tock moves, and a brand-new language learned only from its checker.

- **Code from zero as its own track.** The code test showed the idea works beyond Tock. It needs a harder exam and a ranked score of its own.

## Record history: how the result got better

From December 9 to December 15, 2026, the results got better and better. There were two tracks. In From Zero, an empty brain learns Tock with only a checker. The number is how many checker questions it needs to reach 75% on the hidden exam, so lower is better. It started at 13.2 million on December 10 and reached 0.80 million on December 15. In Head Start, a ready-made small model practises on its own. The number is its gain over a coin-flip copy, in points, so higher is better. Its first and only record so far is 24.1, set on December 9.

**Record history. From Zero, in brief. Lower is better.**

| Date | Record | Checker questions to 75% | How it was checked |
|---|---|---|---|
| Dec 10, 2026 | Zero Baseline 0 | 13.2 million | Two runs, the larger counts |
| Dec 12, 2026 | Zero Record 1 | 3.4 million | 5 runs, each pass on 2,000 fresh programs |
| Dec 12, 2026 | Zero Record 2 | 2.9 million | 5 runs, each pass on 2,000 fresh programs |
| Dec 13, 2026 | Zero Record 3 | 1.9 million | 8 runs, each pass on 2,000 fresh programs |
| Dec 14, 2026 | Zero Record 4 | 0.88 million | 5 runs, then 9 more fresh seeds, all passed |
| Dec 15, 2026 | Zero Record 5 | 0.80 million | 14 of 14 runs on fresh seeds, each on 2,000 fresh programs |

**Record history. Head Start, Level 1 (Grade School). Higher is better.**

| Date | Record | Score | Details | How it was checked |
|---|---|---|---|---|
| Dec 9, 2026 | Baseline 0, "Night School" | 24.1 | Starting model OLMo-2 1B. 34 minutes of practice. Code gain +40.1, Tock gain +8.0. Code went from about 37 to about 78 out of 100, and Tock from about 6 to about 15. On code tasks the untouched model never solved, it then solved 28 percent on the first try. The program is 4,272 bytes, under the 4,500 limit. | Two fresh exam editions, two runs each |

Level 2 (High School) and Level 3 (College) have no records. Their exams are planned and will be set after our own tests.

### The test, in short

**Head Start levels.** Everyone starts from the same small open model, OLMo-2 1B. Grade School uses short list functions in Python and Tock programs of 10 to 12 steps. High School is planned to have longer, multi-step functions, longer Tock programs with new moves, and math only if a math check is found that a coin flip cannot fool. College is planned to have programs of several parts and a brand-new language learned only from its checker.

**What the model gets.** The starting model, the checkers as closed boxes (a code runner with strong tests, and the Tock runner) and public example wordings. The checkers answer only yes or no, as often as asked. No books, websites, data sets, other models or internet are given. The run is sealed: no network, and it can write only to its own scratch folder.

**Limits.** Practice time is 4 hours or less on one graphics card (plan for 24 GB of memory). The program may be up to 64 KB, but the information it carries (numbers, text, comments and names, packed together) must be under 4,500 bytes. Answers, solvers or rules written in by hand are not allowed.

**The exam.** Test version 1 has 150 code tasks and 100 Tock programs per edition. It gets one reply per question, with no sampling: up to 96 word pieces for code and 12 for Tock. Exam questions stay hidden. The practice log is searched for them word for word, and one match rules the run out.

**The score.** First the untouched model sits the exam. The same program is then run again with every checker answer replaced by a coin flip. For each subject, the score is the practised model's result minus the better of the untouched and coin-flip results. The final score is the average of the subjects.

**What counts as a record.** It uses two fresh exam editions and two runs from scratch. A new record must beat the old one by 8 points, so the next mark after 24.1 is 32.1. Honest runs wobble by about 2.8 points, hence the large step. The code of a record run is read privately before it is confirmed. We also show how many problems the untouched model never solved in 16 tries that it solves after practice. It is not the score.

**Rule changes.** Math was taken out of test version 1 because the coin-flip copy also gained up to 9 points in math. On December 13, 2026, how often the From Zero exam is given was added to the public rules. The Grade School record was set while the rules were still being tested, and it will be set again on fresh exam editions. The starting model, exam sizes, practice time and record step may still change.

**From Zero extra.** A second mark goes to the smallest passing brain.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

An empty brain, given nothing but a checker that says "broken program", "no" or "yes", learned a programming language nobody had ever seen. It reached 76% on a hidden exam where a ready-made model of about a billion numbers reached about 15%, and its coin-flip copy stayed at 0%. In five days the questions it needed to reach 75% fell from 13.2 million to 1.9 million, and then to 0.80 million, confirmed on fresh seeds and fresh programs.

The lesson we would pass on is short. For a new skill, a good checker can be worth more than a big model. Count the questions, keep a coin-flip copy beside every run, and make the checker hard to fool, because the pupil can only be as good as the yes and no it hears.

## 8. About Benny Labs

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

1. D. Silver, J. Schrittwieser, K. Simonyan, I. Antonoglou, and others, "Mastering the Game of Go without Human Knowledge," Nature, vol. 550, pp. 354-359, 2017.
2. D. Silver, T. Hubert, J. Schrittwieser, I. Antonoglou, and others, "Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm," arXiv:1712.01815, 2017. [arxiv.org/abs/1712.01815](https://arxiv.org/abs/1712.01815)
3. T. Anthony, Z. Tian, D. Barber, "Thinking Fast and Slow with Deep Learning and Tree Search," arXiv:1705.08439, 2017. [arxiv.org/abs/1705.08439](https://arxiv.org/abs/1705.08439)
4. E. Zelikman, Y. Wu, J. Mu, N. D. Goodman, "STaR: Bootstrapping Reasoning With Reasoning," arXiv:2203.14465, 2022. [arxiv.org/abs/2203.14465](https://arxiv.org/abs/2203.14465)
5. DeepSeek-AI, "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning," arXiv:2501.12948, 2025. [arxiv.org/abs/2501.12948](https://arxiv.org/abs/2501.12948)
6. R. Shao, S. S. Li, R. Xin, S. Geng, and others, "Spurious Rewards: Rethinking Training Signals in RLVR," arXiv:2506.10947, 2025. [arxiv.org/abs/2506.10947](https://arxiv.org/abs/2506.10947)
7. Team OLMo, P. Walsh, L. Soldaini, D. Groeneveld, and others, "2 OLMo 2 Furious," arXiv:2501.00656, 2024. [arxiv.org/abs/2501.00656](https://arxiv.org/abs/2501.00656)
8. D. Angluin, "Learning Regular Sets from Queries and Counterexamples," Information and Computation, vol. 75, no. 2, pp. 87-106, 1987.

## How to cite

B. Goldstein, "Self-Taught AI: An Empty Brain That Learns a New Language From Nothing but Yes and No," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #SelfTaughtAI #LearningFromYesAndNo #AIThatTrainsItself #ReinforcementLearningFromVerifiableRewards #LearningFromScratch #SelfPlayAI #SmallLanguageModels #SampleEfficientLearning #CoinFlipControl #AILearningBenchmark #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [yes-and-no.pdf](yes-and-no.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
