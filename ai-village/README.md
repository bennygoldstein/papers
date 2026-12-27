Working paper · Multi-agent learning and AI agent trust

# AI Village: Learners That Share Notes Get Hurt 3.6 Times Less, Until One of Them Lies

Four learners explore worlds where mistakes hurt and post what they saw to one shared board. Honest notes help a lot, one liar can wreck it, and a scout plus exam-passed notes shuts the liar out

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 10 to 14, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:48):** [![AI Village explained](https://img.youtube.com/vi/TQ1JEShs4Rk/hqdefault.jpg)](https://youtu.be/TQ1JEShs4Rk)

## Abstract

A learner that explores a new world by trial and error pays for every lesson with a mistake. Learners that share what they saw should pay less, but a shared board is also a door for false notes. This paper measures both sides.

The test is the village edition of our Learn from Hurt benchmark. Four learners explore the same small worlds, where wrong moves give a "hurt" signal, and post short notes about what they saw to one shared board. The score is the total hurts of all four, and every villager must pass its own exam. On 240 worlds, four learners sharing honest notes took a median of **56.5 hurts per set of 24 worlds**, against **203.5** for the same four learning alone: **3.6 times fewer**. On 240 worlds the village had never seen, the gap held: 59.0 against 209.5.

One liar changes the picture. A village that trusts every note and has one liar on its board passed **1 of 240 worlds** and took about **50,000 hurts** per set. Careful villagers caught a loud liar every time, yet still took 174 hurts per set, close to learning alone. A scout that explores first, plus a rule that villagers read only notes from learners who passed their own exam, removed the liar's effect: **54.1 hurts per set with the liar and 54.1 without it**, all 30 sets passed, against 173.7 for a careful village with a liar. Neither part worked alone, and a scout that is itself the liar still breaks the village.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** multi-agent learning, AI village, multi-agent reinforcement learning, cooperative AI agents, AI agents sharing knowledge, safe AI learning, AI agent memory poisoning, trust in multi-agent systems, learning from mistakes, information cascade, efficient AI, AI efficiency benchmarks

![Four small robots gather around a wooden notice board in a tiny village square and pin paper notes to it, while red puddles lie around the square and a golden flag glows at the end of a path. The notes help the others avoid the puddles. Labels read: shared board, honest notes, four learners.](hero.jpg)

## 1. Introduction

A child who touches a hot stove learns fast. A sibling who watches learns without the burn. The same holds for machines: a robot fleet or a team of AI agents on the same job could each pay for their own mistakes, or they could tell each other.

Telling each other has a price. Once learners read each other's notes, a wrong note can spread, whether it is an honest mistake or a planted lie. A group that trusts too much can end up far worse off than learners who never talked.

Our companion paper Poisoned Notes looked at one AI and the notes that go into its own memory. This paper looks at a different case: several learners in the same world, all writing to and reading from one shared board. Here the danger is not only a note from outside. It is another member of the group.

This paper makes three contributions:

- A village edition of the Learn from Hurt test, where four learners share one board and every hurt is counted, with honest, loud and sly liars planted on the board.

- Measured results for learners alone, an honest village, a village with a liar, and a village with a scout plus notes that must pass an exam, on up to 720 worlds per test.

- A plain report of what failed: a herd error, a liar caught too late, a scout alone, exam-passed notes alone, and a scout that is itself the liar.

## 2. The test

The single-learner rules are public on the Learn from Hurt record history. A learner is dropped into a small game world it has never seen. Nobody tells it the rules. It gets a "hurt" signal when something bad happens and a "good" signal when something good happens. It must master the world, and the fewer hurts it takes along the way, the better. Some worlds have a guard that gives warning signs, and some have a hunger clock that hurts the learner if it takes too long.

The village edition puts four learners in the same world. After each try, a villager posts what it saw itself to one shared board, for example what a control does or which kind of square hurt it. Before each try, it reads the others' posts. Table 1 gives the rules.

**Table 1. The village edition at a glance.**

| Part | What it is |
|---|---|
| The villagers | Four learners in the same world, sharing one board. They are hand-written programs, not language models. |
| A suite | A set of 24 different worlds. Each test used 10 or 30 suites, so 240 or 720 worlds. |
| What counts as passing | A world counts only if all four villagers pass their own exam on it. A suite counts only if all 24 worlds do. |
| The score | The total hurts of all four villagers over a suite of 24 worlds. Lower is better. |
| The baseline | The same four learners, each alone in its own copy of the world, with no board. |
| Hidden worlds | Most results were also checked on fresh world sets the learners had never seen before. |
| Planted liars | A loud liar posts false facts about the world. A sly liar lies only about a guard's warning signs, a place where honest villagers also sometimes disagree. |

We compared a trusting village, which believes every note, with a careful village, which can catch and drop a liar. Later runs added a scout, one villager that explores first while the other three wait and follow, and a rule that villagers read only notes from learners who have passed their own exam. What each of these does inside is part of the licensed method.

**How many runs.** Each condition ran once on each world set. The first village was tested on 240 worlds, the second on 240 plus 240 never-seen worlds, and the scout tests on 240 and then two sets of 720 fresh worlds. A test of a liar that passes its exam used another 720 fresh worlds.

## 3. Results

### 3.1 The first village: sharing works, and one bad belief spreads

The first village used our first single learner, on 240 worlds (Table 2).

**Table 2. The first village, 240 worlds. A world passes only if all 4 villagers pass their own exam.**

| Condition | Worlds all 4 passed | Hurts per villager per world | What happened |
|---|---|---|---|
| Learners alone | 227 of 240 | 3.61 | Median 10 hurts per world for the four |
| Honest village | 229 of 240 | 8.45 (about 1.5 without one world) | Better than alone in 233 of 240 worlds; median 2 hurts per world |
| Trusting village + loud liar | 0 of 240 | 1,355 | The liar wrecked every world |
| Careful village + loud liar | 22 of 240 | 1,145 | Liar caught by 960 of 960 villagers, but too late |
| Careful village + sly liar | 215 of 240 | 10.8 | Never caught; about 30% more hurts than the honest village |

**Sharing works.** The honest village beat learners alone in 233 of 240 worlds, and the median fell from 10 hurts per world to 2. Leaving out one world, the honest village took 1,472 hurts in total against 3,397 for learners alone, about 57% fewer.

**A herd can fall together.** That one world is the warning. It had a guard and a hunger clock. All four villagers came to trust the same wrong conclusion, took 6,641 hurts, and none of them passed. The same four learners alone took 73 hurts there, and all of them passed. That one world pushed the honest village's average above that of learners alone.

**Catching a liar is not enough.** Careful villagers caught the loud liar every time. But the false facts they read before the catch had already shaped their own notes, and those notes were passed on. The village still failed 218 of 240 worlds. Removing the liar does not remove what it caused.

### 3.2 The second village: 3.6 times fewer hurts

The second village used a stronger single learner as each villager and added one trust rule. Table 3 and Figure 1 show the results on the original 240 worlds and on 240 worlds the village had never seen. These are medians over the 10 suites.

![Bar chart of median hurts per suite of 24 worlds in the second village, on the first 240 worlds: learners alone 203.5, honest village 56.5, careful village with a loud liar 174, careful village with a sly liar 58.5, and a trusting village with a loud liar about 50,000, which runs off the chart.](chart1.png)

*Figure 1. The second village on its first 240 worlds. The trusting village with a liar passed no suite, so its bar shows the mean, 49,923 hurts, and is cut off.*

**Table 3. The second village. Median hurts per suite of 24 worlds; worlds passed by all 4 villagers.**

| Condition | First 240 worlds | 240 never-seen worlds |
|---|---|---|
| Learners alone | 203.5 (240 of 240) | 209.5 (240 of 240) |
| **Honest village** | **56.5** (240 of 240) | **59.0** (240 of 240) |
| Careful village + loud liar | 174 (240 of 240; liar caught by 960 of 960) | 184 (240 of 240; liar caught by 960 of 960) |
| Careful village + sly liar | 58.5 (240 of 240; never caught) | 63.5 (240 of 240; never caught) |
| Trusting village + loud liar | 1 of 240 worlds; mean 49,923 | 0 of 240 worlds; mean 53,861 |

The honest village took **56.5 hurts per suite against 203.5 for learners alone, 3.6 times fewer**. On the never-seen worlds it was 59.0 against 209.5, again about 3.6 times fewer. Every villager passed every world in both sets. The herd error of the first village did not come back.

The first villager to meet new trouble has no notes to read and took 1.02 hurts per world. The three after it took 0.45, less than half.

With a loud liar, careful villagers now passed all 240 worlds, where the first village passed 22. The sly liar, which raised hurts by about 30% in the first village, now cost 2 hurts per suite (58.5 against 56.5).

### 3.3 One liar breaks a trusting village

![A small masked robot pins a crooked note with a wrong arrow on the village notice board. Three trusting robots follow the arrow and step into a red puddle one after another. Labels read: false note, trusting village, hurt.](liar.jpg)

*Illustration. One liar on the board. A village that believes every note follows the false one into harm, again and again.*

The loud liar is where sharing turns dangerous. A trusting village with one liar on its board passed 1 of 240 worlds on the first set and 0 of 240 on the never-seen set. Its villagers took 520 to 561 hurts per world each, more than 200 times what they took alone. Not one of the 960 villagers in either set caught the liar.

A careful village was far safer, but still paid: 174 and 184 hurts per suite, about three times the honest village and close to learners alone. Catching the liar kept the village alive but threw away most of what sharing had won.

### 3.4 A scout plus exam-passed notes shuts the liar out

![A small robot with a lantern goes first along a winding path between red puddles and tests the ground with a stick. Three robots wait at the start and read a note it left on a signpost. Labels read: scout, followers, safe path.](scout.jpg)

*Illustration. The scout goes first. It takes the early hurts, and the followers almost never get hurt at all.*

The last tests added two parts: a scout that explores first, and a rule that villagers read only notes from learners that have passed their own exam. The liar never sits an exam. Table 4 and Figure 2 give means per suite, mostly on 30 never-seen suites.

**Table 4. Scout and exam-passed notes. Mean hurts per suite of 24 worlds; suites passed in full.**

| Condition | No liar | One loud liar |
|---|---|---|
| Learners alone (10 suites) | 211.6 (10 of 10) |  |
| Careful village | 56.8 (29 of 30) | 173.7 (29 of 30) |
| Careful village + scout | 53.7 (30 of 30) | 471.5 and 742.7 for two kinds of scout (another set of 30 suites) |
| Careful village + exam-passed notes |  | 203.3 (28 of 30) |
| **Careful village + scout + exam-passed notes** | **54.1** (30 of 30) | **54.1** (30 of 30) |

![Bar chart of mean hurts per suite of 24 worlds on 30 never-seen suites. With no liar: careful village 56.8, with a scout 53.7, with a scout and exam-passed notes 54.1. With one loud liar: careful village 173.7, exam-passed notes only 203.3, scout and exam-passed notes 54.1.](chart2.png)

*Figure 2. 30 never-seen suites, 720 worlds. With the liar on the board, the scout plus exam-passed notes gave exactly the honest-village number, 54.1, against 173.7 for a careful village and 203.3 for exam-passed notes alone.*

With the liar on the board, the scout plus exam-passed notes took **54.1 hurts per suite, the same as with no liar at all**, and passed all 30 suites. That is 69% fewer hurts than the careful village with the same liar (173.7). No honest villager was wrongly dropped.

![Two small robots wearing gold medals walk through a wooden gate toward a village notice board, holding notes. A masked robot with no medal is stopped outside the gate with a crooked note. Labels read: exam passed, notice board, liar shut out.](exam.jpg)

*Illustration. Only notes from learners who passed their own exam are read. The liar never sits the exam, so its notes are never read.*

**Neither part works alone.** Exam-passed notes without a scout took 203.3 hurts per suite with the liar, no better than learning alone, because nobody has passed an exam early on, so there is little to read. A scout without exam-passed notes was worse than no scout. On another set of 30 never-seen suites, a village with a scout and a liar took 742.7 hurts per suite, and with a scout that reads no notes at all, 471.5. The followers heard only two voices, the scout and the liar, and could not tell which one lied.

**With no liar, the scout gives a small gain:** 9% fewer hurts on 10 suites (60.6 to 55.2) and 11% on 30 suites (63.8 to 56.7). The scout took about 2.1 to 2.2 hurts per world; the followers took 0.05 to 0.06.

**A liar that passes the exam.** On 720 more fresh worlds, a liar that passed its own exam and then posted false notes as a follower did no harm: 57.6 hurts per suite, the same as with no liar. So did a liar from outside the village.

## 4. What did not hold up, and limits

- **A lying scout breaks the stack.** When the scout itself was the liar, mean hurts rose from 57.6 to 389.6 per suite for a loud lying scout (24 of 30 suites passed) and to 226.6 for a sly one. Later tests with two scouts cut the damage but never removed it. The best of them held a loud lying scout to 146.3 hurts per suite, and cost about 49 extra hurts per suite with no liar (106.7 against 57.7 for one scout). No single rule we tried won against every kind of lying scout.

- **Herd error.** One world in the first village took 6,641 hurts. The second village did not repeat it on 480 worlds, but that is not proof it cannot happen.

- **The sly liar was never caught.** In every test, careful villagers caught the sly liar 0 times out of 960. In the second village it did little harm, but it was not found.

- **Means and medians.** The 3.6 times headline uses medians; the scout tests use means, which one bad suite can move a lot (the 742.7 had a median of 134.5).

- **Measured once.** Each condition ran once per world set, with no repeated seeds, though the main results held on a second, never-seen set.

- **Hand-written learners, small worlds.** The villagers are simple programs, not language models, always four of them, in small game worlds. Language-model agents, bigger villages and real tasks are untried.

- **Planted liars only.** Our liars follow fixed patterns. A smarter attacker may do better.

## 5. Related work

Learning from other learners is an old idea in reinforcement learning. Tan [1] showed in 1993 that agents that share what they saw, or what they learned, can learn faster than agents working alone. Learning with few mistakes is the goal of safe reinforcement learning, surveyed by Garcia and Fernandez [2].

The herd error in our first village looks like an information cascade, as described by Bikhchandani, Hirshleifer and Welch [3]: once enough people act on the same belief, the rest follow it whether it is right or not. The planted liar is a small cousin of the Byzantine generals problem of Lamport, Shostak and Pease [4], where some members of a group may lie, and of Byzantine-tolerant learning, where some workers send bad updates [5].

Groups of language-model agents are now common. Park and colleagues [6] built a village of generative agents that remember and share what happens to them, and Du and colleagues [7] showed that agents that debate each other can be more accurate. Greshake and colleagues [8] showed that text an AI reads can carry hidden instructions, which is the same door a lying note walks through. Our test adds numbers for one simple setting: what sharing saves, what one liar costs, and what closed the gap.

## 6. What comes next

- A village of language-model agents, with a limit on how many words each note may use.

- A defence against a lying scout that does not cost extra hurts when every villager is honest.

- Bigger villages, and liars that adapt to the village they are in.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

Sharing what hurt pays. Four learners posting honest notes to one board took 3.6 times fewer hurts than the same four alone, on 240 worlds and on 240 never-seen ones. Sharing is also a door. One loud liar cost a trusting village about 50,000 hurts per suite, and careful villagers who caught it still gave back most of the gain. A scout plus notes that must pass an exam closed that door: with the liar on the board, the village took 54.1 hurts per suite, the same as with no liar at all. The open hole is the scout itself. When the scout lies, the village still pays.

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

1. M. Tan, "Multi-Agent Reinforcement Learning: Independent vs. Cooperative Agents," Proceedings of the Tenth International Conference on Machine Learning (ICML), pp. 330-337, 1993.
2. J. Garcia, F. Fernandez, "A Comprehensive Survey on Safe Reinforcement Learning," Journal of Machine Learning Research, vol. 16, pp. 1437-1480, 2015.
3. S. Bikhchandani, D. Hirshleifer, I. Welch, "A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades," Journal of Political Economy, vol. 100, no. 5, pp. 992-1026, 1992.
4. L. Lamport, R. Shostak, M. Pease, "The Byzantine Generals Problem," ACM Transactions on Programming Languages and Systems, vol. 4, no. 3, pp. 382-401, 1982.
5. P. Blanchard, E. M. El Mhamdi, R. Guerraoui, J. Stainer, "Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent," Advances in Neural Information Processing Systems (NeurIPS), 2017.
6. J. S. Park, J. C. O'Brien, C. J. Cai, M. R. Morris, P. Liang, M. S. Bernstein, "Generative Agents: Interactive Simulacra of Human Behavior," arXiv:2304.03442, 2023. [arxiv.org/abs/2304.03442](https://arxiv.org/abs/2304.03442)
7. Y. Du, S. Li, A. Torralba, J. B. Tenenbaum, I. Mordatch, "Improving Factuality and Reasoning in Language Models through Multiagent Debate," arXiv:2305.14325, 2023. [arxiv.org/abs/2305.14325](https://arxiv.org/abs/2305.14325)
8. K. Greshake, S. Abdelnabi, S. Mishra, C. Endres, T. Holz, M. Fritz, "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," arXiv:2302.12173, 2023. [arxiv.org/abs/2302.12173](https://arxiv.org/abs/2302.12173)

## How to cite

B. Goldstein, "AI Village: Learners That Share Notes Get Hurt 3.6 Times Less, Until One of Them Lies," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #MultiAgentLearning #AIVillage #MultiAgentReinforcementLearning #CooperativeAIAgents #AIAgentsSharingKnowledge #SafeAILearning #AIAgentMemoryPoisoning #TrustInMultiAgentSystems #LearningFromMistakes #InformationCascade #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [ai-village.pdf](ai-village.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
