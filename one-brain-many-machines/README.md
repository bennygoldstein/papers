![A row of five small computers, each holding one glowing piece of a brain. The middle one is dark, and its neighbor holds a sketched spare copy of the missing piece, so the thread of light continues.](hero.jpg)

Working paper · Distributed LLM inference and fault tolerance

# One Brain, Many Machines: A Split LLM That Keeps Answering When Machines Are Lost

A 32-billion-weight model split across machines, tested on a real line between two data centers and with up to half of its layers lost. Low-bit spare copies of only the missing layers bring the test score back to that of the whole model

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 10 to 16, 2026 · Some methods are described only by their measured effect

## Abstract

A large language model split across ordinary machines has two weak points. The pieces talk too much, and losing one machine leaves a hole in the middle of the model. Our earlier [Brain Splitting paper](../brain-splitting/) dealt with the talk. This paper reports what came next, on the same model, Qwen2.5-32B-Instruct.

First, a real line. With half the model in a data center in Iowa and half in Missouri, the split model wrote about **14 tokens a second**, against 19 on one machine. With a 100 ms round trip it wrote 6 a second, 5.6 times faster than the remote mode of llama.cpp. Second, lost machines. With 7 of the model's 64 layers lost and skipped, the test score fell from 72.2 to **57.8**. Small trained stand-ins brought it back to between 62.2 and 72.2. A 3-bit spare copy of only the missing layers, made with no training, scored **73.3**, the same as the whole model. On 300 fresh questions, with a third of the layers running on 4-bit spare copies, the model scored **70.3 against 70.7** whole. The same model with every layer at 3 bits scored only 63.3. Third, for the pieces that matter most, an exact standby machine took over in the middle of an answer with no pause and no change in the text.

**Keywords:** distributed LLM inference, fault tolerance, LLM quantization, 4-bit quantization, 3-bit quantization, model compression, layer dropping, pipeline parallelism, edge inference, Qwen2.5-32B

## 1. Introduction

Qwen2.5-32B-Instruct [1] has 32 billion weights. At 16-bit precision they fill about 65 GB, more than most home computers hold. Cut into ten pieces, each is about 6.5 GB. Cut into a hundred, each is about 650 MB, small enough for a phone. The memory to run a strong model is already in homes, schools and offices. What has been missing is a good way for the pieces to work as one.

A split model has two weak points. It talks too much, because every new word must pass through every piece, and on an internet line each hand-off costs tens of milliseconds. And it breaks easily, because home machines are switched off, moved and unplugged, and each lost machine leaves a hole in the model.

The first weak point was the subject of the Brain Splitting paper. This paper adds three things that paper did not have: a timed test on a real line between two cities (Section 4), a study of what to put in the place of a lost machine (Sections 5 to 7), and a test of an exact standby that takes over in the middle of an answer (Section 8).

## 2. Setup

**Model and test.** All main results use Qwen2.5-32B-Instruct at its native 16-bit precision. It has 64 layers. The test has 90 questions: 30 grade-school math word problems (GSM8K [2]) and 60 multiple-choice questions at high-school and college level (MMLU [3]). Each is asked twice in different wording and counts only if both answers are right. Because 90 questions are noisy, the key results were confirmed on 300 fresh questions. Across runs the whole model scored 72.2 to 73.3 on the 90 questions and 70.7 on the 300.

**Losing machines.** To test lost machines we mark a set of layers as missing and compare four kinds of answer: the whole model, skipping the missing layers, a trained stand-in, and a low-bit spare copy. Two layouts are used. In a *scattered* loss, every eighth layer is missing (layers 8, 16, 24, 32, 40, 48 and 56, about a tenth of the model). In a *block* loss, seven layers in a row are missing (layers 28 to 34).

## 3. Where splitting stands

The Brain Splitting work makes the pieces of a split model talk far less. On a standard slow line (50 ms per message, 10 Mbit/s), network time per 1,000 words fell from 158.8 to 50.1 seconds on 2 machines, from 936 to 287 on 10, and from 10,884 to 4,092 on 100, with the same test passed every time. Those times are calculated from a count of every message. The methods, the step-by-step results and one negative result are in the [Brain Splitting paper](../brain-splitting/) and are not repeated here.

## 4. A real line between two data centers

![A hand-drawn map with two data-center buildings far apart, each holding half of a brain, joined by one long line with an envelope travelling each way.](fig1.jpg)

