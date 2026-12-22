![A small friendly robot at a workbench lowers a tiny glowing brain into a pocket-sized device. Behind it, a giant overstuffed suitcase of number cards is stuck in a doorway that is too small for it.](hero.jpg)

Working paper · Model compression and on-device language models

# Tiny Brain: Peak Memory, Not File Size, Decides Where a Language Model Can Run

A language model that passes a hidden school test while using 0.632 GB of memory, 68% less than our first record, on an ordinary computer with no graphics card

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 15, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:45):** [![Tiny Brain explained](https://img.youtube.com/vi/0b1S9Zmftsg/hqdefault.jpg)](https://youtu.be/0b1S9Zmftsg)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

A language model can be a small file and still need a great deal of memory to run. Our first brain was a file of about 1.2 GB. Opened the usual way, it took **7.17 GB** of memory. A phone, a car or a toy does not care how small the download was. It has to find the memory, or the model does not run. So this paper scores a model by its **peak memory**: the most memory it uses at any moment while it loads and answers.

Under that score, we brought a brain that passes a four-section school test from **2.02 GB** to **0.632 GB** of peak memory in six days, a drop of 68%. Every record passed all four sections on three hidden tests, on an ordinary computer with 8 processor cores and no graphics card.

The largest single gain came from one idea: **keep the weights packed in memory and unpack only one small piece at a time**. A 4-bit brain run this way answered in 1.25 GB, less than a fifth of 7.17 GB, with the same answers as the same brain opened in full. The rest came from a leaner program around the brain, fewer bits for the parts that do the least work, and grouping those quiet parts so they pack more tightly.

Every number here was tested and measured by Benny Labs in December 2026. We also report what failed, and what the saving costs in time. Section 5 gives the main ideas. The full recipe is available for license.

**Keywords:** peak memory, model compression, LLM quantization, small language models, on-device AI, edge AI, mixed-precision quantization, memory-efficient inference, low-RAM LLM, 4-bit quantization, efficient AI, AI efficiency benchmarks

## 1. Introduction

When people say a language model is "small", they usually mean its file is small. That number is easy to read off a download page, and it is the number most compression work reports. But a file is how a model is stored, not how it works. To answer a question, the model has to be opened in memory, and an opened model can be several times the size of its file.

This matters most on small devices. A phone, a car or a toy has a fixed amount of memory. If the model needs more than is free, it does not run slowly. It does not run at all.

So we asked a different question from the usual one. We fix what a brain must be able to do, by a test with pass marks. Then we ask: what is the least memory it can use while doing it?

### 1.1 Model compression, quantization and peak memory

LLM quantization stores each number of a model in fewer bits, and model compression packs what is left. Both make the file smaller. Neither says how much memory the model needs when it runs, because a packed file is often unpacked in full before the first word is read. Peak memory counts everything: the weights, the program that runs them, and every temporary copy.

This paper makes three contributions:

- A plain and strict score for an on-device model: peak memory while answering, under a time limit, with no reading from disk after loading.

- A path of ten records under that score, from 2.02 GB to 0.632 GB, each one passing all four sections on three hidden tests.

- A report of which ideas gave the gains, which ones failed, and what the gains cost in time.

## 2. The test and the score

The brain sits the Grade School level of the Tiny Brain test. It has 850 questions in four sections, pitched at about what a good 4th to 6th grader can do.

**Table 1. The four sections. A pass needs the mark in every section.**

| Section | What is asked | Questions | Pass mark |
|---|---|---|---|
| Reading | Short everyday stories: where did someone go last, who has the ball now | 250 | 75 |
| Facts | Common knowledge about the world, asked plainly | 100 | 69 |
| Math | Sums and simple word problems | 250 | 54 |
| Puzzles | Number patterns, letters, short logic | 250 | 40 |

**Every question is asked twice, in two different wordings,** and it counts only if both answers are right. That is why the marks look low. The best guessing programs we could write score under 10. Each pass mark is what a well-known small open model, Qwen2.5-1.5B-Instruct [9], scores on average across five fresh tests, minus how much its own score swings from one test to the next.

The test is hidden: each official run draws fresh questions. Every record here passed every section on three hidden tests, and the scores shown are the averages of the three.

The score is the most memory the brain's program uses at any moment while it loads and answers the whole test, in bytes, as counted by the operating system. Four rules keep that number honest:

- **One machine.** 8 ordinary processor cores, no graphics card, 16 GB of memory, no internet.

- **A time limit.** Each answer must come within 2 minutes.

- **No reading from disk after loading.** Otherwise a brain could leave its weights on disk, read a little at a time, and look tiny without being small.

- **Same every time.** The test is run twice with the questions in two different orders, and both runs must give the same answers.

The brain starts from an open model. Everything it needs, including its word list and the program that runs it, counts toward the score. Only Python and NumPy are provided.

## 3. Where the memory goes

A running language model fills memory with the stored weights, the opened copies the arithmetic works on, the program itself, and the notes the model keeps about the text it has read.

The usual way to run a packed model is to open every weight at start-up and keep it open. Then the opened copies are by far the largest part. That is what happened to our first brain: 1.2 GB packed, 7.17 GB opened.

![On the left a small closed suitcase sits on a scale. On the right the same suitcase is open and a mountain of number cards fills the room while a small robot looks up at it.](suitcase.jpg)

*Illustration. A small file can open into something much larger. The room it needs when open is its real size.*

Once the opened copies are dealt with, the other parts come into view. In our early runs about 0.45 GB of the footprint was the program itself, not the brain. Later, with the program trimmed, the packed brain became the floor: 0.919 GB at load. Later still, at 0.764 GB, memory after loading sat near 725 MB and the peak rose about 40 MB above that while the largest blocks were being unpacked. Each stage of the work went after whichever part was largest at the time.

## 4. Results

Figure 1 and Table 2 show all ten records. The numbers are the ones on the public Tiny Brain record page.

![Bar chart. Record 0: 2.02 GB. Record 1: 1.37. Record 2: 1.13. Record 3: 1.03. Record 4: 0.970. Record 5: 0.921. Record 6: 0.812. Record 7: 0.764. Record 8: 0.720. Record 9: 0.632 GB.](chart1.png)

*Figure 1. Peak memory of each record, in GB, with the day it was set in December 2026. Every bar passed all four sections on three hidden tests. The last bar is the current record.*

**Table 2. The ten records. Scores are averages over three hidden tests. Time is seconds per answer on 8 processor cores (Record 8: 6 cores).**

| Record | Day | Peak memory | Below Record 0 | Reading | Facts | Math | Puzzles | Time: usual / slowest |
|---|---|---|---|---|---|---|---|---|
| 0 | Dec 9 | 2.02 GB |  | 79.9 | 75.3 | 61.6 | 45.2 | 29 / 52 |
| 1 | Dec 11 | 1.37 GB | 32% | 79.5 | 75.7 | 56.5 | 45.2 | 46 / 83 |
| 2 | Dec 11 | 1.13 GB | 44% | 79.5 | 75.7 | 56.5 | 45.2 | 32 / 55 |
| 3 | Dec 11 | 1.03 GB | 49% | 79.9 | 78.0 | 58.5 | 44.0 | 32 / 56 |
| 4 | Dec 12 | 0.970 GB | 52% | 79.9 | 78.0 | 58.5 | 44.0 | 39 / 58 |
| 5 | Dec 12 | 0.921 GB | 54% | 78.9 | 77.7 | 60.4 | 41.7 | 45 / 86 |
| 6 | Dec 12 | 0.812 GB | 60% | 77.9 | 74.3 | 60.8 | 41.5 | 42 / 72 |
| 7 | Dec 14 | 0.764 GB | 62% | 77.9 | 74.3 | 60.8 | 41.5 | 65 / 83 |
| 8 | Dec 14 | 0.720 GB | 64% | 76.9 | 76.7 | 60.5 | 44.4 | 69 / 94 |
| **9** | Dec 15 | **0.632 GB** | **68%** | 78.0 | 78.7 | 59.3 | 42.8 | 46 / 58 |
| Pass mark |  |  |  | 75 | 69 | 54 | 40 | 120 at most |

Several pairs of records have exactly the same scores: 1 and 2, 3 and 4, 6 and 7. In each pair the brain is the same and only the way of running it changed. Memory fell and the answers did not move. Puzzles is the tightest section throughout.

### 4.1 The file size said 1.2 GB. The memory said 7.17 GB.

Our first brain was a packed file of about 1.2 GB. Opened in full, it needed 7.17 GB, about six times its file. We rebuilt the program to open one layer at a time, use it and let it go. The same brain then answered in **2,023,378,944 bytes**, about 2.02 GB, less than a third of 7.17 GB. That became Record 0.

### 4.2 Keep it packed, open one piece at a time

The next step carried the same idea further. The weights are loaded once, in packed form, and they stay packed in memory. At each step the program unpacks only the small piece it is about to use, does the arithmetic, and moves on.

![A tall shelf of tightly rolled paper scrolls, all tied shut. A small robot at a small desk has unrolled a single scroll to read it.](unpack.jpg)

*Illustration. The scrolls stay rolled on the shelf. Only the one being read is open, so a small desk is enough.*

A 4-bit brain with a 0.79 GB file, run this way, answered in **1.25 GB** of memory. That is about 38% under Record 0, and less than a fifth of the 7.17 GB we started from. Its answers were the same as those of the same brain opened in full: on a check set of 48 questions, 48 of 48 matched.

That 4-bit brain did not become a record. It passed on average, but it scored 53.2 in math on one of the three hidden tests, just under the mark of 54. The brain that did pass everything, run the same way, needed 1.37 GB. That is Record 1, 32% under Record 0.

The price is time. Each piece is unpacked every time it is needed, so answers come more slowly. The usual answer went from 29 seconds to 46, and the slowest rose to 83 seconds. The time limit on the test was raised from 60 seconds to 2 minutes to make room for it.

### 4.3 A leaner program, and smaller pieces

Record 2 is the same brain as Record 1, with the same answers. Only the program around it changed. It loads the weights straight into their final place instead of through temporary copies. Peak memory fell 17%, to 1.13 GB, and answers became faster, not slower. Trimming the program was the cheapest gain of the whole path.

Record 4 is the same brain as Record 3, unpacked in smaller pieces. Peak memory fell from 1.03 GB to 0.970 GB with the same answers, at about 39 seconds for a usual answer.

### 4.4 Fewer bits for the parts that do the least

By Record 5 the packed brain was nearly all of the footprint, so the brain itself had to shrink. Not every part of a brain needs the same detail. Record 6 kept full detail where the brain is busy and stored the quiet parts in fewer bits.

![A library with a few thick, detailed books in use at the front and many thin booklets at the back. A small robot librarian gathers the thin booklets into one tidy box.](quiet.jpg)

*Illustration. Busy parts keep their detail. Quiet parts are stored more briefly and kept together.*

Two kinds of quiet part passed the tests (Table 3). The first is the rows of the word table that belong to rare words. The second is the attention heads the brain uses least, stored at 4 bits. Together they made the brain 31.9 MB smaller. Alongside them, the weights were held more tightly packed in memory. That change alone brought Record 5 from 0.921 GB to about 0.860 GB with identical answers and no loss of speed. The whole stack measured **0.812 GB**, twice, on fresh machines. On the 48-question check, 46 of 48 answers matched the brain before the cuts, and it passed all three hidden tests.

**Table 3. Cuts tried on the way to Record 6. "Saved" is how much smaller the brain became.**

| What was stored in fewer bits | Saved | Result |
|---|---|---|
| Rows of the word table for rare words (three versions) | 9.1 to 18.2 MB | Passed |
| The least-used attention heads, at 4 bits | 8.3 MB | Passed |
| Quiet heads and rare word rows together | 31.9 MB | Passed; used in Record 6 |
| The quietest neurons | 24 MB | Failed |
| Whole layers that looked safest |  | Failed a hidden test |
| Everything at once | 37 MB | Failed |

### 4.5 Grouping the quiet parts, and one shared work area

Record 8 added two things. First, the quiet parts of the brain were moved next to each other. Parts that are alike pack more tightly when they sit together, and a whole group can then be unpacked or skipped in one go. This squeeze passed all three hidden tests and made the packed brain about 27 MB smaller than Record 6. Second, the program stopped paying for memory it only needed at start-up, and it reused one work area for every piece it unpacked.

The second change went wrong before it went right. A first version kept a separate spare work area for each shape of block. The spares added up to about 70 MB and the peak rose to 0.804 GB, worse than before. With one shared work area the peak came down to 0.719 GB on the eight longest questions, with all answers matching. The record run measured **0.720 GB**, 6% under Record 7 and 64% under Record 0, with the slowest answer at 94 seconds.

### 4.6 The current record: 0.632 GB

Record 9, set on December 15, 2026, stands at **632,176,640 bytes**, about 0.632 GB. It is 12% under Record 8 and 68% under Record 0. It is a smaller brain, squeezed more carefully, and it passed every section on all three hidden tests. A usual answer takes about 46 seconds and the slowest took 58. This paper reports that result but not its method; the same goes for Records 3, 5 and 7.

## 5. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **Stay packed.** The weights are loaded once, in their packed form, and are never all open at the same time. What sits in memory is close to what sat in the file.

- **One piece at a time.** When the brain needs a block of weights, only that block is unpacked into a work area. It is used and then written over by the next one. The smaller the pieces, the lower the peak and the longer each answer takes.

- **A program on a diet.** The program builds each part of the brain directly in its final place, so nothing is held twice, and it gives back the memory it only needed while starting up.

- **One work area for all.** Every block is unpacked into the same shared space, sized for the largest one. Keeping a spare space per kind of block costs more than it saves.

- **Detail where the work is.** We measure which parts of the brain are busy on ordinary text. Rows for rare words and attention heads that are seldom used are stored in fewer bits. When a number loses bits it is rounded again to the nearest value it can still hold, never simply cut short.

- **One tag per block.** Each block carries a small tag that says how much detail it keeps, how tightly it is packed and when it is unpacked. One tag sets all three together.

- **Quiet parts sit together.** Parts stored the same way are placed side by side, so they pack more tightly and can be handled as one group.

- **Check every step.** A change that only moves numbers around must give identical answers. A change that drops detail must first pass practice tests and then all three hidden tests.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 6. What did not work

- **The quietest neurons were not quiet enough.** Storing them in fewer bits would have saved 24 MB, but the brain then failed. They were quiet on everyday text and only half as quiet on quiz text.

- **Whole layers in fewer bits failed.** The layers that looked safest in our measurements still failed a hidden test.

- **Stacking everything failed.** Cuts that each pass alone do not always pass together. The 37 MB stack failed. Later, at 0.764 GB, a stack of 30.2 MB passed all three hidden tests on screening runs, while a larger one of 35.7 MB failed reading on one test, 73.2 against the mark of 75.

- **Slower, tighter packers were not worth it.** They saved less than expected and ran 13 times slower.

- **No duplicate blocks to share.** We looked for blocks of weights that repeat and could be stored once. There were none.

- **Guessing the topic had little to offer.** We hoped to keep open only the parts a given topic needs. But 80% of the busy cells are busy for every topic.

- **Storing scale numbers as differences** saved only 0.04 MB.

## 7. Related work

Deep Compression [1] showed that pruning, shared values and coding together can make a network many times smaller on disk. Integer quantization [2] made low-bit arithmetic practical on phones. For language models, LLM.int8() [3], GPTQ [4] and AWQ [5] store weights at 8, 4 or fewer bits with little loss. Mixed-precision methods such as HAWQ [6] give different layers different numbers of bits, and Michel and others [7] showed that many attention heads can be removed with small effect. Fewer bits for quiet parts is therefore not new, and we do not claim it as such.

Two lines of work are closest to our question. MCUNet [8] treats peak memory, not model size, as the limit on microcontrollers, and plans image models around it. "LLM in a flash" [10] runs language models larger than the free memory by reading weights from flash storage when they are needed. Our rule set points the other way: no reading from disk after loading, so the whole brain must truly fit in memory. Qwen2.5 [9] is the open model family behind the pass marks.

What we add is a strict score for peak memory, ten records measured under it, and a report of what held up and what did not.

## 8. Scope and limits

- **Memory was bought with time.** The current record takes about 46 seconds for a usual answer, and a full test run takes about 22 hours. A product would need a different balance.

- **One level, one test.** All results are on the Grade School level, in English, with short answers that a program can mark. Harder levels will need larger brains.

- **One machine.** Memory was counted on our standard machine with our scoring program. We have not yet run these brains on a phone or a low-cost chip.

- **Close to the marks.** The pass marks allow for the swing between tests, and every record passed three hidden tests. Still, the puzzles score is within a few points of its mark.

- **Our own test.** We wrote the test and the rules ourselves, and the methods are given here only in outline.

## 9. Conclusion

File size is the wrong ruler for a model that has to run on a small device. Our first brain was 1.2 GB on disk and 7.17 GB in memory. Measured by peak memory, the same school test went from 2.02 GB to 0.632 GB in six days, 68% less, with every record passing three hidden tests on an ordinary computer.

The lesson is in the order of the gains. First, stop opening the whole model: keep it packed and unpack one piece at a time. Second, trim the program around it, which costs no answers at all. Only then cut detail from the brain, and only from parts that are quiet on the work it will really do. Check every step against a test the brain has never seen.

For a far smaller brain on a far narrower school, see Grow, Shrink, Check. For models spread over several machines, see Brain Splitting and One Brain, Many Machines. All papers are listed on the research page.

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

1. S. Han, H. Mao, W. J. Dally, "Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding," arXiv:1510.00149, 2015. [arxiv.org/abs/1510.00149](https://arxiv.org/abs/1510.00149)
2. B. Jacob, S. Kligys, B. Chen, M. Zhu, and others, "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference," arXiv:1712.05877, 2017. [arxiv.org/abs/1712.05877](https://arxiv.org/abs/1712.05877)
3. T. Dettmers, M. Lewis, Y. Belkada, L. Zettlemoyer, "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," arXiv:2208.07339, 2022. [arxiv.org/abs/2208.07339](https://arxiv.org/abs/2208.07339)
4. E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh, "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers," arXiv:2210.17323, 2022. [arxiv.org/abs/2210.17323](https://arxiv.org/abs/2210.17323)
5. J. Lin, J. Tang, H. Tang, S. Yang, and others, "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration," arXiv:2306.00978, 2023. [arxiv.org/abs/2306.00978](https://arxiv.org/abs/2306.00978)
6. Z. Dong, Z. Yao, A. Gholami, M. W. Mahoney, K. Keutzer, "HAWQ: Hessian AWare Quantization of Neural Networks with Mixed-Precision," arXiv:1905.03696, 2019. [arxiv.org/abs/1905.03696](https://arxiv.org/abs/1905.03696)
7. P. Michel, O. Levy, G. Neubig, "Are Sixteen Heads Really Better than One?" arXiv:1905.10650, 2019. [arxiv.org/abs/1905.10650](https://arxiv.org/abs/1905.10650)
8. J. Lin, W.-M. Chen, Y. Lin, J. Cohn, and others, "MCUNet: Tiny Deep Learning on IoT Devices," arXiv:2007.10319, 2020. [arxiv.org/abs/2007.10319](https://arxiv.org/abs/2007.10319)
9. Qwen Team, "Qwen2.5 Technical Report," arXiv:2412.15115, 2024. [arxiv.org/abs/2412.15115](https://arxiv.org/abs/2412.15115)
10. K. Alizadeh, I. Mirzadeh, D. Belenko, K. Khatamifard, and others, "LLM in a flash: Efficient Large Language Model Inference with Limited Memory," arXiv:2312.11514, 2023. [arxiv.org/abs/2312.11514](https://arxiv.org/abs/2312.11514)

## How to cite

B. Goldstein, "Tiny Brain: Peak Memory, Not File Size, Decides Where a Language Model Can Run," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The methods are given only in outline, as stated in Section 8.

Keywords: #PeakMemory #ModelCompression #LLMQuantization #SmallLanguageModels #OnDeviceAI #EdgeAI #MixedPrecisionQuantization #MemoryEfficientInference #LowRAMLLM #4BitQuantization #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [tiny-brain.pdf](tiny-brain.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
