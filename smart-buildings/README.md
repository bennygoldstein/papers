Working paper · Smart buildings and HVAC control

# Who Pays for a Bad Sensor: Smart Building Controllers That Win on Clean Data Can Break First

Five heating and cooling controllers, ten buildings, broken sensors in one room in ten, and 32 hold-out buildings never used for tuning

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 13 to 19, 2026 · The results are shown here; the full method is open for licensing

 

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (1:45):** [![Smart Buildings explained](https://img.youtube.com/vi/z8yWf5xWP_o/hqdefault.jpg)](https://youtu.be/z8yWf5xWP_o)

## Abstract

A heating and cooling controller for a building is usually judged in a simulator where every sensor tells the truth. In real buildings sensors freeze and drift, and valves stick. This paper asks a plain question: does the controller that wins on clean data still win when a few sensors break, and who pays when they do?

We ran five controllers on 10 building scenarios of 14 days each in the open simulator of the NeurIPS 2026 Smart Buildings Challenge, clean and with a fault in 10% of the rooms. The controller with the best clean score became **about 3 times worse** when those rooms had a stuck sensor (0.010309 to 0.030688, lower is better), while the runner-up got 74% worse. The ranking flipped. Comfort made up 69% to 99% of the extra loss, and the room with the broken sensor took **92%** of it.

A simple guard that copies the commands of healthy rooms on the same air unit removed **55% to 75%** of the stuck-sensor loss on four controllers, with no change to their clean scores. On the tuning side, a warm-up lead and a hot-water setting beat the default on all four checks, clean and noisy, on the main set and on 32 hold-out buildings. Industry-style levers stacked on top reached **3.7% better on the main set and 6.0% better on the hold-out set**. Two things did not hold up: a tuning that won by 2.5% on clean sensors lost 3.6% once the sensors had realistic noise, and our lab gains did not carry over to the public leaderboard.

Every number here was tested and measured by Benny Labs in December 2026. The results are shown here; the full method is open for licensing.

**Keywords:** smart building HVAC control, HVAC sensor fault, stuck temperature sensor, fault tolerant building control, building energy simulation, HVAC controller benchmark, NeurIPS Smart Buildings Challenge, ASHRAE Guideline 36, hot water reset, morning warm-up HVAC, efficient AI, AI efficiency benchmarks

![A cut-away office building with six rooms on one shared air duct, where small robots work comfortably in five rooms. In the sixth room the wall thermometer is cracked and the robot shivers under a blanket by a frosted window. Labels read: shared air unit, stuck sensor, cold room.](hero.jpg)

## 1. Introduction

An office building has a thermometer in every room. A controller reads them every few minutes and decides how much warm or cool air each room gets, how hot the heating water should be, and when to start warming up before people arrive.

Readings are not always right. A sensor can freeze on one value, read a degree too warm, or drift a little each day. A valve can stick shut. Engineers have studied how to find faults like these in buildings for decades [1, 2]. Yet controllers are usually ranked on clean simulations, which quietly assumes that the best clean controller is also the one you want when something breaks.

We tested that assumption, and it did not hold. We also asked who pays when a sensor breaks, and which tuning gains survive noisy sensors and new buildings.

This paper makes three contributions:

- A fault test of five controllers on the same scenarios, clean and with seven kinds of fault, showing that the controller with the best clean score is the most fragile one under stuck sensors: about 3 times its clean loss.

- A split of the extra loss by cause and by room. Comfort is 69% to 99% of it, and 92% falls on the room with the broken sensor.

- A tuning study where every gain had to hold on noisy sensors and on 32 hold-out buildings. A warm-up lead and a hot-water setting passed all four checks, and industry-style levers stacked to 6.0% on the hold-out set.

## 2. The test

### 2.1 The simulator and the score

All runs used the open building simulator of the NeurIPS 2026 Smart Buildings Challenge, a public contest on Kaggle. Every 5 minutes one control program reads the sensors and sets the air handlers, the hot-water plant, and a damper and reheat valve in every room. The public rules score each step as a weighted sum of three penalties: 0.6 for discomfort, 0.2 for energy cost and 0.2 for carbon. The score is the average loss per step. Zero would be perfect, and **lower is better**.

The simulator is repeatable: CtrlX scored 0.010417472 on the clean scenarios both times we ran it.

### 2.2 What a fault is

In each faulty run, 10% of the rooms in every building got one fault from hour 30 onward, and kept it to the end. One fault type was tested at a time: a stuck sensor that freezes on its last reading, a sensor that reads 1 K too warm, a sensor that drifts by 0.2 K a day, a reheat valve stuck shut, a valve stuck half open, a damper stuck at its minimum, and a damper stuck open.

### 2.3 Clean runs, noisy runs and the hold-out set

Perfect sensors flatter a controller, so we also ran a realistic sensor setting with 0.05 K of noise and readings rounded to 0.1 K. Noise alone made CtrlX 10% worse (0.011427 against 0.010417).

Tuning can overfit, like a student who learns the answers to one practice exam. So every tuning gain was checked on a hold-out set of 32 generated buildings never used to choose any setting.

**Table 1. The test at a glance.**

| Part | What it is |
|---|---|
| Simulator | The open simulator of the NeurIPS 2026 Smart Buildings Challenge, 5-minute steps |
| Main set | 10 building and weather scenarios of 14 days each, the same for every controller |
| Hold-out set | 32 generated buildings, never used for tuning |
| Score | Average loss per step: 0.6 discomfort, 0.2 energy cost, 0.2 carbon. Lower is better |
| Controllers | Heat-balance (public score 0.00948), CtrlX (open, public score 0.00983), Controller W, Zonal, a public predictive controller (public score 0.00943), and a simple rule as a floor |
| Faults | One of seven types in 10% of rooms, from hour 30 to the end |
| Sensors | Perfect, or 0.05 K noise and 0.1 K rounding |

## 3. Results

### 3.1 The best clean controller is the most fragile

Table 2 gives every controller under every fault on the main set. On clean data the heat-balance controller is best, at 0.010309, about 1% ahead of CtrlX. With stuck sensors in 10% of rooms it scored 0.030688: **about 3 times its clean loss**, or 198% worse. CtrlX, Controller W and Zonal each got 71% to 74% worse, so all three overtook it. The public predictive controller held up best of all at 55% worse, even though it was not the best on clean data in our runs.

**Table 2. Score on the 10-scenario main set, clean and with a fault in 10% of rooms. Lower is better. Bold marks the best controller in each column.**

| Controller | Clean | Stuck sensor | 1 K bias | Drift | Valve shut | Valve half | Damper min | Damper open |
|---|---|---|---|---|---|---|---|---|
| Heat-balance | **0.010309** | 0.030688 | **0.011314** | **0.011442** | 0.028310 | 0.012213 | **0.014828** | **0.011343** |
| CtrlX | 0.010417 | 0.018120 | 0.011368 | 0.011494 | 0.027392 | 0.012177 | 0.015646 | 0.011811 |
| Controller W | 0.010673 | 0.018245 | 0.011554 | 0.011674 | **0.026387** | 0.012259 | 0.016181 | 0.012237 |
| Zonal | 0.010733 | 0.018471 | 0.011548 | 0.011678 | 0.027659 | **0.012164** | 0.014894 | 0.011972 |
| Public predictive | 0.010497 | **0.016303** | other faults not run |
| Simple rule (floor) | 0.080830 | 0.091123 | 0.081328 | 0.079481 | 0.106767 | 0.091104 | 0.076376 | 0.081581 |

![Grouped bar chart of clean and stuck-sensor scores, lower is better: heat-balance 0.0103 clean and 0.0307 stuck, plus 198 percent; CtrlX 0.0104 and 0.0181, plus 74 percent; Controller W 0.0107 and 0.0182, plus 71 percent; Zonal 0.0107 and 0.0185, plus 72 percent; public predictive 0.0105 and 0.0163, plus 55 percent.](chart1.png)

*Figure 1. Clean and stuck-sensor scores for five controllers on the same 10 scenarios. The controller with the best clean score loses the most when sensors stick. The percent under each name is the rise from its own clean score.*

With a valve stuck shut, Controller W was best (0.026387) and heat-balance was the worst of the four (0.028310). Small, steady errors behaved differently: with a 1 K bias or a slow drift every controller lost only 8% to 11%, and heat-balance stayed in front. The faults that hurt are the ones where a room stops responding.

### 3.2 Who pays: the broken room

We split the extra loss two ways. By part of the score, faults cost comfort, not energy. On clean runs comfort is a tiny share of the score: for CtrlX it was 0.000054 of 0.010417, about half a percent. Under faults it became most of the extra loss (Table 3).

**Table 3. Share of each fault's extra loss that is discomfort, main set.**

| Controller | Stuck sensor | 1 K bias | Valve shut | Damper min |
|---|---|---|---|---|
| Heat-balance | 69% | 94% | 92% | 73% |
| CtrlX | 90% | 93% | 94% | 85% |
| Controller W | 99% | 92% | 97% | 86% |
| Zonal | 81% | 92% | 95% | 78% |

The exception is heat-balance with stuck sensors: 21% of its extra loss was energy and 10% carbon, extra heat spent on rooms whose readings never changed.

By room, we measured CtrlX with stuck sensors, counting discomfort as kelvin-hours outside 20 to 24 °C between 7:00 and 18:00. The room with the broken sensor took 92% of the extra discomfort, about 114 K-h per room. Rooms on the same air unit took about 4% (1.1 K-h per room), and all other rooms about 3% (1.1 K-h per room). Stuck rooms ran 0.5 K warmer on average, but the range by building was from 1.5 K too cold to 3.5 K too warm.

![Horizontal bar chart of where the extra discomfort from stuck sensors goes, for CtrlX: the broken room 92 percent, about 114 kelvin-hours per room; neighbours on the same air unit 4 percent, 1.1 kelvin-hours per room; other rooms 3 percent, 1.1 kelvin-hours per room.](chart2.png)

*Figure 2. Who pays for a bad sensor. Almost all of the extra discomfort stays in the room whose sensor is stuck. The shares add to 99% because of rounding.*

![A balance scale holds a tall heavy stack of blocks beside a tiny room with a cracked thermometer, and two very small stacks beside ordinary rooms. A small robot with a clipboard studies the heavy side. Labels read: broken room, neighbours, other rooms.](broken-room.jpg)

*Illustration. Who pays. When a sensor sticks, almost all of the extra discomfort stays in the room with the broken sensor.*

We had expected more spill-over through the shared air unit. In this simulator it was small. The cost of a bad sensor falls on the person sitting under it, so a fix should start with that room.

### 3.3 Copying healthy neighbours

When a room's sensor is stuck, a simple guard that has the room copy the commands given to healthy rooms on the same air unit removed **55% to 75%** of the stuck-sensor loss on four controllers (heat-balance 0.030688 to 0.015450, CtrlX 0.018120 to 0.013913), with clean scores unchanged to six decimal places, and it brought the fragile controller from 3.0 times its clean loss to 1.5 times.

![Three small rooms share one duct. The robot in the middle room has a thermometer with a stopped needle and copies the dial settings that two healthy neighbours hold up through the doors. Labels read: dead sensor, healthy neighbours, copied setting.](neighbours.jpg)

*Illustration. A dead sensor can borrow. Copying what healthy rooms on the same air unit are told to do removed most of the stuck-sensor loss.*

A stuck valve is a harder case, because no command can open it. The best result we measured there removed only 25% to 31% of the extra loss.

### 3.4 Tuning that survives noise

Next we tuned the heat-balance controller one setting at a time. Two changes stood out: the hot-water supply temperature and the warm-up lead, which is how early each room starts warming before people arrive. A first combination, B, was 2.5% better than the default on clean sensors (0.010055 against 0.010309) and 4.0% better on the hold-out set (0.005085 against 0.005297).

Then we turned on realistic sensor noise, and B lost. It was 3.6% worse than the default on the main set (0.010979 against 0.010594) and 3.7% worse on the hold-out set. One part of B made the controller react faster to disturbances, and with noisy sensors it chased the noise. A narrower setting, D, kept only the hot-water and warm-up-lead changes. D beat the default on all four checks (Figure 3).

![Bar chart of the change in loss against the default heat-balance controller, below zero is better. Setting B: clean main minus 2.5 percent, noisy main plus 3.6 percent, clean hold-out minus 4.0 percent, noisy hold-out plus 3.7 percent. Setting D: clean main minus 2.1 percent, noisy main minus 1.5 percent, clean hold-out minus 3.5 percent, noisy hold-out minus 3.2 percent.](chart3.png)

*Figure 3. A tuning that wins on clean sensors can lose on noisy ones. Setting B won both clean checks and lost both noisy ones. Setting D, the hot-water and warm-up-lead changes alone, won all four.*

![A small robot turns two big knobs on a panel in a workshop full of practice house models. Through the window a path leads to a village of new houses it has never seen. Labels read: practice buildings, two knobs, new buildings.](hold-out.jpg)

*Illustration. Tune on one set of buildings, keep only what also wins on buildings never used for tuning, with clean and with noisy sensors.*

A version of D with a slower reaction to disturbances did even better under noise: 5.3% better than the default on the noisy hold-out set (0.005219 against 0.005512) and 3.1% better on the clean hold-out set. Air-side and model settings, such as damper floors, duct pressure and recirculation limits, were all within 0.1% of B or worse.

### 3.5 Industry-style levers stack to 6%

We then added standard levers in the style of ASHRAE Guideline 36 [3] to the clean-tuned base: a hot-water reset in the trim-and-respond style, a morning warm-up start chosen room by room, an early plant stop at the end of the day, a cap on the longest warm-up, and a rule for when a whole air unit may start its warm-up. Table 4 shows the steps on clean sensors.

**Table 4. Industry-style levers stacked on the tuned heat-balance controller, clean sensors. Percent is against the default.**

| Step | Main set | Hold-out set (32 buildings) |
|---|---|---|
| Default heat-balance | 0.010309 | 0.005297 |
| Tuned (B) | 0.010055 (-2.5%) | 0.005085 (-4.0%) |
| + hot-water reset, room-by-room warm-up start, early evening stop | 0.010009 (-2.9%) | 0.004990 (-5.8%) |
| + cap on the longest warm-up | 0.009962 (-3.4%) | 0.004995 (-5.7%) |
| **Full stack (+ air-unit start rule and a small warm-up change)** | **0.009930 (-3.7%)** | **0.004978 (-6.0%)** |

The full stack was the best all-round setting we found. The gains were flattening, though. The air-unit start rule gave the same score, about 0.00993, at three different settings, a sign that this kind of tuning is close to its limit.

## 4. What did not hold up, and limits

- **Clean wins can be noise losses.** Setting B was 2.5% better on clean sensors and 3.6% worse with realistic noise.

- **The stack is not better everywhere.** In a building-by-building check, the full stack was slightly worse (0.1% to 1.2%) on 18 of 32 hold-out buildings. Its average gain came mostly from buildings that heat hard at night.

- **Picking settings per climate barely helps.** Even choosing the best setting for each climate with hindsight, across the 245 runs we had, would have gained only 0.7% on the main set and 0.26% on the hold-out set.

- **Lab gains did not reach the public leaderboard.** The full stack scored 0.00946 on the contest's public leaderboard, the same as an already public notebook, while the leaders were near 0.00816. In a later check, our local scores for nine entries did not track their leaderboard scores (correlation -0.07). Our harness tests fault behavior; it is not a stand-in for the contest's hidden buildings.

- **Ideas that lost.** Closing the outdoor air during morning warm-up made things 12.2% worse. Letting rooms coast on stored heat at the end of the day cost 7% to 11%. Capping airflow during warm-up cost 5% to 52%, because rooms arrived cold.

- **The guard is not finished.** On realistic sensors, the neighbour guard removed 52% of the stuck loss on CtrlX and 77% on heat-balance, at a clean cost of 0.1% to 0.4%. In later runs on perfectly clean or coarsely rounded sensors, some versions raised false alarms and cost from about 5% up to 19% on the clean score.

- **One fault at a time, in one simulator.** Each fault type was tested alone, in 10% of rooms, starting at hour 30, on 14-day scenarios. The room split was measured on one controller.

- **Measured once.** The simulator is repeatable, so each number is a single run. A different set of buildings could move them.

## 5. Related work

Fault detection and diagnosis for buildings is an old field. Katipamula and Brambley [1] reviewed the methods in 2005, and Kim and Katipamula [2] updated the review in 2018. Both cover faulty sensors and stuck valves. Most of this work asks how to find a fault. We ask how much each controller suffers from a fault it does not know about, and who pays.

ASHRAE Guideline 36 [3] sets out standard sequences for air handlers and hot-water plants, including trim-and-respond resets. Our levers in Section 3.5 follow that style.

Predictive control for buildings is reviewed in [4] and reinforcement learning in [5]. Benchmarks such as BOPTEST [6] and calibrated simulators [7] let controllers be compared on the same buildings. Our warning: rank on faulty data too, because the order can flip. One other public entry in the same contest reported that stuck sensors in 10% of zones made its own loss 2.30 times larger, which falls between what we saw for CtrlX (1.74 times) and for heat-balance (2.98 times).

The danger of tuning and testing on the same cases is well known in machine learning [8]. Our tuning adds a twist: a gain can survive new buildings and still fail on noisy sensors.

## 6. What comes next

- **More faults at once.** Mix stuck, biased and drifting sensors in one building.

- **A guard that is safe on every kind of sensor.** Clean, noisy and coarsely rounded readings each need to pass before the guard is ready.

- **Less heat in cold buildings.** In our runs, heating buildings were 71% to 74% carbon, and one cold-climate building was 47% of the whole main score. Further gains must come from burning less heat there, not from more settings.

- **A real building.** Measure how often sensors stick in a working building, and check the room split there.

> **Consulting and licensing.** The results are shown here; the full method behind this paper is open for licensing. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 7. Conclusion

On the same 10 scenarios, the heating and cooling controller with the best clean score became about 3 times worse when one room in ten had a stuck sensor, and three controllers that were slightly worse on clean data overtook it. The extra loss was almost all discomfort, and 92% of it fell on the room with the broken sensor. Having that room copy the commands of healthy neighbours removed 55% to 75% of the loss at no clean cost.

The tuning results say the same from another side: a setting that wins on clean sensors can lose on noisy ones. Judge a building controller on broken sensors, noisy sensors and buildings it has never seen, not on clean data alone.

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

1. S. Katipamula, M. R. Brambley, "Methods for Fault Detection, Diagnostics, and Prognostics for Building Systems: A Review, Part I," HVAC&R Research, vol. 11, no. 1, pp. 3-25, 2005.
2. W. Kim, S. Katipamula, "A Review of Fault Detection and Diagnostics Methods for Building Systems," Science and Technology for the Built Environment, vol. 24, no. 1, pp. 3-21, 2018.
3. ASHRAE, "Guideline 36: High-Performance Sequences of Operation for HVAC Systems," American Society of Heating, Refrigerating and Air-Conditioning Engineers, 2021.
4. J. Drgoňa, J. Arroyo, I. Cupeiro Figueroa, D. Blum, and others, "All You Need to Know About Model Predictive Control for Buildings," Annual Reviews in Control, vol. 50, pp. 190-232, 2020.
5. Z. Wang, T. Hong, "Reinforcement Learning for Building Controls: The Opportunities and Challenges," Applied Energy, vol. 269, 115036, 2020.
6. D. Blum, J. Arroyo, S. Huang, J. Drgoňa, F. Jorissen, and others, "Building Optimization Testing Framework (BOPTEST) for Simulation-Based Benchmarking of Control Strategies in Buildings," Journal of Building Performance Simulation, vol. 14, no. 5, pp. 586-610, 2021.
7. J. Goldfeder, J. Sipple, "A Lightweight Calibrated Simulation Enabling Efficient Offline Learning for Optimal Control of Real Buildings," Proceedings of the ACM International Conference on Systems for Energy-Efficient Buildings, Cities, and Transportation (BuildSys), 2023.
8. G. C. Cawley, N. L. C. Talbot, "On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation," Journal of Machine Learning Research, vol. 11, pp. 2079-2107, 2010.

## How to cite

B. Goldstein, "Who Pays for a Bad Sensor: Smart Building Controllers That Win on Clean Data Can Break First," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests were run and paid for by Benny Labs. No model publisher or other party supported this work. Results are reported in full; the method is described only in outline.

Keywords: #SmartBuildingHVACControl #HVACSensorFault #StuckTemperatureSensor #FaultTolerantBuildingControl #BuildingEnergySimulation #HVACControllerBenchmark #NeurIPSSmartBuildingsChallenge #ASHRAEGuideline36 #HotWaterReset #MorningWarmUpHVAC #EfficientAI #AIEfficiencyBenchmarks

---

PDF: [smart-buildings.pdf](smart-buildings.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
