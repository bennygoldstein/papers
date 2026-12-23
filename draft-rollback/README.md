![Illustration of a friendly robot sliding a bookmark back along a long row of pages, while beside it another robot photographs a chalkboard before wiping it.](hero.jpg)

Working paper · Language models and efficient inference

# Exact Rollback for Speculative Decoding on Hybrid Models

Attention caches undo a rejected draft by moving a cursor. Running-memory layers overwrite themselves, so they need a saved copy. A design for doing this exactly and cheaply

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Design paper: no speed measurements are reported

## Abstract

Speculative decoding lets a cheap draft propose several tokens that the full model then checks in one pass. When the check rejects some of them, the model's internal state must go back to where it was before the draft, exactly, so that the output is the same as if the draft had never happened. In a pure attention model this is easy, because the key-value cache only ever grows: the rejected entries are dropped by moving a length marker back. In a hybrid model that mixes attention layers with running-memory layers (recurrent, state-space or gated linear-attention layers) and short convolutions, the running state is overwritten in place at every token, and nothing is left to move back to.

This paper sets out a design for exact rollback on such models. The first token of the checking block, the "pending token", is computed once, as part of the block. A layer-aware snapshot is taken before the pending token is written, and is checked for completeness against a manifest with checksums. A bounded journal replaces the full snapshot: it records only a cursor for attention layers and copies a running-memory layer's state lazily, the first time the block writes to it, so layers the block never reaches cost nothing. If the journal would grow past its bound, the system takes a full snapshot instead. Counter-based random state makes a replay draw the same random values. When checksums match, a commit can be made by swapping pointers instead of copying. We report no measured speed-ups. The paper states the design, the invariants it relies on, and the measurements that would show whether it pays.

**Keywords:** speculative decoding, hybrid language models, state-space models, recurrent state, KV cache, rollback, copy on first write, counter-based random numbers, serving, faster LLM inference, KV cache caching, long context, efficient AI