*Figure 1. The two-city test. Half the model sits in each data center, and each token needs one message each way.*

The splitting records are calculated. So we also ran the model on two real machines in two data centers, one in Iowa and one in Missouri, and timed it. This test used only a straight hand-off, with one message each way per token, and none of the other splitting methods.

![chart](chart1.png)

*Figure 2. Measured time for one token, computing included. The 50 and 100 ms bars are the real line with extra delay added. Median over three prompts.*

- On the real line the split model wrote about **14 tokens a second**, against 19 for the whole model on one machine.

- Held to 10 Mbit/s, it still wrote 11.

- With a 100 ms round trip, roughly an ocean crossing, it wrote 6 a second. That is **5.6 times faster** than the remote (RPC) mode of llama.cpp [4], a popular free tool, on the same line.

That comparison is not perfectly even. The tool ran the model in four parts and ours ran it in two, which helps us. The tool used a lighter 4-bit model that computes faster, which helps it. What decides the result is the number of trips: about 9 round trips per token for the tool, and 1 for ours.

The words came out right, too. All five two-city runs gave identical text. Two of the three answers matched the one-machine answer exactly. The third matched for 52 tokens and then took a different turn, most likely because the two sites had different graphics cards, which round numbers slightly differently.

## 5. What a lost machine costs

![A tall stack of thin glowing layers with a few layers missing, a beam of light dimming at the gaps, and a test paper with a low grade.](fig2.jpg)

*Figure 3. A lost machine takes its layers with it. Skipping the gap keeps the model running, but the score falls by about 15 points.*

The simplest thing to do when a machine is lost is to skip its layers and pass the signal straight to the next machine. With 7 scattered layers skipped, the score fell from 72.2 to **57.8**, a loss of 14.4 points. With the 7-layer block skipped, it fell to 56.7. Skipping is the floor that every repair has to beat.

One tempting shortcut did worse than skipping. Running the layer before each missing one a second time, in place of the missing layer, scored **38.9**. A neighbor layer is not a substitute for the layer that was lost.

## 6. Trained stand-ins

Our first repair was a stand-in: a small part, prepared in advance, that imitates what a layer does to the signal and runs in its place. A small stand-in is about 1.3 MB per layer, against roughly 1 GB for the layer itself. We tried several sizes and several ways of preparing them. Three findings stand out.

- **One stand-in for a whole block beats one per layer.** A single small stand-in for the 7-layer block scored 68.9, recovering 79% of the lost points. Seven separate small stand-ins for the scattered layers scored 62.2, recovering 31%. One stand-in makes one error. Seven add their errors up through the model.

- **Simple and well-fed beats clever.** For scattered loss, a plain full-size stand-in prepared on a large set of examples scored 67.8, better than every richer variant. A larger low-rank one, about 5 MB per layer, scored 72.2, level with the whole model. The same one scored only 60.0 on the block.

- **A better fit is not a better answer.** A short round of extra training against the whole model made the stand-ins imitate it more closely, and usually lowered the test score (to 60.0 for the small stand-ins and 52.2 for the full-size one). A stand-in should be chosen by right answers, not by how well it fits.

## 7. Low-bit spare copies

![A chain of five computers. Computer 3 is dark and unplugged. Computer 2 takes a rough copy of piece 3 from a drawer, runs it, and passes the result to computer 4.](fig3.jpg)

*Figure 4. A spare copy in action. Machine 3 is lost, so machine 2 runs its low-bit copy of piece 3 and the answer goes on.*

### 7.1 A 3-bit copy repairs the model with no training

The better repair needs no preparation at all. Each machine keeps a low-bit copy of the layers of the machine it backs up: the same weights, stored in 2, 3 or 4 bits instead of 16. A 3-bit copy is about a fifth of the size of the real layers, and a 4-bit copy about a quarter. When the machine drops out, its neighbor runs the copy in its place.

![chart](chart2.png)

*Figure 5. Test score with 7 scattered layers of 64 lost, by kind of repair. A 3-bit spare copy brings the score back into the range of the whole model.*

**Table 1. Test score (90 questions, both wordings right) with 7 of 64 layers missing. Whole model: 72.2 to 73.3.**

| Repair | Scattered loss (every eighth layer) | Block loss (7 layers in a row) |
|---|---|---|
| Skip the missing layers | 57.8 | 56.7 |
| Repeat the previous layer | 38.9 | — |
| Small stand-ins | 62.2 (one per layer) | 68.9 (one for the block) |
| Full-size stand-in | 67.8 | 65.6 |
| Larger low-rank stand-in | 72.2 | 60.0 |
| 2-bit spare copy | 70.0 | 61.1 |
| **3-bit spare copy** | **73.3** | **70.0** |
| 4-bit spare copy | 73.3 | — |

