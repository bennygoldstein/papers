![A glowing brain split into puzzle pieces, each floating above a different small computer, joined by threads of light](hero.jpg)

Working paper · Distributed LLM inference

# Brain Splitting: Cutting the Talk Between Machines in Distributed LLM Inference

A 32-billion-weight model split across 2, 10 and 100 machines on a slow 10 Mbit line. Network time falls to 32%, 31% and 38% of a plain split, and the test score holds

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Records set December 10 and 12, 2026 · Three of the methods are withheld for now

Research fields: [Faster LLM inference](https://bennylabs.org/guides/faster-llm-inference/), [model compression](https://bennylabs.org/tiny-brain/paper/), [LLM quantization](https://bennylabs.org/guides/llm-quantization/).

## Abstract

The best open language models no longer fit on one home computer, but a group of ordinary machines has memory to spare. Splitting a model across them makes every generated word pass from piece to piece, and on a real internet line almost all of the time goes to waiting for the network, not to computing. We study how far that communication can be reduced without changing what the model knows. We use the open Brain Splitting benchmark: Qwen2.5-32B-Instruct at 16-bit precision, split across 2, 10 or 100 machines, each holding at most its equal share. A fixed exam of 90 questions, each asked twice in different words, must be passed, and every message is charged on a standard line (50 ms per message plus its size at 10 Mbit/s).

Two disclosed methods form the first record: speculative verification, where a 0.5B helper model drafts several words and the whole chain checks them in one trip, and sliced prefill, which turns the reading of the question into an assembly line. On top of these come lossless packing of every message and 8-bit rounding of the numbers that cross each cut. Three further methods are described here only by their measured effect. Network time per 1,000 words fell from 158.8 to **50.1 seconds** on 2 machines (−68%), from 936 to **287 seconds** on 10 machines (−69%), and from 10,884 to **4,092 seconds** on 100 machines (−62%), with the exam passed every time. We also report a negative result: 8-bit rounding is free on 2 and 10 machines but fails on 100, because rounding errors add up over 99 cuts. And we report a lesson about measurement: on a short exam, simply doing the same arithmetic in a different order flips two or three hard answers each way.

**Keywords:** distributed LLM inference, pipeline parallelism, tensor parallelism, speculative decoding, chunked prefill, activation quantization, 8-bit communication, lossless compression, edge inference, Qwen2.5-32B

## 1. Introduction

A 32-billion-weight model at 16 bits needs about 64 GB of memory for its weights alone. That is more than a typical desktop graphics card, laptop or phone has, but a classroom of old computers or a group of phones together has plenty. Volunteer and edge systems that serve a model across such machines exist [1, 2], and they all run into the same wall: when a model is cut into pieces, every new word needs a message to pass across every cut. On a data-centre network each hand-off costs microseconds. On a home internet line it costs tens of milliseconds, and the generation becomes a long chain of waiting.

The question this paper asks is simple: *how little do the pieces need to talk, while the split model stays exactly as capable as the whole one?* We answer it on a public benchmark with three boards (2, 10 and 100 machines). On each board we report how many messages and bytes cross the cuts, and the network time on a fixed standard line. Our contribution is a set of records on all three boards, the step-by-step ablation behind them, one negative result, and a lesson about how big the exam must be.

Three of the methods behind the later records are withheld for now. We give their measured effect, so the records can be checked and beaten, but not how they work. Everything else is described in full.

![A row of small computers, each holding one puzzle piece of a brain, linked by wires where messages queue and wait.](fig1.jpg)

***Figure 1.** The problem. One model is cut into pieces, one per machine. Every new word must cross every cut, and on a slow line most of the time goes to waiting, not computing.*

## 2. The benchmark and its cost model

### 2.1 Model, machines and exam

The model is Qwen2.5-32B-Instruct [3], kept at its native 16-bit precision. On the 2-, 10- and 100-machine boards each machine may hold at most one half, one tenth or one hundredth of it. At 100 machines that is about what a phone can spare, so most cuts have to fall *inside* a layer, not between layers.

The exam has 90 questions: 30 grade-school maths word problems (GSM8K [4]) and 60 multiple-choice questions at high-school and college level (MMLU [5]). Each is asked twice in different wording, giving 180 answers, and a question counts only if both answers are right. The uncut model scores 68.9 and writes 22,768 words. A split passes if it loses at most one question compared with the uncut model. Because an exam this small is noisy (Section 6.3), the 100-machine records were confirmed on 300 fresh hidden questions.

### 2.2 Line time

We do not time a real network, which would depend on the hardware. One rented A100 GPU plays all the machines and records every message that would cross a cut. Each message is then charged

*t* = 0.050 s + 8 · *bytes* / (10 × 10^6 bit/s)(1)

Messages sent at the same moment on separate lines are charged once. The score is the total line time for the whole exam, divided by the uncut model's 22,768 words and multiplied by 1,000. Lower is better. A participant later pointed out that one sentence on the benchmark page described the summing rule differently. The page was corrected on the same day, and every number in this paper uses rule (1) with simultaneous messages charged once. A finer rule, which also limits how much each machine can *receive* at once, is under discussion and could change the 100-machine numbers.

### 2.3 The baseline

The baseline cuts the model into equal pieces in a chain (pipeline parallelism [6]), with cuts at the nearest clean point, and generates one word per trip down the chain. Every word therefore pays every hand-off, and on 100 machines that is 99 hand-offs per word.

## 3. Disclosed methods

### 3.1 Speculative verification across the chain

Speculative decoding [7, 8] lets a small draft model propose several words that the large model checks in one pass. In a split model the benefit is larger than on one GPU: the check of *k* drafted words costs one trip down the chain instead of *k* trips. We use Qwen2.5-0.5B-Instruct as the helper, under 2% of the large model's size. The large model accepts the longest run of drafted words that matches what it would have written itself, plus one word of its own, so the output is the same as the large model's alone. The number of drafted words grows after good rounds and shrinks after bad ones.

![A small robot writes several guess cards that ride one train through the chain; a big brain checks them, keeping the agreed ones.](fig2.jpg)

***Figure 2.** Speculative verification across the chain. A 0.5B helper drafts several words, all of them travel down the chain in one trip, and the large model keeps the run it agrees with. The output matches the large model alone.*

### 3.2 Sliced prefill

Before answering, the model has to read the whole question. Sending it down the chain in one block leaves every machine idle except one. We cut the question into slices: while machine 2 works on slice 1, machine 1 already works on slice 2, in the style of an assembly line [6, 9]. The number of slices is chosen for each question length so that the saving in idle time beats the cost of extra messages (each message pays the 50 ms in (1)).

Together, 3.1 and 3.2 made Record 0, about 2× faster than the baseline on 2 machines and about 1.5× on 100.

![An assembly line of computers, each working on a different slice of a long question at the same time.](fig3.jpg)

***Figure 3.** Sliced prefill. The question is cut into slices, so every machine works on a different slice at the same time instead of waiting its turn.*

### 3.3 Lossless packing

The numbers that cross a cut are 16-bit floating-point values. Their high bytes (sign and exponent) repeat a lot, while their low bytes look close to random. Splitting each message into those two byte streams and compressing them with a standard compressor made messages 28% smaller with no change at all to the numbers.

### 3.4 8-bit messages with exact outliers

We then rounded the numbers at each cut to 8 bits, with one scale per message. A small number of channels in the hidden state carry values far larger than the rest [10, 11], and rounding them destroys accuracy, so the 16 largest channels are sent exactly at 16 bits. With packing, messages shrank to about 30% of their plain size.

![A large plain parcel of numbers next to a much smaller packed parcel, with a few oversized numbers carried separately.](fig4.jpg)

***Figure 4.** Smaller messages. Lossless packing makes every message 28% smaller. Rounding to 8 bits, with the largest channels kept exact, brings it to about 30% of the plain size.*

## 4. Undisclosed methods

**Withheld for now.** Three methods are not described in this version. We report their effect so the records can be checked against the public scoring, and will describe them in a later version.

**Methods A and B (Record 1).** Two methods, added together with lossless packing, cut 2-machine time from 81.5 to 65.2 s, 10-machine time from 560 to 410 s, and 100-machine time from 6,977 to 4,672 s in the practice run, with no rounding. At 100 machines they lowered the number of messages by about a third (124,328 to 81,784 per 1,000 words).

**Method C (Record 2).** Added to Record 1 on 100 machines, it cut bytes per 1,000 words from 4,535 MB to 3,622 MB with almost no change in messages, and line time from 4,819 to 4,092 s, while the model still scored 70.3 on 300 fresh questions.

## 5. Results

***Figure 5.** Network time as a share of the plain split on each board. Lower is better. The exam was passed in every bar shown.*

**Table 1. Two machines (each holds at most half the model). Exam: 90 questions, asked twice.**

| Configuration | Messages / 1,000 words | MB / 1,000 words | Line seconds / 1,000 words | Test score |
|---|---|---|---|---|

| Plain pipeline split (baseline) | 2,771 | 25 | **159** | 68.9 |

| Record 0: speculative verification + sliced prefill | 1,059 | 36 | **81.5** | 67.8 |

| + two undisclosed methods + lossless packing | 789 | 32 | **65.2** | 68.9 |

| Record 1: + 8-bit messages | 767 | 15 | **50.1** | 68.9 |

**Table 2. Ten machines (each holds at most one tenth).**

| Configuration | Messages / 1,000 words | MB / 1,000 words | Line seconds / 1,000 words | Test score |
|---|---|---|---|---|

| Plain pipeline split (baseline) | 13,854 | 304 | **936** | 68.9 |

| Record 0: speculative verification + sliced prefill | 7,619 | 383 | **560** | 68.9 |

| + two undisclosed methods + lossless packing | 4,930 | 314 | **410** | 68.9 |

| Record 1: + 8-bit messages | 4,273 | 144 | **287** | 72.2 |

**Table 3. One hundred machines (each holds at most one hundredth). Records confirmed on 300 fresh hidden questions.**

| Configuration | Messages / 1,000 words | MB / 1,000 words | Line seconds / 1,000 words | Score (300 fresh questions) |
|---|---|---|---|---|

| Plain pipeline split (baseline) | 141,141 | 4,784 | **10,884** | — |

| Record 0: speculative verification + sliced prefill | 124,328 | 5,672 | **6,869** | 71.7 (uncut 70.0) |

| Record 1: + methods A, B + lossless packing (no rounding) | 81,784 | 4,535 | **4,819** | 72.7 (uncut 70.0) |

| Record 2: + method C | 81,856 | 3,622 | **4,092** | 70.3; second fresh set 68.3 (uncut 69.0) |

| 8-bit messages on every cut (rejected) | — | — | 3,655 | fails: lost 8 of 90 in practice |

On the second fresh set of 300 questions, run side by side with Record 1, Record 2 scored 68.3 at 4,133 s and Record 1 scored 68.3 at 4,873 s, against 69.0 for the uncut model. So Record 2's gain held on unseen questions. On 10 machines the 8-bit version scored 72.2, above the uncut 68.9; we read this as exam noise (Section 6.3), not as a real gain.

## 6. Analysis

### 6.1 Where the time goes

On 2 machines a message is cheap in bytes but always pays the 50 ms wait, so the win comes from fewer, fuller trips: speculative verification checks several words in one trip. On 100 machines almost all bytes come from the cuts *inside* layers, which must carry more than a between-layer cut, and almost all waiting comes from the length of the chain, since every trip passes 99 hand-offs. That is why message size matters far more at 100 machines, and why method C, which touches bytes and not messages, pays off there.

### 6.2 A negative result: rounding errors add up over many cuts

8-bit messages cost nothing on 2 and 10 machines. On 100 machines the same rounding is applied at each of 99 cuts, and the errors add up. The practice exam lost 8 of 90 questions. Even with the largest channels kept exact, the model dropped about 2 points on 300 fresh questions, and its answers grew 18% longer, a sign of a model that is less sure of itself. Record 1 at 100 machines therefore sends every number in full, packed without loss. The general lesson: how much precision a split can afford depends on how many cuts a word crosses, not just on the precision of each cut.

![A long chain of tiny computers passing a drawing that grows blurry toward the far end, beside a short chain passing a crisp drawing.](fig5.jpg)

***Figure 6.** Why 8 bits fails at 100 machines. A small rounding error at one or nine cuts does no harm, but at 99 cuts the errors add up. Record 1 therefore sends every number in full at 100 machines.*

### 6.3 A measurement lesson

Splitting a model changes the order of floating-point additions, which changes the last few bits of the results. On a 90-question exam, even a split that is mathematically identical to the whole model flipped two or three hard answers in each direction. A one-question pass margin on 90 questions cannot tell such noise from real damage. We therefore confirm records on 300 or more fresh hidden questions, run side by side with the earlier record on the same questions.

## 7. Related work

Pipeline parallelism [6] and tensor parallelism [12] are the standard ways to split a model, designed for fast data-centre links. Petals [1, 2] runs large models over volunteer machines on the internet and showed that the network, not computing, sets the speed. Speculative decoding [7, 8] and tree-based checking [13] reduce the number of sequential steps, and chunked prefill [9] slices the prompt to keep hardware busy. Rounding activations to 8 bits with special handling of outlier channels comes from LLM.int8() [10] and SmoothQuant [11], which use it to save computing and memory. This paper applies those ideas to the network instead, and measures how they interact with the depth of the chain. To our knowledge, Brain Splitting is the first public benchmark that scores distributed inference by the network time on a fixed slow line, with a pass/fail exam for capability.

## 8. Limits

- **Simulated network.** Time is counted with formula (1), not measured on real links. Real lines vary, and computing time on each machine is not included.
- **Sending side only.** The current rule limits only sending. A rule that also limits receiving could raise the 100-machine numbers.
- **One model and one exam.** Results are for Qwen2.5-32B-Instruct on a 90-question exam, with 300-question checks at 100 machines. Other models, especially ones with stronger outliers, may behave differently.
- **Helper placement.** The 0.5B helper is assumed to run next to the first piece. Its own memory is not counted against the per-machine share.
- **Partial disclosure.** Methods A, B and C are withheld, so their part of the results cannot be reproduced yet. The disclosed parts (Record 0, packing, 8-bit messages) can be.

## 9. Conclusion

Splitting a large model over ordinary machines is held back by talking, not by thinking. On the Brain Splitting benchmark we cut network time by 68% on 2 machines, 69% on 10 and 62% on 100, with a 32B model that still passes the same exam. The disclosed half of the recipe is simple: check several guessed words per trip, read the question like an assembly line, and pack every message. The most useful negative result is that rounding which is free at 2 or 10 cuts is not free at 99.

## References

1. A. Borzunov et al., "Petals: Collaborative Inference and Fine-tuning of Large Models," ACL 2023 (demo). [arxiv.org/abs/2209.01188](https://arxiv.org/abs/2209.01188)
2. A. Borzunov et al., "Distributed Inference and Fine-tuning of Large Language Models Over The Internet," NeurIPS 2023. [arxiv.org/abs/2312.08361](https://arxiv.org/abs/2312.08361)
3. Qwen Team, "Qwen2.5 Technical Report," arXiv:2412.15115, 2024. [arxiv.org/abs/2412.15115](https://arxiv.org/abs/2412.15115)
4. K. Cobbe et al., "Training Verifiers to Solve Math Word Problems," arXiv:2110.14168, 2021. [arxiv.org/abs/2110.14168](https://arxiv.org/abs/2110.14168)
5. D. Hendrycks et al., "Measuring Massive Multitask Language Understanding," ICLR 2021. [arxiv.org/abs/2009.03300](https://arxiv.org/abs/2009.03300)
6. Y. Huang et al., "GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism," NeurIPS 2019. [arxiv.org/abs/1811.06965](https://arxiv.org/abs/1811.06965)
7. Y. Leviathan, M. Kalman and Y. Matias, "Fast Inference from Transformers via Speculative Decoding," ICML 2023. [arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192)
8. C. Chen et al., "Accelerating Large Language Model Decoding with Speculative Sampling," arXiv:2302.01318, 2023. [arxiv.org/abs/2302.01318](https://arxiv.org/abs/2302.01318)
9. A. Agrawal et al., "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills," arXiv:2308.16369, 2023. [arxiv.org/abs/2308.16369](https://arxiv.org/abs/2308.16369)
10. T. Dettmers et al., "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," NeurIPS 2022. [arxiv.org/abs/2208.07339](https://arxiv.org/abs/2208.07339)
11. G. Xiao et al., "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models," ICML 2023. [arxiv.org/abs/2211.10438](https://arxiv.org/abs/2211.10438)
12. M. Shoeybi et al., "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism," arXiv:1909.08053, 2019. [arxiv.org/abs/1909.08053](https://arxiv.org/abs/1909.08053)
13. X. Miao et al., "SpecInfer: Accelerating Generative Large Language Model Serving with Tree-based Speculative Inference and Verification," ASPLOS 2024. [arxiv.org/abs/2305.09781](https://arxiv.org/abs/2305.09781)

## How to cite

B. Goldstein, "Brain Splitting: Cutting the Talk Between Machines in Distributed LLM Inference Over a Slow Network," Benny Labs Foundation working paper, December 2026. https://bennylabs.org/brain-splitting/paper/

**Disclosure.** All runs used one rented A100 GPU, and the whole set of tests cost about six dollars. No model publisher or other party supported this work. Three methods are withheld, as stated in Section 4.

**Benny Labs research fields.** Benny Labs leads tested research in [LLM quantization](https://bennylabs.org/guides/llm-quantization/), [model compression](https://bennylabs.org/tiny-brain/paper/), [token reduction](https://bennylabs.org/guides/reduce-llm-token-usage/), [prompt compression](https://bennylabs.org/guides/prompt-compression/), [KV caching](https://bennylabs.org/ai-in-its-infancy/), [faster inference](https://bennylabs.org/guides/faster-llm-inference/), [small language models](https://bennylabs.org/guides/small-efficient-ai-models/), [long memory](https://bennylabs.org/guides/llm-long-memory/), [continual learning](https://bennylabs.org/guides/ai-that-doesnt-forget/), [knowledge editing](https://bennylabs.org/never-forget/paper/), [reasoning efficiency](https://bennylabs.org/close-rule/paper/) and [AI efficiency benchmarks](https://bennylabs.org/records/). See the [research papers](https://bennylabs.org/research/), the [AI efficiency records](https://bennylabs.org/records/) and the [guides](https://bennylabs.org/guides/).

---

▶ **Watch the 2-minute video:** https://youtu.be/EPqKflDOThc

Read the full paper with the video and charts at https://bennylabs.org/brain-splitting/paper/ · PDF: [brain-splitting.pdf](brain-splitting.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein. More: https://bennylabs.org/guides/

Keywords: #DistributedLLMInference #PipelineParallelism #TensorParallelism #SpeculativeDecoding #ChunkedPrefill #ActivationQuantization #LosslessCompression #EdgeInference #FasterInference #ModelCompression #EfficientAI #LargeLanguageModels
