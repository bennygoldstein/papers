![A friendly old robot sits at a wooden workbench. Its head and chest are small wooden cabinets of glowing drawers, and it plugs a new sensor probe into one open drawer while the other drawers stay closed.](hero.jpg)

Working paper · Multimodal AI and continual learning

# New Senses for an Old Brain: Adding a Sensor to a Trained Model Without Changing What It Knows

A trained model gets a sensor it never had, and every answer it gave before stays exactly the same

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 15 to 17, 2026 · The main ideas are given in brief; the full recipe is available for license

**Video (1:58):** [![New Senses for an Old Brain explained](https://img.youtube.com/vi/-5rSjF4A7Tw/hqdefault.jpg)](https://youtu.be/-5rSjF4A7Tw)

## Abstract

A trained model knows the senses it was trained with. What happens when a new sensor arrives later? The usual answer is to make the model wider and train again, and that changes what the model already knew. This paper tests a different answer: give the model a spare, switched-off place for a sense on its first day, and switch it on when the sensor arrives.

With this **sleeping sense slot**, every old sense stayed exactly unchanged in **10 of 10 runs**. When the model was widened instead, the old senses stayed unchanged in **0 of 10 runs**. Five more tests cover what a new sense needs to be useful. A reading kept in its own "drawer" beat the same reading written out as text on real foods the model was never told about, 86% against 69%, with 3 to 4 times fewer words in each question. Practice on simulated readings, before the real sensor existed, raised early accuracy from 23% to 40% on foods. A dead-sensor flag made the model answer "unknown" on 100% of dead readings, with no wrong guesses. And re-asking 20 fixed questions after a change caught 153 of 153 harmful changes.

The weak spot is stated plainly: switching a sense on late does not teach it. Both methods learned the new sense in only about one run in three, so a late sense needs extra training.

Every number here was tested and measured by Benny Labs in December 2026, on a very small model. Section 4 gives the main ideas. The full recipe is available for license.

**Keywords:** multimodal AI, sensor fusion, continual learning, catastrophic forgetting, model editing, sensor grounding, modular neural networks, AI reliability, adding new modalities, embodied AI, fault-tolerant AI, efficient AI

## 1. Introduction

A model that works with the real world reads sensors: a scale, a thermometer, a camera, a chemical probe. The list of sensors is never final. A device gets a new part, a factory adds a probe, a robot gets a better hand. The model behind it was trained before that part existed.

There are two common ways to deal with this. One is to write the new reading into the question as text, such as "protein: 12 grams". That needs no change to the model, but it makes every question longer, and the model reads the number as words. The other is to make the model wider and train it on the new sense. That gives the reading a real place inside the model, but training moves the old numbers too. Things the model answered correctly last week may come out differently this week, and nobody is told.

For a product, that second problem is the serious one. A team that has tested a model does not want to test all of it again because one sensor was added.

This paper asks a narrow question: can a sense be added later so that *nothing* the model already knows changes? And if so, what else is needed to make the late sense worth having? We report six small tests. Each one has a count of runs and a plain result, including the results that went against us.

The paper makes four contributions:

- A sleeping sense slot that left the old senses exactly unchanged in 10 of 10 runs, against 0 of 10 for widening.

- A measured comparison of a reading stored in a drawer against the same reading written as text, on real foods.

- Two additions that make a late sense safer to use: practice on simulated readings, and a dead-sensor flag.

- Two checks for after any change: a read-back of the other senses after steering one, and a fixed list of 20 questions that caught every harmful change.

## 2. How it was measured

All tests used a very small model that we call a sense brain. Each object it knows has a name, and next to the meaning of that name sit separate sections of numbers, one for each sense. We call these sections **drawers**. A sensor reading goes into its drawer. Questions are then asked about the object: what is its exact level right now, which of eight items is highest, how much protein does it have.

We used two worlds. The first is a made-up world, where every object and every reading is invented, so the brain cannot lean on anything learned elsewhere. The second is real foods, with real readings such as protein, sodium, fat and food group. In both worlds the questions that count are about objects the brain was **never told about** in training. It has to use the reading, because it has nothing to remember.

Each test was run many times from different random starts. All of them ran on rented machines on December 15 and 17, 2026. Table 1 lists them.

**Table 1. The six tests in this paper.**

| Test | Question asked | Runs |
|---|---|---|
| 1. Sleeping slot | Do the old senses change when a new one is added? | 10 for each method |
| 2. Drawer or text | Is a reading better in a drawer or written into the question? | 80 |
| 3. Phantom practice | Does practice on simulated readings help before the sensor exists? | 60 |
| 4. Dead-sensor flag | Does the brain say "unknown" when a sensor is dead? | 60 |
| 5. Steer and read back | Can one sense be pushed without moving the others? | 40 |
| 6. Damage check | Which check catches a harmful change? | 40 |

In Test 2, both versions of the brain were trained the same way, including the same name-swapping method, so the only difference was where the reading was put.

## 3. Results

### 3.1 A sleeping slot leaves the old senses untouched

![A wooden cabinet shaped like a brain with many small drawers. Three open drawers glow and are labelled Old senses. One closed drawer with a crescent moon is labelled Sleeping slot, and a small key beside it is labelled Wake it later.](slot.jpg)

*Illustration. The spare drawer is built in on the first day and stays shut until its sensor arrives.*

We trained a brain, finished its training, and then added a sense in two ways. In the first, a drawer had been reserved from day one and left switched off; we switched it on. In the second, the brain had no spare drawer, so we widened it to make one.

With the sleeping slot, every old sense was **exactly unchanged in 10 of 10 runs**. Not close: the same. With widening, the old drawers were unchanged in **0 of 10 runs**. The whole test cost $2.65 in machine time.

The second number in this test is less kind. Both methods learned the new sense in only about one run in three. So the sleeping slot solves the safety problem, not the learning problem. Section 3.3 is our first answer to that.

### 3.2 A drawer beats the same reading written as text

Is a drawer worth the trouble? The fair rival is plain text: write the same reading into the question and let the brain read it. We ran both, 80 runs in all, and asked about real foods the brain had never been told about.

**Table 2. Drawer against plain text on real foods the brain was never told about. Share of right answers.**

| Question | Reading in a drawer | Reading as text | Difference |
|---|---|---|---|
| Exact level of a live item, right now | 86% | 69% | +17 points |
| Which of eight items is highest | 79% | 66% | +13 points |
| Protein | 94% | 86% | +8 points |
| Sodium | ahead | behind | +4 points |
| Fat, food group | tie | tie | 0 |

![Bar chart. Exact level of a live item: drawer 86 percent, text 69 percent. Highest of eight: drawer 79 percent, text 66 percent. Protein: drawer 94 percent, text 86 percent.](chart1.png)

*Figure 1. Right answers on real foods the brain was never told about. The drawer questions were also 3 to 4 times shorter.*

The drawer won where the reading changes from moment to moment, and it did so with **3 to 4 times fewer words in each question**, because the reading is not spelled out. Shorter questions mean less to process on every call.

In the made-up world the picture was different: mostly a tie, with plain text slightly ahead on sweetness. We report that as it is. The gain showed up on real foods, not everywhere.

### 3.3 Phantom practice: learn the sense before the sensor exists

A late sense is learned poorly (Section 3.1). One fix is to start early. Before the real sensor is built or delivered, the reserved slot practises on **simulated readings**. We call this a phantom sense.

After the real sensor arrived and the brain had taken 250 training steps on it, accuracy on objects it was never told about rose from 10% to 39% in the made-up world, and from 23% to 40% on foods, across 60 runs. This held even when we made the simulator inaccurate on purpose. The practice does not need to be right about the world. It needs to teach the brain how to use the slot.

### 3.4 A dead sensor gets an honest answer

![A small robot with a row of sensor probes in its chest. One probe has a snapped wire and is labelled Dead sensor, a small red flag above it is labelled Flag goes up, and the robot shrugs with a question mark, labelled I don't know.](flag.jpg)

*Illustration. When a sensor dies, its flag goes up and the brain stops guessing.*

An earlier test showed a real danger in drawers. When a sensor died, the drawer version quietly guessed, while the text version at least answered "unknown". A confident wrong reading is worse than no reading.

The fix is a separate dead-sensor flag for each sense. With it, across 60 runs, the brain answered "unknown" on **100% of dead readings**, with zero wrong guesses, and with zero false "unknown" answers on healthy readings.

### 3.5 Steer one sense, then read back the others

Sometimes a sense is changed on purpose: "the same food, but with more protein". The risk is that the push moves other things too. We pushed one sense of a food upward and then read back the other senses to see whether anything else had moved. We compared brains with a separate section for each sense against brains with one shared drawer, at four strengths of push, in 40 of 40 completed runs for $0.87.

- With separate sections, 0.76 to 0.83 of the edits were clean. With one shared drawer, 0.51 to 0.63.

- On real foods, separate sections won by 20 to 40 points at every strength. In the made-up world the two tied, at 0.90 to 0.94.

- Without the read-back, a strong push changed other facts 82% to 100% of the time.

- Small pushes worked best.

### 3.6 Twenty fixed questions catch every harmful change

![A small robot with a clipboard stands between two identical glowing brains, labelled Before the change and After the change. It shows both the same list of question cards, labelled Same 20 questions, and compares their answers with check marks and one cross.](check.jpg)

*Illustration. The same questions are asked before and after. Any answer that moves is a warning.*

After any change to a sense brain, how do you know whether it did harm? We made 280 changes, 153 harmful and 127 harmless, and tried three checks on each (40 runs).

**Table 3. Three ways to check a brain after a change: 153 harmful changes and 127 harmless ones.**

| Check | Harmful changes caught | False alarms on harmless changes |
|---|---|---|
| Re-ask 20 fixed questions | 153 of 153 | 2 of 127 |
| Sense-swap test | 139 of 153 | 0 of 127 |
| Fingerprint of the stored numbers | not useful alone | 87 of 127 |

Re-asking 20 fixed questions caught every harmful change. The sense-swap test missed 14 but never raised a false alarm. So the best order is to ask the fixed questions first and confirm with the swap test. A fingerprint of the numbers says only that something changed, not whether it matters, and it flagged 87 of the 127 harmless changes.

## 4. How it works, in brief

The full recipe is available for license. These are the main ideas, one for each part.

- **Room that waits.** From the first day, the numbers that stand for each object are split into named sections, one per sense, and a few spare sections are built in and switched off. A sleeping section adds nothing, so the rest of the brain never comes to depend on it.

- **Waking without rewriting.** When the sensor arrives, the spare section is switched on and trained by itself. The old sections are not part of that training, which is why the old senses come out exactly the same and not just nearly the same.

- **A drawer, not a sentence.** A reading is placed straight into its section instead of being spelled out in the question. The brain gets the value as a number in a known place, and the question stays short.

- **Practice on a phantom.** Before the hardware exists, the slot is trained on readings from a simulator. The brain learns how to use the slot early, and the real sensor later corrects the details.

- **A flag beside every sense.** Each sense carries its own small flag that says the sensor is dead. The brain is taught that a raised flag means the right answer is "unknown", so an empty drawer is never mistaken for a reading.

- **Push, then look around.** To steer one sense, the brain nudges that section and then reads back all the others. If something else moved, it tries a gentler nudge, and if that still does harm it leaves the object alone.

- **The same questions, every time.** A short fixed list of questions is answered before any change and again after it. Answers that move are a warning, and a second test that swaps senses confirms it.

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 5. What did not work, and limits

- **Switching on is not learning.** Both the sleeping slot and widening learned the new sense in only about one run in three. A late sense needs extra training. Phantom practice helps, but 39% and 40% after early training are a start, not a finished sense.

- **The drawer did not win everywhere.** In the made-up world, drawer and text mostly tied, and text was slightly ahead on sweetness. On fat and food group for real foods, they tied.

- **Drawers guessed on dead sensors until they were given a flag.** The flag in Section 3.4 covers a sensor that is known to be dead.

- **Steering is only as clean as the sections.** With one shared drawer, up to about half of the edits moved something else. Strong pushes did harm almost every time without the read-back.

- **A fingerprint of the numbers is not a safety check.** It raised 87 false alarms in 127 harmless changes.

- **A very small model.** All six tests used a tiny brain and two small worlds. We do not know yet how much carries over to a large language model.

- **The slot must be planned.** A sleeping slot has to be reserved before training. A model that was trained without spare room cannot be given one afterwards by this method.

- **Our own tests.** We made the worlds and the questions ourselves, and the recipe is given here only in outline.

## 6. Related work

Changing a trained network without losing what it knows is an old goal. Net2Net [1] widens or deepens a network while keeping its function at the moment of the change. Progressive neural networks [2] freeze the old network and add new columns beside it. Elastic weight consolidation [3] slows down changes to the numbers that matter most for old tasks. Adapters [4] add small new modules and leave the original model frozen. Our sleeping slot belongs to this family. The difference is that the room is reserved inside the model from the start, for one named sense, and that we count whether the old senses are exactly the same afterwards.

Adding a new kind of input to a frozen language model has also been done. Frozen [5] trains a vision encoder whose output a frozen language model can read, and Flamingo [6] links frozen vision and language models with new layers between them. These attach a large new encoder. We look at the small case: one scalar sensor, one drawer.

Practising on simulated data before meeting real data is the idea behind sim-to-real transfer and domain randomization [7]. Letting a model decline to answer is studied as selective classification [8]. Pushing a model's internal numbers to change its output is known as activation steering [9], and direct edits of stored facts, with tests for side effects, are studied in model editing [10]. Fixed question lists as a regression test follow the spirit of behavioural testing [11].

None of the parts is new as a broad idea, and we do not claim them as such. What we add is the combination for one job, adding a sensor late, and a count for each part.

## 7. What comes next

- **A bigger brain.** The first step is to repeat the drawer tests on a larger model.

- **More about each reading.** A reading could carry its source, its units, its age and how much to trust it, and not only a dead-or-alive flag.

- **One object in front of the sensor.** A temporary entry for a single object being sensed right now, which expires afterwards so that stored meaning never changes.

- **Figures of speech.** A "cold reception" has no temperature. A sense brain that reads text needs a way to tell the two apart.

- **More senses.** The tests here used readings from foods. Sight, sound and touch are the obvious next drawers.

Related Benny Labs papers: Grow, Shrink, Check, on brains that are born with sleeping room and wake it when learning stalls, and One Brain, Many Machines, on a model that keeps answering when parts of it are lost.

## 8. Conclusion

A sensor can be added to a trained model without changing what it knows, if room for it was reserved from the start. With a sleeping sense slot, the old senses were exactly unchanged in 10 of 10 runs; with widening, in 0 of 10. A reading in a drawer beat the same reading as text on real foods, 86% against 69%, with 3 to 4 times fewer words. Simulated practice gave the new sense an early start, a flag made a dead sensor answer "unknown" every time, and 20 fixed questions caught all 153 harmful changes.

The honest summary has two halves. Keeping the old knowledge safe is solved in these tests. Teaching the new sense well is not: it worked in about one run in three without help. The advice from six tests is simple. Leave an empty drawer, practise before the sensor arrives, flag it when it dies, and ask the same questions after every change.

## 9. About Benny Labs

Benny Labs specializes in making AI smaller, faster and cheaper to run: LLM quantization (4-bit and 8-bit), model compression, small language models, faster LLM inference, lower token use and token cost, prompt compression, KV caching, long memory and continual learning. Every result comes with a test, a number and a date.

> **Consulting and licensing.** Benny Labs offers consulting to AI companies around the world. We help teams shrink models, cut token costs, speed up inference and test what quantization really costs in right answers. The full recipe behind this paper is available for license, and we are looking for partners to carry this work into products. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## References

1. T. Chen, I. Goodfellow, J. Shlens, "Net2Net: Accelerating Learning via Knowledge Transfer," arXiv:1511.05641, 2015. [arxiv.org/abs/1511.05641](https://arxiv.org/abs/1511.05641)
2. A. A. Rusu, N. C. Rabinowitz, G. Desjardins, H. Soyer, and others, "Progressive Neural Networks," arXiv:1606.04671, 2016. [arxiv.org/abs/1606.04671](https://arxiv.org/abs/1606.04671)
3. J. Kirkpatrick, R. Pascanu, N. Rabinowitz, J. Veness, and others, "Overcoming catastrophic forgetting in neural networks," arXiv:1612.00796, 2016. [arxiv.org/abs/1612.00796](https://arxiv.org/abs/1612.00796)
4. N. Houlsby, A. Giurgiu, S. Jastrzebski, B. Morrone, and others, "Parameter-Efficient Transfer Learning for NLP," arXiv:1902.00751, 2019. [arxiv.org/abs/1902.00751](https://arxiv.org/abs/1902.00751)
5. M. Tsimpoukelli, J. Menick, S. Cabi, S. M. A. Eslami, O. Vinyals, F. Hill, "Multimodal Few-Shot Learning with Frozen Language Models," arXiv:2106.13884, 2021. [arxiv.org/abs/2106.13884](https://arxiv.org/abs/2106.13884)
6. J.-B. Alayrac, J. Donahue, P. Luc, A. Miech, and others, "Flamingo: a Visual Language Model for Few-Shot Learning," arXiv:2204.14198, 2022. [arxiv.org/abs/2204.14198](https://arxiv.org/abs/2204.14198)
7. J. Tobin, R. Fong, A. Ray, J. Schneider, W. Zaremba, P. Abbeel, "Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World," arXiv:1703.06907, 2017. [arxiv.org/abs/1703.06907](https://arxiv.org/abs/1703.06907)
8. Y. Geifman, R. El-Yaniv, "Selective Classification for Deep Neural Networks," arXiv:1705.08500, 2017. [arxiv.org/abs/1705.08500](https://arxiv.org/abs/1705.08500)
9. A. M. Turner, L. Thiergart, G. Leech, D. Udell, and others, "Steering Language Models With Activation Engineering," arXiv:2308.10248, 2023. [arxiv.org/abs/2308.10248](https://arxiv.org/abs/2308.10248)
10. E. Mitchell, C. Lin, A. Bosselut, C. Finn, C. D. Manning, "Fast Model Editing at Scale," arXiv:2110.11309, 2021. [arxiv.org/abs/2110.11309](https://arxiv.org/abs/2110.11309)
11. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," arXiv:2005.04118, 2020. [arxiv.org/abs/2005.04118](https://arxiv.org/abs/2005.04118)

## How to cite

B. Goldstein, "New Senses for an Old Brain: Adding a Sensor to a Trained Model Without Changing What It Knows," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran on rented machines paid for by Benny Labs. No model publisher or other party supported this work. The recipe is given only in outline, as stated in Section 5.

Keywords: #MultimodalAI #SensorFusion #ContinualLearning #CatastrophicForgetting #ModelEditing #SensorGrounding #ModularNeuralNetworks #AIReliability #AddingNewModalities #EmbodiedAI #FaultTolerantAI #EfficientAI

---

PDF: [new-senses.pdf](new-senses.pdf)

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.
