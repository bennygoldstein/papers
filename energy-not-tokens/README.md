![A bus that keeps driving its full route until the last passenger gets off, with empty seats where early passengers left.](benny-labs-foundation_why-saving-llm-tokens-does-not-save-energy-in-a-fixed-batch_energy-not-tokens-hero_benny-goldstein.jpg)

Working paper · Language models and efficient inference

# Tokens Saved Are Not Energy Saved

Measuring what an early-stop rule really saves in a batched language-model server

**Benny Goldstein** · Benny Labs Foundation, New York  
Working paper, December 2026

## Abstract

A rule that ends an answer early removes output tokens. It is natural to report that saving as an energy saving. This paper shows, with measurements from one serving setup, that the two can be far apart. An accelerator spends energy on each step of the server, not on each token, and in a fixed batch a stopped row leaves an empty seat while the batch runs on to its slowest row. On 320 mixed requests, one rule removed 11.9% of the output tokens in fixed batches of 16 and saved 0.8% and 1.2% of the energy in two passes, inside the 1.0% spread between two repeats of the same run. When each freed seat was given to the next waiting request at once, the same kind of rule removed 12.7% of the tokens and saved 4.9% of the energy per request, with repeats 0.21% apart, and cut the energy per complete and correct answer by 19.4%.

We describe how to meter net energy from the accelerator's own counter, how to keep a table of energy per complete and correct answer by request class and load, and why such a table must be read by energy and not by time: in one test a route that took 1.4% longer used 0.4% less energy. We also report that load changes the energy of identical work by a factor of three, and that removing a wait for a depth plan changed no output token on 189 of 189 requests and cut wall time by 24.3 seconds. All results come from one model on one accelerator and are limited accordingly.

**Keywords:** language-model serving, energy per answer, batching, early stopping, accelerator energy counter, route table, load

