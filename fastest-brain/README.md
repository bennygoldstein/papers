Working paper · Faster LLM inference on ordinary computers

# Fastest Brain: Passing a Whole School Test on an Ordinary 8-Core Computer in 110 Seconds per 1,000 Questions

No graphics chip, one stopwatch for the whole test, start-up included, and every section still has to pass

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 10 to 14, 2026 · The results are shown here; the full method is open for licensing

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:54):** [![Fastest Brain explained](https://img.youtube.com/vi/wZIsStcro9o/hqdefault.jpg)](https://youtu.be/wZIsStcro9o)

## Abstract

Most AI answers come from large graphics chips in distant data centers. Fastest Brain asks a plainer question: how quickly can a small AI pass a whole school test on an ordinary computer with 8 processor cores and no graphics chip at all? The score is the time for the whole test, start-up included, written as seconds per 1,000 questions. An entry counts only if it still passes every section of the test.

The first Benny Labs entries, on December 10, 2026, took **210 seconds** per 1,000 questions at Grade School, **645** at High School and **1,102** at College. Four days later the records stood at **110**, **239** and **353**. The Grade School record of 110 seconds came from a run that was 15.8% faster than the previous record of 131, timed side by side on the same machine, on two different hidden tests.

We also measured where the time goes. The answers are one or two word pieces long, so reading the question takes about **83% to 87%** of the time on the full test, and writing the answer takes the rest. Letting the brain keep the fixed opening of every question, instead of reading it again each time, cut the time per answer by **32%**. Several things did not hold up: squeezing a brain too hard failed the reading section, a simply smaller brain failed badly, and on a later third hidden test some records sat just under a pass mark.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** faster llm inference, llm inference on cpu, cpu inference benchmark, llm speed benchmark, run llm without gpu, small language models, llm quantization, prompt caching, mixture of experts, prefill vs decode, efficient AI, AI efficiency benchmarks

![A small robot sits at a school desk beside an ordinary desktop computer and races through a stack of test papers. A large stopwatch on the wall times the whole test. Labels read: school test, one stopwatch, ordinary computer.](hero.jpg)

## 1. Introduction

A large AI model usually runs on an expensive graphics chip in a data center far from the person asking. A brain that is smart enough and quick on a plain processor could run on a laptop, an office server, a car or a phone. Speed on everyday hardware is what makes AI cheap and private.

Speed alone is easy to fake: a brain that answers instantly and gets everything wrong is no use. So Fastest Brain ties speed to a school test with pass marks. It is the speed twin of our Tiny Brain work, which uses the same test and scores memory instead of time.

Timing is the hard part. One answer takes a fraction of a second, too short to time fairly, and rented machines of the same type differ a lot. One entry took 135.9 seconds per 1,000 questions on one machine and 99.5 on another of the same kind.

This paper makes three contributions:

- A speed test that is hard to game: one stopwatch for a whole hidden school test, start-up included, on one ordinary 8-core computer, with each new entry timed side by side with the old record.

- Four days of records: Grade School from 210 to 110 seconds per 1,000 questions, High School from 645 to 239, College from 1,102 to 353.

- Where the time goes (mostly reading the question), and what did not hold up.

## 2. The test

Table 1 gives the short version of the public rules. The Record history section of this paper gives the rest.

**Table 1. The Fastest Brain test at a glance.**

| Part | What it is |
|---|---|
| The machine | One fixed type of ordinary computer: 8 processor cores, no graphics chip, fixed memory. |
| Three levels | Grade School (reading, facts, math, puzzles; size limit 2.5 GB), High School (reading, facts, math, logic; 5 GB) and College (science, math, reasoning, code; 12 GB). |
| The questions | The same school test as Tiny Brain. Every question comes in two wordings, so a Grade School run is 1,700 questions, High School 1,800 and College 1,900. |
| Pass marks | Every section must pass. Grade School: reading 75, facts 69, math 54, puzzles 40. High School: 32, 71, 29 and 31. College science: 61. |
| Hidden tests | Drawn fresh for each official run; never a public practice question. |
| One at a time | A judge hands over one question and waits for the answer before the next. |
| The opening | One fixed opening starts every question. Since December 11, 2026 it may hold up to 2 solved examples per section from the public practice questions, and the brain may keep it in memory. Nothing else may be kept. |

**The score.** The stopwatch starts before the brain is loaded and stops after the last answer. The total is divided by the number of questions and multiplied by 1,000. Lower wins. Start-up counts because a real user waits for it too.

**Why one stopwatch.** Our first draft scored seconds per answer: 0.28, 0.77 and 1.34 at the three levels. A whole test takes minutes and is easy to time exactly. The three Grade School runs of our first entry gave 208.2, 210.3 and 211.0, within about 1% of each other.

**Why side by side.** Each new entry takes turns with the current record on the same machine. The new record is the old record's time times the ratio of the two, averaged over two hidden tests, so a fast or slow machine affects both equally. A session is thrown out if a fixed reference brain drifts by more than 5%. The rules ask for at least 5% faster on three hidden tests in a row; Section 4 says where our records fall short of that.

![Two small robots race in two lanes of one track built on top of a single computer. One shared stopwatch times them both, so a slow or fast day affects both. Labels read: same machine, new entry, old record.](side-by-side.jpg)

*Illustration. Side by side. A new entry and the old record take turns on the same machine, and the record is set by the ratio of their times.*

## 3. Results

### 3.1 The records, step by step

Table 2 lists every Benny Labs record with its date. Each step was timed side by side with an earlier record on the same machine and passed every section on two different hidden tests.

**Table 2. Fastest Brain records, seconds per 1,000 questions (lower is better).**

| Date (2026) | Record | Grade School | High School | College | What was compared |
|---|---|---|---|---|---|
| Thu, Dec 10 | Record 0 | 210 | 645 | 1,102 | The starting line: a 1.5-billion, 3-billion and 7-billion-number brain |
| Fri, Dec 11 | Record 1 | 169 | 435 | 551 | A faster program to run the brain; a newer, smaller brain for College |
| Fri, Dec 11 (evening) | Record 2 | 143 | 348 | 551 (stands) | Solved examples allowed in the opening |
| Sat, Dec 12 | Record 3 |  |  | 383 | A mixture-of-experts brain |
| Sat, Dec 12 | Record 4 | 131 | 317 |  | Not described here |
| Sat, Dec 12 | Record 5 |  |  | 353 | Not described here |
| Mon, Dec 14 | Records 5 to 7 |  | 288, 256, **239** |  | Not described here |
| Mon, Dec 14 | Record 5 | **110** |  |  | Not described here |

Figure 1 shows the Grade School path. In four days the time for 1,000 questions fell from 210 to 110 seconds, a cut of 48%. High School fell by 63% and College by 68%.

![Bar chart of the Grade School Fastest Brain record in seconds per 1,000 questions: Record 0 210 on December 10, Record 1 169 and Record 2 143 on December 11, Record 4 131 on December 12, and Record 5 110 on December 14, 2026.](chart1.png)

*Figure 1. The Grade School record, December 10 to 14, 2026. Each step passed every section on two hidden tests, timed side by side with an earlier record on the same machine. Grade School has no Record 3; that number went to a College step.*

### 3.2 How each step was checked

The raw times move a lot from machine to machine; the ratio stays steady. Record 1 at Grade School ran 118.5 seconds against Record 0's 146.9 on one hidden test, and 113.6 to 113.9 against 141.0 and 142.2 on the other: 20% faster. At College the mixture-of-experts brain of Record 3 took 374.5 seconds against Record 0's 1,082.7 and 1,170.7, and 376.4 against 1,036.5 and 1,036.6, while scoring 93 to 94 in science against a mark of 61. The faster program behind Record 1 gave 18% to 32% on its own.

Table 3 shows the check behind the current Grade School record. The two machines differed by more than a quarter in raw speed, yet the ratio came out the same on both.

**Table 3. Grade School Record 5 against Record 4, seconds per 1,000 questions, same machine for each hidden test.**

| Hidden test | Record 4 (three runs) | New entry (two runs) | Faster by | Thinnest section |
|---|---|---|---|---|
| A | 135.9, 135.3, 135.3 | 114.7, 113.5 | 15.8% | puzzles 45.6 (mark 40) |
| B | 99.5, 98.8, 98.8 | 83.7, 83.0 | 15.8% | math 58.0 (mark 54) |
| Posted record: 131 × (1 − 15.8%) = 110 seconds per 1,000 questions. |

The High School records of December 14 were checked the same way: Record 5 (288) was 11.1% and 7.4% faster than Record 4, Record 6 (256) 11.9% and 10.6% faster than Record 5, and Record 7 (239) 7.4% and 6.0% faster than Record 6.

![Grouped bar chart of seconds per 1,000 questions, first record against current record: Grade School 210 to 110, High School 645 to 239, College 1,102 to 353.](chart2.png)

*Figure 2. First and current record at each level. Grade School is 48% faster, High School 63% and College 68%, every one still passing every section of its test.*

### 3.3 Where the time goes: reading the question, not writing the answer

A school answer is very short: a letter, a number or one word. On the full Grade School test our first builds wrote 1.76 word pieces per answer on average, against about 52 word pieces in each question. So the brain spends most of its time reading. Table 4 gives the share of time spent reading the question in the logged runs.

**Table 4. Share of answer time spent reading the question, Grade School, 1.5-billion-number brain.**

| Run | Questions | Seconds per answer | Reading share | Writing share |
|---|---|---|---|---|
| 8-bit build, full test, 8 cores | 1,700 | 0.294 | 83.3% | 16.7% |
| 4-bit build, full test, 8 cores | 1,700 | 0.249 | 85.3% | 14.7% |
| 6-bit build, full test, 8 cores | 1,700 | 0.336 | 86.5% | 13.5% |
| 6-bit build, opening kept between questions | 400 | 0.435 | 93.4% | 6.6% |
| 6-bit build, opening read again every time | 400 | 0.641 | 95.5% | 4.5% |
| Later record build, per question | timed sample | about 0.155 | about 80% | about 20% |

On the full test reading took 83% to 87% of the time, so shortening answers can win back only a small slice. Keeping the fixed opening in memory, instead of reading it again for every question, cut the time per answer from 0.641 to 0.435 seconds in a 400-question comparison, 32% less. Even in a later, much faster build, reading took about 124 thousandths of a second per question against about 31 for writing.

![A small robot reads a long scroll that spills onto the floor, while holding only a tiny card for its answer. An hourglass beside the scroll shows where the time goes. Labels read: reading the question, short answer, most of the time.](reading.jpg)

*Illustration. Where the time goes. The questions are long and the answers are a word or two, so most of the time is spent reading.*

**Cores.** The same 6-bit brain took 2.52 seconds per answer on 1 core and 1.36 on 2 cores (200-question samples), and 0.336 on all 8 cores (full test). The samples differ, so this is a rough guide, but every core counts.

## 4. What did not hold up, and limits

- **Two hidden tests, not three.** The rule asks for three hidden tests in a row; every record in Table 2 was checked on two. On a later official third High School test, Record 4 (317) passed, but the brain behind Records 5 to 7 scored 31.2 in reading against a mark of 32.

- **Grade School sits close to the reading mark.** On a fresh Grade School test we drew ourselves, outside the official set, the Record 4 brain and the Record 5 entry scored 72.4 to 72.8 in reading against 75. Passing depends on the draw.

- **Squeezing too hard.** The plain 4-bit build was the fastest first build (0.249 seconds per answer) but scored 72.4 in reading and failed. A squeeze that keeps the most important parts sharp passed.

- **Smaller brains.** A half-billion-number brain scored 29 to 40 in reading. Brains of about one billion numbers from three other families failed reading and puzzles. Cutting layers out of a brain wrecked its scores.

- **Examples are not always faster.** At College, solved examples raised the scores but slowed the mixture-of-experts brain from 374 to 456 seconds. A lighter squeeze of it was also slower, at 528.

- **The program matters.** The same brain took 671 seconds on a standard program and 374 on a faster one.

- **Other brains.** The December 12 speed changes made Llama-3.2-3B 13% to 14% faster and Gemma-3-4B about 11% faster, but Llama-3.2-3B failed High School logic (24 to 25 against 31).

- **Machines drift.** Raw times swung by up to a fifth. One machine ran Record 2 at 194 and 219 seconds where it usually took about 160, and was thrown out.

- **Single runs and our own test.** The High School and College starting times are one run each. We built the test, the judge and every record so far.

![A small robot squeezes a thick book in a wooden press, and a few pages slip out onto the floor. A balance scale beside it weighs speed against passing the test. Labels read: squeezed too hard, lost pages, still must pass.](squeeze.jpg)

*Illustration. Too much squeeze. A brain squeezed too hard got faster but lost enough to fail a section of the test.*

## 5. Related work

MLPerf Inference [1] set a common way to time models on many kinds of hardware under fixed accuracy targets. Fastest Brain keeps that spirit, speed counts only if the answers are right, and narrows it to one ordinary computer, one stopwatch for a whole school test and a side-by-side ratio.

Much of the speed in our records comes from familiar families of ideas. Storing a model's numbers in fewer bits makes it faster on a plain processor, and work such as LLM.int8() [2], GPTQ [3] and AWQ [4] showed how far that can go before quality drops. Our 4-bit failure fits that picture. Reusing the shared opening of a prompt is the idea behind prefix sharing in serving systems such as vLLM's PagedAttention [5] and SGLang's RadixAttention [6]. Our measurements show why it matters so much here: when answers are a word long, reading is the cost. Mixture-of-experts models [7] wake only part of their numbers for each word, which is why a large one could be both smarter and faster at College. Solved examples in the prompt go back to few-shot prompting [8].

What we add is a fixed public speed test on ordinary hardware with pass marks, dated records on it, and a plain report of what failed.

## 6. What comes next

- **A third hidden test for every record.** Each record needs a third official hidden test to meet the posted rule, and the thin reading margins need a closer look.

- **Reading faster.** With 80% or more of the time spent reading, faster question reading is the clearest road to the next records. Our Dynamic Beads paper measures one route to faster prompt reading on a larger model.

- **Under 100 seconds.** The benchmark marks a Grade School pass under 100 seconds per 1,000 questions as a milestone. The current record is 110.

## Record history: how the result got better

From December 10 to December 14, 2026, we got better and better. The first Grade School entry needed 210 seconds per 1,000 questions. The record now stands at 110. High School went from 645 to 239, and College from 1,102 to 353. The number is the time for the whole school test, start-up included, divided by the number of questions and multiplied by 1,000. Lower is better, and a time counts only if every section passes.

The tables below list every record at each level, oldest first. They add two things Table 2 does not show: the size of each brain and how each time was checked. All entries are Benny Labs entries, and all passed the school test.

**Record history. Grade School, seconds per 1,000 questions (size limit 2.5 GB).**

| Date (2026) | Record | Score | Size | How it was checked |
|---|---|---|---|---|
| Thu, Dec 10 | Record 0 | 210 | 1.1 GB | Three full runs: 208, 210 and 211 |
| Fri, Dec 11 | Record 1 | 169 | 1.1 GB | Side by side with Record 0: 20% faster, two hidden tests, four full runs |
| Fri, Dec 11 | Record 2 | 143 | 1.14 GB | Side by side with Record 0: 32% faster, two hidden tests |
| Sat, Dec 12 | Record 4 | 131 | 1.14 GB | Side by side with Record 2: 8% faster, two hidden tests, at least two runs each |
| Mon, Dec 14 | Record 5 | 110 | 1.5 GB | Side by side with Record 4: 15.8% faster, two hidden tests, two runs each |

**Record history. High School, seconds per 1,000 questions (size limit 5 GB).**

| Date (2026) | Record | Score | Size | How it was checked |
|---|---|---|---|---|
| Thu, Dec 10 | Record 0 | 645 | 2.8 GB | One full run of 1,800 questions, start-up included |
| Fri, Dec 11 | Record 1 | 435 | 2.8 GB | Side by side with Record 0: 32% faster, two hidden tests |
| Fri, Dec 11 | Record 2 | 348 | 2.17 GB | Side by side with Record 0: 46% faster, two hidden tests |
| Sat, Dec 12 | Record 4 | 317 | 2.0 GB | Side by side with Record 2: 9% faster, two hidden tests, two runs each |
| Mon, Dec 14 | Record 5 | 288 | 2.0 GB | Side by side with Record 4: 11% and 7% faster on two hidden tests |
| Mon, Dec 14 | Record 6 | 256 | 3.1 GB | Side by side with Record 5: 12% and 11% faster on two hidden tests |
| Mon, Dec 14 | Record 7 | 239 | 3.1 GB | Side by side with Record 6: 7% and 6% faster on two hidden tests, two runs each |

**Record history. College, seconds per 1,000 questions (size limit 12 GB).**

| Date (2026) | Record | Score | Size | How it was checked |
|---|---|---|---|---|
| Thu, Dec 10 | Record 0 | 1,102 | 4.7 GB | One full run of 1,900 questions, start-up included |
| Fri, Dec 11 | Record 1 | 551 | 3.3 GB | Half the time of Record 0 side by side, two hidden tests |
| Sat, Dec 12 | Record 3 | 383 | 11.8 GB | Side by side with Record 0: 65% faster, two hidden tests |
| Sat, Dec 12 | Record 5 | 353 | 11.8 GB | Side by side with Record 3: 8% faster, two hidden tests, two runs each |

### More raw times from the first two steps

Each pair below is the new entry against Record 0, in seconds, on the same machine.

- **Record 1, High School:** 427.7 against 632.5 on the first hidden test, and 376.9 against 558.4 on the second.

- **Record 1, College:** 414.9 against 877.3 on the first hidden test, and 550.4 against 1,044.2 on the second.

- **Record 2, Grade School:** 114.4 against 170.8 on the first hidden test. On the second, 121.8 and 122.3 against 175.8.

- **Record 2, High School:** 367.9 against 662.5 on the first hidden test, and 352.3 against 673.5 on the second.

### The test, in short

Table 1 and Section 2 give the main rules. These are the other public ones.

- **Two wordings.** A pass mark is the percent of questions answered right in both wordings.

- **All College pass marks:** science 61, math 26, reasoning 16 and code 14.

- **The machine:** the 8 cores are pinned, with 16 GB of memory and no internet.

- **Time limits:** up to 10 minutes for start-up plus the first answer, then 60 seconds per answer.

- **What is allowed:** any engine, any programming language and hand-tuned code for the processor. Any way of making the brain smaller or simpler, as long as it fits the size limit and still passes.

- **The record step:** at least 5% faster than that level's record, on three hidden tests in a row. Section 4 says where our records were checked on two.

- **Other milestones named:** Blink, a Grade School pass under 100 seconds per 1,000 questions. Twice as fast, halving a level's record in one step. One core, a Grade School pass on a single processor core in under 1,000 seconds. Quick and tiny, also holding the Tiny Brain record for the same level.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

A small AI can pass a whole school test on an ordinary 8-core computer with no graphics chip, quickly. In four days the Grade School record fell from 210 to **110 seconds per 1,000 questions**, High School from 645 to 239 and College from 1,102 to 353, each step timed side by side on the same machine and passing every section on two hidden tests. Reading the question takes most of the time, about 83% to 87% on the full test, so that is where the next gains are. The limits are real: our records were checked on two hidden tests where the rule asks for three, and some sit just above, or on a later test just below, a pass mark. The rest of the rules are in the Record history section of this paper.

## 8. About Benny Labs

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

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and test what a change really costs in right answers. The full method behind this paper is open for licensing, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. V. J. Reddi, C. Cheng, D. Kanter, P. Mattson, and others, "MLPerf Inference Benchmark," arXiv:1911.02549, 2019. [arxiv.org/abs/1911.02549](https://arxiv.org/abs/1911.02549)
2. T. Dettmers, M. Lewis, Y. Belkada, L. Zettlemoyer, "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," arXiv:2208.07339, 2022. [arxiv.org/abs/2208.07339](https://arxiv.org/abs/2208.07339)
3. E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh, "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers," arXiv:2210.17323, 2022. [arxiv.org/abs/2210.17323](https://arxiv.org/abs/2210.17323)
4. J. Lin, J. Tang, H. Tang, S. Yang, and others, "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration," arXiv:2306.00978, 2023. [arxiv.org/abs/2306.00978](https://arxiv.org/abs/2306.00978)
5. W. Kwon, Z. Li, S. Zhuang, Y. Sheng, and others, "Efficient Memory Management for Large Language Model Serving with PagedAttention," arXiv:2309.06180, 2023. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
6. L. Zheng, L. Yin, Z. Xie, and others, "SGLang: Efficient Execution of Structured Language Model Programs," arXiv:2312.07104, 2023. [arxiv.org/abs/2312.07104](https://arxiv.org/abs/2312.07104)
7. N. Shazeer, A. Mirhoseini, K. Maziarz, A. Davis, Q. Le, G. Hinton, J. Dean, "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer," arXiv:1701.06538, 2017. [arxiv.org/abs/1701.06538](https://arxiv.org/abs/1701.06538)
8. T. B. Brown, B. Mann, N. Ryder, M. Subbiah, and others, "Language Models are Few-Shot Learners," arXiv:2005.14165, 2020. [arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)

## How to cite

B. Goldstein, "Fastest Brain: Passing a Whole School Test on an Ordinary 8-Core Computer in 110 Seconds per 1,000 Questions," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #FasterLlmInference #LlmInferenceOnCpu #CpuInferenceBenchmark #LlmSpeedBenchmark #RunLlmWithoutGpu #SmallLanguageModels #LlmQuantization #PromptCaching #MixtureOfExperts #PrefillVsDecode #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [fastest-brain.pdf](fastest-brain.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
