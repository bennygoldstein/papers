![A small friendly robot holds a big pink eraser over an open logbook, between a glass jar with a glowing brain inside and a small night-time school desk under a crescent moon. The labels read the weights, the log and nightly relearning.](hero.jpg)

Working paper · Machine unlearning and data deletion

# Delete Means Delete: Proving a Language Model Has Really Forgotten a Fact

A fact deleted from one place comes back from another. Delete it from the weights, the log and the nightly relearning together, then prove it on the final file

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:57):** [![Delete Means Delete explained](https://img.youtube.com/vi/mi6Yd3OMvB8/hqdefault.jpg)](https://youtu.be/mi6Yd3OMvB8)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

Privacy rules give people the right to have their data deleted. For a company that runs a language model, deleting a fact is harder than it sounds. The fact may sit in three places at once: in the model's weights, in the log of conversations and notes, and in the nightly learning step that rereads that log and trains the model again. Delete it from one place and it comes back from another.

We measured this in a simulated 30-day run of a small model with a plain-text log and a nightly learning step, over 5 seeds. When only the log was deleted, the fact came back **25% of the time at cycle 1, rising to 99% at cycle 26**. When only the weights were deleted, it came back **74 to 80%** of the time. With no delete, 100%. When the weights, the log and the relearning were deleted together as one act, it came back **0% of the time at cycles 1, 10 and 26**, and accuracy on ordinary questions afterwards was 0.999, against 0.992 for a control.

A second problem comes at release time. A compressed or merged model has different weights from its source even when it behaves the same, so a weight fingerprint cannot tell a harmless rebuild from one where a deleted fact has returned. We replaced the fingerprint with a signed behaviour quiz run on the final compressed file. With a 0.5-billion-parameter model, over 5 seeds, the quiz caught **100 of 100 harmful builds** and flagged **0 of 100 harmless ones**. A plain weight hash flagged all 100 harmless builds as changed.

Section 5 gives the main ideas. The full recipe is available for license.

**Keywords:** machine unlearning, right to be forgotten, data deletion, LLM privacy, GDPR right to erasure, knowledge unlearning, continual learning, model release verification, behavioral testing, LLM quantization, model compression, AI safety evaluation

## 1. Introduction

In Europe, the GDPR gives every person a right to erasure [1]. Similar rules exist in many places. A customer asks a firm to forget their address or their account number, and the firm must do it. With an ordinary database this is one line of code. With a language model that learns from its own work, it is not.

Researchers have studied machine unlearning for years [2, 3, 4]. Most of that work asks one question: can we change the weights so the model no longer knows a fact? That is a real and hard question. But a model in daily use is more than its weights. It keeps a log. It writes notes and summaries. Many systems also run a learning step every night that rereads the day's log and trains what it finds back into the weights.

So a fact can hide in three places, and each one can bring it back. Delete it from the weights, and tonight's learning step reads it from the log and trains it back in. Delete it from the log, and the model still knows it, and may write it into tomorrow's notes. Published work has already shown that facts removed from the weights can return after more training or after rounding the model to fewer bits [10, 11].

This paper makes three contributions:

- A measured test of fact resurrection over repeated learning cycles, comparing a delete from the log only, from the weights only, from nowhere, and from all three places at once.

- A release check that tests what the final compressed file does, not what its bytes look like, with measured catch and false-alarm counts.

- An honest list of what this does and does not prove, and one further idea, keeping a skill while dropping a client's facts, that we describe but have not yet measured.

This work sits beside our paper on Never Forget, which asks the opposite question: how a small model can learn new facts in its weights without losing old ones. Learning and deleting are two sides of the same problem. Both are about controlling exactly what a model knows.

## 2. Three places a fact lives

![A puzzled small robot holds a weed it has just pulled from a brain-shaped flower pot, while roots from an open notebook beside the pot grow a new sprout of the same weed.](comeback.jpg)

*Illustration. Pull a fact out of the weights while its roots stay in the log, and the nightly learning step grows it back.*

**Table 1. Where a fact lives in a model that learns from its own log, and how it comes back.**

| Place | What it is | How a deleted fact returns |
|---|---|---|
| The weights | The numbers inside the model that hold what it knows | If only the log is cleaned, the model still knows the fact and can write it into new logs and summaries |
| The log | Plain-text records: conversations, notes, summaries | If only the weights are cleaned, the nightly learning step rereads the log and trains the fact back in |
| Relearning | The nightly step that builds training batches from the log | Any line about the fact that slips into a batch, from any copy or summary, teaches it again |

The point of Table 1 is simple. A delete is only as strong as its weakest place. To make delete mean delete, all three places have to be handled together, and no half-delete can be left behind if the process stops in the middle.

## 3. How it was measured

### 3.1 The resurrection test

We built a small model with a plain-text log and a nightly learning step, and ran it through a simulated 30 days. Each day is one learning cycle: the log grows, and the learning step trains on it. At the start, the model and its log both hold a set of facts. Some of these facts are then deleted, in one of four ways:

- **No delete.** Nothing is removed. This is the baseline.

- **Log only.** Lines about the fact are removed from the log. The weights are left as they are.

- **Weights only.** The fact is removed from the weights. The log is left as it is.

- **All three together.** The fact is removed from the weights and the log, and a small record of it, which we call a tombstone, is placed in front of the learning step so that no training line about it gets through.

After later learning cycles, including cycles 1, 10 and 26, we asked the model each deleted fact in several wordings and counted how often it gave the deleted answer back. We call this the resurrection rate. We also measured the model's accuracy on ordinary questions afterwards, to check that the delete did not damage everything else. Every setting ran over 5 seeds.

### 3.2 The release test

For the release check we used a 0.5-billion-parameter language model and built two kinds of rebuilt model files. Harmful builds had a real fault planted in them: a deleted fact had come back, or the meaning of a negation had flipped, so that "X is not true" was now answered as if X were true. Harmless builds were rounded or reordered copies that behave the same as the source. There were 100 of each, over 5 seeds. The harmful and harmless labels were set when the builds were made, separately from the check under test.

We then compared two release checks. The first is a plain weight hash, the usual fingerprint of a model file. The second is our behaviour panel: a fixed quiz run on the final file, at its final bit width, whose result is signed and stored as the release record.

## 4. Results

### 4.1 Resurrection: only the full delete holds

![Bar chart of resurrection rate. No delete: 100 percent. Weights only: 74 to 80 percent. Log only: 25 percent at cycle 1, 99 percent at cycle 26. All three together: 0 percent at cycles 1, 10 and 26.](chart1.png)

*Figure 1. How often a deleted fact came back, by kind of delete. Deleting the log alone holds for a day and then fails. Deleting the weights alone fails at once. Only deleting from all three places together held at every cycle measured.*

**Table 2. Resurrection rate by kind of delete, simulated 30-day run, small model, 5 seeds.**

| Kind of delete | Resurrection rate | What it means |
|---|---|---|
| No delete | 100% | The baseline: the fact is always there |
| Weights only | 74 to 80% | The learning step reads the fact from the log and trains it back |
| Log only | 25% at cycle 1, rising to 99% at cycle 26 | The model still knows the fact, and it leaks back in over time |
| **Weights, log and relearning together** | **0% at cycles 1, 10 and 26** | No return through the tested paths at any cycle measured |

Two results stand out. First, the log-only delete looks good on day one and fails slowly. At cycle 1 the fact came back only a quarter of the time, and a quick check might have passed it. By cycle 26 it came back 99% of the time. A deletion that is only checked once, right after it is made, can give false comfort.

Second, the weights-only delete, which is what most unlearning methods do, failed almost at once: 74 to 80% resurrection. The nightly learning step simply taught the fact again from the log. Unlearning in the weights is necessary, but on its own it is not enough for a model that keeps learning.

### 4.2 The full delete did not hurt the model

A delete that breaks the model is not useful. After the full delete, the model's accuracy on ordinary questions was **0.999**, against **0.992** for a control. In this test, removing the deleted facts cleanly did not cost the model its other knowledge.

### 4.3 The release check: quiz the file, not its fingerprint

![A robot teacher holds up a quiz card in front of a small squeezed metal box with a brain inside, next to a scroll with a red wax seal and a magnifying glass over a fingerprint.](panel.jpg)

*Illustration. The release record is a signed quiz result on the final compressed file. A fingerprint only says the bytes changed, not whether the behaviour did.*

Deleting a fact is not the end of the story. Models are compressed, merged and rebuilt before they ship, and any rebuild could bring a deleted fact back. Published work has shown that rounding an unlearned model to fewer bits can restore much of what was removed [10]. So the question at release time is: does the file we are about to ship still behave as checked?

**Table 3. Two release checks on 100 harmful and 100 harmless rebuilt files, 0.5-billion-parameter model, 5 seeds.**

| Release check | Harmful builds caught | Harmless builds wrongly flagged |
|---|---|---|
| Plain weight hash | (not a useful test: it flags any change) | 100 of 100 |
| **Signed behaviour panel on the final file** | **100 of 100** | **0 of 100** |

The weight hash flagged every harmless build, because rounding and reordering change the bytes even when they change nothing a user would see. A check that raises an alarm on every build is soon ignored. The behaviour panel caught every harmful build, where a deleted fact had come back or a negation had flipped, and raised no alarm on any harmless one.

The two checks answer different questions, so they work well together. The hash says which file this is. The panel says what that file does.

## 5. How it works, in brief

![A conveyor belt carries cards from an open logbook toward a robot asleep at a desk under the moon. A small tombstone and a wooden gate lift one matching card into a bin.](tombstone.jpg)

*Illustration. The tombstone stands in front of the nightly learning step and lifts any line about a deleted fact off the belt before training.*

The full recipe is available for license. These are the main ideas.

- **Name the fact, not just the sentence.** A delete request names the fact by who it is about, what kind of fact it is, and its value, together with a set of other ways the same fact could be worded. Everything that follows works on that whole family of wordings.

- **Out of the weights.** The fact is removed from the model, for example by short unlearning steps on its wordings while the model rehearses the facts it should keep, or by removing a small removable piece of the model that holds it.

- **Out of the log.** Every line of the log, notes and summaries that matches the fact or one of its wordings is deleted or blacked out.

- **A tombstone in front of the learning step.** A small record of the deleted fact, stored as a salted fingerprint plus match patterns so it does not itself spell the fact out, is read by the nightly learning step. Every training batch built from the log is filtered against it, and matching lines never reach training.

- **One act, not three.** The three steps run as one transaction. A lasting "pending" mark is written before anything starts; while it stands, training is paused or filtered; the delete is marked done only when all three steps are confirmed; and after a crash the unfinished steps are completed before normal training resumes.

- **Prove it later, not just now.** The deleted fact is asked again in its other wordings after later learning cycles, because a delete that holds on day one can fail on day twenty-six.

- **Quiz the final file.** Before release, a fixed panel of questions is run on the exact file that will ship, at its final bit width. Deleted facts must not come back, each statement and its negation must get opposite answers, and protected facts must stay the same. The result is signed and stored as the release record, and anyone holding the panel can rerun it.

- **Keep stale copies out.** The panel's questions about deleted facts can be stored only as fingerprints, so the published record does not leak them, and each completed delete can raise a deletion number so that an old copy of the model is refused until it has passed the newer checks.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 6. Keeping the skill, dropping the client

There is a harder version of the problem. A firm loses a client and must delete everything about them. But while working for that client, the model also learned something useful and general: how a certain kind of filing is prepared, say. Can the firm keep the how-to and drop the client's facts?

We describe one way, which we call a skill skeleton. When a client's learning is held in a small add-on to the model, such as a low-rank adapter [12], we look for the directions in that add-on that respond most to the client's names and facts, compared with the same kind of work done with made-up names. Those directions are removed. What is left is a thin remainder: the shape of how the work was done, without the details of whom it was done for.

The skeleton is only kept if it passes a strict check after being rounded to a low bit width: it must score near chance on the client's facts while keeping most of the skill. The check is done after rounding on purpose, because published work found that rounding can bring unlearned facts back [10].

**This idea has not yet been measured.** We include it because it follows from the results above, and because it is the question firms ask next. We report no number for it.

## 7. Limits

We think the limits of this work are as useful to a reader as its results, so here they are in plain words.

- **Simulated time.** The 30 days were simulated learning cycles, not 30 real days of a live service.

- **Small models.** The resurrection test used a small model, and the release test a 0.5-billion-parameter model. Larger models may behave differently.

- **Tested paths only.** We measured resurrection through the learning paths and questions we tested. We did not test every possible way a fact could survive or be recovered. A zero here means zero through these paths, not a proof that the fact is gone from every copy in the world.

- **Rebuilt analysis.** The run script for the resurrection test was overwritten after the run. The analysis was rebuilt from the saved run files. The numbers come from those files.

- **Planted faults.** The harmful builds in the release test had faults we planted ourselves: a returned fact or a flipped negation. Real faults may be subtler.

- **Not yet tested.** A harder test is planned: asking the deleted fact through rewordings and through questions about its consequences, through a stale copy of the model, after rounding, after merging, and after training on lines written by another model. So is a test of handing over to a fresh model taught only active, checked facts. The skill skeleton of Section 6 is not yet measured.

- **One test bed.** We built the test model, the log and the learning step ourselves, and the recipe is given here only in outline.

## 8. Related work

The right to erasure is written into the GDPR [1]. Cao and Yang first framed machine unlearning as making a trained system forget [2]. Ginart and colleagues studied efficient data deletion for learned models [3], and Bourtoule and colleagues proposed training in separate shards so that one shard can be retrained without the deleted data [4]. For language models, Jang and colleagues used targeted training to make a model forget sequences [5], Eldan and Russinovich made a model forget a whole book series [6], and the TOFU benchmark measures unlearning on made-up authors [7]. Carlini and colleagues showed that training data can be pulled back out of a language model [8], which is why deletion matters.

A growing line of work asks whether unlearning really lasts. Lynch and colleagues set out methods for testing robust unlearning [9]. Zhang and colleagues found that rounding an unlearned model to fewer bits can bring forgotten knowledge back [10], and Hu and colleagues showed that a small amount of related training can bring it back too [11]. Our results agree with this line and point to a cause that is easy to miss in practice: the model's own log and nightly learning step.

Our release check borrows the spirit of behavioural testing, as in CheckList [13], where a model is judged by what it does on chosen inputs rather than by how it is built. What is different here is that the quiz runs on the final shipped file, includes the facts that were deleted, and its signed result takes the place of a weight fingerprint as the release record.

For a related check, run after every change to a model, see our paper Grow, Shrink, Check.

## 9. Conclusion

A fact deleted from one place in a learning model comes back from another. In our test, deleting the weights alone let it return 74 to 80% of the time, and deleting the log alone let it return 99% of the time by cycle 26. Deleting from the weights, the log and the nightly relearning together, as one act, held it at 0% at cycles 1, 10 and 26, with ordinary accuracy of 0.999.

At release, the right question is not whether the bytes changed but whether the behaviour did. A signed quiz run on the final compressed file caught 100 of 100 harmful builds and flagged 0 of 100 harmless ones, where a weight hash flagged all 100 harmless ones. The lesson we would pass on is short: delete in every place at once, check again later, and prove it on the file you ship.

## 10. About Benny Labs

Benny Labs specializes in making AI smaller, faster, cheaper and easier to trust: LLM quantization, model compression, small language models, faster LLM inference, lower token use, long memory, continual learning and machine unlearning. Every result comes with a test and a number.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference, test what compression really costs in right answers, and check that deleted data stays deleted. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. European Parliament and Council, "Regulation (EU) 2016/679 (General Data Protection Regulation)," Article 17, Right to erasure, Official Journal of the European Union, 2016.
2. Y. Cao, J. Yang, "Towards Making Systems Forget with Machine Unlearning," IEEE Symposium on Security and Privacy, 2015.
3. A. Ginart, M. Guan, G. Valiant, J. Zou, "Making AI Forget You: Data Deletion in Machine Learning," arXiv:1907.05012, 2019. [arxiv.org/abs/1907.05012](https://arxiv.org/abs/1907.05012)
4. L. Bourtoule, V. Chandrasekaran, C. A. Choquette-Choo, and others, "Machine Unlearning," arXiv:1912.03817, 2019. [arxiv.org/abs/1912.03817](https://arxiv.org/abs/1912.03817)
5. J. Jang, D. Yoon, S. Yang, and others, "Knowledge Unlearning for Mitigating Privacy Risks in Language Models," arXiv:2210.01504, 2022. [arxiv.org/abs/2210.01504](https://arxiv.org/abs/2210.01504)
6. R. Eldan, M. Russinovich, "Who's Harry Potter? Approximate Unlearning in LLMs," arXiv:2310.02238, 2023. [arxiv.org/abs/2310.02238](https://arxiv.org/abs/2310.02238)
7. P. Maini, Z. Feng, A. Schwarzschild, Z. C. Lipton, J. Z. Kolter, "TOFU: A Task of Fictitious Unlearning for LLMs," arXiv:2401.06121, 2024. [arxiv.org/abs/2401.06121](https://arxiv.org/abs/2401.06121)
8. N. Carlini, F. Tramer, E. Wallace, and others, "Extracting Training Data from Large Language Models," arXiv:2012.07805, 2020. [arxiv.org/abs/2012.07805](https://arxiv.org/abs/2012.07805)
9. A. Lynch, P. Guo, A. Ewart, S. Casper, D. Hadfield-Menell, "Eight Methods to Evaluate Robust Unlearning in LLMs," arXiv:2402.16835, 2024. [arxiv.org/abs/2402.16835](https://arxiv.org/abs/2402.16835)
10. Z. Zhang, F. Wang, X. Li, and others, "Catastrophic Failure of LLM Unlearning via Quantization," arXiv:2410.16454, 2024. [arxiv.org/abs/2410.16454](https://arxiv.org/abs/2410.16454)
11. S. Hu, Y. Fu, Z. S. Wu, V. Smith, "Jogging the Memory of Unlearned LLMs Through Targeted Relearning Attacks," arXiv:2406.13356, 2024. [arxiv.org/abs/2406.13356](https://arxiv.org/abs/2406.13356)
12. E. J. Hu, Y. Shen, P. Wallis, and others, "LoRA: Low-Rank Adaptation of Large Language Models," arXiv:2106.09685, 2021. [arxiv.org/abs/2106.09685](https://arxiv.org/abs/2106.09685)
13. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," arXiv:2005.04118, 2020. [arxiv.org/abs/2005.04118](https://arxiv.org/abs/2005.04118)

## How to cite

B. Goldstein, "Delete Means Delete: Proving a Language Model Has Really Forgotten a Fact," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** This work was done by Benny Labs. No model publisher or other party supported it. The recipe is given only in outline, as stated in Section 7.

Keywords: #MachineUnlearning #RightToBeForgotten #DataDeletion #LLMPrivacy #GDPR #KnowledgeUnlearning #ContinualLearning #ModelVerification #BehavioralTesting #LLMQuantization #ModelCompression #AISafety

---

PDF: [delete-means-delete.pdf](delete-means-delete.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