- [1. Introduction](#s1)
- [2. Background](#s2)
- [3. Method](#s3)
- [4. How it was measured](#s4)
- [5. Results](#s5)
- [6. Related work](#s6)
- [7. Limits](#s7)
- [8. Conclusion](#s8)
- [How to cite](#cite)

**There's more to this work.** This paper covers the core idea. The full work goes much deeper, with more versions, design details and results, and Benny Goldstein is glad to share it with anyone interested in a licensing agreement. You are welcome to try these ideas for personal, non-commercial use; commercial use needs a license.

## 1. Introduction

Many language models write more than the reader needs. A model asked for one number may add a paragraph of explanation, or keep writing until it hits the output limit. A rule that notices the answer is complete and ends the request there looks like a clear win: fewer tokens out, less time, less energy. Operators and researchers often report the first number, the tokens saved, and let the reader assume the rest follows.

This paper checks that assumption on a real server. The question is narrow. When an early-stop rule removes some share of the output tokens, how much energy does the server actually save, and what has to be true of the server for the saving to show up?

The short answer is that energy is spent per step, not per token. A server that processes many requests together does one step for all of them. If one request ends early and nothing takes its place, the step still runs, and it still draws nearly the power of a full step. Figure 1 shows the picture: a bus that runs until the last passenger gets off, whatever the early passengers did.

![A fixed batch of sixteen rows. Three rows finish early and leave empty seats, while the batch keeps running to the slowest row.](benny-labs-foundation_fixed-batch-runs-to-its-slowest-row-and-wastes-energy-on-empty-seats_energy-not-tokens-fig1_benny-goldstein.jpg)

**Figure 1.** A fixed batch. Three rows have ended, their seats are empty, and the batch still runs until the slowest row ends. The steps cost nearly what full steps cost.

The paper makes four points, each supported by measurements below.

- In fixed batches, an early-stop rule that removed 11.9% of the tokens saved no energy that could be told apart from run-to-run noise.
- When the freed seat is refilled at once, the same kind of rule saved a measurable share of the energy, and a larger share per complete and correct answer.
- Time and energy can move in opposite directions, so a table of measured times is not a table of energy.
- Load matters as much as the rule: the same work used 104.73 Wh one request at a time and 35.28 Wh with up to 16 at once.

## 2. Background

### 2.1 Steps, rows and batches

A language-model server generates text one step at a time. In each step it computes the next token for every request it is serving. The requests being served together form a batch, and each request occupies one row, or seat, in it. A step takes roughly the time and power it takes whether the batch has 16 rows or 3, because the accelerator is working through the model's weights either way and a mostly empty batch wastes most of what it reads.

### 2.2 Fixed batches and continuous batching

In a fixed batch, a group of requests starts together and the batch runs until its slowest row ends. Rows that end early leave empty seats. In continuous batching, which many modern servers use, the server hands a freed seat to the next waiting request on the following step. Refilling a freed seat when a request is waiting is already the practice of such servers. The part that is less settled is what to do when no request is waiting: let the batch shrink, or keep its shape.

### 2.3 Why batch shape can matter for answers

Dropping a row changes the batch for the rows that remain. In a batched engine the numerical details of a step can depend on how many requests share it and on the engine's settings. We saw in our own work that a later re-run of a stopped prompt, made without the rule, can differ for reasons that have nothing to do with the rule. An operator who needs stable outputs may therefore not want a stopped row to simply vanish. This is why the method below includes a way to hold the seat without producing anything.

### 2.4 Time is not energy

A server can be slower and use less energy if its steps draw less power. A server can also be faster and use more. A table of measured times therefore does not say which route to choose when energy is the goal. Section 5.5 gives one measured case in which the two disagree.

## 3. Method

### 3.1 Treat the freed seat as a decision

When an early-stop rule ends a request, one seat is freed. We treat what happens to that seat as an explicit scheduling choice (Figure 2).

1. **A request is waiting.** Admit it to the freed seat on the very next step. This is a refill at once, not at the end of the batch. If the waiting request has a long prompt, a chunk of it may be started in the seat.
2. **No request is waiting, and stable output is wanted.** Hold the seat with an inert row for the following steps, until a new request arrives or a hold limit is reached. The inert row produces nothing for any client. It keeps the number of rows in each step as the other running requests saw it before, so their numerics are not moved.
3. **No request is waiting, and stable output is not wanted.** Let the batch shrink.

![A bus stop. One robot steps off and a waiting robot steps into the freed seat. In a second panel an empty seat is held by a grey cushion so other seats do not shift.](benny-labs-foundation_refilling-a-freed-batch-seat-at-once-to-save-llm-serving-energy_energy-not-tokens-fig2_benny-goldstein.jpg)

**Figure 2.** The freed seat. Left: a waiting request takes the seat at once. Right: with nobody waiting, an inert row holds the seat so the other rows see the same batch shape.

The inert row can be made in two ways. It can be the stopped request itself, continued with its output thrown away, which keeps the batch shape exactly. Or it can be a padding token that other rows do not attend to and whose key-value data is not kept. A hold limit, for example from 1 to 1,000 steps, ends the holding and lets the batch shrink, so a long-idle seat does not cost energy forever. The hold is applied only to requests that ask for stable output, so a request that does not ask pays nothing for it.

Two further steps are possible. Surviving requests from two batches can be joined into one, so a few long answers left over finish together instead of each keeping its own batch running at low occupancy. And a seat can be refilled preferentially by a waiting request whose prompt chunk fits the remaining token budget of the step.

### 3.2 Meter net energy from the accelerator

The accelerator keeps a cumulative energy counter that can be read through its management interface. Reading it at the start and end of a measurement window gives the energy of that window. We also sample power about once per second and reconcile the two. Then we measure the idle energy of the accelerator with the engine loaded and no request, and subtract it from the counter difference. The result is a **net** energy for the work; the **gross** figure is kept beside it. Both are useful: net says what the work cost, gross says what the machine cost to run.

Two details prevent overstating a saving. The run is metered through its final completed request, including the drain after the input queue empties, so a measurement is not cut off early. And every comparison is made between a run and a repeat of the same requests in the same order in the same process, so that the spread between repeats gives the noise floor in the units being compared.

### 3.3 A route table of energy per complete and correct answer

A route is a way of serving a request, such as the plain path or the plain path with an early-stop rule. For each combination of request class, load level and route we store the net energy, the count of complete and correct answers, the energy per complete and correct answer computed from them, and the repeat spread. Here "complete and correct" means the value parsed from the answer equals the known value, and the answer ended by itself rather than by reaching the output limit. Figure 3 shows the metering and Figure 4 the table.

![A robot reading a power meter with a large total-draw dial and a small idle-draw dial, subtracting one from the other to get net energy.](benny-labs-foundation_measuring-net-gpu-energy-per-correct-answer_energy-not-tokens-fig3_benny-goldstein.jpg)

**Figure 3.** Metering. The accelerator's counter gives total energy over a window; idle energy measured with the engine loaded and no request is subtracted, leaving net energy. Dividing by complete and correct answers gives the figure the route table keeps.

A batched step mixes rows from several requests, so its energy cannot simply be split among them by token count. Two ways round this are to alternate routes by whole measurement windows, so that each window belongs to one route, or to share the energy of a step among its rows by token-layers and bound the error with occasional single-route windows.

The table is read, not just kept. A route is switched off for a combination when its energy per complete and correct answer is worse than the baseline's by more than the repeat spread. A small share of requests, from 0.5% to 5%, still goes to a switched-off route so the table can learn if it has come to pay, for instance after a change in engine, traffic or load. A window with no complete and correct answer yields no figure and is recorded as empty, not as zero. The measurements in Section 5 are of the quantities such a table would hold; we did not build or test a controller that switches routes by it.

![A hand-drawn route table on grid paper with request kinds as rows and light and heavy load as columns, each cell holding a tick or cross.](benny-labs-foundation_route-table-choosing-llm-routes-by-energy-not-time_energy-not-tokens-fig4_benny-goldstein.jpg)

**Figure 4.** A route table. Each cell is one request class at one load. The table is read by energy per complete and correct answer, not by time, and it is checked by the repeat spread.

### 3.4 Do not wait for a depth plan

Some servers read long prompts at reduced depth, which needs a depth plan computed on the central processor before the prompt can be read. A server that holds every step until the plans of the waiting requests are ready makes every request in the lane pay for the slowest plan, including requests that are only writing. We tested removing that hold: running requests keep stepping while a plan is prepared, and the waiting request joins when its plan arrives. Because a plan depends on the tokens of the prompt and not on when it arrives, removing the hold should not change any answer. Section 5.6 checks this.

## 4. How it was measured

All results come from one hybrid language model of about 27 billion parameters, served in an open-source serving engine on one H200 accelerator. The sets of requests, and any pass marks, were fixed before each run. Electric power was read once per second. Energy is given in watt-hours (Wh), gross and including idle draw, unless stated otherwise.

A "repeat" is the same requests in the same order in the same process. "Correct" means the parsed value equals the known value. "Complete and correct" means correct and ended by the answer itself, not by hitting the output limit. The tests of an early-stop rule in Sections 5.1 to 5.5 ran on the plain path with no reading at reduced depth, so they say nothing about the speed of reading. The request sets were mostly raw completion prompts, such as arithmetic or a stated fact in a long document, ending in an answer prefix; some mixes added chat, code, JSON and tool-call prompts to which the rule was not attached.

Apart from the requests, the same kind of accelerator drew 78.0 to 79.8 watts with no process and 117.2 to 126.1 watts with the engine loaded and no request. This is why net and gross figures differ, and why an engine kept loaded and waiting is not free.

## 5. Results

### 5.1 Fixed batches: tokens fall, energy does not

The first test used 320 requests of mixed kinds. In fixed batches of 16, each running until its slowest row ended, output tokens fell from 49,994 to 44,027 with the rule, a fall of 11.9%. Energy fell by 0.8% in one pass (43.63 to 43.28 Wh) and 1.2% in another (43.86 to 43.32 Wh). Two repeats of the pass with no rule differed by 1.0% (43.63 and 44.07 Wh). A saving of 0.8% or 1.2% is inside that spread, so no energy saving is shown in fixed batches. The batch ran on for rows to which the rule was not attached.

### 5.2 With the seat refilled at once

With 16 requests at once, and each freed seat taking the next request at the moment its request ended, metered through the final completed request, output tokens fell from 50,274 to 43,880, a fall of 12.7%, and energy fell from 25.61 to 24.32 Wh. Energy per request was 0.0760 Wh against a mean of 0.0800 Wh for two repeats with no rule. That is 4.9% less, computed from the unrounded mean; the rounded figures shown give 5.0%. The two repeats were 0.21% apart, and the accelerator's cumulative energy counter gave 5.0%.

Correct answers were 276 against 261 of 320, and complete and correct answers were 276 against 234. Energy per complete and correct answer fell by 19.4%, much of that because answers now ended by themselves. A separate scoring of usefulness read 274 against 273.

**Table 1.** The same kind of rule on 320 mixed requests, 16 at once.

| Serving | Output tokens saved | Energy saved | Noise floor |
| --- | --- | --- | --- |
| Fixed batches | 11.9% | 0.8% and 1.2% (two passes) | 1.0% between repeats |
| Refill at once, per request | 12.7% | 4.9% | 0.21% between repeats |
| Refill at once, per complete and correct answer | — | 19.4% | — |

The comparison is not perfectly clean, because the two serving modes were metered differently (the refill run was metered through its final completed request) and their no-rule token totals differ slightly (49,994 and 50,274). They show the pattern rather than isolating one cause.

### 5.3 The saving depends on the mix and the load

With slots refilled in a closed loop, raw completion prompts were mixed with equal parts of chat, code, JSON and tool-call prompts to which the rule was not attached. Each ratio below is rule over no rule, in one process, with repeats within 0.13% in requests per second.

**Table 2.** The saving by mix and load, with slots refilled. The raw part was 150 prompts (75 in the last row).

| Requests at once | Raw share of mix | Requests per second | Energy | Wh per complete and correct answer, no rule / rule | Output tokens saved | Raw correct, no rule / rule |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | 100% | 1.109x | 0.915x | 0.332 / 0.245 | 66.3% | 133 / 133 |
| 16 | 50% | 1.072x | 0.938x | 0.171 / 0.149 | 23.1% | 133 / 131 |
| 16 | 20% | 1.051x | 0.952x | 0.095 / 0.087 | 7.8% | 133 / 134 |
| 4 | 100% | 1.323x | 0.794x | 0.428 / 0.273 | 64.2% | 133 / 133 |
| 4 | 50% | 1.169x | 0.869x | 0.278 / 0.218 | 24.1% | 134 / 134 |
| 4 | 20% (half size) | 1.085x | 0.925x | 0.210 / 0.187 | 8.5% | 63 / 63 |

Energy tracks the share of tokens the rule can remove, but it does not equal it. With all raw prompts at 16 at once, 66.3% fewer output tokens went with 0.915x the energy. A rule that can touch only a fifth of the mix saves a few percent. The saving of one route differs widely across loads and prompt kinds, so a route should be chosen per combination, not once per model.

### 5.4 The saving at each output limit

On 189 raw completion prompts, 16 at once in fixed batches, each output limit was run with and without the rule on the same requests, each with its own repeat, the worst repeat drift being 0.47%. The rule was attached to the 149 arithmetic prompts and not to the 40 document-fact prompts. Energy per complete and correct answer fell by 26% to 49% and energy per request by 1% to 9%, while output tokens fell by 37% to 64%.

**Table 3.** Output limits, 189 prompts, fixed batches of 16. Each cell is no rule / rule.

| Output limit | Wh per complete and correct answer | Wh per request | Complete and correct of 189 | Correct of 189 | Output tokens |
| --- | --- | --- | --- | --- | --- |
| 64 | 0.466 / 0.238 | 0.1135 / 0.1120 | 46 / 89 | 130 / 131 | 9,372 / 5,951 |
| 128 | 0.290 / 0.198 | 0.1257 / 0.1234 | 82 / 118 | 149 / 150 | 16,475 / 9,451 |
| 256 | 0.286 / 0.208 | 0.1485 / 0.1438 | 98 / 131 | 156 / 154 | 27,272 / 13,879 |
| 512 | 0.347 / 0.255 | 0.1927 / 0.1849 | 105 / 137 | 158 / 155 | 45,279 / 19,971 |
| 1,536 | 0.634 / 0.450 | 0.3687 / 0.3354 | 110 / 141 | 158 / 156 | 109,721 / 39,162 |

Two things stand out. First, the energy per request barely moves at the shortest limits, while tokens fall by more than a third. Second, the large gain per complete and correct answer comes mostly from the count of complete answers rising: the rule lets more answers end by themselves, so more answers count as complete, at nearly the same total energy. A rule for choosing the limit was frozen before the run: the lowest energy per complete and correct answer among limits whose correct count was within 3 points of the best on the ladder.

### 5.5 Energy by load, and a case where time and energy disagree

On the same 189 prompts in fixed batches of the stated size, each batch running to its end with no refill, the original model and the original model with the rule gave the results in Table 4. The output limit was 512 tokens for the 149 arithmetic prompts and 128 for the 40 document-fact prompts. Quality stayed within 3 points on correct values (159, 157 and 158 of 189 without the rule; 156, 154 and 156 with it). In this test the rule shortened most rows of each batch together, so the batches themselves ended sooner; this differs from the mixed set in Section 5.1, in which a batch ran on for rows to which no rule was attached.

**Table 4.** Energy by load. The split between reading and writing is an estimate inferred from the scheduler's state and step times, not metered.

| Requests at once | Gross Wh, no rule / rule | Energy saved | Repeat drift | Wh per complete and correct answer, no rule / rule | Complete and correct of 189, no rule / rule | Estimated reading / writing Wh, no rule | Estimated share of writing |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 16 | 35.28 / 27.09 | 23.2% | 0.00% | 0.371 / 0.218 | 95 / 124 | 18.09 / 17.17 | 49% |
| 8 | 48.41 / 31.83 | 34.2% | 0.50% | 0.515 / 0.259 | 94 / 123 | 17.81 / 30.58 | 63% |
| 1 | 104.73 / 45.44 | 56.6% | 0.23% | 1.126 / 0.367 | 93 / 124 | 15.96 / 88.72 | 85% |

With no rule, the same requests used 104.73 Wh one at a time and 35.28 Wh with up to 16 at once. Load is therefore a first-order term in energy per answer. At light load, requests arrive too far apart to share steps by chance, and an engine that batches for throughput alone does not follow that. One response is to hold a new request for a short window, from 1 millisecond to 500 milliseconds in the design we describe, when accelerator utilization is low, so that more requests share steps, and to lengthen the hold only while the measured energy per complete and correct answer keeps falling. We did not test that hold as a controller; Table 4 shows only the size of the gap it would aim at. The reading and writing split in Table 4 also deserves care: it is inferred, and it shows where the energy sits, not a ceiling on any saving.

Time and energy can also point in opposite directions. On 470 requests in 30 batches, in one process, a shared decoding step took 1.0142 times the time of the plain path and 0.9963 times the energy, as means over three alternating pairs of a fixed workload run to its end: 104.36 Wh against 104.75 Wh. Each of the three pairs showed less energy. Spreads between repeats were 0.12% and 0.14%. Mean power was 644.5 watts against 656.0 watts. Complete and correct answers were 371 against 367 of 470. A choice by time alone would have ranked these the other way. The energy difference here is small, 0.37%, and less than three times the larger repeat spread; we report it as an existence case, not as a general rule about this step.

### 5.6 Removing the wait for a depth plan

On 189 requests at 8 at once, on a build that reads long prompts at reduced depth, with the same rule on each arm, one change was made in one process: before a step, the scheduler no longer waited for the plans of the requests in the lane. The output was token-identical on 189 of 189 requests, with the same finish on 189 of 189 and the same number of steps, 3,473. Wall time fell from 506.58 to 482.30 seconds, a fall of 24.3 seconds. Total plan wait fell from 29.52 to 5.87 seconds. Requests per second rose from 0.3731 to 0.3919, and energy fell from 90.69 to 89.89 Wh.

**Table 5.** Planning without stopping, 189 requests, 8 at once. Each arm ran once.

| Quantity | With the hold | Hold removed |
| --- | --- | --- |
| Output tokens identical | 189 of 189 | |
| Steps | 3,473 on both | |
| Wall time (s) | 506.58 | 482.30 |
| Total plan wait (s) | 29.52 | 5.87 |
| Requests per second | 0.3731 | 0.3919 |
| Energy (Wh) | 90.69 | 89.89 |

![Two scenes. Sixteen small buses each carrying one robot burn much fuel; one big bus carrying sixteen robots burns far less. A clock shows a shortened waiting line.](benny-labs-foundation_batching-sixteen-requests-cuts-llm-energy-use_energy-not-tokens-fig5_benny-goldstein.jpg)

**Figure 5.** Load and waiting. The same work costs far more energy when requests run one at a time than when they share steps, and removing a hold that waits for a plan shortens the line without changing any output token.

Two repeats of the plain path in the same process were 0.06% apart in time and 0.11% apart in energy. The 24.3-second gain in time is about 4.8%, far larger than that, so it is clear. The energy change of 0.80 Wh is about 0.9%, several times the repeat spread, but it comes from a single run of each arm. A plan for a document of code of 64,000 tokens took about 4 seconds on the central processor, which shows how a slow plan could stall a step. In that mix, of 1,704 steps of the reading lane, 93 held only document rows, 1,205 held only writing rows and 406 held both kinds of row.

## 6. Related work

Continuous batching, where a finished sequence leaves the batch and a waiting one takes its place at the next step, is standard in current serving engines, and its throughput benefits are well known. The refill we measure is that practice; what we add is the measurement of its energy effect for an early-stop rule, and a choice between shrinking and holding the batch when nobody is waiting.

Work on energy for language-model inference has shown that energy per token and per request depends on batch size, on prompt and output length, and on hardware settings, and that idle power is a significant part of the total. Work on early exit, on length-controlled reasoning and on stopping rules for chain-of-thought mainly reports tokens or latency. Our results suggest that such reports should carry an energy figure measured at the accelerator, under a stated load, with idle draw stated, before a saving in tokens is read as a saving in energy.

Schedulers that account for output length, and systems that separate the reading phase of a prompt from the writing phase, address related questions about where steps are wasted. We did not compare against them. A direct comparison with named engines and published systems is future work, and we say nothing about how this setup ranks against them.

## 7. Limits

- **One model, one accelerator.** Every number comes from a hybrid language model of about 27 billion parameters in one open-source serving engine on one H200. Other models, engines and accelerators will draw different power per step, and the sizes of the effects may differ.
- **Request sets are small.** The sets were 150 to 470 requests, mostly raw completion prompts of a few kinds: arithmetic, a stated fact in a long document, and in some mixes chat, code, JSON and tool calls. Results on live traffic with other prompt formats are not shown.
- **Single runs in places.** Several comparisons ran each arm once, with the noise floor taken from a repeat of the no-rule arm. Where only one pass was run, as in Section 5.6, a larger effect is more believable than a small one.
- **Not a clean experiment in Section 5.2.** The fixed-batch and refill tests were metered differently and have slightly different token totals, so their difference is a pattern, not an isolated cause.
- **Part of the gain per correct answer is the answer ending itself.** The 19.4% fall in energy per complete and correct answer is not all a saving of energy; much of it is answers that now end rather than reaching the limit. The fall in energy per request, 4.9%, is the plainer figure.
- **Safety of the rule is a separate question.** We report correct counts beside every saving, and they stayed within about 3 points of the no-rule arm in the tests where we compared them, but we do not show that the stop rule is safe on other prompt formats.
- **The reading and writing split is an estimate.** It is inferred from scheduler state and step times and was not metered.
- **No controller was tested.** The route table and the hold window are described and the quantities they would hold are measured, but we did not build or test a controller that switches routes or sets a hold window from the table.
- **Held rows were not measured here.** We describe holding a freed seat with an inert row to keep other rows' numerics unchanged, but this paper reports no measurement of that hold's energy cost.
- **Energy is accelerator energy.** We read the accelerator's counter and its power. Host processor, memory, cooling and network energy are outside the figures.

## 8. Conclusion

An early-stop rule saves tokens first and energy second, and the second depends on what the server does with the seat the rule frees. In fixed batches, a rule that removed 11.9% of the tokens left the energy within noise. With the freed seat refilled at once, a similar rule removed 12.7% of the tokens and saved 4.9% of the energy per request. Energy per complete and correct answer fell by 19.4%, in part because answers ended on their own. Across output limits, tokens fell by 37% to 64% while energy per request fell by 1% to 9%.

Three habits follow. Report energy next to tokens, measured at the accelerator, net of idle draw, over a window that ends at the last completed request. Judge a route by energy per complete and correct answer, by request class and load, with the repeat spread in the same units. And do not assume time ranks routes the way energy does: in one case a route that took 1.4% longer used 0.4% less energy. Finally, load is a large lever in its own right: the same work used 104.73 Wh one request at a time and 35.28 Wh with up to 16 at once, and a hold that waits for a slow plan was removed with no change in any output token on 189 of 189 requests.

These results are one measured setup. We hope others will repeat them on other models and accelerators, and will tell us where they differ.

## How to cite

B. Goldstein, "Tokens Saved Are Not Energy Saved: Measuring What an Early-Stop Rule Really Saves in a Batched Language-Model Server," Benny Labs Foundation working paper, December 2026.

**Disclosure.** The tests used an open model and an open-source serving engine under their publishers' licences, with no affiliation with or support from their publishers. Tests ran on rented cloud hardware paid for by the author.

© 2026 Benny Goldstein. Published by Benny Labs Foundation Inc., a 501(c)(3) nonprofit public charity.

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

Keywords: #LLMServing #EnergyPerAnswer #Batching #EarlyStopping #GPUEnergy #GreenAI #InferenceEfficiency #TokenReduction #EnergyMeasurement #LLMInference #SustainableAI #EfficientAI
