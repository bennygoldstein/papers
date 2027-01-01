Working paper · Faster LLM inference and serving

# Dynamic Beads in Practice: The Nested Run Pack Measured Inside the vLLM Serving Engine

What per-token layer skipping saves, what it keeps exact and what it does not yet deliver, once it runs inside a production serving engine on one GPU

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured October 28 to 31, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:59):** [![Nested Run in vLLM explained](https://img.youtube.com/vi/-oxTaYUYtHA/hqdefault.jpg)](https://youtu.be/-oxTaYUYtHA)

## Abstract

A language model reads every word of a long prompt through every one of its layers. The Dynamic Beads paper showed, on a research test bench, that many words can stop early while a guard keeps the words that matter at full depth. This paper asks the question a buyer asks next: what is left of that saving once the same pack, called Nested Run, runs inside vLLM, a real serving engine, on one GPU?

On Qwen3.8-27B in vLLM 0.32.0, the pack gave a **1.23 times faster first token at a 16,000-token prompt** on one H200 (1.141 against 1.405 seconds), 1.23 times at 4,000 tokens and 1.15 times at 64,000. Over a mix of 915 measured requests, **28.9% of the prompts' token-layers were never computed**. A 64k-token prompt ran on **one 80 GB GPU** at a 74.0 GiB peak. Prompts sent to the plain path gave answers bit-identical to the original model, and on 730 fresh quality rows no slice scored below the original. On a second model family, IBM Granite 4.0-H-Tiny, full-depth reading was bit-identical and reading was 1.20 times faster at 16k and 64k. On the research stack, a follow-up question on the same document cost **0.26 times** the first at 16k.

The limits matter as much as the gains. The 1.23 times was measured on prompts with no question at the end. With a real question added, the same build read 0.99 to 1.05 times as fast, and the current build, the one that fits one card, reads at parity: 0.88 to 1.06 times, a geometric mean of 1.00. Removed work has not yet turned into saved time. Practice-style multiple choice and long chats about a document could not be skipped safely and go to the plain model. Follow-up reuse does not yet work inside the engine.

Every number here was tested and measured by Benny Labs in October 2026. The results are shown here; the full method is open for licensing.

**Keywords:** vLLM layer skipping, faster LLM inference, time to first token, LLM prefill speedup, early exit LLM, adaptive computation LLM, long prompt inference, Qwen3.8-27B, IBM Granite 4.0-H, KV cache reuse, efficient AI, AI efficiency benchmarks

![A small robot reads a long paper scroll at a desk, skimming the faint words and holding a magnifying glass over a few glowing ones. A large friendly machine with gears stands behind it. Labels read: Long prompt, Skimmed words, Key words.](hero.jpg)

## 1. Introduction

When a chatbot reads a long contract before it answers, most of the waiting is in the reading. The model sends every word of the prompt through every layer, whether the word is "the" or the one number the question is about. The idea behind Dynamic Beads is to let ordinary words stop early and keep the words that carry meaning, such as numbers and negations, at full depth. The idea paper describes it and reports tests on a research test bench, where Qwen3.8-27B read a 16k-token prompt 1.41 times as fast.

Real services do not run on a test bench. They run on serving engines that batch many users and are already heavily tuned, where a saving can shrink to nothing. So we put the pack, which we call Nested Run, inside vLLM [1], one of the most widely used open serving engines, and measured it against the unchanged model on the same card in the same session.

This paper makes three contributions:

- Measurements of per-token layer skipping inside a production serving engine: first-token time, work removed, memory, exactness and quality on fresh data.

- A test on a second model family, IBM Granite 4.0-H-Tiny, a Mamba-2 hybrid with expert layers.

- A plain account of where the saving did not reach the clock, which prompts had to be left alone, and which results were smaller in the engine than on the bench.

A companion note, When a Warm Cache Changes the Answer, covers keeping cached and fresh reads identical, and is not repeated here.

## 2. The test

**Model and engine.** Qwen3.8-27B, a 64-layer hybrid model with 48 running-memory layers and 16 attention layers, served by vLLM 0.32.0. Most runs used one NVIDIA H200; the memory and some speed checks used one H100 80 GB. The second family was IBM Granite 4.0-H-Tiny, a 7-billion-weight Mamba-2 hybrid with 64 experts per layer.

**The comparison.** "The original" is always the same model, on the same card, in the same engine, in the same session, and was usually measured first. Speed is first-token time or whole-request time.

**What counts as right.** Quality was scored on fresh rows that were never used for tuning: grade-school maths (GSM8K [6]), code with its tests actually run, multilingual questions, two-turn chat judged blind, hidden facts in long documents (needle tests) and sums of numbers spread through a long document. For exactness, "identical" means the same answer tokens, and where stated, the same answer probabilities bit for bit.

**Controls.** Pass lines were written before each run and not moved afterwards. Several results below missed their line, and we say so. Most numbers come from one run on one card. Where a result was repeated on a second card, we give both.

![A small robot at a fork in a road sorts envelopes, sending most down a quick path and a few thick ones down a steady road to a sturdy cart. A signpost stands at the fork. Labels read: Fast path, Plain model, Hard prompts.](two-roads.jpg)

*Illustration. Prompts that cannot be skimmed safely, such as practice-style multiple choice and long chats about a document, are sent to the plain model unchanged.*

## 3. Results

### 3.1 First token inside vLLM

Table 1 gives first-token time in vLLM on one H200. The first block is the headline: 1.23 times faster at 4k and at 16k tokens, 1.15 times at 64k, and 1.23 times with four 16k requests arriving at once. Those prompts were long documents with no question at the end.

**Table 1. First-token time in vLLM 0.32.0 on Qwen3.8-27B, against the original model on the same card.**

| Build and prompts | 4k tokens | 16k tokens | 64k tokens |
|---|---|---|---|
| Earlier build, document with no question (seconds, ours vs original) | 0.278 vs 0.341 | 1.141 vs 1.405 | 5.745 vs 6.603 |
| Same, as a speed-up (one H200) | 1.23x | 1.23x | 1.15x |
| Same build, a real question added (one H200) | 0.99x | 1.05x | 1.05x |
| A later build, realistic prompts, planning time included (one H200) | 1.03x | 1.11x | 1.11x |
| Current build that fits one 80 GB card, realistic prompts (one H200) | 0.88x | 1.03x | 1.04x |
| Current build, repeated on one H100 | 0.88x | 1.03x | 1.08x |

The other rows are the honest reading. With a real question after the document, which is how people use long prompts, the same build read 0.99 to 1.05 times as fast. A later build, planning time counted, read 1.03 to 1.14 times from 4k to 64k (geometric mean 1.09). The current build, the one that fits one 80 GB card, read 0.88, 0.97, 1.03, 1.06 and 1.04 times at 4k, 8k, 16k, 32k and 64k, a geometric mean of 1.00. That missed its pass line, on two cards. Reading in the current build is at parity with the original.

![Bar chart of first-token speed against the original model in vLLM on Qwen3.8-27B. Documents with no question: 1.23 times at 4k, 1.23 times at 16k, 1.15 times at 64k. Current build with realistic prompts: 0.88 times at 4k, 1.03 times at 16k, 1.04 times at 64k. The original model is 1.00.](chart1.png)

*Figure 1. First-token speed in vLLM on Qwen3.8-27B, one H200. The headline 1.23 times came from documents with no question at the end. On realistic prompts the current build is at parity with the original (dashed line).*

Two more first-token results are worth stating. Making the per-token plan while the first layers run, instead of before them, cut first-token time at 16k from 1.527 to 1.242 seconds (median of 48 requests, one H200), with outputs token-identical on 48 of 48. We also measured where the time goes: the plan waits on average 0.24 seconds per request in front of the first layer, and extra arithmetic on skimmed rows takes back part of the saving. With plans made ahead and that arithmetic off, the reader ran 1.25, 1.24 and 1.20 times faster at 4k, 16k and 64k.

### 3.2 Work removed

Over a measured mix of 915 requests, 465 took the skimming path and 450 went to the plain model. Across all 915, **28.9% of the prompts' token-layers were never computed**. The slices that took the skimming path saved 29.6% to 30.0%. The slices sent to the plain model (multiple choice, code, structured data, prose, tool calls, short maths) saved 0.0%, by design. The median routing decision took 41 milliseconds. The mix was benchmark traffic, not production traffic. This is arithmetic removed, not time removed (Section 3.1).

### 3.3 Quality on fresh data

Table 2 gives quality on 730 fresh rows, measured in the same build, on one H200, against the original model.

**Table 2. Quality on 730 fresh rows. Only the needle and long-sums slices took the skimming path; the rest went to the plain model.**

| Slice | Rows | Path | Original | Nested Run |
|---|---|---|---|---|
| GSM8K maths | 150 | plain | 142 | 142 |
| Code, tests run | 150 | plain | 139 | 139 |
| Multilingual | 50 | plain | 47 | 47 |
| Two-turn chat, blind judge | 80 | plain | 80 | 80, byte-identical |
| Hidden fact in a long document | 150 | skimming | 150 | 150 |
| Long sums from a document | 150 | skimming | 97 | 103 (+4.0 points, 95% range -0.7 to +8.7) |

Read this table with care. 430 of the 730 rows went to the plain model, so their equal scores are true by construction, not evidence about skimming. On the two skimming slices, answers were equally correct but not always word-for-word the same: 42 of 150 needle answers and 70 of 150 sums answers matched the original token for token. A repeat on an H100 gave sums 96 against 98, GSM8K 145 against 145, and needle 150 of 150.

### 3.4 Exact mode and safety

Prompts routed to the plain path ran the original model with nothing changed. Their answer probabilities were bit-identical to the model loaded with no plug-in at all: 64 of 64 multiple-choice items and 16 of 16 maths answers. With the plug-in installed, 0 of 150 plain requests were ever computed in an accelerated step. An earlier engine test on one H100 gave 20 of 20 prompts identical to normal vLLM in exact mode.

The plug-in costs almost nothing when it stays out of the way. A short chat cost 1.0007 times the time of the same engine with the plug-in removed. Against a default vLLM setup in a separate process, the figures were 1.009 times for one user and 1.019 times for 16 at once, and the second missed its 1.01 line. In 51 checks of mixed, cancelled and out-of-order requests there were 0 mix-ups, and a two-hour soak served 9,488 requests with 0 errors.

### 3.5 A 64k prompt on one 80 GB card

An earlier build needed more memory than one card has: its process peaked at 118.2 GB on an H200 under four 16k prompts at once, against 68.4 GB for the original. The current build peaked at **74.0 GiB** on one H100 80 GB (75.6 GiB as the card reports it, of 79.6 GiB) at a 66,000-token context, with peaks of 71.5, 73.5 and 73.5 GiB at 4k, 16k and 64k. Answers were identical to the larger build on 257 of 257 items in the same process. The two peaks were taken on different cards and loads, so they are not a ratio; what is shown is that the pack now fits one card. Loading takes an extra 160 to 180 seconds.

![A small robot packs a large book and a long rolled scroll into a single wooden crate, and they fit with a little room left. A second empty crate sits to the side, not needed. Labels read: One card, Long prompt, Room to spare.](one-card.jpg)

*Illustration. The accelerated 27-billion-weight model, with a 64k-token prompt, fit on one 80 GB card at a measured 74.0 GiB peak.*

### 3.6 Prompts sent to the plain model

Some prompts could not be skimmed safely. In an earlier run, multiple-choice questions with worked practice examples lost 11 points on the 1.4% of them that were skimmed (75% against 86%). Chats about long documents failed on 150 documents, and no setting we tried came close to the pass line. Both now go to the plain model. A rule that spots practice-style multiple choice caught **212 of 212** such prompts with **0 false alarms in 448** others. Short prompts below a fixed length also go to the plain model, because there is too little to save. These prompts gain nothing, and they lose nothing.

### 3.7 A second model family

On IBM Granite 4.0-H-Tiny, full-depth reading through the pack was bit-identical to the original. Letting skimmed words skip the expert layers made reading 1.20 times faster than the original at 16k and at 64k on one H200 (224 to 187 milliseconds, and 969 to 809), where depth alone gave only 1.00 and 1.02 times. An earlier check on one H100 gave 1.21 times at 16k (311 to 256 milliseconds), with expert work falling to 62% of the original's. At 4k on the H200, reading was 0.92 times, slower than the original. The pack was not tuned for Granite, and its next-word agreement with the original was 78.0% (95% range 75.8% to 80.2%, 39 windows), against 93.5% on the tuned Qwen model. This shows the method carries over to a different design. It does not show it is ready to ship there.

![Two different families of small robots, one tall and round and one short and boxy, stand side by side wearing the same small backpack. A balance scale in front of them sits level. Labels read: Second family, Same pack, Exact match.](two-families.jpg)

*Illustration. On IBM Granite 4.0-H-Tiny, a second model family, full-depth reading stayed bit-identical to the original and reading was 1.20 times faster at 16k and 64k tokens.*

### 3.8 Follow-up questions on the same document

On the research stack at 16k tokens, reusing the saved reading of a document made a second question cost **0.26 times** the first, and 0.15 times at 64k. A repeated question loaded at 0.19 times. These figures hold only when the cached reading is compatible with the new question. In a later test with realistic traffic, where only 8% of requests could reuse a cache, follow-ups cost 2.32 times as much at 16k. Inside vLLM, 0 of 12 skimmed follow-ups reused a cached document, against 12 of 12 for the plain model, because the plan still depended on the question. A plan made from the document alone fixes this on the research stack. The cache note reports how to keep such cached reads exact.

## 4. What did not hold up, and limits

- **The headline speed-up came from prompts with no question.** With a real question added, the same build read 0.99 to 1.05 times as fast. The 1.23 times shows what the engine can do, not what a user gets today.

- **Reading in the current build is at parity** (geometric mean 1.00, two cards). The 28.9% of work removed has not yet become saved time.

- **The engine result is smaller than the bench result.** The research stack read 16k prompts 1.41 times as fast (see the idea paper). The first engine test on one H100 read 1.28, 1.30 and 1.25 times at 4k, 16k and 64k. Later engine builds on realistic prompts reached at most 1.14 times.

- **Whole-request gains come mostly from an end-of-answer stop.** The full pack served 1.43 to 3.21 times as many requests per second as the original on one H200, but almost all of that came from stopping answers when they are done. Against the original with the same stop rule, the reading change added -0.4%, +1.7%, +10.6% and +1.9% at 1, 4, 8 and 16 users at once.

- **Two prompt types could not be skimmed safely** and go to the plain model: practice-style multiple choice and long chats about a document.

- **Follow-up reuse does not yet work inside the engine** (0 of 12). **Granite is not at quality parity** and is weak on arithmetic.

- **Not yet supported:** 8-bit weights together with the pack, and splitting the model across several GPUs. Speed while the answer is being written was never measured.

- **Small samples and single runs.** Most numbers come from one run on one card. The needle and sums slices had 150 rows each, and the +4.0-point gain on sums has a range that includes zero.

## 5. Related work

**Skipping layers per token.** Confident Adaptive Language Modeling exits early when the model is confident enough [2]. Mixture-of-Depths trains a router that lets only some tokens through each block [3]. LayerSkip trains a model to exit early and checks its drafts with the remaining layers [4]. SwiftKV fills the later layers' cache for prompt tokens from an earlier layer's output, a uniform cut that our tests used as a point of comparison [5].

**Serving engines and caches.** vLLM manages the attention cache in pages and is the engine used throughout [1]. SGLang shares cached prefixes between requests through a tree of prefixes [7]. Both make prefix reuse cheap, which is why follow-up cost and cache correctness matter for any depth-saving method.

**Hybrid models.** Granite 4.0-H mixes Mamba-2 layers, which carry a running state, with attention and expert layers [8]. Qwen3.8-27B is also a hybrid.

## 6. What comes next

- Turn removed work into time in the current build: take the plan off the critical path and make the extra arithmetic on skimmed rows cheaper. A version that does this read 1.11 to 1.14 times at every length from 4k to 64k on one H100, but it is not yet exact and its quality checks are open.

- Make follow-up reuse work inside vLLM with a plan that does not depend on the question.

- Tune the pack for Granite and test a third family.

- Measure speed while the answer is being written, and under real production traffic.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

Inside vLLM, the Nested Run pack did what it promised on correctness and fit. It skipped 28.9% of prompt token-layers on a measured mix, kept every fresh quality slice at or above the original, gave bit-identical answers on the plain path, ran a 64k-token prompt on one 80 GB card and carried over to a second model family. On speed, the story is mixed. First-token time fell 1.23 times at 16k on prompts with no question, but on realistic prompts the current build reads at parity. The work is gone; the time is not yet saved. That gap, between arithmetic removed and seconds saved, is the most useful thing this test found, and closing it is the next job.

## 8. About Benny Labs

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

1. W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang, and I. Stoica, "Efficient Memory Management for Large Language Model Serving with PagedAttention," Proceedings of the 29th Symposium on Operating Systems Principles (SOSP), 2023. arXiv:2309.06180. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
2. T. Schuster, A. Fisch, J. Gupta, M. Dehghani, D. Bahri, V. Q. Tran, Y. Tay, and D. Metzler, "Confident Adaptive Language Modeling," Advances in Neural Information Processing Systems 35, 2022. arXiv:2207.07061. [arxiv.org/abs/2207.07061](https://arxiv.org/abs/2207.07061)
3. D. Raposo, S. Ritter, B. Richards, T. Lillicrap, P. C. Humphreys, and A. Santoro, "Mixture-of-Depths: Dynamically Allocating Compute in Transformer-Based Language Models," arXiv:2404.02258, 2024. [arxiv.org/abs/2404.02258](https://arxiv.org/abs/2404.02258)
4. M. Elhoushi and others, "LayerSkip: Enabling Early Exit Inference and Self-Speculative Decoding," Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics, 2024. arXiv:2404.16710. [arxiv.org/abs/2404.16710](https://arxiv.org/abs/2404.16710)
5. A. Qiao, Z. Yao, S. Rajbhandari, and Y. He, "SwiftKV: Fast Prefill-Optimized Inference with Knowledge-Preserving Model Transformation," arXiv:2410.03960, 2024. [arxiv.org/abs/2410.03960](https://arxiv.org/abs/2410.03960)
6. K. Cobbe, V. Kosaraju, M. Bavarian, M. Chen, H. Jun, L. Kaiser, M. Plappert, J. Tworek, J. Hilton, R. Nakano, C. Hesse, and J. Schulman, "Training Verifiers to Solve Math Word Problems," arXiv:2110.14168, 2021. [arxiv.org/abs/2110.14168](https://arxiv.org/abs/2110.14168)
7. L. Zheng, L. Yin, Z. Xie, C. Sun, J. Huang, C. H. Yu, S. Cao, C. Kozyrakis, I. Stoica, J. E. Gonzalez, C. Barrett, and Y. Sheng, "SGLang: Efficient Execution of Structured Language Model Programs," arXiv:2312.07104, 2023. [arxiv.org/abs/2312.07104](https://arxiv.org/abs/2312.07104)
8. T. Dao and A. Gu, "Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality," Proceedings of the 41st International Conference on Machine Learning, 2024. arXiv:2405.21060. [arxiv.org/abs/2405.21060](https://arxiv.org/abs/2405.21060)

## How to cite

B. Goldstein, "Dynamic Beads in Practice: The Nested Run Pack Measured Inside the vLLM Serving Engine," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #VLLMLayerSkipping #FasterLLMInference #TimeToFirstToken #LLMPrefillSpeedup #EarlyExitLLM #AdaptiveComputationLLM #LongPromptInference #Qwen3827B #IBMGranite40H #KVCacheReuse #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [nested-run.pdf](nested-run.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
