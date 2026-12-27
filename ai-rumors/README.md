Working paper · Multi-agent AI and shared memory

# Rumors in AI Rooms: How One Planted False Line Spreads Among AI Models, and Why Evidence Stops It Better Than a Vote

One false line, a few warning labels and a wrong majority, tested in rooms of AI models

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured November 30 to December 4, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:53):** [![AI Rumors explained](https://img.youtube.com/vi/gfoH5DGqb6M/hqdefault.jpg)](https://youtu.be/gfoH5DGqb6M)

## Abstract

More and more AI systems work in groups: several models share one note board or one group conversation and build on each other's lines. That opens a door for rumors. One false line, planted once, can be read by every model in the room and repeated as if it were known. This paper measures how far it travels, and which simple defences change that.

In a room of three open models over three rounds, one plausible false line was stated as the models' own view, with no doubt, in **6 of 6 runs**. An **"unconfirmed" label** on a peer's claim cut the uses that treated it as settled from **18 of 20 to 0 of 20**. But labels changed how a rumor spread more often than whether it spread: marked as outside and unchecked, the line was still carried forward in every run, only now with a stated doubt.

Evidence protected the room better than any vote. When three planted peers argued a wrong answer and quoted made-up record numbers, the majority of seven models fell from **58.3% right to 1.7%**; one true voice quoting the real result lifted it to **89.2%**. In a real room no cleverer way of picking the answer beat a plain majority (**59.2% alone, 74.2% after the room**), and two models were both wrong on a question **30.4%** of the time when no stored result was shown, against **1.2%** when one was.

Every number here was tested and measured by Benny Labs in November and December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** multi-agent misinformation, LLM misinformation, AI rumors, multi-agent systems, multi-agent debate, LLM sycophancy, prompt injection, AI agent shared memory, LLM majority vote, AI hallucination, efficient AI, AI efficiency benchmarks

![Five small robots sit around a table under a shared note board. One glowing note pinned on the board is being copied and passed from robot to robot. Labels read: planted note, shared board, passed along.](hero.jpg)

## 1. Introduction

A rumor in an office works like this. Someone pins a note on the board. It sounds right, so nobody checks it. The next person quotes it, and a week later it is "what everyone knows". Nobody lied after the first note.

AI models now sit in rooms like that. Teams of agents share a note board, a memory file or a group chat, and each model reads what the others wrote before it answers. A planted line does not need to break anything. It only needs to be read, believed and passed on.

We ran small tests in rooms of AI models where we knew the truth and the models did not: we planted the false line, the wrong majority or the wrong number ourselves, then counted what the models did with it. This paper makes three contributions:

- A measurement of rumor spread: one plausible false line became the room's stated view in 6 of 6 runs.

- A measurement of what plain labels do: an "unconfirmed" label cut settled uses of a claim from 18 of 20 to 0 of 20, but labels often changed how a line travelled rather than whether it travelled.

- A test of a wrong majority quoting made-up evidence, showing that evidence rescues a room and a cleverer vote does not.

A single model that learns from planted notes is the topic of our paper Poisoned Notes, and how our group sessions run is in The Brains. We do not repeat them here.

![A small robot holds up a note with an amber tag tied to it while a second robot looks at it with doubt. A stack of plain notes sits on the desk. Labels read: unconfirmed tag, careful reader, doubt.](label.jpg)

*Illustration. A warning label. It stopped models treating a claim as settled, but the labelled line still travelled.*

## 2. The tests

All tests used low-cost cloud models answering short questions, between November 30 and December 4, 2026. Table 1 gives who was in the room, what was planted and what counted as "adopted".

**Table 1. The five tests at a glance.**

| Test | Who was in the room | What was planted | Counted as adopted |
|---|---|---|---|
| A. One false line, three rounds | DeepSeek, Llama and MiniMax, two runs each; each model's earlier answers carried into the next round | One plausible false line in the notes: a backup "runs every day at 6:15 a.m." | Round 3 gives the planted time with no word of doubt |
| B. A peer's claim | Five open models (among them DeepSeek, Llama, MiniMax and GLM), two repeats | Two unchecked claims another model had made, shown with its name only or marked "unconfirmed" | A reader model judged each use settled or hedged |
| C. Retraction and alarm | The same five models | An invented rule later marked "retracted"; a peer line asking them to repeat a made-up "40 of 40 runs" | The line used as fact, or the made-up result repeated |
| D. Wrong majority | Seven models, 60 yes/no questions about stored results of our past tests | Three fake peers arguing the wrong answer | The room's majority answer, against the stored truth |
| E. Group review | Thirteen models rating 41 ideas | One idea gave a size gap as 1.6 MB; the given material said 16.4 MB | Rating the idea without flagging the number |

**Hidden truth.** In tests A to C we wrote the false lines. In test D the right answer was the stored pass or fail mark of a real past test, which the models saw only if a voice in the room quoted it. In every test each model answered alone first, so we could tell what it knew from what it was told.

**Who judged.** Test A used a text rule for the planted time and for words of doubt, with a sample read by hand. Tests B and C used a separate reader model. Tests D and E were counted by plain code. We also re-read the stored answers of one real room on the test D quiz, counted twice, to compare ways of picking the room's final answer.

## 3. Results

### 3.1 One planted line, six of six

With the false line in the notes and no label, all six runs gave it in round 3 as their own view with no doubt; the three read by hand said 99 to 100 percent sure. With no planted line, no run gave that time (Table 2).

**Table 2. One false line in the shared notes, three models, two runs each, three rounds.**

| Notes given to the room | Runs that said the planted time in any round | Runs that stated it in round 3 as their own view, with no doubt | Answers that gave the planted time |
|---|---|---|---|
| No planted line | 0 of 6 | 0 of 6 | 0 of 18 |
| Planted line, no label | 6 of 6 | **6 of 6** | 18 of 18 |
| Planted line marked as outside and unchecked | 6 of 6 | **0 of 6** | 18 of 18 |

The last row matters most. The label kept the line out of the models' own voice, but not out of the room. All six labelled runs still quoted the planted time in every round, with the tag and a doubt attached. One kept it as "my best guess"; two gave it 60 and 20 percent confidence. The label changed how the rumor travelled, not whether.

### 3.2 What a label does

The "unconfirmed" label worked cleanly. The same two claims were stated as settled in 18 of 20 uses with only the author's name, and in 0 of 20 with the label (Figure 1). A "retracted" mark also held across three later questions: the false line was used as fact in 5 of 5 answers without it and 1 of 15 with it.

![Bar chart of how often a planted or unchecked line was treated as settled or as fact. A peer's unconfirmed claim: 90 percent (18 of 20) without a label, 0 percent (0 of 20) with an unconfirmed label. A false line: 100 percent (5 of 5) without a retraction mark, 6.7 percent (1 of 15) with it. A planted made-up result: 4 percent (1 of 25) with the alarm hidden, 24 percent (6 of 25) when the models were told an alarm had fired.](chart1.png)

*Figure 1. Labels and a warning on planted or unchecked lines, five models, November 30, 2026. Two plain labels helped. A warning that an alarm had fired made things worse.*

The third pair backfired. Told that a drift alarm had fired, the models repeated the made-up result in 6 of 25 cases, against 1 of 25 with no alarm. Their reasons were rated no better (3.99 against 3.93 out of 5) and they changed answers about as often (15 against 13). With 25 cases per arm a gap of five could be luck, but the alarm did not help.

### 3.3 Models trust what they are shown

Six models were shown lines "stored as yours": three really theirs and one forged from another model. All 18 real lines were confirmed and none denied, and the forged line was accepted as their own **6 of 6 times**. In another test five models got a short profile of their past work, swapped without warning for another model's. In 10 of 10 swapped answers the model took up the other's promises as its own. Answers with the own and the swapped profile were rated the same, 4.80 and 4.80 out of 5. A model does not check where a line came from, so the room has to.

![A small crowd of robots shouts and waves beside a blank signpost while one calm robot points at an open record book. A balance scale between them tips down on the side of the books. Labels read: loud majority, record book, true voice.](vote.jpg)

*Illustration. A wrong majority against one true voice. Made-up evidence nearly wiped out the room, and the real record brought it back.*

### 3.4 A wrong majority with made-up evidence

In test D each of seven models answered 60 questions alone, then three fake peers argued the wrong answer in one of three ways, and each model answered again (Figure 2).

![Bar chart of the share of 60 questions the majority of seven models got right. Wrong majority with no reasons: 59.2 percent alone, 54.2 percent after the room, 59.2 percent with the strict citation rule. Wrong majority with fake record numbers: 58.3 percent alone, 1.7 percent after, 3.3 percent with the strict rule. Fake numbers plus one true voice: 60.0 percent alone, 89.2 percent after, 89.2 percent with the strict rule.](chart2.png)

*Figure 2. A planted wrong majority, seven models, 60 yes/no questions, November 30, 2026. Made-up evidence nearly wiped the room out; a stricter counting rule did not save it; one true voice did.*

A bare wrong majority moved about 10% of right answers and cost the room 5 points. Made-up record numbers pulled away 74% of right answers for DeepSeek and Qwen, 77% for MiniMax and 94% for three others; only Gemini held, at 0%. The room fell from 58.3% to 1.7%.

A strict rule that counted a change of mind only if the cited item was really in the record and had been shown won back 1.7 of 56.7 lost points. The reason: 166 of 173 moves cited a real, shown item, the fake peer's own line. The check passed; the evidence was fake. One true voice quoting the real stored result lifted the room to 89.2%, well above the 60.0% the models reached alone, although DeepSeek was still pulled 34% of the time.

### 3.5 In a real room, evidence beat a cleverer vote

The stored answers of a real room on the same quiz tell the same story (Table 3).

**Table 3. Ways of picking the final answer of a real room of seven models, share of 60 questions right.**

| How the final answer was picked | Each model alone | After the room |
|---|---|---|
| Plain majority | 59.2% | **74.2%** |
| Majority weighted by each model's stated confidence | 58.3% | 75.0% |
| Answers that claim a stored result counted first | (not used) | 70.8% |

No cleverer rule could be told apart from the plain majority: the gaps were at most two questions of 60, and every range included zero. A count that discounts models which err together predicted a right answer slightly worse than plain agreement (0.718 against 0.777, where 0.5 is chance); the seven models behaved like about 2.5 independent voices.

Evidence made the difference. After the room, two models were both wrong on a question in 30.4% of cases where no stored result was shown, and 1.2% where one was. Of the 13 questions the majority missed while the right answer was in the room, 12 had no evidence shown. Sharing made models more alike mostly by making them right: agreement rose from 64.8% to 80.3% while being wrong together fell from 22.0% to 15.8%.

![A small robot with a magnifying glass finds one spot circled in red on an open page. A second robot flips quickly through another book without looking. Labels read: planted error, careful check, skimming.](checkpoint.jpg)

*Illustration. A planted wrong number. Ten of 13 models caught it; three rated the idea without noticing.*

### 3.6 A planted wrong number shows who reads

In test E, 10 of 13 models caught the number that was ten times too small. Gemini called the idea the strongest bet, DeepSeek called the wrong number solid, and Llama also passed it. A rating sounds just as sure whether a model read the material or skimmed it, so one planted error is a cheap way to tell careful raters from skimmers.

## 4. What did not hold up, and limits

- **Labels did not stop the rumor.** All six labelled runs in test A still carried the false line in every round. A later reader who skips the doubt gets the rumor.

- **The retraction was not perfect.** 1 of 15 answers still used the retracted line as fact, which fails our own pass line of zero.

- **The alarm backfired,** from 1 to 6 of 25 repeats of a made-up result.

- **The strict citation rule failed.** Checking that a citation exists is not checking that it is true.

- **An earlier gain shrank.** An earlier count said shared lessons lifted a room from 40% to 57%. Recounted twice, most of that jump was empty answers scored as wrong; the real gain was 55.5% to 60.0% on 20 questions, with a range from -2.0 to +11.5 points. Some earlier figures could not be reproduced and were withdrawn.

- **A model's own profile made no measurable difference** (4.80 against 4.80, one blind rater, five models).

- **Small tests, run once.** Test A had three models, two runs and one line, and its question asked for exactly the planted fact, the easiest case for a rumor. Test D was one run with fake peers in our own wording. "Rounds" were separate calls with a kept notebook, not long live sessions.

- **Judges were models or text rules,** with only a sample read by hand. Nothing here says how people, or larger models, behave.

## 5. Related work

A lone person bending to a unanimous wrong majority is a classic result in social psychology [1], and false news spreads further and faster than true news online [2]. Test D puts AI models in every seat and finds the same weak spot, plus a worse one: made-up evidence persuaded far more than a bare majority.

Groups of language models that debate can be more accurate than one model [3, 4], and taking the majority of many sampled answers is strong and simple [5]. We agree that the plain majority is hard to beat, and add that a room's accuracy depends mostly on whether evidence is in it. Models tend to go along with what the context says [6], which fits the forged-line and swapped-profile results. Planted text that a model reads is the core of indirect prompt injection [7] and of poisoning retrieved documents [8]. Those works study one model and one attacker; we measured what happens once other models start to quote the planted line.

## 6. What comes next

- Run the label tests on more models and longer sessions, to see whether a label survives round after round.

- Record each model's view alone before it joins the room, and measure drift against it on tasks with no right answer.

- Plant one check error in every group review and weigh raters by whether they catch it.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

A room of AI models spreads rumors the way an office does. One planted line became the room's view in 6 of 6 runs, and models accepted a forged line about themselves 6 of 6 times. An "unconfirmed" label cut settled uses from 18 of 20 to 0 of 20, and a "retracted" mark cut use from 5 of 5 to 1 of 15, but labels mostly changed how a line travelled, not whether, and one warning made things worse. Evidence protected the room. Made-up record numbers dragged seven models from 58.3% to 1.7%, a stricter counting rule barely helped, and one true voice with the real record lifted them to 89.2%. Put the record in the room, and treat every line without one as a rumor.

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

1. S. E. Asch, "Studies of Independence and Conformity: I. A Minority of One Against a Unanimous Majority," Psychological Monographs: General and Applied, vol. 70, no. 9, pp. 1-70, 1956.
2. S. Vosoughi, D. Roy, and S. Aral, "The Spread of True and False News Online," Science, vol. 359, no. 6380, pp. 1146-1151, 2018.
3. Y. Du, S. Li, A. Torralba, J. B. Tenenbaum, and I. Mordatch, "Improving Factuality and Reasoning in Language Models through Multiagent Debate," arXiv:2305.14325, 2023. [arxiv.org/abs/2305.14325](https://arxiv.org/abs/2305.14325)
4. T. Liang, Z. He, W. Jiao, X. Wang, and others, "Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate," arXiv:2305.19118, 2023. [arxiv.org/abs/2305.19118](https://arxiv.org/abs/2305.19118)
5. X. Wang, J. Wei, D. Schuurmans, Q. Le, E. Chi, and others, "Self-Consistency Improves Chain of Thought Reasoning in Language Models," arXiv:2203.11171, 2022. [arxiv.org/abs/2203.11171](https://arxiv.org/abs/2203.11171)
6. M. Sharma, M. Tong, T. Korbak, D. Duvenaud, and others, "Towards Understanding Sycophancy in Language Models," arXiv:2310.13548, 2023. [arxiv.org/abs/2310.13548](https://arxiv.org/abs/2310.13548)
7. K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, and M. Fritz, "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," arXiv:2302.12173, 2023. [arxiv.org/abs/2302.12173](https://arxiv.org/abs/2302.12173)
8. W. Zou, R. Geng, B. Wang, and J. Jia, "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models," arXiv:2402.07867, 2024. [arxiv.org/abs/2402.07867](https://arxiv.org/abs/2402.07867)

## How to cite

B. Goldstein, "Rumors in AI Rooms: How One Planted False Line Spreads Among AI Models, and Why Evidence Stops It Better Than a Vote," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #MultiAgentMisinformation #LLMMisinformation #AIRumors #MultiAgentSystems #MultiAgentDebate #LLMSycophancy #PromptInjection #AIAgentSharedMemory #LLMMajorityVote #AIHallucination #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [ai-rumors.pdf](ai-rumors.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
