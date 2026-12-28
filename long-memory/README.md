Working paper · Long memory and small language models

# Long Memory: Reading a Million-Word Book Once and Answering Trap Questions From 256 KB of Notes

One made-up book, one reading, a small notebook, and 200 questions about who lives where now

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 16, 2026 · DOI [10.5281/zenodo.25723532](https://doi.org/10.5281/zenodo.25723532) · The results are shown here; the full method is open for licensing

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:42):** [![Long Memory explained](https://img.youtube.com/vi/0F3Z8UcID58/hqdefault.jpg)](https://youtu.be/0F3Z8UcID58)

## Abstract

Large AI systems can take in a million words at once, but they need huge computers and still miss facts in the middle. This paper reports a stricter test of long memory. A reader is handed a made-up book of about a million words, once. While reading it may keep notes of at most **256 KB**. Then the book is deleted, and a second program must answer **200 hidden questions** from the notes alone, such as "In which town does the owner of the dog Biscuit live now?"

The book is full of traps: visits that are not moves, plans that fell through, past homes, cousins who moved, nicknames, and secret writing styles that are never published. A wrong answer costs a point and "unknown" costs nothing, so guessing does not pay. Storage alone cannot win: writing down every fact in the book takes about **2.5 times** the notes limit, so a reader must understand what it keeps.

Our first reader, built from word lists alone, scored **12.3**. Over five days the record rose from **37.0 to 54.0** (December 11), then to 60.2, 64.5, 67.8, 71.9 and **78.4** (December 16, 2026), against a perfect reader's 84.6. Every record from Record 1 on held on 20 fresh books it had never been tuned on: the latest scored **78.6** there. Wrong answers fell from 12.5% to **1.8%**, and the reader uses a 1.5 billion weight model at under 2% of the work budget. The largest step since Record 1 came from finding people the book names only by a description, such as "the whistling miller."

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** LLM long memory, long-context benchmark, long document question answering, AI note-taking memory, million-token context, multi-hop reasoning benchmark, lost in the middle, small language models, Qwen2.5-1.5B, benchmark that cannot be gamed, efficient AI, AI efficiency benchmarks

![A small friendly robot sits next to a towering stack of books and writes in one tiny notebook. Through a door it later faces a board of question cards holding only that notebook. Labels read: one huge book, tiny notebook, 200 questions.](hero.jpg)

## 1. Introduction

Imagine reading ten thick novels in one sitting, with only a pocket notebook. Later the novels are taken away and someone asks: "Where does the baker's dog live now?" The baker moved on page 5, visited his sister on page 4,000 and settled elsewhere on page 9,000. To answer, you had to write down the right things, and know which mentions of a town were real moves.

That is the long memory problem in everyday terms. Modern language models can read very long texts, but reading is not remembering. Studies have shown that models often miss facts placed in the middle of a long input [1], and that their usable context is shorter than the advertised one [2]. Connecting facts that sit far apart, and telling a real fact from one that only looks like it, is still hard.

Benny Labs built the Long Memory test to measure exactly that, on a fixed budget of AI work, so a bigger computer gives no edge. The full public rules and every record are in the Record history section of this paper, and a general introduction to the field is in our LLM long memory guide.

This paper makes three contributions:

- A long memory test built to resist shortcuts: made-up million-word books, a 256 KB notes limit, trap sentences, secret writing styles, and a score that punishes guessing. We report the checks that show it measures understanding, not storage.

- A measured climb of the record from 37.0 to 78.4 in five days, every step from Record 1 on confirmed on 20 fresh books.

- A plain list of what did not hold up, including a higher score we chose not to post because it did not hold on fresh books.

![A small robot with a magnifying glass stands among village houses: one with a suitcase for a visit, one with an old photo for a past home, and one with a key in the door for the real home. It must pick the house where the person lives now. Labels read: only a visit, past home, home now.](traps.jpg)

*Illustration. The traps. A visit, a past home and a plan that fell through all look like a home on the page. Only one is where the person lives now.*

## 2. The test

### 2.1 The task

**Table 1. The Long Memory test at a glance.**

| Part | What it is |
|---|---|
| The book | A made-up book of about a million words, written fresh for each test, so no model could know it beforehand. It opens with an index of every person, pet and town. |
| The story | Each person has a life story: moves, visits, relatives, nicknames and pets. Pets live with their owners. |
| Reading | One pass through the book, with no internet. While reading, the reader writes notes of at most 256 KB. Then the book is deleted. |
| Questions | 200 hidden questions, drawn only after the notes are locked: "In which town does X live now?", "In how many different towns has the owner of pet Y lived?", and questions the book cannot answer. |
| Scoring | Right +1, "unknown" 0, wrong -1, as a percent of the questions. Some people never move, so the honest answer for them is "unknown". A perfect reader scored 84.6 on the 20 scoring books. |
| Writing styles | Facts are written in several styles, like a diary, a police report or a letter. Some styles are secret and appear only in the test books. |
| Work budget | The size of each AI model used, times the word-pieces it reads and writes, may not pass 1,500 trillion per book. Plain program code is not counted. |

### 2.2 The traps

Most sentences that name a person and a town are not moves. A person may visit a town, plan a move that falls through, remember a town they used to live in, or have a cousin who moved there. People also go by nicknames, and many sentences name them only by a description. A reader that writes down "the last town mentioned next to each name" walks straight into these traps.

We also built a harder trap version of the test, which adds sentences about earlier homes placed after a person's last move. On it, even our best reader of December 11 answered only about half of the trap questions right (52.7%), so this version is kept ready to harden the contest later.

### 2.3 Why storage alone cannot win

Before the test opened, we checked that it cannot be passed by keeping everything, or by learning our sentences. Table 2 gives the checks. Some ran on early draft books of about 703,000 words, which we then fixed to full length.

**Table 2. Checks on the test itself, run December 9 to 11, 2026.**

| Check | Result |
|---|---|
| Can the book be answered? | A reader that knows every wording scored 100% of the questions right on a draft book. |
| Do simple cheats fail? | A pattern reader built from one writing style got 19.5%, all of it from "unknown" answers. A reader that keeps the last town next to each name got 4.5%. |
| Can you keep everything? | Writing down every sentence as a fact takes 2.52 times the notes limit. Even real text, three classic novels of 1.13 million words together, squeezed by the best of four standard compressors, still needs 6.89 times the limit. |
| How much is really needed? | The facts behind the 200 questions fit in about 4.5 KB, but the reader does not know which facts will be asked, so it must choose. |
| Can you learn our sentences? | A reader built on one writing style scored 100 on that style and 23 on each of the other three, all of it from "unknown" answers. |
| Does the right sentence decide the answer? | Changing the one needed sentence flipped the answer in 100 of 100 twin books. Changing a harmless nearby sentence changed no answers in 100 of 100. |
| Is one run enough? | On 5 fresh books, the gap between two readers varied by only 0.65 points, while one reader's own score varied by 2.08 points. So readers are compared on the same books. |

The first draft also had faults we fixed: its book was too short, its background sentences squeezed too easily (1.33 times the limit), and "unknown" gave free points. Under the current scoring, a reader that answers "unknown" to everything scores exactly 0.

![A balance scale holds a tall spilling pile of papers on one side and one small neat notebook on the other. A small robot with scissors and a highlighter stands beside it, choosing what to keep. Labels read: every fact, the notes limit, choose what matters.](notebook.jpg)

*Illustration. Why storage alone cannot win. Writing down every fact in a book takes about 2.5 times the notes limit, so a reader has to choose what to keep.*

### 2.4 Scoring books, fresh books and the record step

Every reader runs on 20 scoring books, where any setting is chosen, then with the same settings on 20 fresh books it has never seen. A new record must beat the old one by at least 3 points on the scoring books and hold on the fresh books.

## 3. Results

### 3.1 From 12.3 to 78.4

Figure 1 and Table 3 show every record. The first reader, built from short word lists with no AI model, scored 12.3 on the hidden test, though it scored 56.5 on the practice books, which use only the public styles. That gap is the secret styles doing their job.

![Bar chart of the Long Memory score on 20 scoring books: word lists 12.3 on December 9, Record 0 37.0 and Record 1 54.0 on December 11, Record 2 60.2 on December 12, Records 3, 4 and 5 at 64.5, 67.8 and 71.9 on December 14, and Record 6 78.4 on December 16, 2026. A dashed line marks the perfect reader at 84.6.](chart1.png)

*Figure 1. The Long Memory score, December 2026. Each bar is the mean over 20 scoring books of about a million words. The dark bars are the three records described in Section 3.2.*

**Table 3. Every record. Scores are means over 20 books; right, unknown and wrong are shares of the questions on the scoring books.**

| Record | Date | Scoring books | Fresh books | Right | Unknown | Wrong | Notes | AI work per book (trillion) |
|---|---|---|---|---|---|---|---|---|
| Word lists only | Dec 9 | 12.3 |  | 42.6% | 27.1% | 30.4% | about 100 KB | none |
| Record 0 | Dec 11 | 37.0 |  | 49.5% | 38.0% | 12.5% | about 166 KB | about 340 |
| Record 1 | Dec 11 | 54.0 | 55.8 | 66.3% | 21.4% | 12.3% | about 170 KB | about 750 |
| Record 2 | Dec 12 | 60.2 | 61.6 | 68.9% | 22.4% | 8.7% | about 179 KB | about 1,435 |
| Record 3 | Dec 14 | 64.5 | 63.8 | 70.8% | 22.9% | 6.3% | about 182 KB | about 14 |
| Record 4 | Dec 14 | 67.8 | 69.3 | 73.1% | 21.6% | 5.3% | about 162 KB | about 22 |
| Record 5 | Dec 14 | 71.9 | 70.9 | 75.1% | 21.7% | 3.2% | about 168 KB | about 22 |
| **Record 6** | Dec 16 | **78.4** | **78.6** | 80.2% | 18.1% | 1.8% | about 173 KB | about 23 |

Each fresh-book score in Table 3 is the new reader's score on 20 books it was never tuned on. Record 0 was not run on fresh books, so its cell is empty. Head to head on the same books, Record 1 beat Record 0 on 20 of 20, Record 2 beat Record 1 on all 20, and Record 6 beat Record 2 on 20 of 20. Every record reader uses the same small open model, Qwen2.5-1.5B-Instruct [7], with 1.5 billion weights. From Record 3 on, the reader uses under 2% of the work budget, about 1% of what Record 2 used, with a higher score.

### 3.2 The last three steps

**Record 4 (67.8): hard sentences are sent to the small judge instead of thrown away.** Earlier readers set the hardest sentences aside. An error count showed that missed facts, not misread ones, now cost the most points. Sending those sentences to the small judge as doubtful checks raised the score from Record 3's 64.5 to 67.8 on the scoring books. On the fresh books it scored 69.3, against 63.9 for the Record 3 reader in the same run.

**Record 5 (71.9): the sentence-type checks count for less.** Making one family of checks count for less lifted the score from 67.8 to 71.9, and the fresh books from 69.3 to 70.9. Wrong answers fell from 5.3% to 3.2%. A second run gave exactly the same score.

**Record 6 (78.4): people named only by a description are matched to people.** We counted where the remaining missed moves were hiding. On 6 scoring books, 14 of 15 missed current homes and 17 of 19 missed earlier homes appeared only in sentences that never used the person's name. They used a description instead: "the whistling miller changed residence to X". Matching descriptions to people gave the largest step since Record 1: 71.9 to 78.4 on the scoring books and 70.9 to 78.6 on the fresh books. Wrong answers fell to 1.8%, fewer than 2 in 100. A repeat of the first version of this reader reproduced its score exactly.

![A whistling miller with a flour sack walks toward a new village with a cart of furniture, and no name tag. A small robot behind him links him to one name on its list. Labels read: the whistling miller, list of names, new town.](whistler.jpg)

*Illustration. Most moves that were still being missed named the person only by a description, like the whistling miller. Matching descriptions to people gave the largest step since Record 1.*

### 3.3 Wrong answers

Figure 2 shows that each record climbed mostly by making fewer mistakes, not by guessing more.

![Bar chart of the share of wrong answers on the scoring books: word lists 30.4%, Record 0 12.5%, Record 1 12.3%, Record 2 8.7%, Record 3 6.3%, Record 4 5.3%, Record 5 3.2% and Record 6 1.8%.](chart2.png)

*Figure 2. Wrong answers on the 20 scoring books. Each wrong answer costs a point, so the fall from 30.4% to 1.8% carries much of the climb.*

### 3.4 The trap test and the small level

**Table 4. Two side tests, each run once on December 11, 2026 with the readers of that day.**

| Reader | Normal test | Harder trap test | Pocket level (100,000 words, 32 KB notes) |
|---|---|---|---|
| Perfect reader | 84.6 | 84.8 |  |
| Word lists only | 12.3 | 1.5 | 14.4 |
| Record 0 | 37.0 | 20.6 | 39.4 |
| Record 1 | 54.0 | 44.1 | 54.4 |

The trap test cost Record 1 about 10 points and Record 0 more than 16. The newer readers have not yet run either side test.

## 4. What did not hold up, and limits

- **A small AI reading every sentence.** Using the small model on every sentence, with no word lists, scored 1.3 with the 1.5 billion weight model and -0.7 with a 7 billion weight model, against 7.4 for word lists alone on the same 5 books. The mix of plain rules and a small checker is what worked.

- **Bigger checkers.** Larger and newer models as the checker did worse. In one round on 13 books, the best larger checker reached 23.8 where the 1.5 billion weight model reached 52.3. In a later reader, 7 billion and 14 billion weight judges scored 42.85 and 38.65 against 61.95 for the small one, and 57.58 and 49.17 even after their own settings were tuned.

- **Worked examples, or separate settings per question type.** Worked examples pushed the checker to say yes too often: 21.6 against 54.0. Separate settings scored 45.0.

- **Saying unknown near the line.** Folding to "unknown" whenever a needed fact was close to the checker's line lost every time (best 59.8 against 60.2). Facts near the line are right more often than wrong.

- **An outside judge model.** It added about 1 point, only inside its own setup, and never beat the record reader.

- **Word order inside one sentence.** Letting the later town in a sentence win gave a score identical to the control: 69.95 and 69.95.

- **Two more ways to find described people.** One made no difference; the other lowered the score from 77.3 to 70.0.

- **A higher score we did not post.** One setting scored 79.6 on the scoring books but fell to 78.15 on the fresh books, below the posted reader's 78.6. We treat that as fitting the scoring books, not as progress.

- **Run to run noise.** Two runs of the Record 4 reader scored 70.22 and 67.83 on the scoring books, a gap of 2.4 points with no cause found. We posted the lower one. Both cleared the 3-point step.

- **Measured once.** The trap test, the Pocket level and the description count (6 books) ran once each.

- **One model, one kind of question.** All records use one small model family. The questions ask where people live now and how many towns they lived in, plus questions the book cannot answer. Other kinds of joins, such as who knew whom, are not yet asked.

- **Our own test.** We wrote the books, the styles and the questions. The secret styles were never shown to the reader, but they are still ours.

## 5. Related work

Liu and colleagues showed that language models use information at the start and end of a long input far better than information in the middle [1]. RULER [2] found that many models fall well short of their claimed context length once tasks need more than finding one planted sentence. LongBench [3] gathers long-document tasks, and BABILong [4] hides chains of simple facts, in the style of bAbI [5], inside long text. We add a hard notes limit, trap sentences, secret styles and a score that punishes guessing.

NarrativeQA [6] asks questions about whole books that need reading for meaning. Our books are made up, so no model can know the answers in advance.

Retrieval-augmented generation [8] and MemGPT [9] keep text in an outside store and look it up later. Long Memory deletes the book and allows only 256 KB, so the reader must decide while reading what is worth keeping.

## 6. What comes next

- **More described people.** Missed moves still sit mostly in sentences without a name. Dhruv Walia's entry has since passed our 78.4 with 84.6 (December 23, 2026).

- **Harder versions.** Run the newest reader on the trap test and the Pocket level, and add new question types.

- **Outside entries.** Readers built by others are the real check of the test.

## Record history: how the result got better

Between December 9 and December 16, 2026, we got better and better at this test. Our first try used word lists only and scored 12.3. Record 0, the official starting point, scored 37.0 on December 11. Seven days after the first try, Record 6 reached **78.4**.

The score is the share of questions answered right minus the share answered wrong, averaged over 20 books of about a million words each. "Unknown" counts as zero. Record 6 answered 80.2% right, said "unknown" to 18.1% and was wrong on 1.8%. A perfect reader scored 84.6.

**Record history. Every Long Memory record, oldest first.**

| Date | Record | Score | How it was checked |
|---|---|---|---|
| Wednesday, December 9, 2026 | Word lists only | 12.3 | Our first attempt. No fresh-book check is listed. |
| Friday, December 11, 2026 | Record 0 | 37.0 | Beat the word-lists-only reader on all 20 books (37.0 against 12.3). No fresh-book check is listed. |
| Friday, December 11, 2026 | Record 1 | 54.0 | Beat Record 0 on all 20 books (54.0 against 37.0). Scored 55.8 on 20 fresh books. |
| Saturday, December 12, 2026 | Record 2 | 60.2 | Beat Record 1 on all 20 test books (60.2 against 54.0). Held on 20 fresh books (61.6 against 55.8). |
| Monday, December 14, 2026 | Record 3 | 64.5 | Beat Record 2 on the 20 test books (64.5 against 60.2). Held on 20 fresh books (63.8 against 61.6). |
| Monday, December 14, 2026 | Record 4 | 67.8 | Beat Record 3 on the 20 test books (67.8 against 64.5). Held on 20 fresh books (69.3 against 63.9). |
| Monday, December 14, 2026 | Record 5 | 71.9 | Beat Record 4 on the 20 test books (71.9 against 67.8). Held on 20 fresh books (70.9 against 69.3). |
| Wednesday, December 16, 2026 | Record 6 | 78.4 | Beat Record 5 on the 20 test books (78.4 against 71.9). Held on 20 fresh books (78.6 against 70.9). |
| Wednesday, December 23, 2026 | Record 7, by Dhruv Walia (outside entry, private method) | 84.6 | Tested by Benny Labs. Beat Record 6 on the 20 test books (84.6 against 78.4). Held on 20 more books (85.1 against 78.6). No wrong answers. |

"Fresh books" are books the reader had never been tuned on.

### The test, in short

Section 2 gives the book, the questions, the scoring and the record step. These are the remaining rules.

- **Two levels.** The main level uses a book of about a million words, 256 KB of notes and a budget of 1,500 trillion units of AI work per book. The Pocket level uses a 100,000-word book, 32 KB of notes and a budget of 150 trillion. The Pocket record was 54.4 until December 23, 2026, when Dhruv Walia's entry scored 85.1.

- **What AI work means.** It is the number of weights in each AI model used, times the word-pieces that model reads and writes. A model with 1.5 billion weights may read and write about 1 million word-pieces on the main level.

- **Time limit for reading.** Plain program code is not counted as AI work. Still, the whole reading must finish within 24 hours on the standard machine.

- **Change on December 12, 2026.** Before that date the limit was time: 4 hours on 4 ordinary computer cores. It became a work budget so that the speed of the computer no longer matters. The budget was set so that every earlier record still fits.

- **Added December 17, 2026.** The program that answers the questions may use an AI model too. Its work counts toward the same budget for each book. It has 1 hour for the 200 questions. The standard machine has 16 GB of memory.

- **Your own model (added December 17, 2026).** A fine-tuned model is allowed. The training done beforehand is not counted. Only the words it reads and writes during the test count.

- **Why 20 books.** Some books are harder than others. Record 0 scored from 29.0 to 42.0 on single books, and Record 1 from 44.5 to 66.5. The average keeps a lucky book from setting a record.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

Long Memory asks a reader to go through a made-up million-word book once, keep 256 KB of notes, and answer 200 questions full of traps. Checks showed that simple cheats fail, that not every fact fits in the notes, and that the right sentence decides each answer. On that test the record rose from 37.0 to 78.4 in five days, and it held on 20 fresh books at 78.6, against a perfect reader's 84.6. It did so with a 1.5 billion weight model, under 2% of the work budget, and fewer than 2 wrong answers in 100.

The lesson we would pass on: in long memory, the hard part is not storage but knowing which mentions are real, who a sentence is about, and when to say "unknown". Each step that taught the reader one of those things moved the score more than any bigger model did.

## 8. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

**Table 5. Benny Labs results by field, as of December 16, 2026. Each was measured by Benny Labs.**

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

1. N. F. Liu, K. Lin, J. Hewitt, A. Paranjape, M. Bevilacqua, F. Petroni, P. Liang, "Lost in the Middle: How Language Models Use Long Contexts," arXiv:2307.03172, 2023. [arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172)
2. C.-P. Hsieh, S. Sun, S. Kriman, S. Acharya, D. Rekesh, F. Jia, Y. Zhang, B. Ginsburg, "RULER: What's the Real Context Size of Your Long-Context Language Models?," arXiv:2404.06654, 2024. [arxiv.org/abs/2404.06654](https://arxiv.org/abs/2404.06654)
3. Y. Bai, X. Lv, J. Zhang, H. Lyu, and others, "LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding," arXiv:2308.14508, 2023. [arxiv.org/abs/2308.14508](https://arxiv.org/abs/2308.14508)
4. Y. Kuratov, A. Bulatov, P. Anokhin, I. Rodkin, D. Sorokin, A. Sorokin, M. Burtsev, "BABILong: Testing the Limits of LLMs with Long Context Reasoning-in-a-Haystack," arXiv:2406.10149, 2024. [arxiv.org/abs/2406.10149](https://arxiv.org/abs/2406.10149)
5. J. Weston, A. Bordes, S. Chopra, A. M. Rush, B. van Merriënboer, A. Joulin, T. Mikolov, "Towards AI-Complete Question Answering: A Set of Prerequisite Toy Tasks," arXiv:1502.05698, 2015. [arxiv.org/abs/1502.05698](https://arxiv.org/abs/1502.05698)
6. T. Kočiský, J. Schwarz, P. Blunsom, C. Dyer, K. M. Hermann, G. Melis, E. Grefenstette, "The NarrativeQA Reading Comprehension Challenge," arXiv:1712.07040, 2017. [arxiv.org/abs/1712.07040](https://arxiv.org/abs/1712.07040)
7. Qwen Team (A. Yang and others), "Qwen2.5 Technical Report," arXiv:2412.15115, 2024. [arxiv.org/abs/2412.15115](https://arxiv.org/abs/2412.15115)
8. P. Lewis, E. Perez, A. Piktus, F. Petroni, V. Karpukhin, N. Goyal, and others, "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," arXiv:2005.11401, 2020. [arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401)
9. C. Packer, S. Wooders, K. Lin, V. Fang, S. G. Patil, I. Stoica, J. E. Gonzalez, "MemGPT: Towards LLMs as Operating Systems," arXiv:2310.08560, 2023. [arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)

## How to cite

B. Goldstein, "Long Memory: Reading a Million-Word Book Once and Answering Trap Questions From 256 KB of Notes," Benny Labs Foundation working paper, December 2026. DOI [10.5281/zenodo.25723532](https://doi.org/10.5281/zenodo.25723532).

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #LLMLongMemory #LongContextBenchmark #LongDocumentQuestionAnswering #AINoteTakingMemory #MillionTokenContext #MultiHopReasoningBenchmark #LostInTheMiddle #SmallLanguageModels #Qwen2515B #BenchmarkThatCannotBeGamed #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [long-memory.pdf](long-memory.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
