---
title: Barbara - Training the Router
description: How I turned Gemma 3 270M into Barbara's router, a classifier that maps a spoken request to one of 47 actions, and what moved its accuracy - the method, and mostly the data.
---

## One Sentence In, One Action Out

**Summary:**
Barbara's router reads what the speech recognition heard and returns one of 47 action tokens in a single pass. It is Gemma 3 270M with a small classification head, trained on about 28,000 generated sentences. This part is my journal of how I built it: the dataset, the method, how I read the training graphs, and the changes that really moved the score. Spoiler: the data won.

## Why a Router

In my first attempt, a small language model chose the module: every module's description went into the prompt, and the model answered with a name. On the Orin, that was too slow and not reliable enough.

So I turned the question around. Routing is a **classification** problem: a sentence comes in, and one label out of a fixed list comes out. Each action gets its own token, and the token is the full action, not a module name to resolve later:

- "what's the weather like" → `<weather>`
- "turn off the sofa light" → `<lights_sofa_off>`
- "add milk to the shopping list" → `<shopping_add>`
- anything Barbara can't do, or can't understand → `<unknown>`, which goes to chat

The input is only what I said: no module descriptions, no context. That makes it fast, with a short input and a single pass, and reliable, because the model can only pick one of the 47 tokens (46 actions and `<unknown>`): its answer can't be malformed. With so few choices, a very small model is enough.

```mermaid
flowchart LR
    stt["'switch of the sofa'"] --> router["Router"]
    router --> p{"Top probability ≥ 0.8?"}
    p -->|yes| module["#lt;lights_sofa_off#gt;: lights module"]
    p -->|no| chat["#lt;unknown#gt;: chat"]
```

## The Model: Gemma 3 270M With a New Head

A language model normally ends with a "head" that scores every word of its vocabulary to guess the next one. For Gemma 3 270M, that is 262,144 scores. I replaced it with a much smaller head: 47 scores, one per action token. This follows Sebastian Raschka's LLM classifier (chapter 6 of *Build a Large Language Model (From Scratch)*), and transformers ships it as `Gemma3TextForSequenceClassification`.

```mermaid
flowchart TD
    T["Transcript, tokenized, padded on the left"] --> E["Token embeddings: 168M parameters, frozen"]
    E --> F["Blocks 1 to 14: frozen"]
    F --> L["Blocks 15 to 18: trained, 5.6M parameters each"]
    L --> N["Final norm: trained"]
    N --> H["Hidden state of the last token: 640 numbers"]
    H --> S["New head: 640 → 47, trained, replaces the 640 → 262,144 word head"]
    S --> Y["Softmax: one probability per action token"]
```

Three details matter:

- **The last token reads the whole sentence.** The model is causal: each position only sees the words before it. So the head reads the hidden state of the last real token, the only one that has seen everything. With left padding, it is always the last position of the row.
- **The embeddings stay frozen.** They are 168M of the 268M parameters, mostly for tokens my data never uses. Training them would cost a lot for nothing.
- **Only the end of the network learns.** The head, the final norm and the last 4 of the 18 blocks: 22.3M trainable parameters. How many blocks to train was the first real decision; see [the method section](#method-how-much-of-the-model-to-train).

Why Gemma 3 270M? With only a head trained on top of the frozen model, Qwen3-0.6B-Base reached 74.9% against Gemma's 71.1%. Not enough to justify 2.2 times the parameters and 3.6 times the CPU time. The sentences are short (median 8 tokens, at most 21), so inputs are cut at 32 tokens.

Training is plain supervised fine-tuning with the Hugging Face Trainer: AdamW, learning rate 5e-5, batch 16, 10% warmup then linear decay, weight decay 0.01, up to 5 epochs with early stopping. A step is one batch of 16 sentences; an epoch is one pass over the training set, about 1,270 steps today.

## The Dataset

I had no recordings of French-accented English spoken to a home robot, so I generate the data. One script, standard library only, with a fixed seed: the same input always gives byte-identical files.

```mermaid
flowchart LR
    hand["Hand-written phrasings"] --> groups["One group per phrasing"]
    tpl["Light templates"] --> groups
    groups --> split["Split by family"]
    split --> noise["1 clean + 4 noisy variants"]
    noise --> checks["Automatic checks"]
    checks --> files["Train, test, eval files"]
```

### Hand-written phrasings and templates

Each token has a file of base phrasings, one per line. I write what a real person says to a home robot: short commands ("sofa off"), questions, polite forms, indirect requests ("it's dark in here"), with or without her name. A realism pass dropped contrived lines like "let there be light": nobody talks like that.

Labels follow written rules (about ninety, each with examples), so generation and review agree. A few examples:

- "switch the bedroom light", without on or off, is a toggle;
- "it's dark in the bedroom" means bedroom lights on;
- common French calques count as what they mean: "open the light" is on, "what hour is it" is the time;
- negations and "keep as is" are `<unknown>`: "don't turn off the light", "leave the sofa light on".

Light tokens also get **templates**: frames like "turn {on/off} {target}" crossed with every name of a light. They fill each light token up to 110 groups, but they always stay under half of a token's groups: they turned out far too easy (see the graphs below).

Every token gets about the same number of groups (107 to 113 lines for a non-light token), so no action dominates; `<unknown>` gets more, because it covers everything else.

### Speech-to-text noise for a French accent

The router never reads clean text: it reads what the speech recognition wrote while I spoke English with a French accent. Speech recognition writes **real words**, close to the sound: "of" for "off", "life" for "light", "so far" for "sofa", "bad room" for "bedroom", "sis" for "this", "well" for "will". It never writes non-words like "ze".

So each base phrasing becomes a group of five examples: the clean text and four noisy variants. Noise comes in three kinds, often combined: wrong words, missing words and extra words (fillers like "euh" and "um", repeated words and restarts, and rarely a garbled background capture like "la la la"). Here is a real group from the dataset:

| Variant | Text |
|---|---|
| clean | turn off the sofa light |
| wrong word | torn off the sofa life |
| wrong word + extra word | turn erm off the sofa like |
| wrong word | turn off the sofa life |
| wrong word | turn of the sofa light |

The hard part is that noise must never change the label:

- the words that carry the label are never dropped: dropping "on" from "switch light on" gives "switch light", which is a toggle;
- they are only replaced by confusions that keep the meaning ("on" → "one", never "on" → "off");
- inserted background fragments never contain a word that could change the label ("light", "time", "music"...);
- light lines keep their polarity: a script checks that no "off" or "of" ever appears in an "on" example.

One dataset pass removed the unrealistic substitutions, and far-fetched homophones ("thyme", "lice") stay out: unrealistic noise teaches the model nothing useful.

### `<unknown>` and near-misses

`<unknown>` is the hardest class. It is not just "anything else": it is full of **near-misses**, sentences that look like an action but aren't one:

- lights Barbara doesn't control: "kitchen light", "desk lamp";
- other devices: "turn the tv volume up", "close the shutters in the bedroom";
- state questions: "is the bedroom light on";
- the radio: "play france info" is not the news;
- truncated requests: "turn the", "barbara" alone.

Each near-miss teaches the model where an action stops. Without them, it would learn that any sentence with "light" in it switches a light.

### Splitting by phrasing family

The split decides what the scores mean. The rule: never let a phrasing, or a near-copy of it, be in two splits. Otherwise the model is tested on sentences it has already seen, and the score lies.

- All five variants of a group go to the same split.
- Groups are gathered into **families**: the same set of words in any order, ignoring articles, "please", her name, a few small words, and "light" or "lamp". "turn on the princess lamp" and "turn on princess" are one family, and a family never spans two splits. On an early dataset, an independent check found that about 10% of the test groups had a near-copy in train; they scored 98% and inflated the headline by about half a point.
- Each action token gets exactly 15 groups in test and 15 in eval; `<unknown>` gets its proportional share.

The checks that must pass before any training include: no text or group shared between splits, no text with two labels, no family across splits, and every non-unknown token within ±10% of the others in each split.

Today the dataset holds 27,810 examples in 5,562 groups: 20,280 for training, 3,765 for test and 3,765 for eval. 20% are clean.

## Three Splits, One Rule

| Split | Used for | Never used for |
|---|---|---|
| train | fitting the weights | any decision |
| test | choosing: early stopping, best checkpoint, threshold, which run to keep | fitting |
| eval | watching, to detect that I overfit test | any decision |

Every choice I make on test leaks a little of test into the model: pick the best of ten runs on test, and test flatters it. Eval is the honest witness, so it never drives anything. It is measured at the same moments and only logged.

I follow two scores: accuracy, the share of right answers, and **macro-F1**, which scores each token on its own (balancing missed requests against false alarms) and then averages them, so a small token weighs as much as a big one. On the current router, eval minus test macro-F1 is 0.0 points (−2.0 to +1.8): no sign that I overfit test.

There is a trap in the code. The Hugging Face Trainer prefixes every evaluation metric with `eval_`. So I pass only test to the Trainer (its metrics become `eval_test_*`), and the eval split goes through a separate callback that only writes logs.

## How Sure Are the Numbers?

A score without an error bar is a guess. Each held-out split has about 750 phrasing groups, and the five variants of one group are not independent: if the clean sentence is wrong, its variants usually are too. So confidence intervals come from a **group bootstrap**: draw 750 groups at random with replacement, compute the score, repeat 1,000 times, and keep the middle 95%.

What it gives in practice:

- the headline accuracy is known to about ±1.6 points: 92.0% (90.4–93.5%) on the current test;
- one wrong group moves a class's recall by about 7 points, since each class has 15 groups per split;
- comparing two models on the same split uses a paired bootstrap, on the same examples.

Most differences between my runs are inside these bars. That kept me from chasing noise.

## Method: How Much of the Model to Train

The first measurements, on the first dataset versions:

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#3b82c4"}}}}%%
xychart-beta
    title "Test accuracy (%)"
    x-axis ["Untrained", "Head only", "2 blocks", "+ realism", "+ contrasts", "4 blocks"]
    y-axis "Test accuracy (%)" 0 --> 100
    bar [4.0, 71.1, 90.9, 92.4, 92.6, 93.4]
```

*From left to right: the untrained model with a random head; only the head trained; the head, the final norm and the last 2 blocks trained; the same after two dataset reworks; then 4 blocks on the same data as the bar before it. The last two bars also allow up to 5 epochs instead of 3. The dataset changed between some bars, so their test sets differ: read the trend, not the exact gaps.*

- **Untrained, 4.0%**: worse than it sounds. 34% of its eval predictions were the same token, `<lights_living_room_on>`.
- **Head only, 71.1%**: the frozen model already "understands" the sentences, but a single linear layer on top of it struggles to separate close actions. 291 of its 701 errors were on/off/toggle mix-ups on the right light.
- **Last 2 blocks, 90.9%**: +19.8 points. Those mix-ups fell from 291 to 56. Training the last blocks lets the model weigh the small words that decide the action, like "on" and "off".
- **Last 4 blocks, 93.4%**: on the same data as 2 blocks, the test gain (+0.8 points) is inside its paired interval (−0.7 to +2.2), so not significant on test. Eval gained +1.5 (+0.3 to +2.9), and wrong actions fell clearly. I took 4 blocks as the default, for 0.19 instead of 0.15 s per step on the CPU.

Accuracy is not what I care about most. A wrong action is worse than "sorry, I didn't get that": it switches off the light I'm reading under. So I count **wrong real actions**: the model fired an action, and it was the wrong one.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#3b82c4"}}}}%%
xychart-beta
    title "Wrong real actions on the same test set"
    x-axis ["2 blocks", "4 blocks", "4 blocks + 0.8 threshold"]
    y-axis "Wrong real actions" 0 --> 180
    bar [168, 128, 99]
```

*Same test set for the three bars. The threshold is explained [below](#calibration-and-the-08-threshold).*

Early stopping had its own lesson. The Trainer measures test every 200 steps and stops after 3 measures without progress. Once, a noisy dip stopped a run at 2,200 steps with its best at step 1,600, while the score was still rising. It was undertrained: it even missed a sentence pinned in its own training set. With a patience of 6, the same data gave 94.1% macro-F1 instead of 91.2%. The metric is noisy, and patience must outlast its dips.

I never ran a long hyperparameter search. After the 4-block run, the plateau came from the data, not the settings, and 90% is good while 95% is largely enough for a home robot.

## Data: Where the Points Really Come From

### First, look at the errors

After each run, I sort the test errors by phrasing group:

- **the clean text is wrong**: the model never learnt this way of saying it, a phrasing gap;
- **only noisy variants are wrong**: the noise broke it; I check that this noise is realistic.

After the first real run, 60% of the test errors came from 32 groups whose clean text was already wrong. "Turn on the main light" failed 5 times out of 5, because "main light" had one training example. Dimming the lights that can't dim (only the bedroom can, so "dim the sofa lamp" is `<unknown>`) had zero training examples. The first dataset rework (realistic phrasings, gaps filled) took test errors from 220 to 184 and the F1 of `<unknown>` from 69% to 76%, with the same code.

### Coverage: one wording is not enough

The split works by family, so a cue that exists as a single family lands entirely in train, or entirely in test. When it lands in test, the model has never seen it and fails 5 times out of 5. My rule now: **every important cue gets at least 3 differently worded families**.

The other side of this coin: adding or removing one line reshuffles the split of every later token. A sentence that was safely in train can move to test, and the router stops knowing it. That happened, with real consequences:

- "not much", the answer to "what's up?", was held out once and switched every light on (`<lights_all_on>`, 0.99);
- "remind me to buy milk" was held out once and went to the shopping list's check-off action: milk would have been checked off my list.

So a short list of one-liners and dangerous near-misses is pinned to train (`TRAIN_ONLY`) whatever the shuffle. And every comparison across dataset versions is indicative only, because the test set itself changed.

### Contrast: the `<music>` token

The latest example. When Barbara got Spotify on her speaker, I added `<music>` with 113 phrasings. The first run looked fine on paper: 94.7% music recall on test (the share of music requests that reached `<music>`). But its errors showed that TV, video and radio requests went to music:

- "put on netflix", "play a video on youtube", "turn the tv volume up", "play france info" → `<music>`;
- "add this song to my playlist" → `<music>`, though playlist edits aren't supported.

The fix was **contrast lines**: 21 new `<unknown>` lines for the TV, videos, the radio, games and playlist edits ("open netflix", "lower the tv volume", "play a game with me", "save this song to my playlist"), and reworded music lines for what was missing on the music side ("music for cooking", "change the song", "what's playing").

Judging the fix needs care. The new lines reshuffled the split, and some of the failing sentences moved to train, where they are easy. Only the groups held out in both runs give a fair comparison:

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#3b82c4"}}}}%%
xychart-beta
    title "Music-related groups held out in both runs: wrong answers out of 40"
    x-axis ["Before contrasts", "After contrasts"]
    y-axis "Wrong answers" 0 --> 40
    bar [22, 11]
```

*8 groups of 5 sentences, held out in both runs.*

Half the errors gone. And of the new music lines held out, none of their 35 sentences was wrong. But not everything moved: "add this song to my playlist" still goes to `<music>` 5 times out of 5, with a probability around 0.9999, and "turn down the volume a little" still dims the bedroom. The headline barely changed (test macro-F1 93.4% → 93.2%, inside the interval): the gain is in the sentences that matter, not in the average. Eval even fell from 94.7% to 93.2%, also inside its interval, mostly through `<unknown>` (see [what's next](#whats-next)).

Another example, with timers: when I decided timers and pings are reminders, a probe of 66 timer, alarm, ping and phone-call sentences went from 33 right with the router then in service to 65 right.

### Adding tokens without losing accuracy

Barbara went from 34 to 47 tokens in nine days: metro and news, the shopping list, the calendar, reminders, Christmas, wake-ups, music. Each new token went through the same loop: rules first, phrasings, near-misses moved out of `<unknown>`, a run, the errors, contrast lines, another run.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#3b82c4"}}}}%%
xychart-beta
    title "Test macro-F1 (%) of the last kept run for each number of tokens"
    x-axis ["34", "36", "39", "41", "44", "45", "46", "47"]
    y-axis "Test macro-F1 (%)" 85 --> 100
    line [94.9, 94.9, 94.2, 94.1, 94.1, 93.2, 93.3, 93.2]
```

*Each point has its own test set, and the intervals are about ±1.6 points.*

The score drifts down by about 1.7 points while the task grows from 34 to 47 choices, many of them close to each other (three shopping actions, three reminder actions). I can live with that.

## Reading the Training Graphs

Every run writes ten diagnostic graphs and a report that flags each one OK, WATCH or PROBLEM. Here are three I find most telling, from the current router; a fourth, the threshold, has [its own section](#calibration-and-the-08-threshold).

### The loss: right more often, but too sure of itself

![Train and held-out loss across training steps](../../../assets/barbara/part-2/01_loss.png)

The **loss** measures how surprised the model is by the right answer: low when it gives the right token a high probability, very high when it is confidently wrong. The green line is the training loss: it falls to 0.003, so the model knows its training set almost by heart. That is normal for 22M parameters on short sentences.

The blue (test) and orange (eval) lines are the loss on sentences it never trained on. They reach their minimum early (test 0.588 at step 1,800) and then slowly rise. Yet the score kept improving until step 3,800, the checkpoint I kept. Both are true at once: the model gets more answers right, and its wrong answers get more confident. Loss punishes a confident mistake hard, accuracy doesn't. This is called overconfidence, and it matters for [the threshold](#calibration-and-the-08-threshold).

### Systematic errors or noise?

![Phrasing groups and errors, split by kind](../../../assets/barbara/part-2/10_groups.png)

Each held-out group is put in one of three bins: all five sentences right, only noisy variants wrong, or the clean sentence wrong. 84% of the groups are fully right. Only 6% have a wrong clean sentence, but they carry 66% of the test errors. Those are not bad luck: the model has never seen that way of saying it. More training won't fix them; new phrasings will.

The **flip rate** (5.4% on test) is how often a noisy variant gets a different answer than its clean sentence: the cost of the speech recognition errors.

### Noise and sources

![Accuracy by noise type and by source, with confidence intervals](../../../assets/barbara/part-2/09_slices.png)

The top part shows accuracy by kind of noise, with its interval. Clean sentences reach 93.8% on test, and the noisy kinds land between 89% and 94%, mostly inside each other's intervals: the noise costs a few points, not a collapse. One slice on eval (wrong word plus extra word, 89.2%) sits entirely below clean, so I keep checking that noise for realism.

The bottom part is the lesson about templates: template sentences score 99.3%, hand-written ones 94.0%, and the intervals don't touch. Templates are too regular to measure anything. They fill the light tokens, but the real progress shows on hand-written lines, so that's what I add.

## Calibration and the 0.8 Threshold

![Wrong real actions and lost requests against the confidence threshold](../../../assets/barbara/part-2/06_threshold.png)

The router always returns a probability with its token. If the top probability is under a threshold τ, Barbara ignores the action and answers through chat instead. In the left graph, moving τ to the right turns more wrong actions (solid lines) into harmless chat answers, but also sends more action requests to chat (dashed lines), some of them answered right before.

At τ = 0.8, on test, wrong real actions fall from 271 to 219, for 28 correct actions that now get a chat answer instead. Since a wrong action costs me more than a "sorry?", that's a good trade. I chose 0.8 on test only, after the first runs (on the 4-block run above, it cut wrong real actions from 128 to 99), and the current graph still supports it.

Why not a higher threshold? Because the model is **overconfident**. A model is well **calibrated** when its 90% answers are right 90% of the time. Mine are not: 57% of its test errors come with a probability of 0.99 or more, and no sensible threshold can catch those. Confidence still separates right from wrong fairly well (AUROC 0.90 on test, 0.86 on eval); its probabilities are simply too close to 1. The calibration error (ECE, the average gap between confidence and actual accuracy) is 0.068 on test and 0.069 on eval, flagged PROBLEM. Confident errors need data. The rest needs calibration.

## Training on the Orin's GPU

The same Docker setup trains on my laptop's CPU or on the Orin's GPU: an extra compose file switches the image to NVIDIA's PyTorch for Jetson. On the GPU, the code trains in bf16 mixed precision; on the CPU, fp32, because bf16 brings nothing on a CPU without native support.

Measuring the CPU taught me something: 8 threads was the fastest setting, and 16 threads was 20 times slower, because the low-power and efficiency cores of the hybrid processor stall the others.

On the Orin, a step takes 0.22 to 0.23 s, stops included; the current router stopped early at 4,400 steps, after 986 s. The 4-block run on the laptop needed 19 minutes for 3,000 steps on a smaller dataset. The Orin is my default for training.

## What's Next

- **Temperature scaling.** Divide the model's scores by one number T before the softmax, fitted on test, so its probabilities mean what they say. Then judge the calibration on eval (test is in-sample once T is fitted on it) and re-choose τ on test.
- **`<unknown>` is still the weakest class**: 69.6% F1 on test. On eval, it is recognized only half the time: lights in rooms I don't have go to the living room or bedroom lights, holidays go to `<christmas>`, travel questions go to `<metro>`. More near-misses and contrasts.
- **Known misses**: the two music ones above, and "why is the bedroom so dark", which still goes to `<unknown>` instead of switching the bedroom on.
- **Real transcripts.** Every test sentence today is generated. Barbara's exchange log keeps what she really heard; once labelled, those sentences become the eval set that no generator can flatter.

See you in the next part!