A 3-bit spare copy recovered all of the lost points for scattered loss and beat every trained stand-in for a block. Thin 2-bit copies hold up when the losses are scattered (70.0) but not for a block (61.1). With a finer 2-bit format the block score rose to 72.2.

### 7.2 Losing more of the model

**Table 2. Larger losses, all repaired by spare copies (90 questions). Whole model: 72.2 to 73.3.**

| Layers on spare copies | Layout | Copy | Score |
|---|---|---|---|
| 14 of 64 | Every fourth layer | 3-bit | 68.9 |
| 14 of 64 | Every fourth layer | 4-bit | 72.2 |
| 14 of 64 | 14 in a row | 3-bit | 68.9 |
| 14 of 64 | 14 in a row | 2-bit, finer format | 70.0 |
| 21 of 64 | Every third layer | 4-bit | 73.3 |
| 21 of 64 | Every third layer | 2-bit, finer format | 67.8 |
| 21 of 64 | 21 in a row | 4-bit | 70.0 |
| 32 of 64 | Every other layer | 4-bit | 71.1 |
| 64 of 64 (control) | Whole model at 3 bits | — | 63.3 |

The control is the key line. With every layer at 3 bits the model scored only 63.3. With full precision everywhere except where a part was missing, it scored up to 73.3. Spare copies are spares, not a replacement. It is the mix of mostly full layers and a few rough ones that holds up.

### 7.3 Confirmation on 300 fresh questions

We repeated the largest cases on 300 fresh questions, where the whole model scored 70.7.

- **A third of the layers on 4-bit copies: 70.3**, against 70.7 whole.

- **Half of the layers on 4-bit copies: 68.3.** That is 2.3 points lower, a gap that could still be chance.

- **A third of the layers on 2-bit copies: 64.7**, a real loss. The copies have to be good enough.

## 8. An exact standby for the pieces that matter most

![Two twin computers side by side. The first has stopped, with a dark screen, and hands a relay baton to the second, which glows and carries on. A stopwatch sits between them.](fig4.jpg)

*Figure 6. An exact standby. A second machine follows one piece step by step and takes over when the first one stops.*

Some pieces matter more than others. For those, a second machine can hold an exact copy and follow every step. In a smaller test on one graphics card, we cut a model of 7 billion weights into four parts and stopped one of them in the middle of an answer.

- The standby took over within the time of one normal token, and all three answers were the same as with no failure.

- Loading the lost part again from disk instead took between 4 and 11 seconds, and one of the three answers changed.

The price of an exact standby is a second full machine for that piece, so it suits the pieces that matter most. Spare copies cover the rest at a quarter of the memory.

## 9. Related work

Petals [5, 6] runs very large models over volunteer machines on the internet and reroutes to another server holding the same block when one leaves. Pipeline parallelism [7] is the base of the split used here. For lost machines, Bamboo [8] keeps a neighbor's layers as a redundant copy while a model is trained on machines that can be taken away, Oobleck [9] recovers large-model training from failures with pipeline templates, and DéjàVu [10] streams the attention cache so that serving can recover after a failure. Studies of layer removal show that many middle layers of a language model can be dropped with modest loss [11, 12]. Low-bit weight storage is well studied, for example GPTQ [13], and Matryoshka Quantization [14] and Any-Precision LLM [15] store one model that can be used at several bit widths. Our contribution is to measure, on one model and one test, what kind of spare is worth its memory while the model is answering, and to show that a low-bit spare of only the missing layers beats both trained stand-ins and a fully quantized model.

## 10. Limits

- **Simulated losses.** The spare copies were in place from the start of each answer. We have not yet switched a machine off in the middle of an answer with a spare copy stepping in. The mid-answer test so far used an exact standby on a 7B model.

- **Small tests.** Most loss results use 90 questions, where differences of one or two points are within noise. Only the one-third and one-half results were confirmed on 300 questions, and for the one-third case 300 questions cannot rule out a loss of up to about 3 points.

- **One model.** All loss results are for Qwen2.5-32B-Instruct. Other models may need thicker copies.

- **Extra memory.** A spare copy adds about a fifth (3-bit) to a quarter (4-bit) of the backed-up layers' size to each machine.