- [1. Introduction](#s1)
- [2. Background](#s2)
- [3. Method](#s3)
- [4. What to measure](#s4)
- [5. Related work](#s5)
- [6. Limits](#s6)
- [7. Conclusion](#s7)
- [References](#refs)

**There's more to this work.** This paper covers the core idea. The full work goes much deeper, with more versions, design details and results, and Benny Goldstein is glad to share it with anyone interested in a licensing agreement. You are welcome to try these ideas for personal, non-commercial use; commercial use needs a license. Contact [b@bennylabs.org](mailto:b@bennylabs.org).

## 1. Introduction

Generating text one token at a time leaves most of a modern accelerator idle, because each step reads all the model's weights to produce one token. Speculative decoding [1, 2] uses that spare capacity. A small, fast source of guesses proposes several next tokens. The full model then reads the guesses in a single pass, which costs little more than one ordinary step, and keeps the longest run of guesses it agrees with. If the guesses are good, several tokens are won for the price of one pass.

The trick has a catch that is easy to forget in a pure attention model and hard to forget in a hybrid one. The pass that checks the guesses has already written them into the model's state. If the third guess is wrong, guesses three to five must be taken back out, and the state must be left exactly as if they had never been written. "Nearly" is not good enough: a state that differs in the last decimal place will give a slightly different next token sooner or later, and a server that cannot promise the same text with and without drafting cannot be trusted to use it.

In an attention layer, taking guesses back out is trivial. In a running-memory layer it is not. The layer keeps one fixed-size memory that every token updates, and the update is generally not reversible in floating point. Hybrid models, which mix a few attention layers with many running-memory layers [3, 4, 5, 6], are now common in open releases, so the question is practical.

This paper describes a way to make the rollback exact and keep its cost in proportion to the draft rather than to the whole context. Figure 1 shows the core idea: a bookmark for the layers that only grow, and a photograph taken just in time for the layers that overwrite themselves.

![Two ways to undo. On the left, a bookmark slid back along a row of pages: the attention cache only grows, so the cursor moves back. On the right, a chalkboard that must be photographed before it is wiped: the running-memory layer is overwritten in place.](fig1.jpg)

**Figure 1.** Two ways to undo. Left, an attention cache is append-only, so a rejected draft is undone by sliding a cursor back. Right, a running-memory layer overwrites its state in place, so a copy must be taken before the first overwrite.

We are explicit about what this paper is. It describes a design and the reasons for each part. It does not report timings or acceptance rates, because we have no measured results for this part of the work to report. Section 4 lists what to measure; Section 6 lists what could go wrong.

## 2. Background

### 2.1 Speculative decoding and the verification block

In one step of speculative decoding the server holds a **committed** history of tokens. The last committed token has been chosen from the model's output but has not yet been fed back in; we call it the **pending token**. The draft source then proposes a few more tokens after it. The pending token and the drafts together form the **verification block**, and the full model processes the whole block in one pass through all layers.

The model's output at each position of the block says what it would have chosen next. Draft tokens are kept while they match, and the first mismatch ends the accepted run. Everything written for the positions after the accepted run must be undone.

It is worth noticing what the pending token is. It is not a guess. It is the next token of the real sequence, and it has to be computed anyway. Placing it at the head of the verification block means it is computed once, as the first token of the block, instead of once alone and then again as part of the block. This small arrangement is what makes the rollback point clean: the state to return to is the state just before the pending token is written.

### 2.2 Attention layers: append-only

An attention layer keeps the keys and values of every earlier token, the key-value (KV) cache [7]. Processing a new token appends one entry and reads the older ones. Nothing already stored is changed. To undo the last three tokens, shorten the cache by three entries. All that has to be remembered is the length before the block. The entries beyond that length are garbage and will be overwritten by the next tokens.

### 2.3 Running-memory and convolution layers: overwritten

A running-memory layer keeps, in place of all earlier keys and values, a memory of fixed size. Each token updates the memory in sequence order, and later tokens read it. State-space layers such as Mamba [3, 4], gated linear-attention and gated delta-rule layers [5], and the recurrent blocks of other hybrids [6] all have this shape. Many of them also run a short convolution over the last few inputs, which needs those inputs kept as well.

These updates overwrite. After three tokens the memory is a function of the old memory and three inputs, and the old memory is gone. One might try to run the update backward, but a floating-point update that mixes and rounds cannot in general be inverted bit for bit. So the old state has to be saved, not reconstructed.

### 2.4 What else is state

Besides the layer states there is a small amount of other state that a draft can disturb: the position counters, the attention masks, the stopping state (which sequences have finished), and, when tokens are sampled rather than chosen greedily, the state of the random number generator. A rollback that restores the layers and forgets these will be wrong in ways that are hard to see.

## 3. Method

### 3.1 The layer-aware snapshot

The straightforward design is a snapshot taken at one moment: after the pending token has been selected and before it is written into any layer. The snapshot holds

- for each running-memory layer, its memory and its convolution inputs;
- for each attention layer, only the length of its KV cache;
- the positions, masks and stopping state; and
- when tokens are sampled, the random generator state.

It is "layer-aware" because it treats the two kinds of layer differently: a length for the layers that only grow, a copy for the layers that overwrite. A whole-cache copy for every layer would be correct, but would cost as much as the context is long. A layer-aware copy costs in proportion to the number of running-memory layers and the size of their fixed memories, which does not grow with the context.

On rejection, the saved memories are copied back, the cache lengths are restored, and the accepted prefix is replayed, that is, the accepted tokens are run again one at a time (or as a smaller block) so that the state ends up exactly where the accepted tokens put it. On full acceptance the snapshot is dropped.

![A hybrid model drawn as a stack of layers: a few attention layers each with a cursor marker, and many running-memory layers each with a small saved copy beside it.](fig2.jpg)

**Figure 2.** A layer-aware snapshot. Attention layers record only a cursor, the cache length before the block. Running-memory layers keep a saved copy of their memory and convolution inputs. Positions, masks, stopping state and random state are saved as small scalars.

### 3.2 Checking the snapshot for completeness

A snapshot that is missing one layer is worse than no snapshot, because it will roll back most of the model and quietly leave one layer in a drafted state. To rule this out, each snapshot is checked, when it is taken, against a **manifest**. The manifest lists, for every layer, the tensors expected, their shapes, data types and devices, and the version of the cache layout, together with checksums of the saved state taken block by block. A snapshot that does not match is not used.

What happens on a failed check matters as much as the check. In this design a transient mismatch may be retried once. If it fails again the step falls back to plain decoding, one token at a time, with no drafting, and the fallback is counted so that it shows up in monitoring. Drafting is an optimization; failing to draft must never change the output.

### 3.3 A journal instead of a snapshot

Taking a snapshot of every running-memory layer before every block can be wasteful. Two things make it avoidable. First, some blocks do not reach all layers: if the model can stop some tokens early, those tokens never write to the deeper layers. Second, when the draft is short, the amount that actually changes is small. The refinement is a **journal** that copies only what the block will overwrite, and only when it is about to overwrite it.

- **Attention layers.** The journal records one number per layer, the cache length before the block. Because the cache is append-only during verification, a rejection is undone by moving the cursor back. No key or value is copied.
- **Running-memory layers.** The journal holds a protected copy of the layer's memory and convolution inputs, taken lazily, immediately before the block's *first* in-place write to that layer. This is copy on first write. A layer the block does not reach is never copied.
- **Small scalars.** Positions, mask state, stopping state and random state are recorded as small values.

The journal stores **original values, not inverse operations**. Undo copies the original bytes back into the same buffers, so the restored state is bit-identical without any reliance on inverting a floating-point update. Each entry carries a sequence number and a checksum. Copying back into the same buffers, at the same addresses, also means that a captured kernel graph, which holds fixed addresses, stays valid after a rollback.

The cost of journaling is then proportional to the number of running-memory layers the block actually wrote, not to the size of the whole cache and not to the number of layers in the model.

![A long row of layer boxes in a robot workshop; only the first few have a robot photographing them before the block writes, while the later boxes, which the block never reaches, stay untouched.](fig3.jpg)

**Figure 3.** Copy on first write. The journal copies a running-memory layer only the first time the block writes to it. Layers the block never reaches, for example because tokens stopped early, cost nothing.

### 3.4 Generations

If the verification block may have to be rolled back to any accepted position inside it, not just to its start, the journal can keep several generations: one protected copy per running-memory layer for each generation, with a cap on how many generations are held (for example two to eight). On full acceptance the protected copies are discarded. The cap keeps memory use bounded.

### 3.5 A bound, and a fallback

The journal has a size bound. If a draft is long compared with the size of the state, the journal could end up holding more than a full snapshot would. In that case the system takes a full snapshot of the affected layers for that draft instead. The choice can be made ahead of time from the expected draft length and the measured rejection rate: a long draft that is rejected often favours the snapshot, a short draft that is usually accepted favours the journal.

A checksum failure while undoing is treated as serious. The request is recomputed from its last committed tokens, which is slow but correct. The system never goes forward from a state it cannot verify.

![A fork in a path drawn on grid paper: a short winding path labelled journal and a wide straight path labelled full snapshot, with a robot holding a measuring tape at the fork.](fig4.jpg)

**Figure 4.** A bounded journal with a fallback. Short drafts take the cheap journal path. If the journal would exceed its bound, the system takes a full snapshot of the affected layers instead. A checksum failure on undo means recomputing from the last committed tokens.

### 3.6 Random state that can be replayed

When tokens are sampled rather than chosen greedily, rollback has a further trap. If drafting uses the random generator, and the draft is then undone, the generator has advanced, and the replay will draw different numbers from those it would have drawn with no drafting. The text would then depend on whether drafting was on.

The design uses a counter-based generator, whose state is just a key and an offset. These can be derived from the request identifier and the number of committed tokens. Saving and restoring the state is then a copy of two integers. A replay after rollback draws exactly the values it would have drawn without drafting. Counter-based generators of this kind are a standard idea in parallel random number generation [8].

Separate streams, with separate keys or separate offset ranges, are used for proposing drafts, for testing whether a draft is accepted, and for sampling a replacement token after a rejection. This keeps one use from consuming or skipping the draws of another, which would bias the result. The committed-token stream advances only by the number of tokens actually committed.

### 3.7 Committing by pointer swap

Some servers run a fast verification pass and then replay the accepted tokens one at a time in order to get the exact sequential state. If the fast pass already produced the right state, the replay is wasted work. The design allows a shortcut: while verifying, record per-layer checksums of the state the fast pass produced. After the accepted tokens are known, compute the same checksums for the sequentially replayed state and compare. If they match, commit by swapping a pointer to the verified state, a double buffer, instead of copying. The sequential replay is run only when a checksum differs. Where states are small, double buffering with a swap can replace copying entirely.

![Two identical buffers on a workbench with a robot flipping a switch from one to the other, and a ledger beside it showing matching checksums.](fig5.jpg)

**Figure 5.** Commit by pointer swap. Per-layer checksums recorded during verification are compared with those of the replayed state. When they match, the committed state is made current by swapping a pointer to a second buffer, with no copy. A mismatch triggers the slower sequential replay.

### 3.8 The invariants

The design stands on a short list of properties, which any implementation should test directly.

1. After rollback, every byte of every layer state, the positions, masks, stopping state and random state equals what it was before the block.
2. Replaying the accepted prefix after rollback gives the same state as running those tokens with no drafting at all.
3. The output tokens, greedy or sampled with the same random key, are the same with drafting on as with drafting off.
4. No draft is committed unless the completeness check passed.

The first two are about state, the third is about the one thing users see, and the fourth is about failure. Property 3 is the one that matters most and is the cheapest to test: run the same prompts with and without drafting and compare outputs token for token.

## 4. What to measure

We have not run these experiments, so there are no results to give. The following measurements would show whether the design is correct and whether it pays. We list them so that anyone implementing the design, including us, can test it the same way.

**Table 1.** Measurements that would settle correctness and cost. None has been run for this paper.

| Question | Measurement | What a good answer looks like |
| --- | --- | --- |
| Is the rollback exact? | Hash all layer state, positions, masks, stopping state and random state before a block and after rollback, over many blocks with forced rejections at every position. | Hashes equal in every case. |
| Is the output unchanged? | Same prompts and random key, drafting on and off, greedy and sampled. Compare tokens. | Identical outputs. |
| Does the journal beat the snapshot? | Bytes copied and time spent per block, journal against full snapshot, across draft lengths and rejection rates. | Journal cheaper for short drafts; crossover found and matched by the bound. |
| How much does lazy copying save? | Fraction of running-memory layers actually written per block, when some tokens stop early. | Fewer copies than layers when stopping is common. |
| How often does the check fail? | Count manifest mismatches, retries and fallbacks to plain decoding. | Rare, and always counted. |
| Does pointer-swap commit work? | How often per-layer checksums from verification match the replayed state, and the time saved by skipping the replay. | High match rate where the block and one-at-a-time paths agree; plain replay otherwise. |
| Does drafting pay at all? | Time per committed token including drafting, verification and rollback, against plain generation, at the draft length chosen. | Lower than plain generation; otherwise drafting is suspended. |

The last row deserves a note. Rollback is one part of the cost of drafting, along with drafting and verifying. The honest figure of merit is time per committed token including all three, measured against plain generation on the same hardware. A reasonable server would track this over recent steps, shorten the draft when longer drafts raise the cost, and stop drafting when it does not pay.

A second question is subtler, and the model's own structure decides it. Some running-memory kernels process a block of tokens in parallel by a different arithmetic order from the one-token-at-a-time path. If so, a state computed in a block can differ in low bits from the same state computed token by token. The exactness test above, and the match rate for pointer-swap commits, will show how often this happens on a given model and kernel. We state it as an open measurement, not as a result.

## 5. Related work

**Speculative decoding.** The method of proposing tokens cheaply and verifying them in one pass of the full model was introduced independently by Leviathan, Kalman and Matias [1] and by Chen and colleagues [2], with an acceptance rule that keeps the output distribution unchanged. Later work builds the draft source in different ways, for example extra prediction heads on the model itself [9] or a light head on its features [10]. This paper does not propose a draft source; it concerns what the server must do about the state after any draft source is wrong.

**Hybrid and recurrent models.** State-space models with input-dependent updates, notably Mamba [3] and its structured-duality successor [4], and gated delta-rule layers [5], keep a fixed-size memory per layer. Hybrids interleave such layers with attention, as in Jamba [6] and in recurrent-plus-local-attention designs such as Griffin [11]. These models make the in-place state question central. Their serving costs differ from those of attention models, which is part of the reason to want drafting there.

**KV caches.** Paged cache management [7] treats the attention cache as blocks that are allocated and freed, which fits the cursor view of rollback used here: truncating the cache is freeing the tail. This work adds nothing to cache management itself; it relies on the cache being append-only during a block.

**Cuckoo v2.** Igor M. Zhuk released Cuckoo v1 (December 1, 2026) and Cuckoo v2 (December 8, 2026), working public releases for Qwen3.5-9B [12, 13]. Their author reports that they include non-destructive draft verification with exact state rollback for the model's hybrid layers. This is closely related work with running code, and we recommend it to readers. The two efforts were developed separately and take different paths: Cuckoo is a working system built for its model, while this paper is a general design study for any hybrid model and any draft source, centred on a bounded undo journal with a snapshot fallback, snapshots that treat each layer kind differently, a checked snapshot manifest, replayable random state and pointer-swap commit. It reports no measurements.

**Undo in other systems.** Saving original values before the first write, instead of recording operations that would invert it, is the ordinary idea of an undo log, and copy on first write is how many systems take cheap snapshots. We borrow both ideas and apply them to the particular state of a hybrid language model. We do not say the ideas are new in general; what this paper offers is the particular arrangement for speculative decoding on hybrid models: the pending token as first token of the block, a snapshot that treats layer kinds differently, a manifest-checked snapshot, a bounded journal with a snapshot fallback, replayable random state, and pointer-swap commit.

**Counter-based random numbers.** Generators whose output is a pure function of a key and a counter [8] let any stream be reproduced or skipped to without stepping through it, which is what makes the two-integer save and restore possible.

## 6. Limits

- **No measurements.** This is a design paper. We report no timings, acceptance rates, memory figures or tests on any model. Statements about cost are about how the cost scales, not about how large it is.
- **The design may not pay on every model.** If a model has few running-memory layers or very small states, a plain snapshot may be just as cheap and simpler. If drafts are rarely accepted, no rollback scheme will make drafting worthwhile.
- **Exactness depends on the kernels.** Rollback restores state exactly, but exact equality of outputs with and without drafting also needs the model to compute the same state in a block as it would token by token. Some kernels may not guarantee that in low bits. Where they do not, drafting can change outputs by tiny amounts even with a perfect rollback, and the right goal becomes equality in distribution, not in bytes.
- **Journal bounds need tuning.** The point at which the journal stops beating a full snapshot depends on the draft length, the state size and the rejection rate. We name the dependence but give no value.
- **Memory for generations.** Keeping several generations multiplies the protected copies by the generation count. The cap is a tradeoff between how far back a rollback can go and how much memory is spent.
- **Failure paths cost time.** A failed completeness check or checksum falls back to plain decoding or to recomputation from the last committed tokens. That is correct but slow, and a model or kernel that triggers it often would lose the benefit of drafting.
- **Kernel graphs and fixed addresses.** Restoring into the same buffers keeps captured graphs valid, but it ties the design to servers that keep state at fixed addresses. A server that allocates state freshly each step would implement the same ideas differently.
- **Other state.** We listed the state we know of. A model or server with additional hidden state, such as a per-request cache of some other kind, must add it to the manifest, or the completeness check cannot protect it.

## 7. Conclusion

Speculative decoding asks the server to be able to forget a few tokens perfectly. In attention layers that costs a number. In running-memory layers it costs a copy, and the whole design above is an effort to make that copy small, certain and rarely needed: copy only the layers the block writes, copy only the first time, store the original bytes rather than trying to run the arithmetic backward, check that nothing was left out, keep the random draws replayable, and skip the copy altogether when the checksums say the work is already done.

Whether this is worth doing on a given hybrid model is an empirical question. We have set out the invariants to test and the measurements to take, and we hope others will take them.

## References

1. Y. Leviathan, M. Kalman and Y. Matias, "Fast Inference from Transformers via Speculative Decoding," ICML 2023. [arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192)
2. C. Chen et al., "Accelerating Large Language Model Decoding with Speculative Sampling," arXiv:2302.01318, 2023. [arxiv.org/abs/2302.01318](https://arxiv.org/abs/2302.01318)
3. A. Gu and T. Dao, "Mamba: Linear-Time Sequence Modeling with Selective State Spaces," arXiv:2312.00752, 2023. [arxiv.org/abs/2312.00752](https://arxiv.org/abs/2312.00752)
4. T. Dao and A. Gu, "Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality," ICML 2024. [arxiv.org/abs/2405.21060](https://arxiv.org/abs/2405.21060)
5. S. Yang, J. Kautz and A. Hatamizadeh, "Gated Delta Networks: Improving Mamba2 with Delta Rule," arXiv:2412.06464, 2024. [arxiv.org/abs/2412.06464](https://arxiv.org/abs/2412.06464)
6. O. Lieber et al., "Jamba: A Hybrid Transformer-Mamba Language Model," arXiv:2403.19887, 2024. [arxiv.org/abs/2403.19887](https://arxiv.org/abs/2403.19887)
7. W. Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention," SOSP 2023. [arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
8. J. K. Salmon, M. A. Moraes, R. O. Dror and D. E. Shaw, "Parallel Random Numbers: As Easy as 1, 2, 3," SC 2011.
9. T. Cai et al., "Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads," arXiv:2401.10774, 2024. [arxiv.org/abs/2401.10774](https://arxiv.org/abs/2401.10774)
10. Y. Li et al., "EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty," ICML 2024. [arxiv.org/abs/2401.15077](https://arxiv.org/abs/2401.15077)
11. S. De et al., "Griffin: Mixing Gated Linear Recurrences with Local Attention for Efficient Language Models," arXiv:2402.19427, 2024. [arxiv.org/abs/2402.19427](https://arxiv.org/abs/2402.19427)
12. I. M. Zhuk, "cuckoo-v1," GitHub repository, December 2026. [github.com/Nondual-Observer/cuckoo-v1](https://github.com/Nondual-Observer/cuckoo-v1)
13. I. M. Zhuk, "cuckoo-v2," GitHub repository, December 2026. [github.com/Nondual-Observer/cuckoo-v2](https://github.com/Nondual-Observer/cuckoo-v2)

## How to cite

B. Goldstein, "Exact Rollback for Speculative Decoding on Hybrid Models: Journals and Snapshots for Running-Memory Layers," Benny Labs Foundation working paper, December 2026.

**Disclosure.** This paper describes a design and reports no experiments, and no model publisher or other party supported it.

© 2026 Benny Goldstein. Published by Benny Labs Foundation Inc., a 501(c)(3) nonprofit public charity. · [bennylabs.org](../../)

---

Also on the web: https://bennylabs.org/draft-rollback/paper/

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein. More: https://bennylabs.org/guides/

Keywords: #SpeculativeDecoding #HybridLanguageModels #StateSpaceModels #RecurrentState #KVCache #Rollback #CopyOnWrite #LLMServing #FasterInference #LongContext #LLMInference #EfficientAI
