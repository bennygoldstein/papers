Working paper · AI agents and games

# AI Game Agents: One Small Program per Game, Backed by a Random-Play Safety Net

Ten games the agent has never seen, a fair live test with no restarts, and a separate world where every hurt is counted

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 13 to 19, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:54):** [![Game Safety Net explained](https://img.youtube.com/vi/Lpuqg0Zu3mM/hqdefault.jpg)](https://youtu.be/Lpuqg0Zu3mM)

## Abstract

A game-playing AI agent is dropped into a game it has never seen, with only the screen and the keys. One way to play is to let a language model write a small program for each new game. Written programs often fail, so this paper keeps random play as a safety net and asks a plain question: does one small program per game, backed by that net, beat random key presses?

On 10 open web games with a 27 billion weight open model, the written programs beat random play in **6 of 10** games after repair and in **7 of 10** in a later lab run, and the safety net kept the average well above random (**0.87 against 0.54**). Those lab runs used restarts and practice plays a live game does not allow. In a fair live test with no restarts, trying proven controllers from earlier games first gave the best run so far: **6 wins, 1 tie and 3 losses** in 10 games. A repeat of that setup won only 3, and on the hidden games of a public competition it did not help.

In a separate setting, Learn from Hurt, a learner must master 24 new worlds while every hurt is counted. Walking to the safe spot that reveals the most new squares per step cut the record from **20 hurts to 17** on two fresh sets of worlds, and a later version passed **288 of 288** runs.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** AI game agent, general game playing AI, LLM writes game code, code as policy, unseen games benchmark, random baseline, AI agent evaluation, safe exploration, frontier exploration, learning from mistakes AI, efficient AI, AI efficiency benchmarks

![A small friendly robot writes a short program on a paper scroll in front of three little arcade cabinets. A soft rope net is stretched underneath it like a circus safety net. Labels read: a new game, small program, safety net.](hero.jpg)

## 1. Introduction

Hand a child a new game and they work it out in a minute: press a few keys, watch what moves, then play on purpose. Getting an AI agent to do the same is hard. Classic game agents learn one game at a time over millions of plays [1], and a benchmark of many different games showed early on how far a general player is from a specialist [2].

Language models offer another route. Instead of learning by trial for hours, a model can look at a new game and write a small program that plays it. Programs written by language models already steer robots [3] and play open-world games [4]. But a program written in one try, for a game nobody has explained, often does nothing useful, or does worse than pressing keys at random.

So this paper keeps random play as a safety net and measures three things. Does one small program per game, backed by that net, beat random play? Does trying proven controllers from earlier games first help on a new game? And in a separate setting where every mistake is counted, does a careful way of exploring cut the number of hurts?

This paper makes three contributions:

- A measured answer on 10 unseen games: written programs with a safety net beat random play in most games in the lab, and the best fair live run won 6 of 10.

- A plain report of how much results swing between runs: the same setup won 6 games one night and 3 the next, and it did not carry over to a public competition's hidden games.

- A new record on the public Learn from Hurt test: 17 hurts across 24 new worlds, down from 20, on two fresh sets of worlds.

Learners that share notes in the same hurt-counting worlds are covered in a separate paper, AI Village. This paper does not retell it.

## 2. The test

### 2.1 Ten games the agent has never seen

We built a small game lab from open web games written for a public game-making contest. Each game runs in a browser on a clock we can pause, so the same key presses give the same score. Of 25 games tried, 11 repeated their score exactly. Ten games make up the test set. The agent sees only the screen and sends only key presses, as in the public competition the lab stands in for.

**Table 1. The game test at a glance.**

| Part | What it is |
|---|---|
| The games | 10 open web games the model was never shown before the test. The agent gets screen frames and sends keys. |
| The model | Qwen3.8-27B, an open model of 27 billion weights, run offline on one rented graphics card. |
| The baseline | Random key presses, played on the same games and the same seeds. |
| Lab runs | Each game scored on 3 seeds. The agent could restart games and use short practice plays to pick a program. |
| Fair live runs | One live 10-minute game per seed, 2 seeds per game, no restarts and no practice plays. Everything happens inside the live game. |
| Win, tie or loss | The agent's average score is compared with the average of 4 random plays. It wins or loses only when the gap is bigger than half the spread between two random plays of the same seed. Otherwise it is a tie. |
| Average place | Each game's scores are scaled from 0 to 1 within one run and averaged over the 10 games. Higher is better. It compares the players inside one run only, not one run with another. |

### 2.2 Learn from Hurt

The second setting is the public Learn from Hurt test. A learner is dropped into a simple world with paths, dangers and a goal. Nobody tells it the rules. It gets only a "hurt" signal when something bad happens and a "good" signal when something good happens. One run is a set of 24 worlds it has never seen, and the run passes only if it masters every world. The score is the total number of hurts in a run. Fewer is better.

Each check uses a fresh set of 48 world suites, run 3 times each: 144 runs per set. The middle result counts, and a record needs two fresh sets.

![A small robot with a lantern stands on a safe stone tile in a misty tiled garden, with fog hiding the far tiles and a gold star half hidden in one corner. Red lava puddles sit on a few tiles. Labels read: unseen squares, safe spot, the goal.](sweep.jpg)

*Illustration. Learning from hurt. Walking to the safe spot that reveals the most new squares per step cut the record from 20 hurts to 17 on 24 new worlds.*

## 3. Results

### 3.1 In the lab: one program per game, plus a safety net

Table 2 shows the four main lab runs. In each one, the model wrote programs for all 10 games, and we counted the games where a written program beat random play.

**Table 2. Lab runs on 10 games, 3 scoring seeds each. Average place is scaled within each run.**

| Lab run | Games where code beat random | Average place: random | Average place: code with safety net |
|---|---|---|---|
| First run: one try per game | 5 of 10 | 0.70 | 0.94 |
| First run: after repair | 6 of 10 |
| Second run: thinking off | 2 of 10 | 0.64 | 0.64 |
| Second run: thinking on | 5 of 10 | 0.79 |
| Third run: best of two copies, picked by practice | 6 of 10 | 0.51 | 0.94 |
| Fourth run: several fast drafts | 7 of 10 | 0.54 | 0.87 |

The written programs alone were uneven. After repair in the first run, they won 6 games but their average place was 0.64, below random's 0.70, because in the games they lost they often scored zero. With the safety net the average rose to 0.94. In the fourth run, several fast drafts written at once beat random in 7 of 10 games, tied for the best count in the lab, and the net lifted the average to 0.87 against random's 0.54.

**A correction.** A later lab run reached 7 of 10 games and an average place of 0.998 against 0.545. On review, that run picked and rewrote programs using about 20 short practice plays per game on a paused clock. A live game cannot be restarted, so those plays would not be available. We treat every number in Table 2 as a lab result, and we then built the fair live test below.

### 3.2 The fair live test, and the controller shelf

In the fair live test, the agent plays each game once per seed, for 10 minutes, with no restarts. Random play runs from second 0 while the first programs are written. The first working program arrived after about 60 to 100 seconds in most games.

![Bar chart of games won against random play, out of 10, in eight fair live runs: base 2, base with small changes 4, controller shelf 6, speed-up 5, more asks 3, shelf with all changes 4, shelf repeat with speed-up 3, thinking on first draft 3.](chart1.png)

*Figure 1. Games won against random play in eight fair live runs, December 14 and 15, 2026. Each run plays all 10 games on 2 seeds with no restarts. The dark bars try proven controllers from earlier games first.*

Table 3 gives the full count for each fair live run. The base run used one small program per game with the safety net and nothing else.

**Table 3. Fair live runs on the same 10 games and the same random baseline. Average place is scaled within each run.**

| Fair live run | Wins | Ties | Losses | Average place: agent vs random |
|---|---|---|---|---|
| Base | 2 | 7 | 1 | 0.855 vs 0.824 |
| Base with small changes | 4 | 5 | 1 | 0.806 vs 0.775 |
| **Controller shelf** | **6** | 1 | 3 | 0.834 vs 0.724 |
| A speed-up | 5 | 3 | 2 | 0.785 vs 0.724 |
| More asks, pick the safest program | 3 | 5 | 2 | 0.860 vs 0.847 |
| Shelf with the speed-up and more asks | 4 | 3 | 3 | 0.827 vs 0.756 |
| Shelf repeat, with the speed-up | 3 | 4 | 3 | 0.807 vs 0.789 |
| Thinking on the first draft | 3 | 5 | 2 | 0.721 vs 0.842 |

![A small robot takes a toolbox from a shelf of toolboxes marked with little game symbols and carries it to a new arcade cabinet. It will try the old tool first and keep it only if it helps. Labels read: tools from old games, try first, keep if better.](shelf.jpg)

*Illustration. The controller shelf. Programs that worked in earlier games are tried first on a new game. In its best fair run this won 6 of 10 games, but a repeat won 3.*

Trying proven controllers from earlier games first gave the most wins of any run: 6 wins, 1 tie and 3 losses, with the games played in a shuffled order. Controllers carried over from other games became the best program in some new games. Table 4 shows every game in that run.

**Table 4. The controller shelf run, game by game. Scores are averages; the agent played 2 live games per game, random played 4.**

| Game | Random play | Agent | Result |
|---|---|---|---|
| junojs | 2,785.5 | 6,540 | win |
| far_from_ground_control | 72.75 | 435.5 | win |
| stay_off_the_line | 1,347.25 | 2,459.5 | win |
| backspace_figadore | 20.5 | 61.5 | win |
| roads | 984.25 | 1,172.5 | win |
| super_section | 29,328.5 | 31,658.5 | win |
| falling_down | 48.75 | 39 | tie |
| captain_katamov | 1,750 | 700 | loss |
| radius_raid | 217.5 | 132.5 | loss |
| glitched_15 | 7.5 | 4 | loss |

The run that stacked the shelf with every other change won fewer games, 4, but set the highest single scores we saw on two games: 7,271 on junojs and 38,279 on super_section. Thinking on the first draft made things worse: it slowed the first program, and the agent's average place fell below random, 0.721 against 0.842.

### 3.3 Learn from Hurt: from 20 hurts to 17

Before this step, the record learner took 20 hurts to master 24 new worlds. Walking to the safe spot that reveals the most new squares per step, instead of the nearest unexplored spot, cut that to 17. Table 5 compares the two on the same fresh sets.

**Table 5. Learn from Hurt, middle hurts per run of 24 worlds on fresh sets of 48 suites (144 runs per set). Fewer is better.**

| Fresh set | Earlier record learner | Sweep to the most new squares | Runs passed (sweep) |
|---|---|---|---|
| Set 1 | 20 (mean 20.1) | **17** (mean 18.5) | 141 of 144 |
| Set 2 | 19 (mean 19.8) | **17** (mean 17.5) | 143 of 144 |
| Set 3, later version | 20 | **17** (mean 17.2) | 144 of 144 |

![Bar chart of middle hurts per run of 24 worlds on three fresh sets: earlier record learner 20, 19 and 20; sweep to the most new squares 17, 17 and 17.](chart2.png)

*Figure 2. Learn from Hurt, middle hurts per run of 24 new worlds on three fresh sets, December 14 and 15, 2026. Set 3 uses the later version of the sweep.*

The first two sets gave the record of 17, with 284 of 288 runs passed. A later version kept 17 hurts and passed every run: 144 of 144 on the set where the hardest world had been found, and 144 of 144 on Set 3, so **288 of 288** over the two record sets. On a further fresh set it again scored 17, with 432 of 432 runs passed over three sets. The full record history, from our first learner's 71 hurts to 17, is on the Learn from Hurt paper.

## 4. What did not hold up, and limits

![A small robot holding dice stands between two identical arcade cabinets. The stack of blocks above the first is tall, six blocks, and the stack above the second is short, three blocks: the same setup gave two different results. Labels read: first run, repeat run, luck spread.](noise.jpg)

*Illustration. Luck between runs. The same setup can win 6 games one night and 3 the next, so a gain smaller than about 2 wins in 10 is not a real gain.*

- **The 6 wins did not repeat.** A later run of the shelf setup, with a speed-up added, won 3 games, tied 4 and lost 3. Across our fair live runs the count of wins moves by about 2 out of 10 from run to run, so most of the differences in Table 3 sit inside that spread.

- **The shelf did not help on a public competition's hidden games.** On the hidden games of a public Kaggle game-agent competition, our entry without the shelf scored 0.379, and with the shelf it scored 0.355 and 0.362. Five plays of the same entry without the shelf scored 0.340 to 0.405 (mean 0.377), so all three sit inside that luck range.

- **Games where the written program lost to random.** In the shelf run the agent lost captain_katamov (700 against 1,750), radius_raid and glitched_15. In the first lab run the repaired programs scored zero on three games where random play scored something: captain_katamov, glitched_15 and radius_raid. In the second lab run with thinking off, the programs beat random in only 2 games, against 6 in the first run with the same setting.

- **Thinking was too slow.** With thinking on, the model took about 375 seconds per program against 72 seconds for a short ask. In one lab run with thinking on for all games at once, 5 of 10 games got no working program in time. In another, 8 of 20 thinking asks timed out.

- **Other things tried gave nothing.** Switching between programs during play beat random in only 4 of 10 games. A generic way to find the player on the screen held in only 54% of checks, close to a coin flip. Judging programs by their own predicted scores did not work: the match between predicted and real score was -0.14. A later check that a new program must pass before it gets the keys scored 0.339 on the competition, below the base.

- **Lab limits.** All game results use one model, 10 games and only 2 or 3 seeds per game. When we tried 10 new games, the lab could read the score in only 1 of them, so it can only measure the original 10.

- **The sweep had a weak spot.** On one test set, the first version of the sweep got stuck in a single hard world in 2 runs, with more than 1,150 hurts in each, so its mean was 33.9 even though the middle stayed at 17. A safety stop for looping did not fix it. The later version did.

- **Learn from Hurt ideas that gave nothing.** Being extra wary of risky squares while exploring: 20 against 20. Never testing an unknown move on a risky square: 19 against 19. Other ways to score the sweep: 18 against 18. A rule to break out of loops: worse, mean 36.0. Limiting the sweep to a smaller region: 17 against 17. Each was measured on one fresh set.

## 5. Related work

Deep reinforcement learning showed that one agent design can learn many Atari games from the screen [1], building on the Arcade Learning Environment, a test bed of many games for general agents [2].

Language models that write code to control a robot [3] and agents that write and keep a library of skills in an open-world game [4] are the closest published ideas to one small program per game and to a shelf of proven controllers. The idea that a test of general skill should use tasks the system has never seen, and count how much experience it needs, is argued in [5].

Learn from Hurt sits in the field of safe exploration in reinforcement learning, surveyed in [6]. Walking toward the edge between known and unknown space is a classic idea from robot mapping [7]. Our result measures one form of it in worlds where every mistake is counted.

## 6. What comes next

- Repeat the shelf setup over more seeds, so a real gain can be told apart from the 2-win luck spread.

- Build score readers for more games, so the lab can measure games beyond the first 10.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

An agent that writes one small program for each new game, and keeps random play as a safety net, beat random play in most of our 10 lab games: 6 of 10 after repair and 7 of 10 with several fast drafts, with the net lifting the average place from 0.54 to 0.87. In the fair live test with no restarts, trying proven controllers from earlier games first gave the best run, 6 wins, 1 tie and 3 losses. That run did not repeat, and it did not help on the hidden games of a public competition, so we report it as a best run inside a 2-win luck spread, not a settled gain. In the separate Learn from Hurt test, walking to the safe spot that reveals the most new squares per step cut the record from 20 hurts to 17 on fresh worlds, and a later version passed every one of 288 runs.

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

1. V. Mnih, K. Kavukcuoglu, D. Silver, A. Graves, I. Antonoglou, D. Wierstra, M. Riedmiller, "Playing Atari with Deep Reinforcement Learning," arXiv:1312.5602, 2013. [arxiv.org/abs/1312.5602](https://arxiv.org/abs/1312.5602)
2. M. G. Bellemare, Y. Naddaf, J. Veness, M. Bowling, "The Arcade Learning Environment: An Evaluation Platform for General Agents," arXiv:1207.4708, 2012. [arxiv.org/abs/1207.4708](https://arxiv.org/abs/1207.4708)
3. J. Liang, W. Huang, F. Xia, P. Xu, K. Hausman, B. Ichter, P. Florence, A. Zeng, "Code as Policies: Language Model Programs for Embodied Control," arXiv:2209.07753, 2022. [arxiv.org/abs/2209.07753](https://arxiv.org/abs/2209.07753)
4. G. Wang, Y. Xie, Y. Jiang, A. Mandlekar, C. Xiao, Y. Zhu, L. Fan, A. Anandkumar, "Voyager: An Open-Ended Embodied Agent with Large Language Models," arXiv:2305.16291, 2023. [arxiv.org/abs/2305.16291](https://arxiv.org/abs/2305.16291)
5. F. Chollet, "On the Measure of Intelligence," arXiv:1911.01547, 2019. [arxiv.org/abs/1911.01547](https://arxiv.org/abs/1911.01547)
6. J. García, F. Fernández, "A Comprehensive Survey on Safe Reinforcement Learning," Journal of Machine Learning Research 16, 2015.
7. B. Yamauchi, "A Frontier-Based Approach for Autonomous Exploration," IEEE International Symposium on Computational Intelligence in Robotics and Automation, 1997.

## How to cite

B. Goldstein, "AI Game Agents: One Small Program per Game, Backed by a Random-Play Safety Net," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #AIGameAgent #GeneralGamePlayingAI #LLMWritesGameCode #CodeAsPolicy #UnseenGamesBenchmark #RandomBaseline #AIAgentEvaluation #SafeExploration #FrontierExploration #LearningFromMistakesAI #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [game-safety-net.pdf](game-safety-net.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
