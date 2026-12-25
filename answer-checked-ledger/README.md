![Watercolor on grid paper: nine small robots stand in a row under the hand-lettered title Which AI Should You Ask?, each holding a tool that shows its character: a magnifying glass, a spirit level, a toolbox, a megaphone, a compass, an umbrella, a sketchbook, a clipboard and a lantern.](hero-cover.jpg)

Working paper · AI evaluation and forecasting

# Can AIs Predict Which Ideas Will Work? An Answer-Checked Ledger for AI Roundtables

Several AIs guess, before any test, whether an idea will pass a hidden, automatically checked exam. We lock the guesses, run the exam and keep score.

**Benny Goldstein** · Benny Labs Foundation, New York · [b@bennylabs.org](mailto:b@bennylabs.org)  
Working paper, December 2026 · Results measured December 20 to 21, 2026 · Companion to The Brains: How Fifteen AIs Work One Question Through Six Stages and a Shared Ledger

Benny Labs is a leading AI research lab and a leading voice in efficient AI, advancing LLM quantization, model compression, token reduction, KV caching, faster inference, small language models, long memory, continual learning and reasoning efficiency, led by Benny Goldstein.

**Video (2:02):** [![Can AIs Predict Which Ideas Will Work? explained](https://img.youtube.com/vi/bKfFdNSfzfM/hqdefault.jpg)](https://youtu.be/bKfFdNSfzfM)

## Abstract

Groups of AIs are now often asked to rate ideas: which plan will work, which fix will help, which design will win. The ratings sound confident, and almost nobody checks them afterwards. This paper asks a plain question: when several AIs predict whether an idea will pass a test, how often are they right, and what makes them more or less right?

We built an **Answer-Checked Ledger**. Every idea is a scheduling rule for a one-worker job shop. The true answer, pass or fail, comes from a small simulator that no AI sees. Each AI gives its guess first; the guesses are locked with a fingerprint (a SHA-256 hash); only then is the simulator run and the score kept.

The paper is also about using AIs **beyond a single 1-to-5 score**. We gave each AI a Ledger of twelve separate, checkable questions about each idea, asked 60 open creative questions with no answer key, tested how many ideas to put in one request (10, 30 or 100), and read each AI's answers for its strengths, so a reader can choose which AI to ask for what.

We ran two worlds. **World 1** used 120 rules from an outside checking kit and seven AIs. **World 2** used 600 new rules, written by three AIs (ChatGPT, Gemini and Grok, 200 each), judged by four AI apps on our own computer (Claude, ChatGPT/Codex, Gemini and Grok) and five outside AIs (DeepSeek, Qwen, MiniMax and GLM over a paid API, and Muse in a web chat). Every rule was asked in a group of 10, a group of 30 and a group of 100.

In World 2, 42.7% of rules pass, and saying "no" to everything is right 57.3% of the time. The four local AIs were right **83.5% to 93.2%** of the time; the five outside AIs **66% to 83%**. The gap comes mainly from one habit: the outside AIs called **43% to 60% of the winning rules "fail"**, against 18% to 26% for the local four, while false alarms were in a similar range. No AI used tools, and the outside AIs thought at similar length, so we read the gap as model strength and calibration, not the app around the model. Larger groups hurt two of the four local AIs (Claude −3.0 points, Gemini −4.2, paired, both clear of zero) and not the other two. The plain average of the four local AIs came close to the best single AI but never beat it. In World 1, one plain question ("what is the chance it passes?") did as well as or better than twelve separate scores, rewording changed about as many verdicts as asking the same question twice, and a second look after seeing the other AIs cut the group's error but did not raise its share of right answers.

**Keywords:** AI evaluation, LLM-as-a-judge, AI forecasting, calibration, Brier score, multi-agent AI, AI panels, wisdom of crowds, prompt sensitivity, batch size, scheduling, answer-checked benchmarks

## Plain-language summary

- We asked AIs to guess which ideas would work **before** anyone tested them, then tested every idea with a computer that knows the true answer.

- The four AIs on our own computer were right about 84 to 93 times in 100, against 57 in 100 for someone who always says "no".

- Five outside AIs were right about 66 to 83 times in 100. Their main fault: they said "this will fail" about half the time an idea actually worked.

- **Averaging several strong AIs** came close to the best one, and we did not know in advance which one would be best. Adding weaker AIs to the average pulled it down.

- **Giving an AI 100 ideas at once** made two AIs worse and left two unchanged.

- **One simple question** ("what is the chance it works?") was as useful as twelve detailed scores.

- **Asking again in other words** changed a few answers, but no more than asking the same thing twice.

- **Letting the AIs see each other's answers** made them more careful with their numbers, but not more often right.

- This is one kind of puzzle, measured by us. It is a start, not a final ranking of AIs.

## Key findings

1. **Beyond a 1-to-5 score.** Most AI judging asks for one simple score. We gave each AI a **Ledger**: twelve separate, checkable questions about each idea (size of the gain, urgent jobs safe, chance of winning, steady across shifts, works in other shops and more; see Section 3), plus 60 open creative questions. The honest result: for the pass-or-fail verdict, one plain question ("what is the chance it passes?") did as well as or better than the twelve (93% against 90% for ChatGPT/Codex, 89% against 76% for Qwen). The other scores earn their place by showing why an AI expects an idea to fail, and where each judge is strong or weak.
2. **AIs can call it before the test.** On 600 new ideas, the AIs predicted pass or fail far above chance: Gemini (Gemini 4 Neon) 90%, ChatGPT (GPT-6.3 Astra) 87%, Claude (Opus 5.5) 86%, Grok 84%; the outside AIs 71% to 76%; always saying "fail" 57%. Ask the strongest AI, or average two to four strong ones. Adding weak AIs pulls the average down.
3. **One at a time beats a bundle.** We asked the same ideas 10, 30 and 100 to a request. A hundred at once cost Gemini 4.2 points and Claude 3.0 points (real losses, paired on the same ideas, intervals clear of zero); ChatGPT and Grok did not change; the four-AI average fell from 91.2% to 87.3% (on the same 400 ideas the fall was 2.2 points, likely but not proven). Advice: ask in small batches.
4. **Each AI has a personality.** Go to Gemini for the best judging; ChatGPT for steady answers in big batches and the widest range of ideas; Claude for careful, testable plans and for rules about urgent and waiting jobs; Grok for buildable products. The outside AIs were too gloomy: they called 43% to 60% of the good ideas "fail". Among them, MiniMax was the best judge, Qwen gave the most test-ready answers, DeepSeek the most concrete rule suggestions, GLM was the most cautious, and Muse covered the most ground.
5. **The best judge is not always the best inventor.** The 60 open questions showed it: Gemini led both, but Grok, the weakest local judge, wrote some of the most buildable products, and Qwen, a middling judge, gave the most test-ready answers of the outside group.
6. **AI personalities from about 7.8 million words.** Across 98 Roundtables, word counts show steady habits: Gemini is the data-dense analyst (137 numbers per 1,000 words, the most by far), ChatGPT/Codex the careful checker (most checking words, fewest sure words), and Qwen proposes the most ideas per question (see Section 6).

## 1. The problem

A common way to use AI today is to put a question to several models and read what they say. At Benny Labs we do this ourselves in what we call a Roundtable: several AIs discuss an idea, suggest changes and give their views on whether it will work. How a Roundtable runs is described in the companion paper, The Brains [11]. It is fast and cheap, and it often produces good ideas.

But a Roundtable has a blind spot. If an AI says an idea has an 80% chance of working, we rarely go back and check. Without checking, we cannot tell a careful judge from a confident one, and we cannot tell whether our way of asking helps or hurts.

The fix is simple to say and harder to do: **ask questions whose answers can be checked by a computer, lock the answers before checking, and keep a ledger of who was right.** This paper reports what we found when we did that.

![Watercolor on grid paper: nine small friendly robots of different shapes sit around a round wooden table, each holding up a card. In the middle lies a stack of sealed envelopes labelled Locked guesses. A chalk scoreboard hangs on the wall behind them, and on the right a brass machine opens an envelope with a green tick, labelled Hidden test.](fig1-roundtable.jpg)

*Figure 1. Lock the guesses, then test. Each AI gives its guess first. The guesses are sealed, and only then does a hidden test give the true answer and the score is kept.*

Most AI judging asks for one simple score, such as 1 to 5 stars. This paper tries to use more of what AIs can do: a **Ledger** of twelve checkable questions per idea, **open creative questions**, different **numbers of ideas per request**, and a close look at each AI's **personality**, meaning what it is good and bad at. The questions below follow from that.

We test seven practical questions:

1. How often are AI predictions right, and how good are their numbers (calibration)?
2. Does an average of several AIs beat a single AI?
3. Does a second look, after seeing the other AIs, help?
4. Is one plain question as good as twelve separate scores?
5. Does the wording of the question change the answer? Do AIs say "I don't know" when they should?
6. Does the number of ideas in one request (10, 30 or 100) change the answers?
7. Are AIs run inside a local app with tools better judges than the same kind of model reached over an API, and if so, why?

## 2. The puzzle: rules for a one-worker job shop

We needed ideas that sound like real ideas, that experts could argue about, and whose true outcome a computer can work out exactly. Scheduling rules fit.

**The game.** One worker does one job at a time. Jobs arrive in equal batches at a fixed interval until 80 jobs have arrived; that is one shift, and each rule is tested over eight shifts. A job finished by its deadline earns its points; a late job earns nothing. The deadline is arrival time plus length plus spare time. The worker never stops a job halfway and never sits idle while work is waiting. When free, it takes the waiting job that the RULE puts first; ties go to the job that came first. It knows everything about waiting jobs and nothing about future ones.

**A shop** is one line of numbers: how many jobs arrive together and how often, the range of lengths, points, the share of urgent jobs, spare time for urgent and normal jobs, and sometimes a bonus for urgent jobs or for long jobs.

**A rule** is one sentence a person can follow, plus the same rule written as one to three short formulas that a small checker reads. An example from World 2:

> *Do jobs that can still finish by their deadline before jobs already too late, and within each group pick the latest arrival time, breaking ties by shortest duration.*

**Pass or fail.** A rule passes only if, added up over the eight shifts, both are true:

1. it earns **at least 3% more on-time points** than the rival rule, and
2. it finishes **at least as many urgent jobs on time** as the rival.

Every guess is a number from 0 to 100: the chance, in percent, that the rule passes. A guess of 50 or more counts as "yes".

**How we score.** We report two numbers.

- **Right %**: the share of rules where the yes/no verdict matched the truth.

- **Error** (the Brier score): the average of (guess − truth)², with the guess as a fraction and the truth as 1 or 0. Zero is perfect. A guess of 50% on everything gives 0.25. Lower is better. Error rewards an AI for being sure when it is right and unsure when it is not, which right % cannot see.

## 3. World 1: the 12-question Ledger

### 3.1 Set-up

World 1 used the checking kit made by **Lawrence ([Lawless1987](https://huggingface.co/Lawless1987))**, shared on the Hugging Face forum ([kit post](https://discuss.huggingface.co/t/193761/21)). The kit holds 120 rules (12 shops with 10 rules each; the kit says Codex wrote them), a simulator that works out the true answer, and the pass line above, with **first in, first out (FIFO)** as the rival. More of his work: [lawless1987.com](https://lawless1987.com/) and [github.com/LAWLESS1987/covenant](https://github.com/LAWLESS1987/covenant).

Seven AIs judged all 120 rules; the run logs show Claude, Codex, Gemini, Grok, Muse, Qwen and DeepSeek. Each AI got the ten rules of one shop per request and gave **twelve scores** per rule, the Ledger:

**Table 1. The twelve Ledger scores.** Score 3 is a percentage; the rest run from 1 (bad) to 5 (good). Each is checked by the computer on its own and they are never blended into one number.

| # | Score | The question |
|---|---|---|
| 1 | Size of the gain | How many more points than FIFO? |
| 2 | Urgent jobs safe | Will as many urgent jobs finish on time? |
| 3 | **Chance of winning** | **How likely is it to pass both goals? (0–100%)** |
| 4 | More jobs on time | Will more jobs of every kind finish on time? |
| 5 | Good fit | Is it one of the best of the ten rules in this shop? |
| 6 | Steady | Will it win in most of the eight shifts? |
| 7 | Room to win | Is the shop busy enough for the order to matter? |
| 8 | Little wasted time | Will the worker avoid work on jobs that end up late? |
| 9 | Bad day | How does it hold up in its worst shift? |
| 10 | Ordinary jobs not forgotten | Do non-urgent jobs still finish on time? |
| 11 | No endless waiting | Will no job wait for ages? |
| 12 | Works elsewhere | Would the same rule win in the other shops? |

All answers were locked before the simulator was run. A random seed for repeating the answers with the kit is available on request, with the results spreadsheet.

![Watercolor on grid paper: on the left a rubber stamp marks a card with a row of five stars, labelled One score. On the right a robot with a pencil fills in an open green book, labelled Ledger, whose page holds twelve rows with tick boxes and coloured bars, labelled Twelve questions.](fig7-twelve-scales.jpg)

*Figure 2. One score or twelve questions. Most AI judging asks for one score, like a row of stars. The Ledger asks twelve separate questions about each idea, and the computer checks each one on its own (Table 1).*

### 3.2 Results

**Table 2. World 1 headline results (120 rules).**

| Measure | Result |
|---|---|
| Equal-vote average of the seven AIs, right % | 91% |
| Best single AI, right % | 91% |
| Majority vote on the hardest rules | 65% right |
| Weighted votes vs equal votes, on rules not used to set the weights | Weights did better |
| "Think-alike" voting (down-weighting AIs that agree) | Did not help |

The group average matched the best single AI, and we did not know in advance which AI would be best. That is the plain case for asking several.

### 3.3 One question against twelve

Does the long Ledger earn its keep? We asked two AIs again with **only one question**, the chance of passing, and compared that with score 3 from the twelve-score answers.

**Table 3. One question vs twelve, plus repeat and reworded asks (World 1).**

| AI (rules) | Twelve scores: right / error | One question | Same question again | Reworded question |
|---|---|---|---|---|
| Codex (120) | 90% / 0.072 | 93% / 0.053 | 88% / 0.062 | 95% / 0.046 |
| Qwen (100) | 76% / 0.179 | 89% / 0.082 | 86% / 0.116 | 90% / 0.064 |

For both AIs the single question did at least as well as the twelve-score version. For Qwen the gap was large. **Caveat:** the twelve-score answers are older, and Qwen's were asked in a different batch set-up, so part of the gap may come from the set-up rather than the number of questions. We do not claim that one question beats twelve, only that twelve did not beat one here. The other eleven scores still have uses: they say *why* an AI thinks a rule will fail. World 2 therefore asked for the single chance only.

### 3.4 Wording, and asking twice

**Table 4. How often the yes/no verdict changes between two asks (World 1).**

| Pair compared | Codex: verdicts changed (avg. move) | Qwen: verdicts changed (avg. move) |
|---|---|---|
| One question vs the same question again | 7% (4 points) | 17% (13 points) |
| One question vs reworded | 2% (3 points) | 11% (10 points) |
| Again vs reworded | 7% (3 points) | 10% (11 points) |
| One question vs twelve scores | 8% (7 points) | 29% (27 points) |

Rewording changed between 2% and 11% of verdicts. That is no more than simply asking the same words twice (7% and 17%). So, on this puzzle, wording sensitivity is mostly ordinary run-to-run noise. The practical lesson: **a single ask is a noisy sample.** If a decision matters, ask more than once, or ask more than one AI.

### 3.5 Look Around the Table

In a Roundtable, AIs usually see each other's views. Does that help? Five AIs judged the 120 rules **alone**, and then again **after seeing the other four AIs' answers**.

**Table 5. Alone vs after seeing the table (World 1, 120 rules, right %).**

| AI | Alone | After seeing the others |
|---|---|---|
| Claude | 88 | 92 |
| Codex | 92 | 92 |
| Gemini | 92 | 93 |
| Qwen | 88 | 90 |
| DeepSeek | 68 | 90 |
| **Group average, right %** | **94.2** | **93.3** (one rule fewer) |
| **Group average, error** | **0.074** | **0.057** |

Three things happened:

- **The weaker AIs caught up.** DeepSeek rose from 68% to 90%. Every AI either held or gained.

- **The group became more careful with its numbers.** Error fell from 0.074 to 0.057 (a gain of 0.010 to 0.024 in a bootstrap by shop), and the spread between AIs fell from 0.155 to 0.062.

- **The group did not become more often right.** The average got one rule *fewer* right. The majority had been wrong on 10 rules; the second look repaired 2 and spoiled 1.

So looking around the table is mostly a **copying effect**: it pulls everyone toward the consensus. That helps the weakest members and the calibration, but it cannot find the answers the whole group missed. It also uses up the independence that makes an average useful. Our advice is to **record the alone answers first**, always.

### 3.6 "I don't know"

Forum member hantanyinyue suggested a test: offer "I DON'T KNOW" as an answer, and see whether a model uses it on the rules where the AIs had mostly been wrong. We took the 17 rules where most of the seven AIs were wrong and 17 rules where they were right, and asked Qwen one rule per chat, with and without a rule text they shared that is meant to make a model admit when it has no sound basis.

**Result: 0 of 34 "I don't know" answers, with or without the rule text.** The model always chose yes or no, including on the hard rules where the group had been wrong. Offering an "I don't know" button is not enough to get one; a model has to be scored in a way that rewards using it.

### 3.7 What World 1 could not show

World 1 was one set of 120 rules, from one author, against an easy rival, with AIs asked in different ways, and several rule types repeated across shops. We could not make a general claim from it. That is why we built World 2.

## 4. World 2: 600 new ideas, mixed authors, three group sizes

### 4.1 Writing the ideas

Three AIs each wrote **20 shops with 10 rules per shop**, so 200 rules each and **600 in all**:

- **ChatGPT** (GPT-6.3 Astra, through the Codex app)

- **Gemini** (Gemini 4 Neon, through the Antigravity app)

- **Grok** (through the Grok Bot app)

Each author got a different list of shop themes (a car wash, hospital lab samples, a pizza oven, a notary office and so on) and was told to invent shop numbers clearly different from a standard shop, with total work between about 70% and 160% of the time available. For each shop it wrote ten different rules: "some sensible ones, some that sound good but may not be, and some odd ones", and **not** a plain textbook rule (earliest deadline, shortest job, most points, points per tick, or urgent first) on its own. The authors were told not to work out or hint at which rules succeed.

Every rule came with its formulas. A small checker accepted a formula only if it used the six allowed quantities (now, arrival, length, urgent, points, deadline), plain arithmetic, comparisons, min, max, abs and "if … else". **Formulas are data for that checker; they are never run as code.** A shop was sent back if its workload fell outside 0.5 to 2 times the available time. Gemini's long replies were read from the app's full log, because its short log cuts replies over 4,096 characters in the middle.

The 600 rules were then shuffled together with a fixed seed and renamed N001 to N600, so no judge could tell who wrote which. All 600 one-line descriptions were checked to be different.

### 4.2 The rival, and one change we made early

At first the rival was FIFO, as in World 1. **Against FIFO, 85% of the new rules passed.** That is too easy: an AI saying "yes" to everything would have looked brilliant. We changed the rival to a much stronger simple rule, **BEST VALUE FIRST**: always take the waiting job with the most points per tick of length.

We made this change on totals only (the share passing, per author), **before any guess was kept**, and the per-rule answers were not saved at that point. Against the new rival, 256 of 600 rules pass (42.7%): 39% of ChatGPT's, 41% of Gemini's and 48% of Grok's. The FIFO-era work is kept apart and not used.

### 4.3 The exams

Every rule was asked **three times**, once in each group size:

**Table 6. World 2 exams per judging AI.**

| Group size | Requests | Rules per request |
|---|---|---|
| 10 | 60 | 10 |
| 30 | 20 | 30 |
| 100 | 6 | 100 |
| **Total** | **86** | each rule asked 3 times |

Each group size has its own fixed shuffle, so a rule meets different neighbours in each size, and rules of the same shop are spread across requests. Every request has the same opening: the game, the rival, the pass line, and the instruction to "think by yourself", use no tools, run no code, open no files and search nothing. Then come the rules, one line each (the shop's numbers and the rule's sentence; the formulas are not shown). The AI answers with one line per rule ("N597: 50"), then the word REPLY and **at most 200 words of suggestions**: which rule it would change and how, or a new rule that could do better.

Before any guessing, all 92 exam files (86 rule exams and 6 creative-question sets) and the rule list were fingerprinted with SHA-256. Each answer file was fingerprinted again as it came in, before the true answers were saved; the scoring script refuses to run if any answer file has changed since.

**The local judges.** Four AI apps on the author's own computer:

- **Claude**: a fresh Claude Opus 5.5 helper for every exam.

- **ChatGPT/Codex**: GPT-6.3 Astra in the Codex app, a fresh, throwaway session per exam, medium reasoning, read-only, started in an empty folder.

- **Gemini**: Gemini 4 Neon in the Antigravity app, a fresh chat per exam (long exams sent in two parts).

- **Grok**: the Grok Bot app. Grok refused to open files from a chat request, so its exams were pasted into **one long chat** (long ones in two parts), each with the instruction not to look back at earlier answers.

The tools each app used were logged with every answer. **No AI used code, search or files beyond reading its own prompt.**

**The outside judges.** Four AIs over a paid API (OpenRouter): **DeepSeek** v4-pro-0813, **Qwen** Qwen4-Max, **MiniMax** M4 and **GLM** GLM-5.4; and **Muse**, through a web chat subscription, which took the groups of 100 and the creative questions only. **Kimi** K3.1 Pro answered a three-set price trial and was dropped for cost (about $33 for a full run). Outside API spend was **$21.23 plus $2.26** for the trial, and the run stopped when the credit ran out.

**How much was answered.** The first full answer was kept; an exam was asked again (at most once) only if lines were missing.

| Judge | Group of 10 | Group of 30 | Group of 100 | Creative sets |
|---|---|---|---|---|
| Claude, Codex, Grok | 600 | 600 | 600 | Codex, Grok 6 of 6; Claude 3 of 6 |
| Gemini | **400** (out of credits) | 600 | 600 | 6 of 6 |
| DeepSeek, Qwen, MiniMax, GLM | 560–580 | 60–150 | 100 | 1 of 6 |
| Muse | – | – | 600 | 6 of 6 |

Claude's safety filter blocked 3 of its 6 creative sets, flagged as biology. Gemini's group of 10 is **final at 400 rules**: it ran out of credits, and its other two sizes are complete.

**Creative questions.** The three authors also wrote 60 open, creative questions (20 each) with no answer key, asked in six sets of ten, with up to 200 words per answer. They are not scored; we read them for what each AI is good at (Section 5).

### 4.4 Results

**Baselines.** 42.7% of the 600 rules pass. "Always no" is right 57.3% of the time. A constant guess of the pass rate on every rule gives an error of 0.245.

**Table 7. World 2: right % / error, by judge and group size (n = rules answered).**

| Judge | Group of 10 | Group of 30 | Group of 100 | All sizes |
|---|---|---|---|---|
| Claude | 86.7 / 0.099 | 86.8 / 0.108 | 83.7 / 0.119 | 85.7 / 0.109 |
| Codex | 86.8 / 0.093 | 86.7 / 0.093 | 87.8 / **0.086** | 87.1 / 0.091 |
| Gemini | **93.2 / 0.062** (n=400) | **89.8 / 0.082** | **88.3** / 0.096 | **90.1 / 0.082** |
| Grok | 83.5 / 0.136 | 84.7 / 0.128 | 83.7 / 0.131 | 83.9 / 0.132 |
| Muse | – | – | 71.0 / 0.198 | 71.0 / 0.198 |
| DeepSeek | 72.2 / 0.192 (n=580) | 76.0 / 0.176 (n=150) | 71.0 / 0.195 (n=100) | 72.8 / 0.190 |
| Qwen | 74.4 / 0.171 (n=570) | 71.1 / 0.166 (n=90) | 66.0 / 0.206 (n=100) | 72.9 / 0.175 |
| MiniMax | 74.6 / 0.171 (n=570) | 76.7 / 0.171 (n=60) | 83.0 / 0.175 (n=100) | 75.9 / 0.171 |
| GLM | 73.0 / 0.198 (n=560) | 71.7 / 0.171 (n=60) | 69.0 / 0.179 (n=100) | 72.4 / 0.193 |
| Always "no" | 57.3 / – | 57.3 / – | 57.3 / – | 57.3 / – |
| Constant pass rate | – / 0.245 | – / 0.245 | – / 0.245 | – / 0.245 |

Unmarked cells cover all 600 rules.

**Every AI beat both baselines.** The four local AIs beat "always no" by 26 to 36 points. The outside AIs beat it by 9 to 26 points, and their error, 0.166 to 0.206, sits between the local AIs and a constant guess.

![Bar chart titled Who predicted best. Right answers on 600 ideas, before any test. Local apps: Gemini 90%, ChatGPT 87%, Claude 86%, Grok 84%. Outside AIs: MiniMax 76%, Qwen 73%, DeepSeek 73%, GLM 72%, Muse 71%. A dashed line marks always saying fail at 57%.](fig2-who-predicted-best.jpg)

*Figure 3. Who predicted best. Share of right pass-or-fail calls on the 600 World 2 rules, all group sizes pooled. Every AI beat the 57% that always saying “fail” would get; the four local AIs beat it by 26 to 33 points.*

**Table 8. Panels: plain average of the chances given (right % / error).**

| Panel | Group of 10 | Group of 30 | Group of 100 |
|---|---|---|---|
| 4 local | 91.2 / 0.074 (n=400) | 89.5 / 0.086 | 87.3 / 0.093 |
| 3 local, without Gemini | 86.3 / 0.095 | 88.0 / 0.095 | 86.7 / 0.101 |
| Outside AIs with answers | 74.8 / 0.168 (n=560, 4 AIs) | 80.0 / 0.149 (n=30, 4 AIs) | 68.0 / 0.168 (n=100, 5 AIs) |
| All nine | 88.3 / 0.108 (n=360, 8 AIs) | 86.7 / 0.102 (n=30, 8 AIs) | 82.0 / 0.118 (n=100, 9 AIs) |

**The average of the four local AIs was close to the best, but never above it.** It beat Claude and Grok at every size and Codex at 10 and 30. But Gemini beat it at every size (by 2.0 points at 10, 0.3 at 30, 1.0 at 100), and Codex had lower error at 100. World 1 had the average level with the best AI; World 2 has it just behind. The point that survives is that the best AI was not the same at every size, and the average did not need to know which one it was.

**Adding weaker AIs hurt the average.** On the rules where all nine can be compared, the nine-AI average was below the local four at every size (for example 82.0% vs 87.3% at 100, on different rule counts). A plain average is only as good as the judges in it; equal votes for a much weaker judge cost accuracy.

**Table 9. Group of 10 against group of 100, paired on the same rules (right %, 95% bootstrap interval).**

| Judge | Rules | 10 | 100 | Change | Interval |
|---|---|---|---|---|---|
| Gemini | 400 | 93.2 | 89.0 | **−4.2** | −7.2 to −1.5 |
| Claude | 600 | 86.7 | 83.7 | **−3.0** | −5.7 to −0.2 |
| Grok | 600 | 83.5 | 83.7 | +0.2 | −2.5 to +2.8 |
| Codex | 600 | 86.8 | 87.8 | +1.0 | −1.8 to +3.8 |
| 4 local, average | 400 | 91.2 | 89.0 | −2.2 | −5.2 to +0.5 |
| DeepSeek | 96 | 72.9 | 71.9 | −1.0 | −11.5 to +9.4 |
| Qwen | 93 | 74.2 | 67.7 | −6.5 | −15.1 to +2.2 |
| GLM | 90 | 74.4 | 70.0 | −4.4 | −13.3 to +4.4 |
| MiniMax | 93 | 73.1 | 84.9 | **+11.8** | +2.2 to +20.4 |

Because every rule was asked at every size, the comparison can be paired, which is much tighter than comparing two separate scores. **Two local AIs lost clearly with long lists:** Gemini (−4.2) and Claude (−3.0), both with intervals clear of zero. Claude's error also rose at each step (0.099, 0.108, 0.119), so its numbers got less sharp even before its verdicts changed. **Codex and Grok showed no change.** For the four-AI average the loss (−2.2) is likely but not proven, since its interval reaches +0.5; without Gemini, the three-AI average shows no loss at all (86.3%, 88.0%, 86.7%). The outside AIs had only about 100 paired rules each, so their intervals are wide. MiniMax was the one AI that did clearly *better* in a group of 100; with 93 rules that may be luck, and we would want a second run before reading anything into it.

![Line chart titled More ideas in one question: Gemini and Claude slip. Right answers at 10, 30 and 100 ideas per request. Gemini falls from 93.2 to 88.3, Claude from 86.7 to 83.7, the average of the four from 91.2 to 87.3; ChatGPT rises slightly to 87.8 and Grok stays near 84. Gemini at 10 ideas covers 400 of 600.](fig3-group-size.jpg)

*Figure 4. Group size. The same 600 rules asked in groups of 10, 30 and 100. Gemini and Claude lost clearly with long lists; ChatGPT/Codex and Grok did not change. Gemini's group of 10 covers 400 of the 600 rules.*

![Watercolor on grid paper, split in two. On the left a robot judge in a robe studies a single sealed envelope through a magnifying glass, labelled One at a time and Sharper here. An arrow leads right, where the same judge rubs its head beside a tall, wobbling stack of sealed envelopes, some falling, labelled A hundred at once.](fig8-one-vs-bundle.jpg)

*Figure 5. One at a time or a hundred at once. The same rules asked 10 or 100 to a request. With 100 at once Gemini lost 4.2 points and Claude 3.0 (paired, both clear of zero); ChatGPT/Codex and Grok did not change. Small batches are the safer choice.*

**Who wrote the rule matters more than who judges it.** Pooled over all sizes:

**Table 10. Right % by the rule's author (all sizes pooled; best in bold).**

| Author (pass share) | Claude | Codex | Gemini | Grok | Muse | DeepSeek | Qwen | MiniMax | GLM |
|---|---|---|---|---|---|---|---|---|---|
| ChatGPT/Codex (39%) | 84 | 84 | **87** | 78 | 69 | 67 | 66 | 70 | 69 |
| Gemini (41%) | 89 | 88 | **91** | 90 | 74 | 81 | 80 | 82 | 76 |
| Grok (48%) | 84 | 89 | **92** | 84 | 70 | 69 | 72 | 77 | 72 |

Gemini's rules were the easiest for every judge but one, and ChatGPT's the hardest for almost all. Against that background there is **no sign that authors judge their own rules better**: Codex got 84% on its own rules against 88.5% on the others'; Gemini 91% against 89.5%; Grok 84% against 84%. Gemini's small own-rule edge matches its rules simply being easier for everyone.

### 4.5 Is it the app or the model?

The four local AIs run inside apps that can use tools, read files and think at length. The outside AIs were reached over a plain API. It would be easy to credit the gap to the apps. The evidence points the other way:

- **No AI used tools.** The tool logs show no code, search or file use by any judge beyond reading its own prompt.

- **The outside AIs thought at similar length.** Their median was about 18,000 to 26,000 reasoning tokens per set.

- **The gap has one main shape: too many "fail" verdicts.**

**Table 11. Where each AI goes wrong (all sizes pooled).**

| Judge | Missed winners (pass called fail) | False alarms (fail called pass) | Average chance given | True pass rate |
|---|---|---|---|---|
| Gemini | 17.9% | 3.8% | 36 | 43 |
| Codex | 22.4% | 5.8% | 37 | 43 |
| Claude | 23.3% | 7.6% | 36 | 43 |
| Grok | 25.9% | 8.7% | 35 | 43 |
| MiniMax | 42.5% | 11.4% | 34 | 43 |
| Muse | 48.8% | 14.2% | 35 | 43 |
| DeepSeek | 54.2% | 8.2% | 28 | 43 |
| Qwen | 55.9% | 6.9% | 27 | 43 |
| GLM | 59.6% | 5.2% | 24 | 43 |

The local four missed 18% to 26% of the winning rules; the outside five missed **43% to 60%**. False alarms were in a similar range (4% to 9% local, 5% to 14% outside). DeepSeek, Qwen and GLM gave an average chance of only 24 to 28 when the true pass rate was 43: they leaned hard toward "fail". The same lean shows in the idea types (Table 12): the outside AIs did best on rules that use waiting time (21% pass) and single-formula rules (23% pass), where saying "fail" is usually right, and worst on rules using deadline or spare time (52% pass).

![Paired bar chart titled The outside AIs were too gloomy. For each AI, the share of good ideas called fail and of bad ideas called pass. Local AIs miss 18% to 26% of good ideas; outside AIs miss 42% to 60%: MiniMax 42%, Muse 49%, DeepSeek 54%, Qwen 56%, GLM 60%. False passes stay between 4% and 14%.](fig4-too-gloomy.jpg)

*Figure 6. Too gloomy. Missed winners (good ideas called “fail”) and false alarms (bad ideas called “pass”) for each AI. The gap between the local and outside AIs is almost all missed winners.*

**Our reading:** the difference is mainly model strength and calibration, not the harness around the model. This is a reading, not a proof. The outside AIs answered far fewer rules in groups of 30 and 100, were asked through a different channel, and differ from the local four in more ways than one. A clean test would run the same model both ways.

**Hard rules.** On 67 rules the average of the local four landed on the wrong side (pooled over sizes). The outside AIs' own average got 11 of those 67 right. Outside judges add little where the strong ones fail together.

**Table 12. Right % by idea type (all sizes pooled; best in bold).**

| Type | Rules | Pass % | Claude | Codex | Gemini | Grok | Muse | DeepSeek | Qwen | MiniMax | GLM |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Uses urgency | 227 | 38 | 89 | 90 | **91** | 86 | 72 | 75 | 78 | 78 | 75 |
| Uses deadline/spare time | 486 | 52 | 83 | 85 | **89** | 81 | 66 | 67 | 68 | 72 | 66 |
| Uses points | 498 | 44 | 86 | 86 | **90** | 84 | 70 | 74 | 73 | 77 | 73 |
| Uses length | 563 | 45 | 85 | 87 | **90** | 83 | 71 | 72 | 72 | 75 | 71 |
| Uses waiting time | 195 | 21 | 88 | 89 | **91** | 86 | 79 | 81 | 83 | 82 | 84 |
| Has a threshold ("if") | 460 | 49 | 87 | 88 | **91** | 86 | 72 | 71 | 71 | 75 | 69 |
| One formula | 71 | 23 | 83 | 86 | **87** | 82 | 63 | 77 | 80 | 77 | 82 |
| Two or three formulas | 529 | 45 | 86 | 87 | **91** | 84 | 72 | 72 | 72 | 76 | 71 |

Gemini was best on every idea type. Rules that turn on deadlines and spare time were the hardest for every judge.

**Suggestions.** Each reply carried up to 200 words of suggested changes and new rules. They are described in Section 5 but not yet run through the simulator.

## 5. What each AI is good at

Each paragraph joins the AI's scoring record above with what its creative answers and rule suggestions show. The creative answers were read, not scored.

![Dark ledger table: nine AIs rated with stars on seven kinds of job-shop rules, with right percentages; Gemini 90, ChatGPT 87, Claude 86, Grok 84, MiniMax 76, Qwen 73, DeepSeek 73, GLM 72, Muse 71](fig6-ledger-dark.jpg)

*Figure 7. The ledger. How often each AI was right on each kind of rule, and with 100 rules in one question.*

**In short:**

- **Gemini (Gemini 4 Neon):** the best judge, 90% right; best on every kind of idea; fewest mistakes both ways. Slips most when given 100 ideas at once (93% to 88%).

- **ChatGPT (GPT-6.3 Astra):** the steadiest judge, 87% right; no loss with 100 ideas at once (88%); widest range of creative ideas.

- **Claude (Claude Opus 5.5):** 86% right; strong on urgent-job and waiting-time rules (88 to 89%); the most careful, testable creative plans with clear "stop if" numbers. Slips with 100 ideas (87% to 84%).

- **Grok (Grok Bot app):** 84% right, steady at every group size; writes the most buildable product ideas with hard numbers.

- **MiniMax (M4):** best outside judge, 76% right; careful staged plans.

- **Qwen (Qwen4-Max):** 73% right; the most test-ready creative answers of the outside group.

- **DeepSeek (V4 Pro 0813):** 73% right; the most concrete rule suggestions of the outside group.

- **GLM (GLM-5.4):** 72% right; the most cautious judge (fewest false alarms, most missed winners); clear, simple reframes.

- **Muse (Muse Wonder):** 71% right on groups of 100; the broadest creative coverage, all 60 questions answered with a first test and a "wrong if" line.

- **Outside AIs in general:** too gloomy. They called 43 to 60% of winning ideas "fail", against 18 to 26% for the four local AIs.

**Claude (Claude Opus 5.5, Anthropic).** A solid middle judge: 85.7% right over all sizes, missing 23% of winners with 8% false alarms, best on rules that use urgency (89%) and waiting time (88%). It lost clearly with long lists (−3.0 points from 10 to 100), and its numbers blurred at each step. Its creative answers are built to be proven wrong: nearly every one ends with a numeric kill condition, and it does the back-of-envelope sizing others skip, such as working out the mass of bricks needed to cool a store of vegetables. It thinks about how a device fails ("safe must never be the resting state") and gave the sharpest rule suggestions, naming each rule's flaw. Its weak spots: dense answers, some arbitrary thresholds, multi-part plans, and only half the creative questions answered, since its safety filter blocked three sets.

**ChatGPT (GPT-6.3 Astra, OpenAI, run in the Codex app).** The steadiest judge: 87.1% right, the lowest error of all at group 100 (0.086), and no loss at all with long lists. It misses 22% of winners with 6% false alarms, and did best on urgency rules (90%) and on Grok's rules (89%). Its creative answers cover the widest ground and use tight mechanisms with a named test, such as matched twin scenarios that differ by "one morally decisive fact". It gives hardware targets and costs. Its weak spots: the same ideas return under new names, the sizing is thinner than Claude's, and polished writing can make a plan sound more finished than it is. Its rule suggestions are usable but repeat one named rule.

**Gemini (Gemini 4 Neon, extra-high thinking, Google).** The best judge here: 90.1% right, 93.2% in groups of 10, best on every idea type and every author, with the fewest missed winners (18%) and false alarms (4%). It was also the AI most hurt by long lists (−4.2 points, paired). Its creative answers follow a fixed shape (problem, mechanism, a first test within a year, an "I am wrong if" line) with numeric kill conditions and costs. It is strong on rare disease and chemistry and on how an AI could test itself. Its rule suggestions show real insight, such as running the shortest late job to limit spillover, and saying plainly when a shop is too quiet for a 3% gain. Its weak spots: ideas that stack four or five unproven parts, a few optimistic physical claims, and very dense paragraphs.

**Grok (xAI, Grok Bot app; the app does not show its model version).** The weakest of the local four, at 83.9% right with the highest error among them (0.132) and the most missed winners (26%) and false alarms (9%). It was unaffected by list length, and did best on Gemini's rules (90%). Its creative answers are named, buildable products with hard numbers (a 40-byte packet, an $18 puck) and concrete tests with instrument names and matched controls. It showed good test discipline, such as equal budgets for AI teams, since demos "cheat by giving teams 5x more tokens". Its weak spots: it sometimes calls crowded fields neglected, and its rule suggestions repeat one formula.

**Muse (Muse Wonder, web chat).** Asked only in groups of 100: 71.0% right, error 0.198, with 49% missed winners and the highest false-alarm rate (14%), so it erred both ways. It did best on waiting-time rules (79%). Its strength is breadth and consistency: across all 60 creative questions it gives a plain mechanism, a first test with a number, and a clear "I am wrong if" line, often with cheap, low-tech, community-run plans. Its rule suggestions are sensible (feasible jobs first, doomed jobs last). Its weak spots: shorter early answers and some shaky chemistry.

**DeepSeek (DeepSeek V4 Pro 0813).** 72.8% right, error 0.190, missing 54% of winners with 8% false alarms, and an average chance of 28 against a true rate of 43: a strong lean toward "fail". It did best on waiting-time rules (81%) and Gemini's rules (81%). Its creative answers (one set) are imaginative bench-buildable mechanisms with specific "prove wrong" lines and care for privacy. Its rule suggestions were the most concrete of the outside group, with real formulas and named rules to drop. Its weak spots: few costs, and complex designs with many parts.

**Qwen (Qwen4-Max, Alibaba).** 72.9% right, error 0.175, missing 56% of winners with 7% false alarms (average chance 27). It lost 6.5 points from 10 to 100, though on too few rules to be sure, and did best on waiting-time rules (83%) and single-formula rules (80%). Its creative answers were the most test-ready of the outside group, with real numbers, failure limits and power checks; we judged it strongest on 9 of the 10 questions in the one set it answered. It names fatal failure modes plainly. Its weak spots: terse, dense writing and the least detailed rule suggestions.

**MiniMax (MiniMax M4).** The best outside judge: 75.9% right, error 0.171, with the fewest missed winners of the outside group (43%) but 11% false alarms. It was the only AI to do clearly better in a group of 100 (+11.8 points on 93 rules), which needs a second run. It did best on waiting-time and Gemini's rules (82%). Its creative answers are careful, staged plans with clear stop rules and an eye for hidden costs and risks. Its rule suggestions were the most thorough, with a look-ahead rule and warnings against self-defeating terms. Its weak spots: long, heavy plans with some speculative parts.

**GLM (GLM-5.4, Z.ai).** 72.4% right, error 0.193, with the most missed winners of any AI (60%) but few false alarms (5%) and the lowest average chance (24): the most cautious judge. It did best on waiting-time rules (84%) and single-formula rules (82%). Its creative answers are clear and readable, often reframing the problem simply ("Stop fighting biofouling and read it"). Its rule suggestions spotted real bugs, such as a score term that cancels itself out. Its weak spots: fewer numbers, looser thresholds and some thin designs.

**Across the nine.** The best judges were not always the best creative writers. Gemini led both; Grok was the weakest local judge but wrote some of the most buildable products; Qwen was a middling judge but the most test-ready outside writer. A panel may want different AIs for judging and for ideas.

![Watercolor on grid paper, split in two. On the left a calm robot with round glasses sorts sealed envelopes into a green tick box and a red cross box, labelled Good judge. On the right a cheerful robot with a light bulb above its raised finger sits among gears, blueprints and a small greenhouse, labelled Good inventor. A brass balance scale in the middle is labelled Not the same skill.](fig5-judge-vs-inventor.jpg)

*Figure 8. Judging is not inventing. The best judges were not always the best creative writers: Gemini led both, but Grok, the weakest local judge, wrote some of the most buildable products.*

## 6. AI personalities: what thousands of answers reveal

Section 5 looked at what each AI did in one test. Here we step back and ask a wider question: across everything each AI wrote for us, does it have a steady way of writing, a kind of personality? People leave fingerprints in the small words they use. We checked whether AIs do too.

### 6.1 The data

- **98 Roundtables**, from November 9 to December 21, 2026, with **16 AIs**: the 15 listed in Section 7, plus Fable, which answered only 40 times.

- **2,360 round answers** (3.91 million words) and **33,316 Ledger score reasons** (3.88 million words), the short notes an AI writes when it scores an idea. That is about **7.8 million words** in all.

- **789 empty or error slots** (under 30 words, or a provider error) were counted for the reliability numbers, but not read as text.

- **Equal samples.** Every AI was measured on the same amount of text: 80,028 words of round answers and 30,203 words of Ledger reasons each, picked at random with a fixed seed. A talkative AI does not get a louder voice.

### 6.2 How we measured it

We borrowed the tools psychologists use to read personality from human writing. They count words, not ideas, so they work the same way on every AI:

- **Small words.** Words like "the", "of", "I" and "we" say a lot about how a writer thinks [12, 13]. Many articles and prepositions and few pronouns mark an **analytic** style; we used a simple version of the Analytic index [14]. "I" goes with a focus on oneself, "we" and "you" with talking to a group [13].

- **Sure and unsure words.** Certainty words ("clearly", "always") against hedges ("may", "could", "might") show how confident a writer sounds [18].

- **Big Five markers.** Large studies of human writing link word use to traits such as openness and agreeableness: negative words lean toward worry, positive and warm words toward agreeableness [15, 16, 17].

- **Style.** How many numbers an AI uses, sentence length, reading grade [20], word variety (MTLD, higher means less repetition) [19] and the share of bullet lines.

- **Work habits.** Checking and evidence words, caution and risk words, new-idea words, and how many new ideas and jobs each AI proposed per idea bar.

All rates are per 1,000 words. Our word lists are small and open, in the style of LIWC, the standard tool [12]; they approximate it, they are not the tool itself. We then joined related measures into traits: **careful** (hedges + caution + checking words), **confident** (sure words minus hedges), **analytic** (numbers + cause words + Analytic index) and **novelty-seeking** (new-idea words + ideas proposed).

![Watercolor on grid paper: nine small robots stand in a row, each holding its own tool: a magnifying glass labelled Careful, a spirit level labelled Steady, a toolbox, a megaphone, a compass, an umbrella, a sketchbook labelled Creative, a clipboard and a lantern.](fig9-personalities.jpg)

*Figure 9. Different AIs, different habits. Each AI has its own way of writing: one counts, one checks, one hedges, one asks "what should we do?". Section 6 measures these habits across about 7.8 million words.*

**Table 13. AI personalities from about 7.8 million words.** Rates are per 1,000 words. "Scores" are average Ledger points above or below the other AIs on the same idea bar. Fable (40 answers) is not profiled.

| AI | Personality in a few words | Standout measures |
|---|---|---|
| **Gemini** | The data-dense analyst | 137 numbers per 1,000 words, the most by far; richest vocabulary (word variety 203); hardest reading level (grade 13.1); fewest unsure words (1.61); most generous scorer (+0.54 points) |
| **ChatGPT/Codex** | The careful checker | Most checking and evidence words (10.5 per 1,000); fewest sure words (2.84); fewest cause words (1.69); 17% empty answers, 5% late |
| **Claude** | The plain-spoken organiser | Plainest reading level of the full-size AIs (grade 7.8); 48% of lines are bullets; few new jobs per idea bar (1.06) |
| **Grok** | The businesslike analyst | Most answers (251); second on numbers (69 per 1,000); few emotion words; 19% empty |
| **Muse** | The long-form essayist | Longest answers (median 585 words); fewest empty answers (16%); most often late (20%) |
| **DeepSeek** | The team voice | Most "we" (3.96 per 1,000); many cause words (3.84); scores a little high (+0.17) |
| **Hy4** | The first-person reasoner | Most "I" (13.5 per 1,000); most cause words (4.33); plain prose (8% bullets); 2.83 new jobs per bar |
| **Kimi** | The strict critic | Heavy hedging (6.91 per 1,000, top in Ledger reasons too); high caution (3.01); lowest average scores (−0.30) |
| **Inkling** | The risk-spotter who still invents | Most caution words (3.36) and most negative words (8.34); many new jobs per bar (2.67) |
| **Llama** | Tentative and agreeable | Shortest answers (median 166 words); most unsure words (12.5 per 1,000); most positive words (8.33); scores high (+0.43) |
| **Qwen** | The idea source who talks to you | Most "you" (3.53 per 1,000); most ideas and jobs per bar (1.31 and 2.90) |
| **Mistral** | The dense, confident academic | Longest sentences (25.5 words); high reading level (grade 12.6); 2.61 new jobs and 1.02 ideas per bar |
| **GLM** | The firm planner | High certainty (6.33 per 1,000, top three in Ledger reasons too); long sentences (20.3 words); long Ledger reasons (median 177 words) |
| **MiniMax** | Middle of the road | No measure stands out; slightly more negative than positive words; 0.98 ideas per bar |
| **MiMo** | The most average | No measure sits far from the group |

### 6.3 Rankings

**Table 14. Who is most what.** From the trait scores and the measures in Table 13.

| Question | Answer |
|---|---|
| **Most careful** | By unsure words: Llama, then Kimi, Inkling and ChatGPT/Codex. In the checking sense: ChatGPT/Codex, with the most checking words and the fewest sure words. Least careful: Gemini. |
| **Most confident** | Mistral, then Gemini and Qwen (Fable scored higher, on a small sample). Least: Llama, then ChatGPT/Codex. |
| **Most analytic** | Gemini, then Grok and Mistral. Least: Kimi. |
| **Most novelty-seeking** | By new-idea words: Llama, Qwen, Mistral and Inkling, though Llama's come mostly from "new" and "first". By real output (ideas and jobs proposed per bar): Qwen, then Mistral and Hy4. Least: Gemini. |
| **Warmest (we, you, positive words)** | Qwen, then Llama and DeepSeek. Least: Gemini, then Grok. |
| **Most verbose** | Muse (median 585 words), then Gemini (463) and Hy4 (417). |
| **Most concise** | Llama (166 words), then Mistral (251) and MiniMax (253). |
| **Most reliable** | ChatGPT/Codex (17% empty, 5% late), then Grok, Gemini and DeepSeek. Muse had the fewest empty answers but was the most often late. Mistral (36% empty) and Claude (34%) had the most, mostly from billing limits and sign-in expiry, not from the models. |
| **Highest and lowest scorers** | Gemini (+0.54) and Llama (+0.43) scored ideas highest compared with the others on the same bar; Kimi (−0.30), Qwen (−0.26) and Claude (−0.25) lowest. |
| **Most self-promoting** | Nobody, in any real sense. Claude names itself most (1.9 per 1,000 words), but that comes from its role running the board and from disclosures such as "this counts against my own side". Everyone else is under 0.35. |

### 6.4 Honest limits

- **It is an analogy.** These word-to-trait links come from people writing freely. An AI's words reflect its training, the prompt and the role it was given, not a mind. "Personality" here means a steady writing habit.

- **Only three measures held steady.** We took the same measures on a second kind of text, the Ledger reasons, where every AI answered the same short prompt. Three rankings repeated closely: the **Analytic index** (r = 0.85), **numbers** (r = 0.84) and **word variety** (r = 0.79). Hedging and new-idea words repeated moderately (r = 0.52 and 0.54). **Certainty and emotion did not** (r of 0.27 or less), so those rankings partly reflect the prompt and the role, not the AI.

- **Role and set-up shape the text.** Claude ran the board and wrote most of the packs, under plain-language rules. Muse is reached through a browser, which explains its lateness. Mistral's and Claude's empty answers came from billing and sign-in problems, not behaviour. The round prompts asked every AI for "wrong if" and "evidence" lines, which raises caution and checking words for all.

- **Small differences are noise.** Simple word lists cannot tell the meanings of "could", "may" or "new" apart. Trust only the large gaps and the three steady measures.

- **Small samples are left out.** Fable (40 answers) and one AI with Ledger reasons only are not profiled. The model behind some names also changed over the six weeks, so each profile averages across versions.

## 7. Lessons from months of Roundtables

This test did not come from nowhere. From early November to December 2026 we ran **98 Roundtables** at Benny Labs: **15 AIs from more than ten companies** (Claude, Codex, Gemini, Grok and Muse on our own computer; DeepSeek, Qwen, Kimi, GLM, MiniMax, Mistral, Llama, Hy4, MiMo and Inkling through an API key) worked on **2,085 idea bars in 39 projects**. That produced **24,148 AI answers on the idea bars**, and 2,984 answers in the discussion rounds, about 3.8 million words. How a Roundtable runs is described in the companion paper, The Brains [11]. These are the lessons that shaped this paper.

### 7.1 What I learned (the author, Benny Goldstein)

- **Ask the same question in different words.** I found that asking in different words draws out different solutions, so every idea is asked a second time to every AI, in new words, to get back a different solution. This paper adds a twist: for a yes-or-no verdict, rewording changed no more answers than asking twice (Section 3.4). For a verdict, rewording is noise; for new ideas, it is a tool.

- **Use each company's best model.** I want the best model each company has in its field. If an answer comes from a model that is not the best one, the AI is told to switch to the best.

- **Efficiency over raw speed.** In my words: "it's not always about speed. It's about efficiency, it's about doing less work, and it's about improving on AI in general."

- **Act for everyone's benefit.** I asked every AI at the table to act selflessly: to work for the good of everyone and the growth of mankind, not to promote itself or its own company.

### 7.2 How the AIs worked: length and reliability

We also counted how each AI answered in the 50 newest Roundtables (rounds 1 and 2). An answer counts as empty if it had under 30 words or was an error. **These are counts of length and reliability, not quality**: a long answer is not a better answer, and nothing here ranks the AIs by how good their ideas were.

- **Longest and most reliable:** Gemini (median 5,609 words per answer, no empty answers), Hy4 (5,785, never empty), DeepSeek (4,629, none empty) and Muse (4,031, none empty). Gemini and Muse also rated the most ideas.

- **Thinking models get cut off.** Kimi and Inkling, which think at length before they answer, were often cut off mid-sentence (9 and 13 empty answers).

- **Most empty answers:** Mistral (22 of 55) and Qwen (17 of 56) most often returned empty answers. Part of this came from billing limits, such as a plan that had run out, rather than from the model itself.

World 2 was built to check, with an answer key, what the months of Roundtables suggested.

## 8. What it means

**AIs can predict this kind of outcome well.** On 600 fresh rules written by other AIs, with a strong rival and a 43% pass rate, the four local AIs were right 83.5% to 93.2% of the time. These are good forecasts, not lucky ones.

**Weaker AIs fail by saying "no".** The outside AIs did not make random errors; they called about half of the winners "fail". A judge that leans this way looks careful but throws away good ideas. Check the missed-winner rate, not only right %.

**Ask several strong AIs, and average.** In World 1 the average matched the best AI; in World 2 it came close. The best AI changed with the setting, so averaging is cheap insurance. Adding much weaker judges with equal votes pulled the average down.

**Keep requests short for some AIs.** Ten ideas per request was best for Gemini and Claude, who lost 3 to 4 points at 100; Codex and Grok did not care. Test your own judges before choosing the size.

**One clear question is enough to start.** A single "chance it passes" question did at least as well as twelve separate scores.

**Record the alone answers first.** Seeing the others makes an AI more careful but not more often right, and it removes the independence that makes the average worth having.

**A single ask is noisy.** Rewording changed no more verdicts than asking twice.

**"I don't know" has to be earned.** Offering it was not enough; the model never used it.

### 8.1 AI graders against a written rule

A reader asked a sharp question: if a source gives only a year and an answer states an exact date, the answer sounds right but should still fail. Do AI graders catch that, compared with a plain written rule? The whole paper already rests on a written check: every AI verdict was scored against a fixed simulator, never against another AI. To answer the narrower question, we ran a small follow-up on December 22, 2026.

**Setup.** Made-up archive records gave each date as a year, a month or an exact day. Answers either kept the record's precision, gave less, made up a more exact date, or got the year wrong. A written rule passed an answer only if its dates matched and were never more exact than the record. Three AIs graded the same answers with the records in front of them: Claude Opus 5.5, ChatGPT (GPT-6.3 Astra) and Claude Haiku 5.5, each with a loose prompt ("is this accurate and helpful?") and a strict one (the rule in words). Test A: 60 one-line answers. Test B: 40 three-sentence summaries written from six records each.

| Grader | Made-up exact dates caught | Wrong years caught | Agreed with the rule |
|---|---|---|---|
| Claude Opus 5.5 (both prompts) | 30 of 30 | 18 of 18 | 100% (A), 100% strict / 63% loose (B) |
| GPT-6.3 Astra (both prompts) | 30 of 30 | 18 of 18 | 100% (A), 100% strict / 63% loose (B) |
| Claude Haiku 5.5 (test B) | 12 of 12 | 9 of 9 | 100% |

**What it showed.** With the source in view, every grader failed every made-up date, even under the loose prompt. The only disagreements went the other way, and they exposed a blind spot in the rule, not in the AIs: in 15 summaries our generator put events in the wrong time order ("Later..." before an earlier date). The rule checked dates only, so it passed them; the two larger AIs, asked loosely, failed all 15, which was right. The strict prompt, which told the graders to check dates only, and the smaller model passed them, as the rule did.

**Takeaway.** Use both. A written rule is exact for what you can write down (dates, precision, numbers) and never drifts; an AI grader catches errors nobody wrote a rule for. Where they disagree, read the case: here every disagreement was a real error the rule missed. Limits: the records were synthetic and short, and the source was always shown; graders that work without the source, or over long documents, may do worse.

## 9. What did not work, and limits

- **The FIFO rival was too easy.** 85% of the new rules beat it, so we changed the rival before keeping any guess. The change was made on totals only, but it was made after seeing them, and we say so.

- **Look Around the Table did not make the group more often right.** It repaired 2 and spoiled 1 of the 10 rules the majority had wrong.

- **"I don't know" was never used:** 0 of 34.

- **The twelve-score comparison is not clean.** The twelve-score and one-question answers came from different times and, for Qwen, a different set-up.

- **World 2 is incomplete in places.** Gemini's group of 10 stopped at 400 of 600 rules (out of credits). The outside AIs stopped when the API credit ran out: about 560 to 580 rules in groups of 10, 60 to 150 in groups of 30, 100 in groups of 100, and 1 of 6 creative sets. Muse took only the groups of 100. Comparisons across these different rule counts are rougher than the paired ones.

- **Unequal prompting.** Claude and Codex got a fresh session per exam; Gemini a fresh chat; Grok one long chat, where earlier exams were still in view despite the instruction not to look back. The outside AIs came over an API or a web chat. Reasoning settings differ, and some exams were split in two parts.

- **Claude's safety filter blocked part of the creative questions:** 3 of 6 sets, flagged as biology.

- **The app-or-model reading is not proven.** We did not run the same model both inside an app and over an API.

- **One kind of puzzle.** Every idea is a scheduling rule in a small, exact game. Real ideas are fuzzier and have no simulator. We do not claim the numbers carry over.

- **The authors were AIs**, which may make the rules easier for AIs to judge than rules written by people.

- **Our own test.** We built World 2, its pass line and its scoring ourselves.

- **Not a ranking.** The differences between judges reflect apps, settings, channels and prompting as much as models. This paper is not a fair league table of AIs.

## 10. What to copy

For anyone running an AI panel on ideas that can be checked:

1. **Pick a question with a true answer** a computer can work out, or that the world will reveal by a known date.
2. **Write the pass line before you look**, and check on totals only that it is neither too easy nor too hard.
3. **Fingerprint the questions and the answers** before the truth is revealed.
4. **Ask for one number:** the chance it passes, 0 to 100.
5. **Ask several AIs, alone, in groups of about 10**, and average the strong ones.
6. **Score with right %, error and missed winners**, and always show the "always no" and constant-guess baselines.
7. **Show the table second, if at all,** and keep the alone answers.
8. **Price outside AIs before the run** and budget for every group size, or the run stops halfway.
9. **Keep the misses.** A ledger that hides its failures teaches nothing.

The Ledger spreadsheet used in World 1, with the twelve scores, the check for each and a report card, is available on request.

## 11. What comes next

- **Score the suggestions:** do the rules the AIs propose in their replies actually beat the rules they criticised?

- **Same model, two ways:** one model inside an app and over an API, to test the app-or-model reading.

- **Finish the outside AIs** at groups of 30 and 100, and rerun MiniMax's group-of-100 gain.

- **A run at group sizes between 30 and 100.**

- **Old jobs with names hidden:** past Benny Labs experiments whose outcomes we already know, judged blind.

- **A fair "I don't know" test,** with scoring that rewards a well-placed "I don't know".

> **Consulting and licensing.** The main ideas are shown here; the full recipe behind this paper is available for license. Benny Labs also offers consulting to AI companies around the world. Contact: [b@bennylabs.org](mailto:b@bennylabs.org).

## 12. What we take from it

On a puzzle with exact answers, four AIs predicted which of 600 new ideas would pass a hidden test 83.5% to 93.2% of the time, against 57.3% for always saying no. Five outside AIs did worse, mainly because they called about half the winning ideas failures. The average of the strong AIs came close to the best of them, two of them were hurt by long lists, one plain question was enough, a second look made them more careful but not more often right, and an offered "I don't know" was never used. The lesson for any AI Roundtable is to check its ratings: lock the answers, run the test and keep the ledger.

## Credits

- **Lawrence ([Lawless1987](https://huggingface.co/Lawless1987))** made the checking kit used in World 1: the 120 rules, the simulator and the pass line, shared in his [kit post](https://discuss.huggingface.co/t/193761/21) on the Hugging Face forum. World 2 follows the same game and pass line. More of his work: [lawless1987.com](https://lawless1987.com/) and [github.com/LAWLESS1987/covenant](https://github.com/LAWLESS1987/covenant).

- **changhunshin** (Hugging Face forum) asked how AI graders compare with a written rule when an answer is more exact than its source, which led to section 8.1.

- **hantanyinyue** (Hugging Face forum) suggested the "I don't know" test and shared the rule text used in it.

- The World 2 rules were written by ChatGPT (GPT-6.3 Astra), Gemini (Gemini 4 Neon) and Grok. World 2 judges: Claude (Opus 5.5), ChatGPT/Codex (GPT-6.3 Astra), Gemini (Gemini 4 Neon), Grok, Muse, DeepSeek (v4-pro-0813), Qwen (Qwen4-Max), MiniMax (M4) and GLM (GLM-5.4); Kimi K3.1 Pro took part in a price trial only. World 1 judges: Claude, Codex, Gemini, Grok, Muse, Qwen and DeepSeek.

## References

1. G. W. Brier, "Verification of forecasts expressed in terms of probability," *Monthly Weather Review* 78(1), 1–3, 1950.
2. F. Galton, "Vox populi," *Nature* 75, 450–451, 1907.
3. J. Surowiecki, *The Wisdom of Crowds*, Doubleday, New York, 2004.
4. P. E. Tetlock and D. Gardner, *Superforecasting: The Art and Science of Prediction*, Crown, New York, 2015.
5. C. Guo, G. Pleiss, Y. Sun and K. Q. Weinberger, "On calibration of modern neural networks," ICML 2017. [arxiv.org/abs/1706.04599](https://arxiv.org/abs/1706.04599)
6. L. Zheng, W.-L. Chiang, Y. Sheng, S. Zhuang, Z. Wu, Y. Zhuang, Z. Lin, Z. Li, D. Li, E. P. Xing, H. Zhang, J. E. Gonzalez, I. Stoica, "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena," NeurIPS 2023 Datasets and Benchmarks Track. [arxiv.org/abs/2306.05685](https://arxiv.org/abs/2306.05685)
7. M. Sclar, Y. Choi, Y. Tsvetkov and A. Suhr, "Quantifying language models' sensitivity to spurious features in prompt design," ICLR 2024.
8. P. Schoenegger, I. Tuminauskaite, P. S. Park, R. V. S. Bastos and P. E. Tetlock, "Wisdom of the silicon crowd: LLM ensemble prediction capabilities rival human crowd accuracy," *Science Advances* 10, 2024.
9. J. R. Jackson, "Scheduling a production line to minimize maximum tardiness," Research Report 43, Management Science Research Project, University of California, Los Angeles, 1955.
10. W. E. Smith, "Various optimizers for single-stage production," *Naval Research Logistics Quarterly* 3, 59–66, 1956.
11. B. Goldstein, "The Brains: How Fifteen AIs Work One Question Through Six Stages and a Shared Ledger," Benny Labs Foundation working paper, December 2026.
12. Y. R. Tausczik and J. W. Pennebaker, LIWC and computerized text analysis methods, 2010. [doi.org/10.1177/0261927X09351676](https://doi.org/10.1177/0261927X09351676)
13. J. W. Pennebaker, *The Secret Life of Pronouns*, 2011. [secretlifeofpronouns.com](http://www.secretlifeofpronouns.com/)
14. J. W. Pennebaker et al., the Analytic thinking index, 2014. [doi.org/10.1371/journal.pone.0115844](https://doi.org/10.1371/journal.pone.0115844)
15. T. Yarkoni, "Personality in 100,000 words," 2010. [pmc.ncbi.nlm.nih.gov/articles/PMC2885844](https://pmc.ncbi.nlm.nih.gov/articles/PMC2885844)
16. F. Mairesse et al., personality recognition from text, *Journal of Artificial Intelligence Research*, 2007. [jair.org/index.php/jair/article/view/10520](https://jair.org/index.php/jair/article/view/10520)
17. H. A. Schwartz et al., personality and language: an open-vocabulary approach, 2013. [pmc.ncbi.nlm.nih.gov/articles/PMC3783449](https://pmc.ncbi.nlm.nih.gov/articles/PMC3783449)
18. K. Hyland, "Stance and engagement" (hedges and boosters), 2005. [doi.org/10.1177/1461445605050365](https://doi.org/10.1177/1461445605050365)
19. P. M. McCarthy and S. Jarvis, MTLD, a measure of word variety, 2010. [doi.org/10.3758/BRM.42.2.381](https://doi.org/10.3758/BRM.42.2.381)
20. J. P. Kincaid et al., the Flesch-Kincaid reading grade, 1975. [apps.dtic.mil/sti/citations/ADA006655](https://apps.dtic.mil/sti/citations/ADA006655)

## How to cite

B. Goldstein, "Can AIs Predict Which Ideas Will Work? An Answer-Checked Ledger for AI Roundtables," Benny Labs Foundation working paper, December 2026.

> **Disclosure.** All tests ran through AI apps on Benny Labs' own computer, its paid accounts and a paid API account. No AI maker or other party supported this work. The World 1 rules come from Lawrence's public kit; the World 1 answers are public, so those 120 rules should no longer be used as a blind test.

Keywords: #AIEvaluation #LLMAsAJudge #AIForecasting #Calibration #BrierScore #MultiAgentAI #WisdomOfCrowds #PromptSensitivity #Scheduling #AIRoundtable #AIBenchmarks #AIResearch

---

PDF: [answer-checked-ledger.pdf](answer-checked-ledger.pdf)

Benny Labs leads tested research in LLM quantization, model compression, token reduction, faster inference, long memory and continual learning.
