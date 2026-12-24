![A small friendly robot sits at a desk with a long lease document and points at one highlighted clause, while a small brass adding machine beside it does the sums.](hero.jpg)

Working paper · Legal AI and contract analysis

# The Model Points, the Code Calculates: Reading Lease Amendments Without Made-Up Answers

A small language model says only which lease items an amendment touches and whether a term is really missing; plain code does the numbers, the dates and the parking of doubtful papers

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · All tests ran on synthetic test leases · The main ideas are given in brief; the full recipe is available for license

**Video (2:05):** [![The Model Points, the Code Calculates explained](https://img.youtube.com/vi/2qFGiTpAv9Q/hqdefault.jpg)](https://youtu.be/2qFGiTpAv9Q)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

## Abstract

Legal AI that invents numbers is a known problem. A lease is rarely one document: it is a base lease followed by amendments, some signed and some only proposed. When a signed amendment changes the rent, the late fee and the deposit cap may have to change with it, while the due dates and the notice deadline must stay as they were. This paper measures what happens when a small language model is asked to do that work alone, and what happens when the work is split: **the model points, the code calculates**.

Asked alone, a model of 1.5 billion parameters found **60.3%** of the derived items an amendment affects and wrongly changed **29.7%** of the items it did not affect. A 0.5-billion model found 23.9% and wrongly changed 33.2%. When the model answered only yes or no for each item and a rule layer computed every number and date, **100% of affected items were found and 0% of unaffected items were changed**.

The same split works for "not in the file". A checklist that first finds the exhibit a clause points to, and checks that it is really in the file, scored 97.5% on pairs of absent and undecidable terms while reading 33% of each file. Keyword search and a 1.5-billion model that reread everything both scored 50.0%. A rule layer over a small clause reader parked every unsigned draft and every clause with a missing exhibit, and 97.4% of direct conflicts, with 3.6% false parks.

All leases are synthetic test leases built for these experiments. Every number was measured by Benny Labs. Section 5 gives the main ideas. The full recipe is available for license.

**Keywords:** legal AI, contract analysis, lease abstraction, AI hallucination, neuro-symbolic AI, small language models, knowledge editing, ripple effects of edits, document AI, trustworthy AI, contract law, AI efficiency benchmarks

## 1. Introduction

Ask a language model for the rent in a lease and it will almost always give you a number. That is the problem. It may give the rent from a proposal nobody signed, the rent from before the last amendment, or a number that appears nowhere in the file. Studies of legal AI tools have found this kind of made-up answer again and again [1, 2]. In contract work, a confident wrong number is worse than no number, because people act on it.

This work comes from a lab with contract-law expertise, and it starts from how lawyers actually read a lease. A lawyer does not read the latest sentence and trust it. For each term, the lawyer asks three questions: which papers speak to this term, which of them are signed, and which signed one is the latest? Then, when one term changes, the lawyer works out by rule what else must change. A late fee set as a share of the rent moves with the rent. A notice deadline counted back from the end date moves with the end date. Nothing else moves.

Language models are good at the first kind of work: reading a sentence and saying what it is about. They are poor at the second kind: keeping a ledger and doing arithmetic on dates and money without slipping. So we split the job. The model points. The code calculates.

This paper makes four contributions:

- A measurement of how badly a small model handles the ripple of a lease amendment on its own, clause by clause, and how a rule layer removes the errors (Section 3.1).

- A test of "model recalls the fact, code computes the consequences" for corrections stored in the model's weights (Section 3.2).

- A way to say "not in the file" that can be trusted, because it first proves the referred exhibit is present (Section 3.3).

- A parking area for doubtful clauses, with measured catch rates and false parks (Section 3.4).

## 2. The test leases

All leases in this paper are **synthetic test leases**, written by a program for these experiments. They read like real commercial and residential leases, with a base document followed by amendments, but no real tenant, landlord or property is involved. Synthetic leases let us know the right answer to every question in advance, which is what a fair test needs.

Each lease is held as a set of fields: the rent, the due day, the end date, the notice period, the late fee, the deposit and others. From these fields come **derived items**, the things a property manager actually uses: the late fee in dollars, every due date, the notice deadline, the deposit cap and the letters that must go out. When a signed amendment changes one clause, some derived items must change and the rest must not.

The models are small open language models of 0.5 billion and 1.5 billion parameters. Each experiment was repeated over several random seeds, and we report the average. In the full system, every answer falls into one of four kinds: a value with the sentence that supports it; not in the document; two papers disagree; or could not read.

![A wooden ladder whose rungs are sheets of paper: a thick base lease at the bottom, sealed amendment sheets above it, and one unsigned sheet held away from the ladder.](ladder.jpg)

*Illustration. Each field of a lease is a ladder. The base lease is the bottom rung and each amendment adds one. Only signed rungs count, and the latest signed rung governs.*

## 3. Results

### 3.1 When one clause changes, what else must change?

The first experiment used 60 leases with 9 derived items per lease, over 10 seeds. A signed amendment changed one clause, and the model was asked to update the derived items.

On its own, the 1.5-billion model found **60.3%** of the items the amendment affected, and it wrongly changed **29.7%** of the items it did not affect. Table 1 shows the errors by clause. It found most rent and late-fee consequences, but it found none of the items that hang on the notice period, and on the due day it changed more wrong items than it found right ones. The 0.5-billion model was worse: it found 23.9% and wrongly changed 33.2%.

**Table 1. A 1.5-billion model updating derived items alone, by the clause that changed (60 leases, 9 derived items each, 10 seeds).**

| Clause that changed | Affected items found | Unaffected items wrongly changed |
|---|---|---|
| Rent | 94% | 33% |
| Due day | 39% | 41% |
| End date | 50% | 15% |
| Notice period | 0% | 22% |
| Late fee | 83% | 35% |
| Deposit | 76% | 35% |
| **All items, 1.5-billion model alone** | **60.3%** | **29.7%** |
| All items, 0.5-billion model alone | 23.9% | 33.2% |
| **Model says yes or no per item, rule layer computes** | **100%** | **0%** |

Then we split the job. The model was asked only one small question per item: is this item affected, yes or no? A rule layer, written as ordinary code, kept a map from each clause to the items that depend on it and recomputed the numbers and dates by fixed formulas. With that split, **100% of affected items were found and 0% of unaffected items were changed**.

![Bar chart: share of affected items found and unaffected items wrongly changed, by clause, for a 1.5-billion model alone, a 0.5-billion model alone, and the split where the model points and code computes (100% found, 0% wrongly changed).](chart1.png)

*Figure 1. Updating derived lease items after a signed amendment. Blue: share of affected items found (higher is better). Amber: share of unaffected items wrongly changed (lower is better). The bottom row is the split: the model says yes or no per item and a rule layer computes.*

### 3.2 The model recalls the fact, the code computes the consequences

The same idea helps when a correction is stored inside the model's own weights rather than read from a document. Suppose the rent is corrected. Plain fine-tuning teaches the new rent, but the model must then also work out the new late fee from memory, and it almost never does. On these dependent questions, plain fine-tuning scored 0.010 on the 0.5-billion model and 0.005 on the 1.5-billion model.

In our version the model is taught, and asked to recall, only the base fact. Fixed rule code, kept apart from the facts, computes everything that follows from it. Dependent answers rose to **0.587** on the 0.5-billion model, passing in all 6 of 6 seeds, and **0.654** on the 1.5-billion model over 3 seeds: a gain of 58 points against a pass line of 30.

**Table 2. Dependent answers after a correction (share right).**

| Method | 0.5-billion model | 1.5-billion model |
|---|---|---|
| Plain fine-tuning on the corrected fact | 0.010 | 0.005 |
| Training on the fact plus its consequences | 0.526 | 0.552 |
| **Model recalls the fact, rule code computes** | **0.587** | **0.654** |

Training on the fact plus its consequences is the stronger baseline, and the rule split still won by 6 and 10 points. Direct answers, the corrected fact itself, scored 0.666, equal to plain fine-tuning and 27 points above training on facts plus consequences. Right after the correction the split scored 1.000, against 0.990.

The split is not proof against everything. After a weight merge and 4-bit rounding it fell to about 0.41, though training on facts plus consequences fell further, to about 0.20. The reason is plain: the rules were still right, but the model's recall of the base fact itself had weakened. A ledger table kept outside the weights, with the same rules, scored 1.000, as it must by construction.

### 3.3 "Not in the file" that you can trust

![A small robot with a checklist opens a filing cabinet drawer and looks in with a magnifying glass; a second drawer beside it is empty.](exhibit.jpg)

*Illustration. Before saying a term is absent, find the exhibit the clause points to and check that it is really in the file.*

A reader that says "there is no renewal option" is only safe if the file is complete. Often a clause says the term is "set out in Exhibit C", and Exhibit C is missing from the file. Then the honest answer is not "absent" but "cannot determine".

We built 50 pairs of questions over 10 seeds. In each pair, one term is truly absent and the other cannot be determined because the exhibit it points to is missing. A reader gets a pair right only if it tells the two apart.

**Table 3. Telling "absent" from "cannot determine" (50 pairs, 10 seeds).**

| Reader | Pair accuracy | Accuracy over all items |
|---|---|---|
| **Checklist: find the exhibit, check it is in the file, read only that part** | **97.5%** | **96.7%** |
| 1.5-billion model rereading everything | 50.0% | 67.6% |
| Keyword search | 50.0% | 55.9% |

The checklist read only **33% of each file**, yet it was right on 97.5% of pairs. Keyword search was fooled by any exception clause: it wrongly said "present" on 100% of files that held an unrelated exception. The model that reread everything was no better than a coin on the pairs. Reading more did not help; checking the right thing did.

### 3.4 Parking doubtful clauses

![A small robot clerk beside a waiting shelf with three cubbyholes: one holds an unsigned sheet, one two crossed sheets, one a sheet with an empty paperclip.](parking.jpg)

*Illustration. Doubtful clauses wait on a shelf instead of changing the lease. Each one is released when it is signed, when the conflict is settled or when the exhibit arrives.*

Some clauses should not change the lease at all yet: an unsigned draft, a clause that conflicts with another clause of the same field and the same effective date, and a clause whose exhibit is missing. We call the place where they wait the **suspense account**, a term any bookkeeper knows. A parked clause changes nothing until it is signed, until the conflict is settled, or until the exhibit is supplied.

Over 60 leases and 10 seeds, a 1.5-billion clause reader with a rule layer on top caught the doubtful clauses as Table 4 shows. Its false parks, clean signed clauses wrongly held back, were 3.6%, inside the limit of 5%.

**Table 4. Parking doubtful clauses (60 leases, 10 seeds; counts in brackets).**

| Kind of clause | 1.5-billion reader with rule layer | Pattern rules alone |
|---|---|---|
| Unsigned drafts parked (250) | 100% | 100% |
| Direct conflicts parked (456) | 97.4% | 100% |
| Missing-exhibit clauses parked (217) | 100% | 100% |
| Clean signed clauses wrongly parked (3,247) | 3.6% | 0.0% |

We say this plainly: on these texts, **pattern rules alone did better than the model**, with 100% on all three kinds and no false parks. Our synthetic leases use regular wording, and regular wording is exactly where patterns shine. Real leases are messier, which is why the model stays in the loop, but this test does not prove that it is needed. A smaller 0.5-billion reader was not usable here: it wrongly parked 64.4% of clean clauses.

## 4. Three readers as an alarm

A correction can live in more than one place: in the documents, in the model's weights, or in both. We asked the same questions about an amendment to three readers: a 1.5-billion document reader given the documents; a fine-tuned 0.5-billion model alone; and the same fine-tuned model given the documents. The test used 30 leases, 10 questions each, over 5 seeds.

On day one the three disagreed on 36% to 71% of questions: on 96% of consequence questions against 40% of direct ones. After a stress fine-tune, disagreement rose to as much as 87%.

**Table 5. Accuracy of the three readers (30 leases, 10 questions each, 5 seeds).**

| Measure | Document reader | Trained model alone | Trained model with documents |
|---|---|---|---|
| Accuracy, day one | 62% | 30% | 32% |
| Accuracy, after stress | 62% | 13% | 15% |
| Accuracy on consequence questions | 24% | 4% | 5% |
| Stale answers | 1% | 22% | 18% |

The lesson is that disagreement is a useful alarm. On up to 49% of questions the readers disagreed while one of them was right. Where they disagree, the correction has not spread, and the document reader's answer should override the stale one. Note how low every reader scored on consequence questions; that is the gap Sections 3.1 and 3.2 close with rule code. Our Never Forget paper looks at the related problem of keeping new facts in a model's weights without losing old ones.

## 5. How it works, in brief

The full recipe is available for license. These are the main ideas.

- **A ladder per field.** Each field of the lease holds every version of itself in order, from the base lease up through each amendment, with its supporting sentence, its effective date and whether it was signed. The small model reads each sentence and labels it: in force, option, proposal, replaced or unsigned.

- **Code picks the governing term.** Plain code, not the model, picks the answer for each field: signed, latest effective date, same field. If two signed papers disagree and no rule settles it, the answer is "two papers disagree" instead of a guess.

- **A map of what depends on what.** A rule layer keeps a map from each clause to the items that hang on it: rent to late fee and deposit cap, due day to every due date, end date to the notice deadline. When a signed change arrives, the model is asked only yes or no per item, and the items the map links to the clause are recomputed whatever the model says.

- **A shelf of rules.** Formulas such as "late fee as a share of rent" live as fixed code on a shelf apart from the facts. A correction changes the inputs to the shelf, never the shelf, so consequences are computed instead of memorized again.

- **Proof before "absent".** When a clause points to an exhibit, a checklist finds that exhibit by its heading, checks that it is in the file and reads only that part. "Absent" is said only when the source is present and complete and the search found nothing; otherwise the answer says what is missing.

- **A suspense account.** Unsigned drafts, direct conflicts and clauses with missing exhibits are parked without touching the lease, and are released when the gap is closed.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 6. Related work

Made-up answers in legal AI are well documented. Dahl and others [1] profiled legal hallucinations across large models, and Magesh and others [2] found them even in commercial legal research tools. Datasets such as CUAD [3] and ContractNLI [4] test clause finding and contract reasoning, and they show that a model labelling clauses is a useful building block. Contract abstraction tools that read a base lease and its amendments in order are common in practice. What we add is that the governing term is chosen by code from signed, dated entries, and that the model never computes a number.

The ripple of a change is a known problem in knowledge editing. RippleEdits [5] and MQuAKE [6] showed that a model edited on one fact often fails on the facts that follow from it; our Section 3.1 and 3.2 numbers are the same effect in lease form. Letting a model hand the arithmetic to a program is also not new: PAL [7] and Program of Thoughts [8] have models write code to compute answers. Here the code is fixed in advance and the model only points.

Saying "I don't know" honestly has a history too. SQuAD 2.0 [9] asked readers to tell answerable from unanswerable questions. We go one step further and separate "absent" from "cannot determine", and we tie the difference to whether the referred exhibit is in the file. For Section 4, Longpre and others [10] studied conflicts between what a model memorized and what a document says; we use agreement between three readers as a measure of whether one correction has spread.

## 7. What did not work, and limits

- **Synthetic leases only.** Every lease is a synthetic test lease. Real leases have scanned pages, handwriting, odd numbering and wording no generator produces.

- **Small models.** The models have 0.5 to 1.5 billion parameters. We did not test larger models.

- **Patterns beat the model at parking.** On these texts, pattern rules alone parked 100% of every doubtful kind with no false parks, better than the model with rules (Section 3.4).

- **The checklist failed on new names.** It failed on exhibit names it had never seen. A real file may call an exhibit a schedule, an annex or a rider.

- **Stress hurts recall.** After a weight merge and 4-bit rounding, dependent answers fell to about 0.41, because recall of the base fact weakened (Section 3.2). Keeping the facts in a ledger outside the weights avoids this.

- **The 0.5-billion clause reader was not usable** for parking: it wrongly parked 64.4% of clean clauses.

- **Our own tests.** We built the leases, the questions and the scoring ourselves, and the recipe is given here only in outline.

## 8. Conclusion

A small language model asked to update a lease after an amendment found only 60.3% of what had to change and changed 29.7% of what had to stay. Asked only to point, with plain code doing the numbers and dates, the same work came out at 100% found and 0% wrongly changed. The same split gave a "not in the file" answer right on 97.5% of hard pairs while reading a third of each file, and a parking area that holds back doubtful clauses instead of acting on them.

The advice is simple, and any contract lawyer will recognise it. Let the model read. Let code keep the ledger and do the arithmetic. And never say a term is absent until you have checked that the whole file is there.

## 9. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run, and more trustworthy where mistakes cost money: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, long memory, continual learning and knowledge editing. The lab brings contract-law expertise to legal AI. Every result comes with a test, a number and a date. See also Grow, Shrink, Check and all research papers.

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

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference, and build document readers that point to their sources instead of making up answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. M. Dahl, V. Magesh, M. Suzgun, D. E. Ho, "Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models," arXiv:2401.01301, 2024. [arxiv.org/abs/2401.01301](https://arxiv.org/abs/2401.01301)
2. V. Magesh, F. Surani, M. Dahl, M. Suzgun, C. D. Manning, D. E. Ho, "Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools," arXiv:2405.20362, 2024. [arxiv.org/abs/2405.20362](https://arxiv.org/abs/2405.20362)
3. D. Hendrycks, C. Burns, A. Chen, S. Ball, "CUAD: An Expert-Annotated NLP Dataset for Legal Contract Review," arXiv:2103.06268, 2021. [arxiv.org/abs/2103.06268](https://arxiv.org/abs/2103.06268)
4. Y. Koreeda, C. D. Manning, "ContractNLI: A Dataset for Document-level Natural Language Inference for Contracts," arXiv:2110.01799, 2021. [arxiv.org/abs/2110.01799](https://arxiv.org/abs/2110.01799)
5. R. Cohen, E. Biran, O. Yoran, A. Globerson, M. Geva, "Evaluating the Ripple Effects of Knowledge Editing in Language Models," arXiv:2307.12976, 2023. [arxiv.org/abs/2307.12976](https://arxiv.org/abs/2307.12976)
6. Z. Zhong, Z. Wu, C. D. Manning, C. Potts, D. Chen, "MQuAKE: Assessing Knowledge Editing in Language Models via Multi-Hop Questions," arXiv:2305.14795, 2023. [arxiv.org/abs/2305.14795](https://arxiv.org/abs/2305.14795)
7. L. Gao, A. Madaan, S. Zhou, U. Alon, and others, "PAL: Program-aided Language Models," arXiv:2211.10435, 2022. [arxiv.org/abs/2211.10435](https://arxiv.org/abs/2211.10435)
8. W. Chen, X. Ma, X. Wang, W. W. Cohen, "Program of Thoughts Prompting: Disentangling Computation from Reasoning for Numerical Reasoning Tasks," arXiv:2211.12588, 2022. [arxiv.org/abs/2211.12588](https://arxiv.org/abs/2211.12588)
9. P. Rajpurkar, R. Jia, P. Liang, "Know What You Don't Know: Unanswerable Questions for SQuAD," arXiv:1806.03822, 2018. [arxiv.org/abs/1806.03822](https://arxiv.org/abs/1806.03822)
10. S. Longpre, K. Perisetla, A. Chen, N. Ramesh, C. DuBois, S. Singh, "Entity-Based Knowledge Conflicts in Question Answering," arXiv:2109.05052, 2021. [arxiv.org/abs/2109.05052](https://arxiv.org/abs/2109.05052)

## How to cite

B. Goldstein, "The Model Points, the Code Calculates: Reading Lease Amendments Without Made-Up Answers," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on synthetic test leases, on machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 7.

Keywords: #LegalAI #ContractAnalysis #LeaseAbstraction #AIHallucination #NeuroSymbolicAI #SmallLanguageModels #KnowledgeEditing #RippleEffects #DocumentAI #TrustworthyAI #ContractLaw #AIEfficiencyBenchmarks

---

PDF: [contract-reader.pdf](contract-reader.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
