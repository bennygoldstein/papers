Working paper · Token reduction and reasoning efficiency

# Short Road: Fewer Tokens per Right Answer, and Why the Score Needed a Miss Charge

A thinking AI on hidden word problems, from about 10,900 tokens per right answer to 456, and then to a fair record of 1,163 with 93.8% right

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 14, 2026 · The results are shown here; the full method is open for licensing

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:59):** [![Short Road explained](https://img.youtube.com/vi/mWRxDo2z0mg/hqdefault.jpg)](https://youtu.be/mWRxDo2z0mg)

## Abstract

Thinking models often think far longer than they need to. Every extra token costs time, money and power, and sometimes the model thinks so long that it runs out of room and never answers. Short Road measures this with one number: how many tokens a thinking model writes for each right answer, on hidden whole-number word problems. The model is the open Qwen3.5-9B, with its weights unchanged.

The plain model wrote about **10,900 tokens per right answer** (10,892 in the run that set the first big record) and finished only about 6 answers in 10. In the first run, every answer it did finish was right. In two days the score under the first rule fell to **456 tokens per right answer**. But that entry got only **57.7%** right, about the same as the plain model. A test of the rule showed why this was a problem: answering only the easiest kind of question scored 141 with 6.2% right.

So the score was changed. Since December 11, 2026, every wrong, unfinished or skipped answer adds a miss charge of **8,192 tokens**, the longest answer allowed. Under this rule the plain model scores **16,077**, the old 456 entry scores 6,470, and the record is **1,163 with 93.8% right** (563 of 600), set on December 14, 2026 and checked again on a fresh hidden set at 1,141. That is 93% below the plain model.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** reduce llm token usage, tokens per correct answer, reasoning efficiency, llm overthinking, thinking tokens, token cost per answer, Qwen3.5-9B benchmark, llm benchmark design, reward hacking a benchmark, cost of wrong answers, efficient AI, AI efficiency benchmarks

![A small robot with a map stands at the foot of a hill where a long road winds back and forth many times before a short straight stretch reaches a glowing flag. Labels read: Long winding road, Short road, Right answer.](hero.jpg)

## 1. Introduction

A thinking model writes out its reasoning before it answers. That helps on hard questions, but it costs a lot. The model circles, checks the same step again and keeps going after it already has the answer. Every token costs time, money and electricity. Sometimes the model thinks for so long that it hits its limit and never answers at all.

Short Road asks one plain question: how cheap can one right answer get? We gave an open thinking model, Qwen3.5-9B, a set of hidden whole-number word problems and counted every token it wrote. The score is tokens per right answer. Lower is better.

This paper tells two stories, and it keeps them apart because they use two different scoring rules.

- **The climb down under the first rule.** Tokens divided by right answers fell from about 10,900 for the plain model to 456 in two days. We show each step and what the model got right at each step.

- **Why the first rule broke, and the fix.** The 456 entry missed 4 answers in 10. A rule that counts only right answers rewards dropping hard questions. We show the test that proved it, the miss charge that closed the gap, and the records set after it, down to 1,163 with 93.8% right.

- **Honest numbers on noise.** We report how much the same entry moves from run to run, and how records are checked on sealed and fresh hidden questions.

The rest of the public rules are in the Record history section of this paper.

## 2. The test

Table 1 gives the test in short form.

**Table 1. The Short Road test at a glance.**

| Part | What it is |
|---|---|
| The model | Qwen3.5-9B, an open thinking model, with its weights unchanged. No second model may help. |
| The questions | Whole-number word problems and number puzzles of 15 kinds: shopping sums, travel times, ages, counting, remainders, digit puzzles, paths on a grid and more. A program writes each question and works out its answer, so every question has one clear right answer. |
| What counts as right | The final number in a box at the end of the answer, matching the program's answer. An unfinished answer counts as wrong. |
| The limit | 8,192 tokens per question, all tries together. |
| What is counted | Every token the model writes: its thinking, its answer, second tries and text that is thrown away. |
| Runs | 200 questions, each answered 3 times with different random seeds: 600 answers per score. |
| Hidden tests | A public practice set for trying ideas. Records are scored on a sealed set made by the same program with a secret seed, then run again on a fresh hidden set before posting. |
| Machine | One rented graphics card per run, with the same public scoring program. |

![A small robot sits at a desk with an open stack of practice papers, a stack sealed in an envelope with red wax and a new stack tied with string. Labels read: Practice set, Sealed set, Fresh check.](sealed.jpg)

*Illustration. How a record is checked. Practice is public, the record is scored on a sealed set, and a fresh hidden set is run before posting.*

**Two scoring rules.** From December 9, 2026 until the change on December 11, the score was all tokens written divided by right answers. We call this the first rule. On December 11, 2026 the rule changed. The score is now all tokens written, plus a miss charge of 8,192 tokens for every wrong, unfinished or skipped answer, divided by right answers. We call this the miss-charge rule. Every score in this paper says which rule it belongs to. The two are not on the same scale. The plain model scored 10,305 under the first rule and 16,077 under the miss-charge rule in the same run.

## 3. Results

### 3.1 What the plain model does

In the first run, 1,200 answers from the plain model, every answer it finished was right: 668 of 668. The other 532 were still thinking when they hit the 8,192-token limit. On these questions the model is not short of skill. It is short of a way to stop.

The plain model's score under the first rule moved between runs. On the sealed set it scored 10,228, 10,656, 10,892, 10,730 and 10,305 in five runs, with 56.3% to 58.7% right. The "about 10,900" starting point in this paper is the 10,892 from the run that set the 3,638 record.

### 3.2 The climb down under the first rule

Figure 1 and Table 2 show each record under the first rule. Each was measured on the sealed set, in the same run as a fresh plain-model score.

![Bar chart of tokens per right answer under the first rule, sealed set: plain model 10,892 with 56.3% right, then records of 8,691 on December 9, 7,097 with 57.8% right, 3,638 with 81.0% right, 543 with 63.5% right and 456 with 57.7% right on December 10, 2026.](chart1.png)

*Figure 1. Records under the first rule (tokens divided by right answers), sealed set, December 9 and 10, 2026. The plain bar is from the run that set the 3,638 record. The last two bars are tiny in tokens but get no more answers right than the plain model.*

**Table 2. Records under the first rule, sealed set. Each row is one run.**

| Date | Tokens per right answer | Right | Plain model in the same run |
|---|---|---|---|
| Dec 9 | 8,691 | not logged for the sealed half alone | 10,228 (entry 15.0% lower) |
| Dec 10 | 7,097 | 57.8% | 10,656 (57.3% right) |
| Dec 10 | 3,638 | 81.0% | 10,892 (56.3% right) |
| Dec 10 | 543 | 63.5% | 10,730 (57.0% right) |
| Dec 10 | **456** | 57.7% | 10,305 (58.7% right) |

The 3,638 entry was a real gain on both counts: 67% fewer tokens per right answer than the plain model in its run, and 81.0% right against 56.3%. The next two steps were different. They cut tokens by another factor of eight, but the share of right answers fell back to the plain model's level. The 456 entry used very few tokens and missed 4 answers in 10.

### 3.3 Why the first rule broke

![A small robot keeps only the easy question cards and drops the heavy hard ones into a basket, while a scoreboard on the wall smiles. Labels read: Easy questions, Hard ones skipped, Looks cheap.](shortcut.jpg)

*Illustration. The loophole. When only right answers are counted, dropping the hard questions makes the score look better.*

A score that divides by right answers does not care how many questions were missed. An entry can drop every hard question, spend nothing on it, and look better. We tested this on purpose. An entry that answered only the travel-time questions, the easiest kind, and skipped the rest scored **141** under the first rule, with only **6.2%** right. That would have beaten 456 by a wide margin while answering almost nothing.

A short road that drops answers is not a short road. It is a road that stops before the destination.

### 3.4 The miss charge

![A balance scale holds a small stack of paper tokens on one side and a heavy iron question mark on the other, while a small robot watches it tip. Labels read: Tokens written, Miss charge, Fair score.](scale.jpg)

*Illustration. The miss charge. A wrong, unfinished or skipped answer now costs as much as the longest answer allowed, so skipping never pays.*

On December 11, 2026 the rule changed. Every wrong, unfinished or skipped answer now adds 8,192 tokens, as much as the longest answer allowed. Skipping a question therefore costs as much as the most expensive way to fail it. Every earlier score was worked out again under the new rule. Table 3 shows the same three entries under both rules.

**Table 3. The same sealed runs scored under both rules.**

| Entry | Right | First rule | Miss-charge rule |
|---|---|---|---|
| Plain model | 58.7% | 10,305 | 16,077 |
| The 3,638 entry | 81.0% | 3,638 | 5,559 |
| The 456 entry | 57.7% | 456 | 6,470 |

The order flipped. Under the miss-charge rule the entry with more right answers beats the one with fewer tokens. The skipping test stops paying too. In a practice run under the new rule, an entry that skipped the hardest kinds scored 2,701, worse than the 2,226 of an entry that tried them.

### 3.5 Records under the miss-charge rule

Figure 2 and Table 4 show the records set under the miss-charge rule, with the plain model and the rescored first-rule entries for comparison.

![Bar chart of the score under the miss-charge rule, sealed set: plain model 16,077 with 58.7% right; earlier entries rescored at 6,470 with 57.7% right, 5,559 with 81.0% right and 3,117 with 89.2% right; then records of 2,513 with 84.0% right, 2,272 with 87.0%, 2,058 with 88.0%, 1,836 with 87.0%, 1,605 with 90.0%, 1,397 with 91.5% and 1,163 with 93.8% right, from December 10 to December 14, 2026.](chart2.png)

*Figure 2. The score under the miss-charge rule, sealed set, December 10 to 14, 2026. The second row under each bar is the share of the 600 answers that were right.*

**Table 4. Records under the miss-charge rule, sealed set, with the check on fresh hidden questions.**

| Date | Score | Right of 600 | Tokens per right answer, misses not counted | Fresh hidden set |
|---|---|---|---|---|
| Dec 11 | 2,513 | 504 (84.0%) | 953 |  |
| Dec 11 | 2,272 | 522 (87.0%) | 1,048 |  |
| Dec 11 | 2,058 | 528 (88.0%) | 940 | 1,829 |
| Dec 12 | 1,836 | 522 (87.0%) | 612 | 1,402 |
| Dec 12 | 1,605 | 540 (90.0%) | 695 | 1,649 |
| Dec 14 | 1,397 | 549 (91.5%) | 636 | 1,498 and 1,519 |
| Dec 14 | **1,163** | 563 (93.8%) | 624 | 1,141 |

The record of **1,163** gets 563 of 600 answers right and writes 624 tokens per right answer. The other 539 points of its score are miss charges for the 37 answers it did not get right. That is 93% below the plain model's 16,077, and the share of right answers rose from 58.7% to 93.8%. On a fresh hidden set the same entry scored 1,141, also with 93.8% right.

One step in the table came from a named idea: the 1,605 record added a drill-loop lesson for one kind of question, and beat the plan without it, run on the same machine, by 8.2% (1,605 against 1,749). The steps after it build on the same base, and their details are part of the licensed method.

Look at the fourth column. Since December 12, tokens per right answer have stayed between 612 and 695. The score kept falling because more answers came out right. Under the miss-charge rule, an extra right answer pays for itself whenever it costs less than the miss charge plus the score: about 10,700 tokens when the score stood near 2,300.

### 3.6 Bigger models, and mixing two models

The same questions, runner and score were also run on two bigger open models from the same family, each on its own board. Table 5 shows the results.

**Table 5. Open class, miss-charge rule, sealed set.**

| Model | Plain model | Entry tuned for the 9B | Its own tuned entry |
|---|---|---|---|
| Qwen3.5-35B-A3B | 10,769 (72.3% right) | 6,606 | 1,342 (91.3% right) |
| Qwen3.5-27B | 13,009 (65.7% right) | 6,812 | 1,183 (92.7% right) |

The bigger models start out more accurate. But an entry tuned for the 9B worked poorly on them, and each needed its own tuning. Once tuned, the 9B record of 1,163 is level with the 27B's 1,183 and below the 35B's 1,342.

Outside the official rules, which allow only one model, we also tried sending each kind of question to whichever of two models answers it more cheaply. Judged on fresh questions, routing between the 9B and the 27B scored 1,496, against 1,561 for the 27B alone and 1,747 for the 9B alone: 4.2% better than the best single model. A second test with the 35B gave 1,261 against 1,326 and 1,546: 4.9% better. Each was measured once.

## 4. What did not hold up, and limits

- **The 456 record.** It was a record only under the first rule. It got 57.7% right, below the plain model's 58.7% in the same run, and it scores 6,470 under the miss-charge rule.

- **Run-to-run noise is real.** Under the first rule the plain model moved between 10,228 and 10,892, and one entry scored 543 in one run and 641 in the next, about 15%. Under the miss-charge rule the plain model scored between 16,077 and 17,242 in four runs. The same entry gave the same score on the same kind of machine, but 2,272 to 2,375 across machines, about 4%. On the 35B, a rerun of the 1,342 entry scored 1,257, a spread of about 6%.

- **The record bar is smaller than the noise.** A new record must beat the old one by 1% on the sealed set. That is less than the spread between machines, which is why the records from 2,058 on were also run on a fresh hidden set before posting. Most records rest on one sealed run and one fresh run. The 1,397 record is the higher of two sealed runs (1,397 and 1,347).

- **Misses still dominate.** 539 of the record's 1,163 points are miss charges. In a second run of the previous record's entry, one kind of question that counts four-digit numbers with a given property made up about 35% of the score, and the model answered only 9 of 39 of them right.

- **Some ideas gave nothing.** Voting across several tries and cheap extra tries on the hardest kinds stayed inside the noise. Three reworded versions of the same entry dropped to 66% to 75% right against 91%. The drill-loop lesson that helped on one kind of question failed on a second kind, with 0 of 42 right.

- **One family of questions.** All questions are whole-number word problems from one program. Results may differ on writing, code or long documents.

- **One main model.** The main board uses one 9B model. The bigger models were each tuned and measured in a few runs, and the two-model routing tests were measured once each.

## 5. Related work

Writing out reasoning step by step before answering, known as chain-of-thought prompting, raised accuracy on maths word problems in large language models [1]. Sampling many reasoning paths and voting on the answer raised it further [2], at the cost of many more tokens. Grade-school word problems of the kind used here became a standard test with GSM8K [3].

As thinking models grew, so did the cost of their thinking. Chen and others showed that such models often spend far too many tokens on easy questions, which they called overthinking [4]. Sui and others survey the growing work on efficient reasoning, from shorter training targets to stopping rules [5]. Muennighoff and others showed that controlling how long a model thinks at test time changes both cost and accuracy [6]. Our own measurement of early stopping is in Early stopping for LLMs that audits itself and Stop the Second-Guessing.

Short Road adds a scoring lesson to this work. When tokens and accuracy are folded into one ratio, the ratio must charge for misses, or it can be gamed by skipping. The model under test comes from the Qwen3 family [7], and all runs were served with vLLM [8]. Token counts are also not the same as energy; see Token savings vs energy savings in LLM serving.

## 6. What comes next

- Cut the misses that remain, starting with the four-digit counting kind, which is still the largest single loss.

- Judge every record on two sealed runs, not one, so the 1% bar sits clear of machine-to-machine noise.

- Run the same score on other model families and other kinds of questions, to see how far the gains carry.

## Record history: how the result got better

Between December 10 and December 14, 2026 we got better and better at this test. The starting line is the plain Qwen3.5-9B, at **16,077** with 58.7% of answers right. The first result on the record list was 5,559. Four days later the record stood at **1,163** with 93.8% right. The number is the score under the miss-charge rule: all tokens written, plus 8,192 for each missed answer, shared over the right answers. Lower is better. So 1,163 means that one right answer now costs about a fourteenth of what it cost the plain model, with the price of the misses included.

**Record history. Qwen3.5-9B, oldest first. Every score is from the sealed set of 600 answers, under the miss-charge rule.**

| Date | Record | Right answers | Fresh check |
|---|---|---|---|
| Starting line | 16,077 (plain model) | 58.7% | none listed |
| Dec 10 | 5,559 | 81.0% | none listed |
| Dec 10 | 6,470 (fewest tokens) | 57.7% | none listed |
| Dec 11 | 3,117 | 89.2% | none listed |
| Dec 11 | 2,513 | 84.0% | none listed |
| Dec 11 | 2,272 | 87.0% | none listed |
| Dec 11 | 2,058 | 88.0% | 1,829 |
| Dec 12 | 1,836 | 87.0% | 1,402 |
| Dec 12 | 1,605 | 90.0% | 1,649 |
| Dec 14 | 1,397 | 91.5% | 1,498 and 1,519 |
| Dec 14 | **1,163** | 93.8% | 1,141 |

The two December 10 rows were first set under the older rule and were later worked out again. That is why the second one has a higher score than the first. It used very few tokens but missed too many answers.

The bigger models have their own open class boards. They use the same questions, the same scoring program and the same score. Their records moved fast too, all on December 12.

**Record history. Open class, Qwen3.5-35B-A3B, sealed set.**

| Date | Record | Right answers | Fresh check |
|---|---|---|---|
| Starting line | 10,769 (plain model) | 72.3% | none listed |
| Dec 12 | 2,299 | 87.2% | none listed |
| Dec 12 | **1,342** | 91.3% | checked on a fresh hidden set |

**Record history. Open class, Qwen3.5-27B, sealed set.**

| Date | Record | Right answers | Fresh check |
|---|---|---|---|
| Starting line | 13,009 (plain model) | 65.7% | none listed |
| Dec 12 | 2,770 | 81.0% | none listed |
| Dec 12 | **1,183** | 92.7% | checked on a fresh hidden set |

### The test, in short

Section 2 gives the main rules. These are the rest.

- How the model is run is open. The prompt, the sampling settings, the moment the thinking stops and the number of tries may all be changed. Any method is allowed, including one nobody has tried.

- The model must do the work. There is no calculator, no code that solves the question, no internet and no stored answers. A program may steer the model, but it may not answer for it.

- The first prompt is not counted, but it may be at most 4,096 tokens long.

- From the second try on, any prompt tokens beyond the first prompt are counted. Earlier work cannot be carried along for free.

Here is one example question: A shop sells notebooks for 100 cents each and binders for 60 cents each. Dana buys 3 notebooks and 4 binders, and a coupon takes 20% off the whole purchase. She pays with 500 cents. How many cents of change does she get?

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

A thinking model can reach the right answer on a far shorter road than it takes by itself. On Short Road the plain Qwen3.5-9B wrote about 10,900 tokens per right answer and left 4 answers in 10 unfinished. Under the first rule an entry reached 456 tokens per right answer, but it got no more answers right than the plain model, and a skipping test scored 141 with 6.2% right. That showed the rule was rewarding dropped questions.

With a miss charge of 8,192 tokens for every wrong, unfinished or skipped answer, the plain model scores 16,077 and the record is **1,163 with 93.8% right**, 93% lower, confirmed at 1,141 on fresh hidden questions. The lesson for anyone measuring AI cost is simple: count the price of a wrong answer, or the cheapest entry will be the one that gives up.

## 8. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

**Table 6. Benny Labs results by field, as of December 16, 2026. Each was measured by Benny Labs.**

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

1. J. Wei, X. Wang, D. Schuurmans, M. Bosma, and others, "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models," arXiv:2201.11903, 2022. [arxiv.org/abs/2201.11903](https://arxiv.org/abs/2201.11903)
2. X. Wang, J. Wei, D. Schuurmans, Q. Le, and others, "Self-Consistency Improves Chain of Thought Reasoning in Language Models," arXiv:2203.11171, 2022. [arxiv.org/abs/2203.11171](https://arxiv.org/abs/2203.11171)
3. K. Cobbe, V. Kosaraju, M. Bavarian, and others, "Training Verifiers to Solve Math Word Problems," arXiv:2110.14168, 2021. [arxiv.org/abs/2110.14168](https://arxiv.org/abs/2110.14168)
4. X. Chen, J. Xu, T. Liang, and others, "Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs," arXiv:2412.21187, 2024. [arxiv.org/abs/2412.21187](https://arxiv.org/abs/2412.21187)
5. Y. Sui, Y.-N. Chuang, G. Wang, and others, "Stop Overthinking: A Survey on Efficient Reasoning for Large Language Models," arXiv:2503.16419, 2025. [arxiv.org/abs/2503.16419](https://arxiv.org/abs/2503.16419)
6. N. Muennighoff, Z. Yang, W. Shi, and others, "s1: Simple Test-Time Scaling," arXiv:2501.19393, 2025. [arxiv.org/abs/2501.19393](https://arxiv.org/abs/2501.19393)
7. A. Yang and others (Qwen Team), "Qwen3 Technical Report," arXiv:2505.09388, 2025. [arxiv.org/abs/2505.09388](https://arxiv.org/abs/2505.09388)
8. W. Kwon, Z. Li, S. Zhuang, Y. Sheng, and others, "Efficient Memory Management for Large Language Model Serving with PagedAttention," arXiv:2309.06180, 2023. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)

## How to cite

B. Goldstein, "Short Road: Fewer Tokens per Right Answer, and Why the Score Needed a Miss Charge," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #ReduceLlmTokenUsage #TokensPerCorrectAnswer #ReasoningEfficiency #LlmOverthinking #ThinkingTokens #TokenCostPerAnswer #Qwen359BBenchmark #LlmBenchmarkDesign #RewardHackingABenchmark #CostOfWrongAnswers #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [short-road.pdf](short-road.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
