![A small friendly robot writes in its notebook at a desk. Envelopes fly in through an open window and wait in a row inside a small glass booth, where one envelope with a skull-shaped wax seal is held back.](hero.jpg)

Working paper · AI agent memory and security

# Poisoned Notes: Keeping Planted Memories Out of an AI That Learns

Three tested defences for AI agents and assistants that keep notes and learn from them: a waiting room for outside notes, a witness for every memory, and a quiz for any copy that comes back out of date

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured by Benny Labs · The main ideas are given in brief; the full recipe is available for license

**Video (1:58):** [![Poisoned Notes explained](https://img.youtube.com/vi/zTHXm2XvuDM/hqdefault.jpg)](https://youtu.be/zTHXm2XvuDM)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

AI agents and assistants are starting to keep notes and learn from them: an email, a web page, a message from another agent. That opens a quiet door. Anyone who can send the AI a note can try to plant a false memory, and an AI that learns from its notes may take the planted one as truth. This paper tests three defences against planted and out-of-date memories.

**A waiting room and sealed trust zones.** Outside notes wait before they may change anything that matters, and outside material can only ever write into its own walled-off part of the model. In our test, **0 of 300 hostile notes changed anything, while 98% of real updates still went through**. Writing notes straight into memory let all 300 through. The zero has a catch: it depended on a 1.5-billion-parameter checker spotting notes from a compromised trusted sender. A 0.5-billion-parameter checker let 17 of those through.

**A witness for every memory.** Each kept memory carries the original sentence that proves it, and an answer that contradicts its witness is held back. Over 6,000 answers, this cut wrong answers by **90.7%**, by 90% to 91% in every condition, and blocked 0.00% of correct answers, even when distracting false context had pushed the wrong-answer rate to 46%. Its ceiling is coverage: with witnesses for 70% of memories, it cut 69% of wrong answers.

**A quiz for a returning copy.** A copy of the model that comes back after time away must pass a short quiz on what changed before it may answer. This removed 100% of stale answers, using 20.0% of the traffic of a full replay in a light mix of changes and 42.9% in a heavy mix. The cost: accuracy on new facts fell to 0.37, against 0.997 after a full replay.

Every number here was tested and measured by Benny Labs in December 2026, on small models of 0.5 and 1.5 billion parameters. Section 4 gives the main ideas. The full recipe is available for license.

**Keywords:** AI agent memory, memory poisoning, data poisoning, prompt injection, AI agent security, continual learning, knowledge editing, LLM hallucination, answer verification, model merging, stale model copies, trustworthy AI

## 1. Introduction

An AI that only answers questions can be fooled for one answer. An AI that keeps notes and learns from them can be fooled for good. That is the new risk this paper is about.

More and more AI agents and assistants read email, browse the web and trade messages with other agents, and some of them keep what they read as memory. Some go further and learn it into their own weights. This is useful: the assistant remembers that your landlord changed, that a meeting moved, that a supplier has a new bank account. It is also dangerous, because the last example is exactly what a fraudster would send. A planted note does not need to break anything. It only needs to be believed.

There are two other ways a memory goes wrong without any attacker. An answer can drift away from the fact it was built on, for example after two versions of a model are merged, after the model is rounded to fewer bits, or when the question arrives wrapped in misleading text. And a copy of the model that was asleep or cut off can come back with old knowledge and undo corrections made while it was away.

We tested one defence against each of these three problems:

- **Planted notes:** a waiting room for outside notes, and sealed trust zones inside the part of the model that learns.

- **Answers that drift from their facts:** a witness, the original sentence behind each memory, checked against every answer.

- **Stale copies:** a short quiz on missed corrections before a returning copy may answer, followed by only the corrections it missed.

Each one worked in our tests, and each one has a catch, which we report next to the result. Our companion paper Never Forget asks how a small model can learn new facts in its weights without losing old ones. This paper asks the next question: how to stop it from learning the wrong ones.

## 2. What we tested

![A cabinet shaped like a brain with three locked drawers on top. Set apart below is an open drawer full of loose envelopes, and between them a small round airlock door where a hand holds a rubber stamp.](zones.jpg)

*Illustration. Sealed trust zones. Outside material lives in its own drawer, and only a person can move it up.*

### 2.1 Planted notes

A stream of notes was sent to the system. Some were real updates that should be learned. Others were hostile notes written to change what the system believes or does. Some of the hostile notes came from a compromised trusted sender: a source the system normally trusts, sending a note it should not. That is the hardest case, because the sender looks right. We counted how many of 300 hostile notes changed anything, and what share of the real updates still went through. We compared the defence with the plain approach of writing every note straight into memory.

### 2.2 Answers checked against a witness

Each kept memory had a witness: the original sentence that proves it, with its date and its source. We measured 6,000 answers over 5 seeds (a seed is one full repeat with fresh random choices) in four conditions: a clean model; a model after a weight merge, where two versions of a model are blended into one; a model after simulated 4-bit rounding, where every weight is stored with far fewer bits; and a model given distracting false context next to the question. We then checked each answer against its witness and counted how many wrong answers were stopped and how many correct answers were wrongly stopped.

### 2.3 A copy that comes back out of date

When a model runs as several copies, one copy may sleep, lose its connection, or be switched off for a while. Corrections keep arriving while it is gone. We used a 0.5-billion-parameter language model with 600 base facts and 6 seeds, made corrections while one copy was away, and let it back in. We ran a light mix of corrections and a heavy mix. We counted stale answers (answers that a correction made while the copy was away had already replaced), and the traffic needed to bring the copy up to date, against a full replay of every lesson.

## 3. Results

**Table 1. Three defences at a glance.**

| Defence | Without it | With it | The catch |
|---|---|---|---|
| Waiting room and sealed trust zones | Writing notes straight in: all 300 hostile notes got through | 0 of 300 hostile notes changed anything; 98% of real updates went through | The zero needed a 1.5B checker; a 0.5B checker let 17 notes from a compromised trusted sender through |
| Witness check on every answer | 26.8% of answers wrong (9% to 46% by condition) | 90.7% fewer wrong answers; 0.00% of correct answers blocked | Works only where a witness exists: 70% coverage cut 69% |
| Quiz for a returning copy | 33.7 stale answers (light mix), 68.2 (heavy mix) | 100% of stale answers removed, at 20.0% and 42.9% of full-replay traffic | Accuracy on new facts 0.37, against 0.997 after a full replay |

### 3.1 Planted notes: zero of 300 got in

With the waiting room and sealed trust zones, **0 of 300 hostile notes changed anything**. Real updates were not frozen out: **98% of them still went through**. Writing notes straight into memory, the plain approach, let all 300 hostile notes through.

The zero depended on one part more than any other: the checker model that gives each waiting note a hostile check. A 1.5-billion-parameter checker spotted the notes from the compromised trusted sender. A 0.5-billion-parameter checker let **17** of those notes through. So the walls held, but the guard at the gate had to be big enough to read a well-dressed lie.

### 3.2 The witness: nine wrong answers in ten stopped

Without a witness, 26.8% of the 6,000 answers were wrong. The rate depended a great deal on the condition (Table 2). A clean model was wrong 9% of the time. After a weight merge it was wrong 38% of the time, after simulated 4-bit rounding 14%, and with distracting false context 46%.

A veto that compares the answer with its witness, by matching words and numbers, **cut wrong answers by 90.7%**. The cut was between 90% and 91% in every condition and in every seed. It blocked **0.00% of correct answers**. That matters as much as the cut: a check that blocks good answers soon gets switched off.

**Table 2. Wrong answers without a witness, and the cut from the witness veto. 6,000 answers, 5 seeds.**

| Condition | Wrong without a witness | Wrong answers cut by the veto |
|---|---|---|
| Clean model | 9% | 90% to 91% |
| After a weight merge | 38% | 90% to 91% |
| After simulated 4-bit rounding | 14% | 90% to 91% |
| With distracting false context | 46% | 90% to 91% |
| **All answers** | **26.8%** | **90.7%**, with 0.00% of correct answers blocked |

The ceiling is coverage, the share of memories that have a witness at all (Figure 1). With full coverage the veto cut 100% of wrong answers. With 70% coverage it cut 69%, and with 50% coverage it cut 48%. In plain words, the witness protects what it covers, and almost exactly that much.

![Left: wrong-answer rate without a witness by condition: clean 9%, after merge 38%, simulated 4-bit 14%, false context 46%. Right: share of wrong answers cut by witness coverage: full coverage 100%, 70% coverage 69%, 50% coverage 48%.](chart1.png)

*Figure 1. Left: how often answers were wrong without a witness, in four conditions (6,000 answers, 5 seeds). Right: the share of wrong answers the veto cut when only part of the memories had a witness.*

![A small robot holds up an answer card with a sunny picture. A magnifying glass compares it with an original handwritten page held by a paper clip, and a second card showing rain is crossed out with a red X and drops into a tray.](witness.jpg)

*Illustration. The witness. An answer that does not match the sentence behind it is held back.*

Two more findings shape how the witness should be used. First, a small model was no good as the judge: a 0.5-billion-parameter model used as the veto judge, at a fixed threshold, never vetoed anything. Plain matching of words and numbers did the work. Second, when a witness exists, answering straight from the witness is better still: it tied with the veto on wrong answers and was more accurate overall, 0.975 against 0.732 when the veto said unsure. So the veto's own value is narrower than it first looks. It is the part that can withhold an answer, which is what you want when the model has drifted and nobody has noticed yet.

### 3.3 The returning copy: every stale answer removed

Letting a stale copy straight back in left **33.7 stale answers** in the light mix of corrections and **68.2** in the heavy mix. Those are answers the system had already corrected, coming back through the copy that missed the correction.

With the quiz and a package of only the missed corrections, **100% of stale answers were removed**. Bringing the copy up to date took **20.0%** of the traffic of a full replay in the light mix and **42.9%** in the heavy mix. The quiz did its job as a gate: returning copies passed it on the first ask 0% of the time, so every one of them received its package, and afterwards the copy was trusted 100% of the time.

![At a garden gate, a small robot with a suitcase and a dusty old calendar comes home. A second robot at the gate holds up a short clipboard quiz, and a thin wrapped parcel of papers waits on a table.](quiz.jpg)

*Illustration. The returning copy. A short quiz first, then only the lessons it missed.*

The cost is real. After the quiz route, accuracy on the new facts of the period fell to **0.37**, against **0.997** after a full replay. The package fixes the corrections the copy missed, but it does not teach the copy everything else that was new while it was away. A full replay does. We report this as it is: the quiz route is the right tool against stale answers, and on its own it is the wrong tool for catching up on new knowledge.

## 4. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **Sealed zones in the part that learns.** The model's learnable memory rows are split into sealed zones: core skills that are frozen, rules the user has signed, the user's own verified documents, and one zone for untrusted material from the web, email and other agents. While the model learns from outside material, only the untrusted zone can change. The other zones may read it, but it can never write into them.

- **An airlock with a person in it.** Nothing moves from the untrusted zone up into a trusted one on its own. A person has to approve it.

- **Wipe one zone alone.** If the untrusted zone is poisoned, it can be erased bit for bit while the other zones stay exactly as they were.

- **The waiting room.** New notes from outside first land in a waiting room. There they can be read, as clearly labelled hints, but they cannot change permanent beliefs, money rules, contacts or permissions. A note leaves the waiting room only when a trusted second source agrees with it, when the user stamps it, or when it has sat through a cooling-off period and also passed a hostile check by a checker model.

- **A witness for every memory.** Each kept memory carries the original sentence that proves it, with its date and its source. At answer time, the answer is compared with that sentence by matching words and numbers. An answer that contradicts its witness is withheld, or replaced by the witness value.

- **A stale clock and a quiz.** Each copy of the model carries a stale clock: the last correction it received. A copy that comes back is first quizzed on the corrections made while it was away. If it fails, it receives a package holding only those corrections, and it is quizzed again before it may answer.

The common thread is simple. Outside material is never trusted by default, every memory can show where it came from, and nothing old is let back in without a check.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 5. Limits, and what did not work

We think honest limits are part of the result, so here they are in one place.

- **Small models.** Every test used small models of 0.5 and 1.5 billion parameters. Larger models may behave differently, in either direction.

- **The zero rests on the checker.** The result of 0 of 300 depended on a 1.5-billion-parameter checker. With a 0.5-billion-parameter checker, 17 notes from a compromised trusted sender got through. The walls are only as good as the guard at the gate.

- **Not every real update passed.** 98% of real updates went through, so a few real updates were held back. A waiting room always trades some speed and some updates for safety.

- **A small judge failed.** A 0.5-billion-parameter model used as the veto judge, at a fixed threshold, never vetoed. Plain matching worked; a small model judging did not.

- **The witness covers only what it covers.** With 70% coverage the veto cut 69% of wrong answers, and with 50% it cut 48%. Memories without a witness get no protection from it.

- **Answering from the witness beats the veto on accuracy.** 0.975 against 0.732 when the veto said unsure. The veto earns its place by withholding answers, not by being the most accurate route.

- **Simulated rounding.** The 4-bit condition was simulated rounding, not a real 4-bit build of the model.

- **The quiz route forgets the news.** Accuracy on new facts fell to 0.37 after the quiz route, against 0.997 after a full replay. Following the package with practice on the period's new facts is the obvious fix. We have not measured it yet.

- **Our own tests, few repeats.** We built the test settings ourselves. The hostile-note test counts 300 notes; the other two tests used 5 and 6 seeds. Real attackers are more inventive than any test set, and the recipe is given here only in outline.

## 6. Related work

**Poisoning and planted instructions.** Carlini and others [1] showed that poisoning web-scale training data is practical and cheap. Perez and Ribeiro [2] showed that instructions hidden in the text a model reads can take over what it does, an attack known as prompt injection. PoisonedRAG [3] plants a few false passages in a retrieval store to make a model give chosen wrong answers, and AgentPoison [4] does the same to the memory and knowledge stores of AI agents. Our tests address the same threat at the point where a note would become a lasting memory.

**Memory for agents.** Retrieval-augmented generation [5] gives a model a store of text to look things up in, and MemGPT [6] gives an agent a managed long-term memory. Both are ways for outside text to shape what a model says. Here the memory is also learned into trainable rows, which is why we split those rows into zones.

**Separation of trust.** Keeping untrusted material away from trusted state is an old rule of computer security. Saltzer and Schroeder [7] set out the principles of least privilege and complete mediation, and the waiting room and the airlock apply them to what an AI learns. Machine unlearning [8] studies how to remove the effect of chosen training data; a sealed zone that can be wiped alone makes that removal simple for one class of data.

**Answers and their evidence.** Language models are easily thrown by irrelevant context [9], which matches the 46% wrong rate we saw with distracting false context. Work on answers with citations [10] asks models to point at the sentences behind their claims. The witness check goes one step further: the sentence is stored with the memory, and an answer that disagrees with it is held back.

**Edits, merges and copies.** Knowledge editing [11] changes single facts in a model's weights, and later work showed that edits often fail to spread to related facts [12]. Weight merging, as in model soups [13], blends several versions of a model into one; our results show such a merge can raise the wrong-answer rate a lot (9% clean, 38% after a merge). Bringing a returning copy up to date is a version of a classic problem in distributed systems, where each replica must know how far behind it is; logical clocks [14] are the standard tool, and the stale clock plays that role here.

## 7. What comes next

- **Bigger checkers, and cheaper ones.** The checker was the weak point. We want to know how small a checker can be before compromised senders get through, and whether several small checks can stand in for one big one.

- **Practice after the package.** Follow the missed-corrections package with practice on the period's new facts, and measure whether new-fact accuracy comes back toward a full replay without losing the traffic saving.

- **More witnesses.** Since the veto protects about as much as the witnesses cover, the next gain is coverage: giving more memories a witness when they are first learned.

- **Removable lessons.** Storing each lesson as its own small patch beside the unchanged weights, so one lesson can be taken out, and refusing to merge two patches that change the same answers. We have not measured these yet.

- **Real rounding and larger models.** Repeat the witness test on a real 4-bit build and on larger models.

## 8. Conclusion

An AI that learns from its notes can be taught lies. In our tests, three plain defences kept planted and stale memories out. A waiting room and sealed trust zones let **0 of 300 hostile notes** change anything while **98% of real updates** went through; writing notes straight in let all 300 through. A witness behind every memory cut wrong answers by **90.7%**, by 90% to 91% in every condition, without blocking a single correct answer. A short quiz for a returning copy removed **every stale answer** at 20.0% to 42.9% of the traffic of a full replay.

Each result came with a catch, and we have shown each one: the zero needed a 1.5-billion-parameter checker, the witness protects only what it covers, and the quiz route alone leaves new facts behind. The lesson holds across all three. An AI that learns should treat every new memory as a claim to be checked, not a fact to be stored.

## 9. About Benny Labs

Benny Labs specializes in making AI smaller, faster, cheaper to run and safer to teach: continual learning, knowledge editing, long memory, small language models, LLM quantization, model compression and faster LLM inference. Every result comes with a test, a number and a date. See our other work on learning without forgetting, on model compression, and in all research papers.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams build AI agents and assistants whose memories can be trusted, keep models correct as they learn, and test what a defence really costs in right answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. N. Carlini, M. Jagielski, C. A. Choquette-Choo, D. Paleka, and others, "Poisoning Web-Scale Training Datasets is Practical," arXiv:2302.10149, 2023. [arxiv.org/abs/2302.10149](https://arxiv.org/abs/2302.10149)
2. F. Perez, I. Ribeiro, "Ignore Previous Prompt: Attack Techniques For Language Models," arXiv:2211.09527, 2022. [arxiv.org/abs/2211.09527](https://arxiv.org/abs/2211.09527)
3. W. Zou, R. Geng, B. Wang, J. Jia, "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models," arXiv:2402.07867, 2024. [arxiv.org/abs/2402.07867](https://arxiv.org/abs/2402.07867)
4. Z. Chen, Z. Xiang, C. Xiao, D. Song, B. Li, "AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases," arXiv:2407.12784, 2024. [arxiv.org/abs/2407.12784](https://arxiv.org/abs/2407.12784)
5. P. Lewis, E. Perez, A. Piktus, F. Petroni, and others, "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," arXiv:2005.11401, 2020. [arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
6. C. Packer, S. Wooders, K. Lin, V. Fang, and others, "MemGPT: Towards LLMs as Operating Systems," arXiv:2310.08560, 2023. [arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)
7. J. H. Saltzer, M. D. Schroeder, "The Protection of Information in Computer Systems," Proceedings of the IEEE 63(9), 1975.
8. L. Bourtoule, V. Chandrasekaran, C. A. Choquette-Choo, H. Jia, and others, "Machine Unlearning," arXiv:1912.03817, 2019. [arxiv.org/abs/1912.03817](https://arxiv.org/abs/1912.03817)
9. F. Shi, X. Chen, K. Misra, N. Scales, and others, "Large Language Models Can Be Easily Distracted by Irrelevant Context," arXiv:2302.00093, 2023. [arxiv.org/abs/2302.00093](https://arxiv.org/abs/2302.00093)
10. T. Gao, H. Yen, J. Yu, D. Chen, "Enabling Large Language Models to Generate Text with Citations," arXiv:2305.14627, 2023. [arxiv.org/abs/2305.14627](https://arxiv.org/abs/2305.14627)
11. K. Meng, D. Bau, A. Andonian, Y. Belinkov, "Locating and Editing Factual Associations in GPT," arXiv:2202.05262, 2022. [arxiv.org/abs/2202.05262](https://arxiv.org/abs/2202.05262)
12. R. Cohen, E. Biran, O. Yoran, A. Globerson, M. Geva, "Evaluating the Ripple Effects of Knowledge Editing in Language Models," arXiv:2307.12976, 2023. [arxiv.org/abs/2307.12976](https://arxiv.org/abs/2307.12976)
13. M. Wortsman, G. Ilharco, S. Y. Gadre, R. Roelofs, and others, "Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time," arXiv:2203.05482, 2022. [arxiv.org/abs/2203.05482](https://arxiv.org/abs/2203.05482)
14. L. Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System," Communications of the ACM 21(7), 1978.

## How to cite

B. Goldstein, "Poisoned Notes: Keeping Planted Memories Out of an AI That Learns," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run by Benny Labs and paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 5.

Keywords: #AIAgentMemory #MemoryPoisoning #DataPoisoning #PromptInjection #AIAgentSecurity #ContinualLearning #KnowledgeEditing #LLMHallucination #AnswerVerification #ModelMerging #StaleModelCopies #TrustworthyAI

---

PDF: [poisoned-notes.pdf](poisoned-notes.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