- **Two-city test.** It used two machines, three prompts and a straight hand-off only. The other splitting methods have not yet been timed on a real line.

- **Partial description.** How the stand-ins and the spare copies are prepared is given only in outline, so not every result can be reproduced yet.

## 11. Conclusion

A split model does not have to be fragile. On a real line between two data centers, a 32B model wrote 14 tokens a second. With a tenth of its layers lost it dropped about 15 points when the gap was skipped, and came all the way back with a 3-bit spare copy that needs no training. With a third of its layers on 4-bit copies it scored 70.3 against 70.7 on 300 questions, while the same model with every layer at 3 bits scored 63.3. And an exact standby took over in the middle of an answer with no pause. The two obstacles to running strong AI on machines people already own, too much talk and too easy to break, both look beatable.

> **About Benny Labs.** Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization, model compression, faster LLM inference and lower token cost. Benny Labs offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. Qwen Team, "Qwen2.5 Technical Report," arXiv:2412.15115, 2024. [arxiv.org/abs/2412.15115](https://arxiv.org/abs/2412.15115)
2. K. Cobbe et al., "Training Verifiers to Solve Math Word Problems," arXiv:2110.14168, 2021. [arxiv.org/abs/2110.14168](https://arxiv.org/abs/2110.14168)
3. D. Hendrycks et al., "Measuring Massive Multitask Language Understanding," ICLR 2021. [arxiv.org/abs/2009.03300](https://arxiv.org/abs/2009.03300)
4. llama.cpp, remote (RPC) mode, version 1.1.1-dev, tested December 2026. [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
5. A. Borzunov et al., "Petals: Collaborative Inference and Fine-tuning of Large Models," ACL 2023 (demo). [arxiv.org/abs/2209.01188](https://arxiv.org/abs/2209.01188)
6. A. Borzunov et al., "Distributed Inference and Fine-tuning of Large Language Models Over The Internet," NeurIPS 2023. [arxiv.org/abs/2312.08361](https://arxiv.org/abs/2312.08361)
7. Y. Huang et al., "GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism," NeurIPS 2019. [arxiv.org/abs/1811.06965](https://arxiv.org/abs/1811.06965)
8. J. Thorpe et al., "Bamboo: Making Preemptible Instances Resilient for Affordable Training of Large DNNs," NSDI 2023. [arxiv.org/abs/2204.12013](https://arxiv.org/abs/2204.12013)
9. I. Jang et al., "Oobleck: Resilient Distributed Training of Large Models Using Pipeline Templates," SOSP 2023. [arxiv.org/abs/2309.08125](https://arxiv.org/abs/2309.08125)
10. F. Strati et al., "DéjàVu: KV-cache Streaming for Fast, Fault-tolerant Generative LLM Serving," ICML 2024. [arxiv.org/abs/2403.01876](https://arxiv.org/abs/2403.01876)
11. X. Men et al., "ShortGPT: Layers in Large Language Models are More Redundant Than You Expect," arXiv:2403.03853, 2024. [arxiv.org/abs/2403.03853](https://arxiv.org/abs/2403.03853)
12. A. Gromov et al., "The Unreasonable Ineffectiveness of the Deeper Layers," arXiv:2403.17887, 2024. [arxiv.org/abs/2403.17887](https://arxiv.org/abs/2403.17887)
13. E. Frantar et al., "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers," ICLR 2023. [arxiv.org/abs/2210.17323](https://arxiv.org/abs/2210.17323)
14. P. Nair et al., "Matryoshka Quantization," arXiv:2502.06786, 2025. [arxiv.org/abs/2502.06786](https://arxiv.org/abs/2502.06786)
15. Y. Park et al., "Any-Precision LLM: Low-Cost Deployment of Multiple, Different-Sized LLMs," ICML 2024. [arxiv.org/abs/2402.10517](https://arxiv.org/abs/2402.10517)

## How to cite

B. Goldstein, "One Brain, Many Machines: A Split LLM That Keeps Answering When Machines Are Lost," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. Some preparation steps are given only in outline, as stated in Section 10.

---

PDF: [one-brain-many-machines.pdf](one-brain-many-machines.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

Keywords: #DistributedLLMInference #FaultTolerance #LLMQuantization #ModelCompression #LayerDropping #PipelineParallelism #EdgeInference #FaultTolerantAI #FasterInference #Qwen #EfficientAI #LargeLanguageModels
