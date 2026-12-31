Working paper · Safe AI learning and learning from few mistakes

# Learn from Hurt: An AI That Masters New Worlds With Fewer and Fewer Mistakes

Twenty-four worlds it has never seen, no rules given, only a hurt signal and a good signal, and a score that fell from 71 hurts to 17 in six days

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 9 to 15, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:55):** [![Learn from Hurt explained](https://img.youtube.com/vi/svwnT0yk5FA/hqdefault.jpg)](https://youtu.be/svwnT0yk5FA)

## Abstract

A robot cannot crash a thousand times while it learns. This paper is about learning safely: working out a brand-new place with as few mistakes as possible. In the Learn from Hurt test, an AI learner is dropped into small game worlds it has never seen. Nobody tells it the rules. It gets only a "hurt" signal when something bad happens and a "good" signal when something good happens. It must master **24 new worlds**, and its score is the number of hurts it takes on the way.

Over six days in December 2026 the result got better and better. Our first learner, built December 9, took **71 hurts** and failed to master at least one world in 28 of 48 runs. On December 12 a new learner mastered every world in all 48 runs, with **51.5**. On December 14 the number fell to 31 and then to 20. On December 15 it reached **17 hurts, about 0.7 per world, with all 24 worlds mastered in 288 of 288 runs**.

That is 76% fewer hurts than the first learner. In a run of the record learner, 46% of the worlds were mastered without a single hurt. A plain trial-and-error learner on the same kind of worlds took more than 7,500 hurts and still did not master them all.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** safe AI learning, safe reinforcement learning, learning from mistakes AI, safe exploration, AI that learns from pain, reinforcement learning with few mistakes, sample efficient learning, AI safety benchmark, grid world test, unseen worlds, efficient AI, AI efficiency benchmarks

![A small friendly robot steps from tile to tile across a square-tiled garden, bending its path around tiles that glow red like hot coals. A golden tile shines in the far corner. Labels read: hurt, good, a new world.](hero.jpg)

## 1. Introduction

Living things learn from pain and pleasure. A child touches a hot stove once, not a hundred times.

Most AI learners are not like that. The usual way to teach a machine by trial and error is to let it fail again and again until it stops failing [1]. In a computer game a failure is free. In the real world it is a broken arm or a dented car. A robot or a self-driving car cannot crash a thousand times while it learns, and learning safely from very few mistakes is one of the big open problems in AI and robotics [2, 3].

So this paper counts what is usually ignored. The question is not only "did it learn?" but "how often did it get hurt while learning?" Every mistake has a price, and the price is the score.

This paper makes three contributions:

- A plain test of safe learning, with one number anyone can understand: hurts taken while mastering 24 new worlds.

- A measured climb on that test, from 71 hurts to 17 in six days, with every step dated and checked on worlds the learner had never seen.

- A report of where the remaining hurts come from, and of the ideas that gave nothing.

Two companion papers use the same worlds. AI Village asks what happens when four learners share notes. AI Game Agents tells the story of the last step, from 20 hurts to 17. This paper is about one learner on its own, and the whole line of results.

## 2. The test

Each world is a small board of squares with walls, dangers and one goal. Some worlds have guards that strike on a rhythm. Some have a hunger clock: take too long to reach the goal and that hurts too. A few hide a surprise, such as ice that makes you slide or a pad that moves you somewhere else.

The learner sees only the squares right around it, as code numbers, and has a few buttons. It is not told which button does what, or which kind of square is dangerous. Those meanings are shuffled again in every world, so nothing it knew about one world gives away the next. Table 1 gives the rest.

**Table 1. The Learn from Hurt test at a glance.**

| Part | What it is |
|---|---|
| One run | A set of 24 worlds the learner has never seen: 6 plain, 6 with guards, 5 with a hunger clock, 4 with both, 2 with moving pads and 1 with ice. |
| The signals | "Hurt", "good" or nothing. A hurt or a good ends the try, and the learner starts again from another square. |
| A fresh start | The learner begins each world knowing nothing about it. Nothing is carried over from the world before. |
| Mastered | The learner says when it is ready. Learning is then switched off and it sits an exam: 40 tries from different starting squares. It must reach the goal without a hurt in at least 36 of the 40, and do well from every type of start, not only the easy ones. It may sit the exam at most 3 times. |
| Passing a run | All 24 worlds must be mastered. Miss one and the run fails. |
| The score | Every hurt in the run, in learning and in exams, added up. Fewer is better. |

**Why mastery comes first.** A learner that never moves would never touch danger. So the exam has to be passed before the hurts count for anything. In the clock worlds, standing still hurts as well.

**How a result is checked.** One lucky run proves nothing. Each check uses many new sets of 24 worlds, and every set is played 3 times. The middle score of the passing runs is reported, not the best one. Old and new learners play the same worlds, so an easy set cannot pass for a better learner. From December 14 on, each record was measured on two separate groups of sets.

**A note on "feelings".** Nobody today can measure whether a machine truly feels anything, and this test does not try. It measures what the learner does with the signal.

![A small robot stands behind a wooden desk with five plain unmarked buttons and is unsure which one to press. A red lamp sits on the left and a golden lamp on the right. Labels read: hurt lamp, good lamp, buttons, no manual.](signals.jpg)

*Illustration. All the learner gets: a few buttons with no manual, one signal for hurt and one for good.*

## 3. Results

### 3.1 How hard is it?

Table 2 shows how some simple players do on two sets of 24 worlds.

**Table 2. Simple players on two hidden sets of 24 worlds, December 9, 2026. One run per set.**

| Player | Worlds mastered | Total hurts |
|---|---|---|
| Stands still | 0 and 0 of 24 | 1,260 and 1,260 |
| Presses buttons at random | 0 and 0 of 24 | 3,112 and 3,192 |
| Plain trial and error (Q-learning [4]) | 18 and 20 of 24 | 7,533 and 7,837 |
| A more careful trial-and-error learner | 20 and 18 of 24 | 7,484 and 8,712 |
| Our first learner | 24 and 24 of 24 | 75 and 76 |
| A guide that is handed the full map | 24 and 24 of 24 | 0 and 0 |

Classic trial and error learns most of these worlds, but it pays with thousands of hurts. Our first learner took about 100 times fewer. The guide with the map took none, so the cost is all in the finding out.

### 3.2 From 71 hurts to 17

The first learner looked good on two sets. Over 48 runs on new worlds it cracked: it mastered everything in only 20, and in its better half of those sets the middle score was 71. Figure 1 shows what came next.

![Bar chart of hurts per set of 24 new worlds, lower is better: first learner 71 with 20 of 48 runs passed, then records of 51.5 on December 12, 31 on December 14, 20 on December 14 and 17 on December 15, 2026.](chart1.png)

*Figure 1. Every result in the Learn from Hurt line, December 2026. Each score is the middle result on world sets the learner had never seen. The first learner was built December 9 and measured on the same sets as Record 1.*

Table 3 puts each new learner next to the one before it **on the same worlds**.

**Table 3. Each step, old learner against new learner on the same fresh worlds. Middle hurts per run of 24 worlds.**

| Step | Old learner | New learner | Runs passed (new) | Fewer hurts |
|---|---|---|---|---|
| First learner to Record 1 | 71 and 93 | 51.5 and 51 | 48 of 48 | 27% and 45% |
| Record 1 to Record 2 | 51 and 52 | 31 and 31 | 144 of 144 | 39% and 40% |
| Record 2 to Record 3 | 30 and 30 | 20 and 20 | 141 of 144 | 33% and 33% |
| Record 3 to Record 4 | 20 (one group) | 17 | 144 of 144 | 15% |

The two numbers in a cell are two separate groups of world sets. In the first three rows the gain showed up in both. The last row uses a slightly improved form of the 20-hurt learner as the old one, and shows one group.

### 3.3 First, master everything

The step from 71 to 51.5 was mostly about not failing. We took the learner's failures one at a time, found the kind of world that caused them, and tried again on new worlds. In the night of December 11 to 12, passing runs on worlds never used before went 45 of 48, 42, 44, 46, 48, 47 and finally 48 of 48. The first learner passed between 18 and 27 of 48 on the same seven groups.

We then ran the finished learner on every group but one, 112 sets of 24 worlds, 3 runs each. It passed **336 of 336 runs**. The first learner passed 159 of the same 336. Many of those sets had helped us find the failures, so the real proof is the 48 of 48 on new worlds.

### 3.4 Where the hurts went

There are two kinds of hurt. A mistake is a step into danger. A clock hurt means the learner ran out of time before it found the goal. Figure 2 splits them.

![Stacked bar chart of mean hurts per set of 24 worlds, split into mistakes and clock hurts: 26.8 and 24.0 for the 51.5 learner, 19.0 and 11.7 for the 31 learner, 11.8 and 8.8 for the 20 learner, 10.6 and 6.6 for the 17 learner.](chart2.png)

*Figure 2. Mistakes and clock hurts per run of 24 worlds. These are means, so the totals differ a little from the middle scores.*

Both kinds fell at every step in Figure 2, but not evenly. From 51.5 to 31, clock hurts were cut in half (24.0 to 11.7). From 20 to 17 nearly all the gain was on the clock: on the same worlds, clock hurts went from 9.7 to 6.6 per run while mistakes went only from 11.2 to 10.6.

![A small robot hurries along a stone path toward a glowing golden door, past a large hourglass that is running low. A patch of red thorny plants grows on the other side of the path. Labels read: time running out, danger, the goal.](clock.jpg)

*Illustration. Two ways to get hurt: step into danger, or run out of time before finding the goal.*

Table 4 shows the same change by kind of world. Every kind got safer.

**Table 4. Mean hurts per world, by kind of world. Each learner on its own fresh sets.**

| Kind of world | 51.5-hurt learner (72 runs) | 17-hurt learner (144 runs) |
|---|---|---|
| Plain | 0.97 | 0.35 |
| Guards | 1.25 | 0.52 |
| Hunger clock | 3.58 | 0.96 |
| Guards and hunger clock | 4.05 | 1.40 |
| Moving pads | 0.99 | 0.35 |
| Ice | 1.43 | 0.88 |

### 3.5 Worlds learned without a single hurt

The 51.5-hurt learner mastered 3.9% of its worlds with no hurt at all. For the 31-hurt learner it was 27%, for the 20-hurt learner 41%, and for the 17-hurt learner **46%** (1,592 of 3,456 worlds). Another 41% cost exactly one hurt.

It is quick, too: about 570 button presses for a typical world, including the 40 tries of the exam.

![Two small robots each stand beside a golden flag at the end of a garden path. The robot on the left wears several little bandages and the one on the right is clean and shiny. Labels read: before, now, no hurts.](untouched.jpg)

*Illustration. Same goal, fewer bandages. The record learner mastered 46% of its new worlds without a single hurt.*

## 4. Record history

From December 9 to 15, 2026, a learner that failed most of its runs became one that passed every run with 17 hurts.

**Table 5. Every Learn from Hurt result, with dates. One run is a set of 24 worlds the AI has never seen.**

| Date | Result | Hurts | Runs passed (all 24 worlds mastered) | How it was checked |
|---|---|---|---|---|
| Wednesday, December 9, 2026 (first built) | Our first learner, for comparison | 71 | 20 of 48 | Run on the same world sets as Record 1. It did not pass: in 28 of the 48 runs it failed to master at least one world. |
| Saturday, December 12, 2026 | Record 1 | 51.5 | 48 of 48 | World sets it had never seen before. |
| Monday, December 14, 2026 | Record 2 | 31 | 144 of 144 | Two world sets it had never seen before, 31 hurts on each. |
| Monday, December 14, 2026 | Record 3 | 20 | 141 of 144 | Two world sets it had never seen before, 20 hurts on each. |
| Tuesday, December 15, 2026 | Record 4, the current record | **17** | 288 of 288 | Two world sets of 48 suites each, 17 hurts on each. |

In this table a "world set" is a whole group of suites, and a suite is 24 worlds. The rules were a first draft, open to change when a test could be made fairer. The score never changed: total hurts, lower wins, the middle run counts.

## 5. What did not hold up, and limits

- **The 20-hurt record missed three runs.** It passed 141 of 144. A more careful version passed all 72 of its runs, but took 22 hurts where the record learner took 20 on the same worlds.

- **Perfect scores can slip.** The 51.5-hurt and 31-hurt learners each passed only 70 of 72 runs on a later group.

- **Ideas that gave nothing.** Three versions that asked for the exam sooner scored 51 against 51. Exploring to learn as much as possible also stayed at 51, but the mean rose from 50.8 to 65.5 and one of 72 runs failed. Two more ways to explore scored 31 against 31, and taking a risk when a try is already lost scored 20 against 20. Ideas tried around the 17-hurt learner are listed in AI Game Agents.

- **The first 17 had a weak spot.** It passed 284 of 288 runs, scored 18 on a third group of worlds, and got badly stuck in one hard world. The version in Table 5 fixed that.

- **One of the two groups behind 288 of 288 was not new to us.** The hard world was found there, and the fix was built with it in mind. The other group was new, and one more new group also gave 17, with 144 of 144 passed.

- **The middle score covers passing runs only.** This is kind to the first learner: with its failed runs counted, its middle scores of 71 and 93 become 85.5 and 114.5. For the records it changes almost nothing.

- **Single runs still vary.** On the new group of 144 runs, the 17-hurt learner took between 10 and 40 hurts, and its worst single world cost 27.

- **Surprises did not catch cheats.** We hoped the ice and pad worlds would expose players tuned to known worlds. They cost every player 1 or 2 hurts and exposed nobody. Shuffling the meanings did: in an early version of the test, hand-tuned rules mastered 21 of 24 practice worlds, then 3 and 2 of 24 hidden ones.

- **Some worlds were swapped out.** Every world is tried before use, and one that our first learner could not master in any trial run is replaced. This may leave out a few very hard ones.

- **Small worlds, our own test.** The learners are small hand-written programs, not language models. We built both the worlds and the exam, and nothing here has been shown on a real robot.

## 6. Related work

Learning by trial and error has a long history, set out in the textbook by Sutton and Barto [1]. Q-learning, the classic method in our Table 2, comes from Watkins and Dayan [4]. Such methods are usually judged on the final player, not on what the learning cost.

Safe exploration asks about that cost. Amodei and colleagues [2] named it as one of the concrete problems in AI safety, and Garcia and Fernandez [3] surveyed the field. Ray, Achiam and Amodei [5] argued that harm should be counted over the whole of training, and built a set of robot tasks to do it. Leike and colleagues [6] made small grid worlds that each test one kind of unsafe behavior.

A second line asks how quickly a system learns something new. One Atari setting [7] limits a learner to about two hours of play per game. Chollet [8] argued that intelligence should be measured by how well a system picks up new skills.

Learn from Hurt puts the two together: new worlds, proven mastery, and one number, how often the learner got hurt.

## 7. What comes next

- **The hurts that are left.** When the score was 20, about 3.5 hurts per run came before the learner knew what any button did, mostly on the very first press of a world. Those are hard to avoid. The rest are worth chasing.

- **Larger worlds, then robots.** Bigger boards with more dangers come first, then a simulated robot, where a hurt is a fall.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 8. Conclusion

A learner that is told nothing, and feels only "hurt" and "good", can now master 24 worlds it has never seen with 17 hurts, about 0.7 per world. It did so in 288 of 288 runs. Our first learner, six days older, took 71 and failed more than half of its runs.

The order of the work mattered. First we made the learner master every world, every time. Then we made it cheaper in hurts. Learning is also about what it costs on the way.

## 9. About Benny Labs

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

1. R. S. Sutton, A. G. Barto, "Reinforcement Learning: An Introduction," second edition, MIT Press, 2018.
2. D. Amodei, C. Olah, J. Steinhardt, P. Christiano, J. Schulman, D. Mané, "Concrete Problems in AI Safety," arXiv:1606.06565, 2016. [arxiv.org/abs/1606.06565](https://arxiv.org/abs/1606.06565)
3. J. García, F. Fernández, "A Comprehensive Survey on Safe Reinforcement Learning," Journal of Machine Learning Research, vol. 16, pp. 1437-1480, 2015.
4. C. J. C. H. Watkins, P. Dayan, "Q-learning," Machine Learning, vol. 8, pp. 279-292, 1992.
5. A. Ray, J. Achiam, D. Amodei, "Benchmarking Safe Exploration in Deep Reinforcement Learning," OpenAI, 2019.
6. J. Leike, M. Martic, V. Krakovna, P. A. Ortega, T. Everitt, A. Lefrancq, L. Orseau, S. Legg, "AI Safety Gridworlds," arXiv:1711.09883, 2017. [arxiv.org/abs/1711.09883](https://arxiv.org/abs/1711.09883)
7. L. Kaiser, M. Babaeizadeh, P. Milos, B. Osinski, and others, "Model-Based Reinforcement Learning for Atari," arXiv:1903.00374, 2019. [arxiv.org/abs/1903.00374](https://arxiv.org/abs/1903.00374)
8. F. Chollet, "On the Measure of Intelligence," arXiv:1911.01547, 2019. [arxiv.org/abs/1911.01547](https://arxiv.org/abs/1911.01547)

## How to cite

B. Goldstein, "Learn from Hurt: An AI That Masters New Worlds With Fewer and Fewer Mistakes," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #SafeAILearning #SafeReinforcementLearning #LearningFromMistakesAI #SafeExploration #AIThatLearnsFromPain #ReinforcementLearningWithFewMistakes #SampleEfficientLearning #AISafetyBenchmark #GridWorldTest #UnseenWorlds #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [learn-from-hurt.pdf](learn-from-hurt.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
