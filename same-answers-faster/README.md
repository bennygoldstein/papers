Working paper · Faster LLM inference and exact output

# Same Answers, Faster: Four Speed-Ups for Language Models, Each Checked Against the Original Output

A built-in draft head, an exact graph decoder, faster planning and a live game agent, each compared with the original model case by case

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured October 30 to December 14, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:57):** [![Same Answers, Faster explained](https://img.youtube.com/vi/0jKsvCXCt10/hqdefault.jpg)](https://youtu.be/0jKsvCXCt10)

## Abstract

Many ways of making a language model answer faster also change the answer a little. For a company that has tested its model and promised the same results, that matters. This paper reports four speed-ups that were each checked, case by case, against the original model, and says plainly where the check failed first.

A **built-in draft head** on Qwen3.8-27B in vLLM made answers **2.19 times** faster for one user (32.4 to 70.8 tokens per second) and **1.53 times** faster with 100 requests at once, and no answer out of 100 changed from right to wrong or from wrong to right. An **exact graph decoder** wrote about **2.6 times** faster than normal writing (21.7 against 55.8 milliseconds per token), and its output matched the original word for word on 16 of 16 answers, and later on **320 of 320** answers written in mixed batches. **Planning**, the step that decides which words of a long prompt get the short path, ran **4.7 times** faster at 64,000 tokens (2.80 to 0.60 seconds) with identical routes on **30 of 30** prompts. In a live game agent, the same draft head cut each request for new code from **96.1 to 55.2 seconds** on average, **1.7 times** faster.

The common thread is that exactness was checked, not assumed. Two of the four first came out fast and wrong: the first graph decoder changed a word, and the first faster planner changed the routes on 9 of 30 prompts. Both were rejected and rebuilt before any speed was claimed.

Every number here was tested and measured by Benny Labs in October to December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** lossless LLM speedup, speculative decoding, multi-token prediction, MTP draft head, vLLM speculative decoding, CUDA graphs LLM decoding, faster LLM inference, LLM decode latency, exact output LLM inference, Qwen3.8-27B, efficient AI, AI efficiency benchmarks

![Two small robots write at two desks, one slowly with a quill and one quickly with a tiny helper holding up guess cards. A magnifying glass in the middle rests over their two finished pages, which look exactly alike. Labels read: the original, the faster one, same page.](hero.jpg)

## 1. Introduction

A language model writes its answer one token at a time, about three quarters of a word each, with a full pass through all its layers for every token. On a large model that is slow. So there are many tricks to go faster: guess a few tokens ahead and check them, cut the overhead of each step, skip work that is not needed.

The catch is that many of these tricks change the output a little. One word comes out different, and three sentences later the answer has drifted. If you run a model for a bank or a hospital, you tested that model. A speed-up that quietly changes its answers is not free. It is a new model that nobody has tested.

So the question this paper asks is simple: can a model answer faster and still give the *same* answer? And the rule we hold ourselves to is just as simple: do not assume it. Compare the new output with the original, case by case, and count the matches. A general overview of the field is in our faster LLM inference guide.

This paper makes three contributions:

- Four measured speed-ups on the same 27 billion weight open model, Qwen3.8-27B: a built-in draft head (2.19 times faster answers), an exact graph decoder (about 2.6 times faster writing), faster planning (4.7 times, identical routing), and the same draft head inside a live game agent (1.7 times faster code requests).

- For each one, a plain count of how "identical" was checked and on how many cases.

- Two cases where the first fast version was not exact, and was thrown out, with the numbers that caught it.

## 2. The test

### 2.1 What "the same" means

We used three levels of "the same", and we say for each result which one applies.

- **Word for word.** Every token of the new answer equals the original's, first to last. We also run the original against itself: if it cannot match itself, a mismatch says nothing about the speed-up.

- **Same plan.** For the planning step, the plan it makes (which words of the prompt go which way) must be byte for byte the same as before.

- **Same right answers.** A fixed grader marks each answer, and we count every flip between right and wrong. This is weaker than word for word.

### 2.2 The four tests

**Table 1. The four speed-ups and how each was tested.**

| Speed-up | Model, setup and hardware | What was timed | How "the same" was checked | Cases |
|---|---|---|---|---|
| Built-in draft head | Qwen3.8-27B in vLLM 0.34.0, one H100 80 GB, December 8, 2026 | Tokens per second while writing, for one request at a time and for 100 at once | Same right answers on a fixed graded set | 100 graded rows; 8 rows of 512 tokens for one-user speed |
| Exact graph decoder | Qwen3.8-27B in the Hugging Face Transformers library; machines with H200 and H100 GPUs, October 30 and 31, 2026 | Milliseconds per token while writing | Word for word against the original, plus the original against itself | 16 answers, then 4 and 8 at once, then 320 answers in 50 mixed batches |
| Faster planning | Qwen3.8-27B with a prompt-reading speed-up that skips work on some words, October 30, 2026 | Seconds spent planning, at 16,000 and 64,000 tokens | Same plan, byte for byte | 30 prompts |
| Draft head in a live agent | Qwen3.8-27B (8-bit weights) in vLLM 0.31.0, one RTX A6000 48 GB, December 14 and 15, 2026 | Seconds from asking for new game code to receiving it | Game results against random play, with run-to-run noise measured | 3 runs with and 3 without, 57 to 79 code requests each |

All speed numbers compare the new version with the original on the same machine, in the same run. Where a test was run only once, or on one seed, we say so in Section 4.

![A small robot compares two long strips of colored beads with a magnifying glass, and the strips match. In a basket behind it lies an older pair where one bead differs and is circled in red. Labels read: compared bead by bead, one bead off, perfect match.](strips.jpg)

*Illustration. The first version of the graph decoder was fast but one word in a long answer could come out different. It was rebuilt until every word of every tested answer matched.*

## 3. Results

Figure 1 puts all the speed-ups side by side. The dark bars are the headline settings. The light bars are the same speed-ups in a second, harder setting, where the gain was smaller.

![Horizontal bar chart of speed-ups over the original model, where 1 means no change: built-in draft head 2.19 times for one user and 1.53 times with 100 requests at once; exact graph decoder 2.57 times for one answer and 1.16 times on mixed batches on a slower software stack; planning 4.67 times at 64,000 tokens and 3.38 times at 16,000 tokens; live agent code requests 1.74 times.](chart1.png)

*Figure 1. Speed over the original model, measured on Qwen3.8-27B, October to December 2026. Every bar was checked against the original for the same output (Table 1 says how). Dark bars are the headline settings; light bars are the same speed-up in a second setting.*

### 3.1 Built-in draft head: 2.19 times faster answers

Some recent open models ship with a small extra part, a draft head, that can guess the next few tokens. The serving engine lets the main model check those guesses, a well-known approach called speculative decoding [1, 2, 3]. We switched the draft head on for Qwen3.8-27B in vLLM [4] and measured.

**Table 2. Built-in draft head on Qwen3.8-27B, one H100, vLLM 0.34.0.**

| Draft head | One user (tokens per second) | 100 at once (tokens per second) | Right answers | Average answer length |
|---|---|---|---|---|
| Off | 32.4 | 363 | 97.0% | 508 tokens |
| On | **70.8** | **555** | 97.0% | 503 tokens |
| Change | **2.19x** | **1.53x** | 0 right to wrong, 0 wrong to right |  |

The gain is largest for one user, because that is when the chip has the most spare room. With 100 requests at once the chip is busier, and the gain falls to 1.53 times. Our pass line, written before the run, was at least 1.30 times faster with accuracy within 2 points. It passed on both counts.

This check was "same right answers", not "word for word". The average length moved from 508 to 503 tokens, so at least some answers were worded a little differently. None changed its grade.

### 3.2 Exact graph decoder: about 2.6 times faster writing

Writing one token takes hundreds of tiny instructions to the graphics chip, and sending them can take longer than the math. Recording the steps once and replaying them, known as CUDA graphs [5], is a well-known cure. Our exact graph decoder is our own version, built to give exactly the original's output.

The story is in Table 3. The first version was fast, about 2.2 to 2.4 times, but its answers were not the original's: a token came out different. The cause was not padding, as first thought. Some numbers were rounded slightly differently from the original, and on a near tie that is enough to flip a token. The decoder was rebuilt. Only then did we time it again.

**Table 3. The exact graph decoder, step by step. Qwen3.8-27B.**

| Version and setting | Same as the original, word for word | Speed | Verdict |
|---|---|---|---|
| First version, one answer at a time | No, a token differed | About 2.2 to 2.4 times faster | Rejected |
| Rebuilt, one answer at a time | **16 of 16** | **21.7 against 55.8 ms per token, about 2.6 times** | Pass |
| Rebuilt, 4 and 8 answers at once | 4 of 4 and 8 of 8 |  | Pass |
| Mixed batches, first try | 91 of 104 |  | Fail (the original did not match itself) |
| Mixed batches, second try (8 H100 machine) | **320 of 320**; original against itself 320 of 320 | 69.8 against 81.0 ms per token, 1.16 times | Pass |

The mixed-batch test is the hard one: 320 answers in 50 batches, prompts of 600 to 6,000 tokens, and 307 answers stopping at different times inside their batch. The first try matched on 91 of 104 and was recorded as a failure. The original did not even match *itself* there, so the test was unsteady. With one setting fixed for both sides before the second try, the original matched itself on 320 of 320 and the decoder matched the original on 320 of 320.

The speed in the mixed-batch test was much smaller, 1.16 times, on a slower software stack. We report both numbers. The 2.6 times is one answer at a time.

### 3.3 Faster planning: 4.7 times, identical routes

Our prompt-reading speed-up, described in the Dynamic Beads paper, lets many words of a long prompt take a shorter path through the model. Before reading, a planning step decides which words go which way. On long prompts that planning step itself had become slow.

A close read of the code found two pieces of work that were being done twice. A first fix removed both at once. It was fast, about 4.4 times at 64,000 tokens, but it changed the routes on 9 of 30 prompts, each off by one or two tokens. That broke our rule that planning must give exactly the same result, so it was dropped. Fixing the two parts separately passed.

**Table 4. Planning time on Qwen3.8-27B, 30 prompts.**

| Version | 16,000 tokens | 64,000 tokens | Routes the same as before |
|---|---|---|---|
| Before | 0.98 s | 2.80 s |  |
| Both fixes at once |  | about 4.4 times faster | 21 of 30 (dropped) |
| The fix that was kept | **0.29 s (3.4x)** | **0.60 s (4.7x)** | **30 of 30, byte for byte** |

One more thing turned up: the speed test's own timer counted planning again on every repeat, making the method look slower than it was. Timers need checking too.

![A small robot at a crossroads holds a route map and a stopwatch, next to two route maps drawn exactly alike. A bin behind it holds crossed-out duplicate copies. Labels read: same route, less waiting, no extra copies.](planner.jpg)

*Illustration. Planning got faster only when the routes it chose stayed exactly the same. A version that was nearly as fast but changed some routes was dropped.*

### 3.4 The draft head in a live agent: code requests 1.7 times faster

Does the draft head help in real use? Our game agent plays browser games it has never seen. It has ten minutes per game, and keeps asking the model to write or rewrite a small program that plays. Every second spent waiting for code is a second not spent improving play.

We ran the agent three times without the draft head and three times with it, on the same ten games, two seeds each, same model, engine and kind of 48 GB card. Figure 2 shows the average wait per code request.

![Bar chart of the average seconds per code request in six runs of the game agent: without the draft head 96.1, 96.6 and 95.8 seconds; with the draft head 55.2, 54.0 and 60.0 seconds.](chart2.png)

*Figure 2. Average wait for one code request in six runs of the game agent, Qwen3.8-27B on one 48 GB card, December 14 and 15, 2026. Each run made 57 to 79 requests. Run 4 is the headline run: 55.2 seconds against 96.1 in run 1, the same agent without the draft head.*

The headline pair is run 1 and run 4, which differ only in the draft head: **96.1 against 55.2 seconds** per request over 58 requests each, which is 1.74 times faster. The other four runs carried other changes to the agent, yet the split is the same: about 96 seconds in every run without the draft head, 54 to 60 seconds in every run with it.

**Table 5. Game results of the headline pair, 10 games, two seeds each, against random play.**

| Run | Wins | Ties | Losses | Place (agent / random) |
|---|---|---|---|---|
| Run 1, draft head off | 4 | 5 | 1 | 0.806 / 0.775 |
| Run 4, draft head on | 5 | 3 | 2 | 0.785 / 0.724 |

Here "the same" can only mean "no worse", because the agent's code is sampled and the games have luck in them. Repeat runs of one setup moved by about two wins out of ten, so these two rows are within noise of each other. The run with the draft head also set the best score yet on one game, 37,692 against random play's 29,329. The faster requests give the agent more tries inside its ten minutes.

![A small robot plays an arcade cabinet while a second robot runs toward it carrying a scroll of code. A large hourglass nearby still has plenty of sand on top. Labels read: live game, code arrives sooner, time left.](agent.jpg)

*Illustration. A game agent has ten minutes per game. With the built-in draft head on, each request for new code came back in about 55 seconds instead of about 96.*

## 4. What did not hold up, and limits

- **Two of the four were first fast and wrong.** The first graph decoder changed a token. The first faster planner changed the routes on 9 of 30 prompts. Both would have looked like wins on a speed test alone.

- **The draft head was checked for right answers, not word for word.** No grade flipped on 100 rows, but the average length moved from 508 to 503 tokens, so some wording changed. It was one run, one seed, on one model. We did not record how many guesses were accepted.

- **The 2.6 times is for one answer at a time.** On mixed batches, on a slower software stack, the exact graph decoder was 1.16 times faster.

- **It adds nothing where the engine already does it.** vLLM and SGLang already replay recorded steps, so there the decoder detects this and stays out of the way. It is for plain or custom servers.

- **Faster planning did not make the whole request faster by itself.** Planning is one part of reading a long prompt, and a later setup showed that the rest of the reading time still decided the total. The lesson was to time the whole request, not one part.

- **The agent result is about speed, not score.** Game results were within run-to-run noise, and each game was played on only two seeds.

- **One model family.** All four results are on Qwen3.8-27B. We have not repeated them on other models.

## 5. Related work

Speculative decoding, where a fast source of guesses proposes tokens and the full model checks them in one pass, was introduced by Leviathan, Kalman and Matias [1] and by Chen and colleagues [2]. Both show that, with the right acceptance rule, the output follows exactly the same distribution as the original model. Medusa [3] adds extra heads to the model itself to make the guesses, and multi-token prediction heads trained with the model [6, 8] are the kind of built-in draft head measured here. Our Exact Rollback paper covers the design problem of undoing rejected guesses on hybrid models, and is not repeated here.

vLLM [4] serves models with paged memory for the attention cache, and it uses CUDA graphs [5] to cut the cost of sending many small instructions. A well-known source of output drift is that floating-point math is not associative: adding the same numbers in a different order can round differently [7]. That is the kind of drift our first graph decoder showed.

## 6. What comes next

- Check the draft head word for word, not only by grade, and record how many guesses are accepted.

- Repeat the exact graph decoder on other model families, and on batches whose answers sit at different positions.

- Time whole requests end to end in every speed test, with planning counted once.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

On Qwen3.8-27B, a built-in draft head gave 2.19 times faster answers with no grade changed, an exact graph decoder wrote about 2.6 times faster and matched word for word (16 of 16, later 320 of 320), planning ran 4.7 times faster with 30 of 30 routes identical, and a live agent's code requests fell from 96.1 to 55.2 seconds. In two of the four cases the first fast version changed the output, and only a direct comparison caught it. A speed-up that keeps the answers the same has to be shown to keep them the same, on real cases, every time.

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

1. Y. Leviathan, M. Kalman, Y. Matias, "Fast Inference from Transformers via Speculative Decoding," arXiv:2211.17192, 2022. [arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192)
2. C. Chen, S. Borgeaud, G. Irving, J.-B. Lespiau, L. Sifre, J. Jumper, "Accelerating Large Language Model Decoding with Speculative Sampling," arXiv:2302.01318, 2023. [arxiv.org/abs/2302.01318](https://arxiv.org/abs/2302.01318)
3. T. Cai, Y. Li, Z. Geng, H. Peng, J. D. Lee, D. Chen, T. Dao, "Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads," arXiv:2401.10774, 2024. [arxiv.org/abs/2401.10774](https://arxiv.org/abs/2401.10774)
4. W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang, I. Stoica, "Efficient Memory Management for Large Language Model Serving with PagedAttention," arXiv:2309.06180, 2023. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
5. NVIDIA, "CUDA C++ Programming Guide," section "CUDA Graphs," NVIDIA developer documentation.
6. F. Gloeckle, B. Youbi Idrissi, B. Rozière, D. Lopez-Paz, G. Synnaeve, "Better & Faster Large Language Models via Multi-token Prediction," arXiv:2404.19737, 2024. [arxiv.org/abs/2404.19737](https://arxiv.org/abs/2404.19737)
7. D. Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic," ACM Computing Surveys 23(1), 1991.
8. DeepSeek-AI, "DeepSeek-V3 Technical Report," arXiv:2412.19437, 2024. [arxiv.org/abs/2412.19437](https://arxiv.org/abs/2412.19437)

## How to cite

B. Goldstein, "Same Answers, Faster: Four Speed-Ups for Language Models, Each Checked Against the Original Output," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #LosslessLLMSpeedup #SpeculativeDecoding #MultiTokenPrediction #MTPDraftHead #VLLMSpeculativeDecoding #CUDAGraphsLLMDecoding #FasterLLMInference #LLMDecodeLatency #ExactOutputLLMInference #Qwen3827B #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [same-answers-faster.pdf](same-answers-faster.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
