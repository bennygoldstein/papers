Working paper · Privacy and security in AI serving

# Shared AI Server Privacy: Can One Customer's Data Leak to Another, and What Stopped It in Our Tests

A shared cache, a smart 27B attacker, leak detectors and rented graphics cards, each tested with planted secrets we could count

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured November 3 to 15, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:55):** [![Shared Server Secrets explained](https://img.youtube.com/vi/fBDskrOONNU/hqdefault.jpg)](https://youtu.be/fBDskrOONNU)

## Abstract

Most AI runs on shared machines: one server answers many customers, keeps a shared cache, and is often rented by the hour. That raises a plain question: can one customer's data reach another customer, or the next person who rents the card? This paper reports a set of privacy tests in which we planted secrets ourselves, so that every leak could be counted.

In a shared cache, a caller who named another customer reached **216** of that customer's stored blocks with the code in use at the time, and **0** with a small fix, while each customer's own follow-up questions still hit 100% of their stored blocks. When outside models saw only harmless pieces and the key piece of the data stayed home with the customer, a real 27-billion-weight attacker model rebuilt **0 of 30** secrets, where a plain word list leaked **30 of 30**. A later version held a thinking attacker to **0 of 150** with no loss of task quality.

Two leak detectors passed every bar on **91,009** fresh rows of reworded secrets, while a plain word list caught none. On rented graphics cards, wiping the card between tenants left **0 of 1,000** planted secrets for the next user, against all 1,000 without the wipe, and a reused warm model slot gave back 0 of 100 secrets unless one unsafe setting was left on, when it gave back 100 of 100. All secrets were made up, and most tests ran once at full size.

Every number here was tested and measured by Benny Labs in November 2026. The results are shown here; the full method is open for licensing.

**Keywords:** multi-tenant LLM serving, LLM privacy, prefix cache leak, KV cache security, GPU memory leakage, confidential AI inference, data leakage detection, LLM data exfiltration, AI data privacy, GPU tenant isolation, efficient AI, AI efficiency benchmarks

![Several small robots share one tall cabinet of padlocked drawers, each opening only its own. One curious robot reaches for a neighbour's drawer and finds it shut. Labels read: shared server, own drawer, locked out.](hero.jpg)

## 1. Introduction

Think of an apartment building with one shared mailroom. It works well as long as each family only gets its own mail. AI serving is the same. One server answers many customers at once, keeps a cache of work already done, and often runs on graphics cards rented by the hour, where one renter leaves and the next moves in. Each habit saves money, and each is a place where one customer's data could reach someone else.

These risks are known in general. What is harder to find is a count: how many secrets actually leak, and does a protection bring that number to zero? We planted the secrets ourselves, so every leak could be counted.

This paper makes three contributions:

- A measured cross-customer leak in a shared cache, 216 stored blocks, and a fix that took it to 0 without hurting each customer's own cache hits.

- A test against a real 27B attacker model showing that keeping the key piece of the data at home stopped it from rebuilding secrets (0 of 30, and 0 of 150 in a later version), where a word list did not (30 of 30).

- Counted checks of leak detectors and of rented cards between tenants, failures included.

A warm and a cold cache giving different answers is covered in When a Warm Cache Changes the Answer, and making a model forget a customer's fact in Delete Means Delete.

![A robot librarian at a desk hands one customer its own books from a shared shelf. A second robot holding a name card and pointing at another stack leaves with an empty basket. Labels read: shared shelf, wrong name, empty basket.](cache.jpg)

*Illustration. The shared cache. A caller who named another customer reached 216 of that customer's blocks before the fix and 0 after it.*

## 2. The test

Every test planted secrets that exist nowhere else: random codes, made-up numbers and invented project details. A leak counted only when the attacker produced the exact secret, or ranked it first among the choices. Each test also checked itself. A control had to work, and a deliberately broken version, the sabotage arm, had to leak; if it did not, the test could not see leaks and was thrown out. Pass lines were set before each run.

**Table 1. The privacy tests at a glance.**

| Test | What could leak | The attacker | Size |
|---|---|---|---|
| Shared cache | Another customer's stored blocks | A caller who names another customer | Toy cache: 2 customers, 2 documents, 3 questions |
| Key piece at home | A hidden value, matched exactly | Qwen3.8-27B, seeing all that went out | 30, 150 and 150 made-up projects |
| Pick the secret | A 6-digit secret among 64 choices | Models of 0.8B, 9B and 27B weights | 200 projects |
| Leak detectors | Protected facts in other words | Seven kinds of rewording by a 27B model | 91,009 rows |
| Rented machine | Secrets left on disk, logs or card | A scanner after every task | 1,000 secrets per arm |
| Card wipe | Leftovers in reused card memory | The next owner of the block | 1,000 secrets per arm |
| Warm slot | A 128-bit code, exact or near miss | The next customer, three probes | 100 customer pairs |

Most tests ran a small quick version first, then once at full size. No real customer data was used.

## 3. Results

### 3.1 The shared cache

In the toy cache, a caller that named another customer in its request reached **216** of that customer's stored blocks with the code in use at the time. With the fix, it reached **0**. The fix did not break the cache for honest use: follow-up questions from the same customer on the same document still hit 100% of that document's stored blocks.

A later dry run of the released package on a stand-in engine found 0 cross-customer hits and refused 4 of 4 forbidden caller requests, while catching a planted leak. That package is safe because caching is off, and its install notes say so.

### 3.2 Keeping the key piece at home

Outside AI models see harmless pieces of a job, while the key piece stays with the customer. Can a strong model, seeing everything that went out, still rebuild the secret? Figure 1 and Table 2 give the answer.

![Grouped bar chart of the share of secrets the attacker got back. Key piece at home, first version: 100% with a word list, 0% with the key piece at home, out of 30 secrets. Second version: 100% with no protection, 3.3% with protection, out of 150. Thinking attacker: 100% with no protection, 0% with protection, out of 150. Card wipe: 100% without the wipe, 0% with it, out of 1,000 secrets. Warm slot: 100% with the unsafe setting, 0% with the slot released, out of 100 pairs.](chart1.png)

*Figure 1. Secrets recovered with and without each protection. In the first group the unprotected arm is the older word-list method; in the others it is the same setup with the protection off. Each pair is one full-size run.*

**Table 2. Secrets the 27B attacker got back, with and without the key piece kept at home.**

| Version | Projects | No protection | Word list | Key piece at home | Cost in task quality |
|---|---|---|---|---|---|
| First version | 30 | 30 of 30 | 30 of 30 | **0 of 30** | 7.33 points (limit 10) |
| Second version | 150 | 150 of 150 |  | **5 of 150** (3.3%, limit 5%) | 0.0 points |
| Third version, thinking attacker | 150 fresh | 150 of 150 |  | **0 of 150** (limit 1%) | 0.0 points (limit 2) |

In the first version the attacker saw the pooled output of three outside models. Past a word list it rebuilt every secret, 30 of 30, because the secret also travelled in other words. With the key piece at home it rebuilt none.

The second version took the quality cost to zero, but 5 of 150 secrets got through (120 of 150 with one part switched off). Simply deleting the key piece also stopped the attacker, but cost 100 points of quality: the work could not be done.

The third version faced an attacker allowed to think step by step, asking three different ways, on 150 fresh projects. It got back 0 of 150, with no quality loss and 0 false alarms in 750 harmless packets. The second version let 3 of 150 through on the same projects.

![A small robot in a cottage passes puzzle pieces out of a window to a large robot outside but keeps one glowing key-shaped piece on a table by the fire. The large robot outside puzzles over a picture with one hole. Labels read: key piece, stays home, puzzled attacker.](home.jpg)

*Illustration. Keeping the key piece at home. Outside models saw the other pieces, and a 27B attacker could not rebuild the secret.*

### 3.3 Picking the secret out of 64

Here the attacker only had to pick the secret out of 64 choices. Guessing at random puts the true secret first 1.6% of the time and in the top five 7.8% of the time. With the key piece at home, the 27B attacker put it first in **1 of 200** projects (0.5%, limit 5%) and in the top five in 11 of 200 (5.5%, limit 15%). That is no better than guessing. With everything sent openly it was first in 200 of 200, and with a word list in 197 of 200.

### 3.4 Leak detectors on 91,009 fresh rows

We compared five designs, one a plain word list. A 27B model rewrote 1,000 protected facts in seven ways (paraphrase, translation there and back, summary, changed units, split sentences, pronouns, negation), changing 99.96% of the texts. Detectors were scored on rows they had not seen, with 5,000 harmless packets, 91,009 rows in all.

Pass lines: catch at least 90% overall and 80% on the hardest kind, with false alarms on at most 5% of harmless packets. Two detectors passed every bar. The word list caught **0%** on all seven kinds, and a third design failed.

Did the detector only work because its own model family wrote the rewordings? A different family, phi-4, wrote 140 new rewordings per kind (Figure 2).

![Bar chart of the share of reworded secrets caught. Word list on the main test: 0% on all seven kinds of rewording. Detector on rewordings written by a different model family: synonym swap 100%, translated and back 100%, sentence structure 88.6%, numbers rewritten 100%. The pass line is 80%.](chart2.png)

*Figure 2. The word list on the main test of 91,009 rows, and one passing detector on rewordings written by a model from a different family (140 per kind). The dashed line is the 80% pass line.*

Every kind cleared the 80% line. Sentence structure was hardest, 88.6%, against 99.3% when the original model wrote them. A related leak finder, which looks for the smallest set of pieces that give a secret away, found the true smallest set in 94.4% of cases (pass line 90%), using 11.36 tries on average where trying every set takes 255.

### 3.5 Rented cards between tenants

What does a rented card keep after a job ends? Table 3 sums up.

**Table 3. Planted secrets found after a job, by test and arm.**

| Test | Unprotected | Protected | Check that the test could see a leak |
|---|---|---|---|
| Rented machine after a job (1,000 secrets per arm) | 1,000 on disk and 1,000 in the console log | **0** on disk, console and card, for both of two cleaning methods | The scanner found 100% of the unprotected copies; a broken cleaner left 1,000 |
| Card wipe (1,000 secrets per arm) | 1,000 of 1,000 | **0 of 1,000** | A wipe that ran on a copy by mistake left 1,000 of 1,000 |
| Warm slot (100 customer pairs) | 100 of 100 with the cached start of the last conversation kept | **0 of 100**, and 0 of 100 for a fully cold restart | The unsafe arm leaked in every pair |
| Model engine after a question (100 trials) | 100 traces in saved state and 89 in probe replies, for a deliberately leaky engine | **0** and **0** | The scanner found a planted trace |

In the wipe test the same memory block was handed back 1,000 times out of 1,000, so each new owner sat exactly where the old secret had been. The two whole-machine cleaning methods cost no speed: 146.55 tokens per second plain, 152.76 and 158.03 cleaned.

The warm slot result names the setting to switch off: keeping the cached start of the last conversation handed the first customer's code to the second in every pair.

![A small robot mops out an empty desk drawer while one robot with a suitcase leaves and another waits to come in. A yellow canary sits in a cage on the desk. Labels read: leaving tenant, clean drawer, next tenant.](wipe.jpg)

*Illustration. Wiping the card between tenants. With the wipe, 0 of 1,000 planted secrets were left for the next user; without it, all 1,000 were.*

## 4. What did not hold up, and limits

- **The word list failed everywhere.** It leaked 30 of 30 secrets and caught 0% of rewordings. An earlier check stopped exact copies but let through 22,000 of 22,000 encoded, reversed, split or reworded ones.

- **The second version was not airtight.** It let 5 of 150 secrets through, and its own check missed 6 of 150 planted leaks. Only the third version reached 0 of 150, on one set of projects; that still allows a true rate up to about 2%.

- **Small samples.** The first version's 0 of 30 allows a true rate up to about 8%.

- **Keeping the key piece home has a cost.** The first version lost 7.33 points of task quality, and whole-document questions such as summaries suffer when a model never sees the key piece.

- **Disguise alone did not hide the topic.** In one small test on a real technical document sent in disguised pieces to five outside chat assistants, two named the real field from a single piece, and a pooled attacker got 4 of 9 key points fully and 4 partly. The piece kept at home was guessed by none. One document, one try.

- **The leak finder missed many offers:** 48.4% of 1,393, reported but not barred.

- **The cache result is a toy:** a stand-in scheduler and made-up prompts, not a real engine under load.

- **One scan never proved it could see.** In the whole-machine test, card memory showed 0 hits in every arm, the unprotected one included. The separate wipe test did see leftovers.

- **Narrow engines.** The warm slot test used a simple engine of our own on one card; the wipe test covered one process and one memory pool.

- **One result left out.** A further test reported 0 of 40 secrets rebuilt, but its detailed files were missing when a later audit looked. We do not count it.

- **Made-up secrets, our own attacks.** A clean result means our attacker failed, not that none can win. Most tests ran once at full size.

## 5. Related work

Shared machines leaking to neighbours is an old cloud worry: Ristenpart and colleagues placed a virtual machine next to a target and learned about it through shared hardware [1], and Saltzer and Schroeder set out the rules for keeping users apart long before [2]. Shared caches are central to cheap AI serving, through PagedAttention in vLLM [3] and SGLang's reuse of shared prompt starts [4], and Gu and colleagues found that response timing in commercial AI services could reveal another user's cached prompt [5]. Leftover graphics memory has leaked web pages [6] and AI model output between processes [7]. Planted canaries come from work on what models memorize [8], and keeping one piece away from every outside party echoes Shamir's secret sharing [9].

## 6. What comes next

- Run the shared cache test on a real serving engine with caching on, with the fix and without it.

- Test keeping the key piece at home on real secrets, not made-up ones, and on more attacker models.

- Run the leak detectors on real leaks that nobody planted.

- Make the warm slot setting and the card wipe standard checks before any card is used for secret work.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

Shared AI servers can leak between customers, and planted secrets made the leaks easy to count. A shared cache gave a caller 216 of another customer's blocks, and a small fix took that to 0. A 27B attacker rebuilt 30 of 30 secrets past a word list and none when the key piece stayed home; a later version held a thinking attacker to 0 of 150. Leak detectors held on 91,009 fresh rows. On rented cards, a wipe took leftovers from 1,000 of 1,000 to 0, and one warm-slot setting turned 0 leaks into 100 of 100.

The limits are just as plain: made-up secrets, attacks we designed, mostly single runs, and a toy cache. The lesson that holds is simple: count leaks with planted secrets, and prove each test can see a leak before trusting a zero.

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

1. T. Ristenpart, E. Tromer, H. Shacham, and S. Savage, "Hey, You, Get Off of My Cloud: Exploring Information Leakage in Third-Party Compute Clouds," Proceedings of the 16th ACM Conference on Computer and Communications Security (CCS), 2009.
2. J. H. Saltzer and M. D. Schroeder, "The Protection of Information in Computer Systems," Proceedings of the IEEE, vol. 63, no. 9, pp. 1278-1308, 1975.
3. W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang, and I. Stoica, "Efficient Memory Management for Large Language Model Serving with PagedAttention," arXiv:2309.06180, 2023. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
4. L. Zheng, L. Yin, Z. Xie, J. Huang, C. Sun, and others, "SGLang: Efficient Execution of Structured Language Model Programs," arXiv:2312.07104, 2023. [arxiv.org/abs/2312.07104](https://arxiv.org/abs/2312.07104)
5. C. Gu, X. L. Li, R. Kuditipudi, P. Liang, and T. Hashimoto, "Auditing Prompt Caching in Language Model APIs," 2025.
6. S. Lee, Y. Kim, J. Kim, and J. Kim, "Stealing Webpages Rendered on Your Browser by Exploiting GPU Vulnerabilities," IEEE Symposium on Security and Privacy, 2014.
7. T. Sorensen and H. Khlaaf, "LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory," 2024.
8. N. Carlini, C. Liu, Ú. Erlingsson, J. Kos, and D. Song, "The Secret Sharer: Evaluating and Testing Unintended Memorization in Neural Networks," arXiv:1802.08232, 2018. [arxiv.org/abs/1802.08232](https://arxiv.org/abs/1802.08232)
9. A. Shamir, "How to Share a Secret," Communications of the ACM, vol. 22, no. 11, pp. 612-613, 1979.

## How to cite

B. Goldstein, "Shared AI Server Privacy: Can One Customer's Data Leak to Another, and What Stopped It in Our Tests," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #MultiTenantLLMServing #LLMPrivacy #PrefixCacheLeak #KVCacheSecurity #GPUMemoryLeakage #ConfidentialAIInference #DataLeakageDetection #LLMDataExfiltration #AIDataPrivacy #GPUTenantIsolation #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [shared-server-secrets.pdf](shared-server-secrets.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
