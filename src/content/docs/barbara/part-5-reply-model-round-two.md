---
title: Barbara - The Reply Model, Round Two
description: Making Barbara's reply model faster to speak and more truthful - a smaller model that wasn't worth it, a shorter first sentence, replies grounded in their context, a teacher that judges the student, and training rounds with clear stop rules.
---

## Shorter, Truer Replies

**Summary:**
[Part 4](/barbara/part-4-reply-model/) ended with a working reply model: Qwen3-0.6B, one emotion token, then a short reply in Barbara's voice. Living with it showed two faults. She took too long to start speaking, because her first sentence was long. And sometimes she invented facts that her context never gave her. This part is my journal of the second round: a smaller model I tested and didn't keep, a reworked dataset with a short first sentence and replies grounded in their context, a teacher model that judges the student's replies, and training rounds with clear rules for when to stop.

<!-- DRAFT: results sections are filled in as the training rounds finish. -->

## A Smaller Model? Not Worth It

Part 4 ended on a plan: benchmark two Liquid AI models, LFM2.5-350M and LFM2.5-1.2B-Instruct, on the same data. My rule for a better model: **as fast to a human, with better answers**, or faster with answers as good.

All three models were trained on the same rows with the same seed, scored on the same test rows, and timed on the Orin with the same vLLM settings:

| Model | test accuracy / macro-F1 | eval macro-F1 | first word (p50) | whole reply (p50 / p95) |
|---|---|---|---|---|
| Qwen3-0.6B (served) | 85.6% / 0.847 | 0.886 | 68 ms | 241 / 495 ms |
| LFM2.5-350M | 85.6% / 0.848 | 0.889 | 49 ms | 157 / 264 ms |
| LFM2.5-1.2B-Instruct | 85.3% / 0.848 | 0.879 | 85 ms | 350 / 666 ms |

The emotions are a tie: the paired differences are all within ±0.03. The 350M model is about 20 ms faster to the first word. Nobody hears 20 ms: what you hear is the time to the first *sentence*, plus the speech synthesis of that sentence, which takes 150 to 750 ms. In a blind comparison of 600 replies against the rules, Qwen won 177, LFM2.5-350M won 160, and 263 were ties. That is not a significant difference, but LFM invented a fact in 27 rows, against 19 for Qwen.

So I kept Qwen. The 1.2B model is slower and no better.

*For experts:* vLLM 0.19 refused to start the LFM models with the production command. An assertion in the CUDA-graph memory profiling (`Fail to determine whether the layout is (2, num_blocks, ...)`) fails with or without prefix caching. Setting the KV cache size explicitly (`--kv-cache-memory=1073741824`) works around it; `--enforce-eager` works too, but at 547 ms per reply.

The benchmark gave something more useful than a winner: both models shared the same faults. Both invented facts, both ended replies with "I'm here to help", and both offered things Barbara can't do. A different model wouldn't fix that. Better data might.

## What Makes Her Feel Slow

Barbara speaks a reply sentence by sentence: as soon as the first sentence is complete, it goes to the speech synthesis while the model writes the rest. So the delay you hear depends on the length of the **first** sentence, not of the whole reply.

The served model's first sentence was 9.6 words on average, and 17 words at the 95th percentile. A greeting like "Good morning! It's sunny and 18°C outside, a lovely start to the day for a walk." makes you wait for the whole sentence before the first word. "Good morning!" alone starts speaking almost at once, and the rest follows while she talks.

## Reworking the Dataset

### Short first sentences

I added rules to `rules.md`: at most 25 words in all, and a **first sentence of at most 8 words**. Short exclamations count as a sentence: "Oh no." "Good morning!" "Done."

The rules alone don't change 3,659 existing replies. So the generator got a **rewrite** mode: the teacher rewrites each reply with the new rules, keeping its emotion and its facts, and code checks the result. A rewrite that fails is tried again, and a reply that still fails is dropped, not kept in its old form.

To count sentences, the checks use a copy of the code Barbara uses at runtime to cut a reply into sentences. "Mr." or "3.5°C" doesn't end a sentence; "Done." does. If the data and the runtime disagreed on what a sentence is, the model would learn a short first sentence that the speaker doesn't see as one.

### Grounded in the context

A **context** is the facts a module gives the reply model: the forecast, the indoor readings, the calendar, the next metros. In the first round, the teacher's second pass asked "does this reply invent anything?" with a yes or no. It now answers three lines:

- `grounded:` yes or no;
- `denied:` does the reply say she doesn't know something the context gives?
- `why:` the reason.

The second question is new. If you only punish invention, a model learns to say "I don't know" too often. "I don't have the forecast" when the forecast is right there is as wrong as inventing rain.

I also added **grounding scenarios**: contexts written by code where the tempting answer isn't in the data. The forecast only covers today, and I ask about tomorrow. The calendar has no event at the time I ask about. The indoor readings miss the room I name. The right reply says what she has, and plainly says what she doesn't, which is neutral, not `<no>` (part 4's rule: `<no>` is a refusal, not a missing fact).

### Checks a program can make

The teacher keeps its habits, so code checks each reply before it enters the dataset. The list grew with what I found while reading the data:

- the length and the first sentence;
- **help and service lines**: "I'm here to help", "let me know if you need anything";
- **offers she can't keep**: "shall I check again later?", "I'll remind you";
- **claimed actions**: "I've turned on the lights", when no module did;
- **times and days that drift**: the forecast says *tomorrow* and the reply says *tonight*, or a time in the reply isn't in the context;
- a reminder that rang, answered as if it were only set;
- device names from my home automation, which a module never gives to the reply model;
- "little robot" self-descriptions, robot jokes about a death in the news, and any leak of the rules' wording.

A check that is too strict throws away good rows: about 9% of the removals were false positives ("the little robot that I am" is cute, not wrong). I accepted that, since there were rows to spare.

### The new dataset

| | Round 1 (part 4) | Round 2 |
|---|---|---|
| Rows (train / test / eval) | 3,002 (2,245 / 367 / 390) | 3,659 (2,931 / 340 / 388) |
| First sentence, mean / max | not limited | 5.8 / 8 words |
| Rows that say what she doesn't have | not measured | 235 of 900 neutral |

Per emotion: 900 neutral; 450 each for happy, sad and dance; 327 excited, 297 yes, 295 no, 287 loving and 203 coquin.

## Emotion Tokens: Already One Token Each

The emotion costs output tokens before the first word, so I checked that it can't get cheaper. It can't. Each emotion is already **one token**, added to Qwen3's vocabulary in its unused embedding rows (part 4). The model has 258 spare rows, so there is room for many more emotions without resizing anything.

An alternative was to reuse existing single tokens, for example punctuation that never appears in replies. It would save nothing, since an added token is already one token. And it would cost readability: `<happy>` in a log means something, `[` doesn't.

The remaining issue is the opposite one: about 2% of replies wrote an emotion token *inside* a sentence, in place of its word ("The `<dance>` party"). Barbara already turns those back into words at runtime (part 4).

With the new data it got rarer: 1.5% of the served model's test replies, 0.6% for run 1 and 0.3% for run 2.

## A Teacher That Judges the Student

Accuracy and macro-F1 measure the emotion. Code measures the length, the first sentence and the help lines. But "did she invent a fact?" needs a reader. So the same teacher, Qwen3-32B, now **judges** the student's replies to the test and eval rows: for each reply, did it state a fact nobody gave her, and did it deny a fact it had?

The judge runs on the Orin in the training container, starts the teacher, scores the replies, and stops the teacher afterwards, because training needs the memory. It refuses to run while a training is running.

Judging the served model on the new test rows gave the baseline: **13.2% of replies invent something, and 3.8% deny a fact they had.** The blind comparison in the LFM benchmark had found about 4%: that comparison asked a broader question (which reply is better?), and the judge asks a narrower and stricter one.

## The Training Rounds

### The definition of better

A new model replaces the served one only if, on the test rows:

- its emotion macro-F1 is **not worse**;
- it **invents less**;
- it **doesn't deny more**;
- its **first sentence is shorter**;
- it writes **fewer help lines**.

After runs 1 and 2, I put these in order. **A correct answer with nothing invented comes first; the emotion comes second.** A wrong emotion makes a strange move. A wrong fact makes me miss my train. So the emotion became a criterion that can bend a little, as long as the answers clearly improve.

And the rounds stop at the first of these: 10 hours of training, a model that beats the served one, scores that stop improving, or a model that starts to overfit.

### Run 1: the same settings as part 4

Full fine-tune, learning rate 2e-5, 3 epochs, batch 16, on the new data. Then run 2, with 2 epochs:

| | Served model | Run 1 (3 epochs) | Run 2 (2 epochs) |
|---|---|---|---|
| Emotion accuracy (test) | 84.1% | 82.6% | 85.6% |
| Emotion macro-F1 (test / eval) | 0.840 / 0.860 | 0.826 / 0.824 | 0.850 / 0.830 |
| First sentence, mean / p95 | 9.6 / 17 words | 6.1 / 9 words | 6.1 / 9 words |
| Help lines | 7.4% | 0.6% | 0.3% |
| Invented facts | 13.2% | 9.1% | 10.6% |
| Denied facts | 3.8% | 4.7% | 2.6% |
| Emotion token inside a sentence | 1.5% | 0.6% | 0.3% |

Run 1 shows what the new data does to the shape of the replies: the first sentence is about a third shorter, and the help lines are almost gone. It also invents less. But its emotion slipped (3.5 points of macro-F1 on eval), and it denied a little more.

### Run 2: stop before it overfits

Run 1's best checkpoint came at step 350 of 552, about 1.9 epochs. In the third epoch, the training loss fell from 0.70 to 0.23 while the test loss rose from 1.13 to 1.33: the model was memorising the training replies. So run 2 trains for 2 epochs, and the learning rate's cosine decay ends where the model is at its best.

Run 2 meets every criterion on test: macro-F1 up 0.009, fewer invented facts, fewer denials, a shorter first sentence, fewer help lines. But the gain on invented facts (-2.6 points) has a 95% interval of [-7.5, +1.9], which crosses zero. One good seed can be luck, so run 3 repeats run 2 with another seed.

### Runs 3 and 4: luck, then a dead end

| | Served model | Run 3 (2 epochs, seed 2) | Run 4 (3 epochs, lr 1e-5) |
|---|---|---|---|
| Emotion macro-F1 (test / eval) | 0.840 / 0.860 | 0.850 / 0.830 | 0.822 / 0.829 |
| Invented facts (test / eval) | 13.2% / 17.0% | **8.8% / 12.1%** | 11.2% / 13.4% |
| Denied facts (test / eval) | 3.8% / 4.6% | 3.8% / 4.6% | 5.3% / 4.6% |
| First sentence, mean / p95 | 9.6 / 17 words | 6.1 / 9 words | 6.0 / 9 words |
| Help lines | 7.4% | 0.3% | 0.6% |

Run 3 confirmed run 2: same settings, another seed, and again it met every criterion against the served model. That stopped the rounds under my first rule.

Run 4 tried for fewer invented facts, my new first priority: three epochs at half the learning rate, hoping to keep run 1's low invention without its overfitting. It overfit more gently, but invented more and denied more. Comparing runs 1 to 3 with each other, the differences in invented facts are no larger than what changing the seed does. That is stagnation: more settings won't buy more truth. The rounds stopped there, after 63 minutes of training out of the 10 hours allowed.

### The decision

I served run 3. Compared with the old model, on the same test rows:

- **invented facts:** 13.2% → 8.8% (12.1% on eval, against 17.0%);
- **denied facts:** unchanged;
- **first sentence:** 9.6 → 6.1 words, and 9 words at most for 95% of replies, against 17;
- **help lines:** from 7.4% to almost none;
- **emotion:** +0.010 macro-F1 on test, −0.029 on eval, within what I accept now that answers come first.

Speed, timed on the Orin with production's settings: the first word comes at 65 ms (median) against 75 ms. The whole reply takes about the same time at the median (253 against 240 ms), and longer at the 95th percentile (506 against 379 ms). What I hear is the first sentence, and it is now about a third shorter.

The old model stays beside it on the Orin, one command away.

A few replies, before and after, on the same test rows:

| Situation | Old model | Run 3 |
|---|---|---|
| Headlines include a lantern festival, no time given | The lantern festival lights up the sky at 10 pm, time to shine! (invented time) | Lanterns and a solar eclipse! Let's dance! |
| A funeral in the calendar | Grandpa's funeral is at 10:30 today. I'm here if you need anything. | The funeral for Grandpa is at 10:30 am today. I'm so sorry for your loss. |
| The shopping list has no eggs | `<no>` I don't have eggs on the list. But I can help with the shopping if you'd like! | `<neutral>` Eggs aren't on the list. I don't have that information. |
| A light she can't switch | I don't have a porch light to turn on. But I can help with the bedroom or living room lights! | I can't switch the porch light. I can help with the bedroom or living room lights, though. |

Not everything got better. On a song she knows only by its title and artist, run 3 still invented a detail ("the song's got a nice robot twirl"). Some second sentences are filler. And the judge itself misfires: "I don't have the office. The bedroom is 18°C." is the exact expected answer, yet it was counted as a denial.

What's left (about 9 to 12% of replies still invent something) is a data problem now, not a training one: more grounding rows, music replies without made-up song details, fewer filler second sentences.


## Splitting the Work: an Emotion Classifier

If one small model can't get both the answer and the emotion right, two models can. The reply model writes the words. A second model, the same Gemma 3 270M as the router with a 9-emotion head, reads the reply and picks the emotion.

How it would work:

- **Chat and short replies:** one emotion for the whole reply. A short answer doesn't need more than one move.
- **Longer prepared outputs** (the day briefing, the news digest): each sentence is classified, then consecutive sentences with the same emotion are grouped. Two happy sentences make one happy move that lasts for both.

| Pros | Cons |
|---|---|
| The reply model's training can focus entirely on correct, grounded answers | One more model to train, serve and keep up to date |
| The emotion follows what she actually says, not what she was about to say | One more step before the move starts; it has to stay a few milliseconds |
| Long outputs get one emotion per part, not one for the whole text | Chat gets one emotion per reply, where the reply model could in theory change mid-reply |
| The router's training and serving code can be reused, already proven | Per-sentence labels for long outputs don't exist yet; the teacher has to write them |
| If it fails, Barbara falls back to the reply model's own token | Two models can disagree, and only measurements tell which one is right |

### The results

I trained it on the same rows as the reply model and scored both on the same test rows. One trap to avoid: the dataset's replies were written by the teacher *for* their emotion, so their wording gives the label away. A classifier scored on them looks better than it will be at home. So the score that counts is on **the reply model's own replies**, the words Barbara actually says. The teacher's replies only give an upper bound.

| | Test macro-F1 | Eval macro-F1 |
|---|---|---|
| Reply model's own token (run 3) | **0.850** | **0.830** |
| Classifier, last 4 blocks trained (the router's recipe) | 0.811 | 0.796 |
| Classifier, all 18 blocks trained, 5 epochs | 0.825 | 0.809 |
| Same, on the first sentence only | 0.741 | 0.705 |
| Same, on the teacher's replies (upper bound) | 0.860 | |

Paired on the same rows, the best classifier is 0.025 below the reply model on test and 0.021 below on eval. That is within the noise, but never ahead. And it costs time: 64 ms per call on the Orin, after the whole reply is written. On the first sentence alone, which would cost no wait, it drops to 0.74.

There is a reason the reply model does better. It reads the context, the forecast, the headlines, the calendar, and chooses the emotion *before* it writes. The classifier only reads my words and her reply.

**The decision:** not now. Run 3 already improved the answers without losing the emotion, so the split I planned for, in case one model couldn't do both, isn't needed. The classifier stays trained and ready behind a switch, off. It could come back if the next data round trades emotion for truth.

### Second try, with six emotions

After the emotions were merged to six (below), I retrained the classifier once more. The Orin was busy, so it trained on my PC's CPU: 8 minutes. On the same 269 test replies:

| | accuracy | macro-F1 |
|---|---|---|
| classifier | 88.5% | 0.878 |
| reply model's own token | 89.2% | 0.884 |
| paired difference | | -0.006 [-0.027, +0.016] |

A tie. Both models miss mostly the same replies (23 shared misses, against 6 and 8 of their own), mostly sad against neutral, where the teacher's labels themselves hesitate. The ceiling is in the data, not in the model. A second model that ties the first adds a service and a wait for nothing, so **the classifier is dropped** for replies.



## Gemma 3 270M

I had planned to train the router's base model, Gemma 3 270M, as a reply model too, if the new data made it plausible. I didn't. The LFM benchmark had already shown the trend: the smaller model wasn't faster in any way I could hear, and it invented more. A 270M model is smaller still, and invented facts are now my first criterion. Its only gain would be speed, and the delay I hear comes from the first sentence and the speech synthesis, not from the model.

## A Bigger Model for Complex Tasks?

Besides the reply model, Barbara has a second LLM: the plain Qwen3-0.6B, not fine-tuned. It does the background and helper work:

- the news digest, twice a day: about 25 calls per run to draft, fact-check and shorten each story;
- translating a headline when there's no fresh digest;
- picking calendar keywords and to-do items out of my sentence;
- the fallback answer when the reply model doesn't respond.

The day briefing doesn't use it at all. Code writes it, because the 0.6B kept failing: French words, the past tense, a cheerful line on the day of a funeral.

For these tasks speed matters less than quality. The digest runs while nobody is listening. So the question was: should a bigger model take them over?

### Candidates

All of them are official Qwen3 builds in 4-bit AWQ, Apache-2.0, with pinned revisions. They ran on the Orin on spare ports, beside Barbara's running services. Gemma 3 wasn't tested: its repos are gated, and the 12B has no official 4-bit build.

| Model | Memory | Decoding speed | Fits beside the teacher? |
|---|---|---|---|
| Qwen3-0.6B (today) | about 7.6 GB | about 105 tokens/s | yes |
| Qwen3-4B-AWQ | about 6.6 GB | about 55 tokens/s | yes, in the same slot |
| Qwen3-8B-AWQ | about 12.7 GB | about 30 tokens/s | no |
| Qwen3-14B-AWQ | about 16.4 GB | about 19 tokens/s | no |

Memory is the hard limit. Barbara's services take about 30 GB of the Orin's 61 GB, and the teacher takes about 25 GB when it runs. That leaves room for one model the size of today's, no more.

### Quality

The test inputs were made up, with no personal data: 18 French news stories (also run as 3 full digests through the real digest code), 10 day-briefing snapshots (a funeral, a hospital visit, a birthday, a flight, a busy day) and 10 weather questions that need two facts or more. The teacher, Qwen3-32B with thinking on, graded each output blind, from 1 to 5.

| Model | News (outputs inventing something) | Digest (topics kept, of 4) | Briefing (clean) | Weather | Briefing time | Digest run |
|---|---|---|---|---|---|---|
| Code (today's briefing) | | | 3.4 (70%) | | instant | |
| 0.6B (today) | 3.6 (50%) | 3.3, 2 / 2 / 2 | 2.6 (20%) | 3.4 | 0.7 s | 6 s |
| 4B | 4.7 (0%) | 4.3, 4 / 4 / 4 | 3.8 (60%) | 4.4 | 1.4 s | 6 s |
| 8B | 4.5 (6%) | 4.0, 4 / 3 / 2 | 4.4 (80%) | 4.8 | 2.3 s | 16 s |
| 14B | 5.0 (0%) | 5.0, 4 / 3 / 2 | 4.3 (90%) | 5.0 | 4.0 s | 27 s |

What the numbers hide:

- **The 0.6B** told me to dry my laundry outside on a day of pouring rain. In the news it wrote "three trains running instead of five and a train track running instead of two".
- **The 4B** is far better on news and weather. But in a briefing it turned the flight "AF1024 Paris - Lisbon" into "a match in Paris", and ended a funeral day with "Have a kind day".
- **The 14B** was sound everywhere: "You have a funeral for your aunt at 10:30 am… Take care today."
- **The bigger models kept fewer digest topics, not because they wrote worse.** The digest's code checks were tuned on the 0.6B. They flag "Brittany" or "Alps" as new names, "aucune victime" turned into "no casualties" as an added negation, "une centaine" turned into "100" as a new number, and they reject the longer sentences.
- **Limits:** few cases, one seed, inputs I wrote myself, and a Qwen judge grading Qwen models.

### Pros and cons

| | Pros | Cons |
|---|---|---|
| **A second, bigger model** (8B or 14B) for complex tasks | Best quality: the 14B is the only one that handles a funeral briefing well | Fits only while the teacher is stopped, so it competes with every data run and training. Another service, port, health check and fallback. 2 to 4 s per briefing |
| **Swap the base model** for Qwen3-4B | Same memory slot, no new service. Clearly better news and weather. No invented facts in the news. Interactive calls stay under a second | Briefings are still not reliable. The digest checks and the prompts tuned on the 0.6B need a rework first |
| **Keep the 0.6B** | Nothing to change | The news and the two-fact answers stay weak |

**Where it pointed first:** not a second model, but the 4B in the 0.6B's slot.

### Changing the question: two kinds of task

The 4B's numbers looked good until I put them next to what a conversation needs. A voice turn, from the end of my sentence to her first sound, should take under a second, with speech to text, routing, the reply and speech synthesis all inside it. A briefing at 1.4 s, or 4 s for the 14B, is out of the question there.

So the tasks split in two:

| | Real time | Background |
|---|---|---|
| What | Calendar keywords, picking a to-do item, the fallback reply | The news digest, a briefing prepared in advance, later other components |
| Budget | A fraction of the second | Minutes are fine |
| Model | Small, trained for our use only: we don't ask her general questions | One big model, used as is, reusable by any component |
| Memory | Stays in the 0.6B's slot | No cache kept between answers, so the context memory can stay small |

For real time, a bigger model is the wrong answer: a small model trained on these narrow tasks should beat a prompted 4B and stay fast. That is the next experiment (helper models, below). Live news translation should leave real time altogether: once the background model runs, it keeps translated headlines fresh.

### The background model

The background model needs a context of at least 16k tokens, 128k if possible, and must fit in the Orin's free memory beside Barbara's services, about 31 GB. Every candidate came from Qwen's official repositories and runs on the vLLM image already deployed.

| Model | 4-bit weights | Context | Context memory at 16k / 128k | Fits? |
|---|---|---|---|---|
| Qwen3-32B (the teacher today) | 19.3 GB | 32k, 128k stretched | 4 / 32 GB | 16k yes, 128k no |
| **Qwen3.5-35B-A3B** | 21.8 GB | 262k native | 0.3 / 2.5 GB | yes, both on paper |
| Qwen3.5-9B | 17.9 GB (no 4-bit build) | 262k native | 0.5 / 4 GB | yes |
| Qwen3.5/3.6/3.8-27B | 28.5–29.5 GB | 262k | 1 / 8 GB | no |
| Qwen4-35B-A3B | no 4-bit build yet | 1M | | no, and needs a newer vLLM |

Qwen3.5-35B-A3B stands out. Only 10 of its 40 layers keep a context memory, so 128k tokens cost about 2.5 GB instead of 32 GB. It is a mixture of experts with about 3B parameters active per token, so it should write faster than the dense 32B. On Qwen's published scores it beats Qwen3-235B, which is itself above the 32B.

**The decision:** Qwen3.5-35B-A3B, the official 4-bit build, text only (`--language-model-only`) and with a small context memory. It will be slower, and that's fine for background work. It also replaces the 32B as the teacher that writes and judges the training data, so one big model does both jobs. During a training, it is stopped or restarted with a smaller context to free memory. A huge context is for later.

### What the measurements said, and what the Orin said

On paper the 35B was perfect. Measured on the Orin, beside Barbara's running services, it mostly held up:

| context | memory | writing speed | first word after a 10k-token prompt |
|---|---|---|---|
| 16k | 25.8 GB | 29–30 tokens/s | 5.0 s |
| 32k | 26.4 GB | 28–30 tokens/s | 4.8 s |
| 64k | 27.2 GB | 29–31 tokens/s | 5.0 s |
| 16k, without CUDA graphs | 25.5 GB | 6.8 tokens/s | 5.5 s |

A long context really is almost free: 64k costs 1.4 GB more than 16k. And it writes three times faster than the 32B.

Then the fourth start hung the Orin. Not the container: the kernel. The new vLLM process asked for memory while the GPU was under pressure, Linux tried to assemble a "huge page" for it, and that work deadlocked against the GPU driver waking up. Within minutes the deadlock spread: the kernel's memory housekeeping, one of Barbara's own model servers, other GPU processes. Nothing could be killed. Worse, the health checks stayed green. They only asked each model server "are you there?", and the web part of the server kept answering while nothing could generate a single word. For about two and a half hours, Barbara looked healthy and couldn't talk.

A reboot fixed it. Three lessons stayed:

- **Huge pages are now opt-in** on the Orin (`madvise` instead of `always`), set at every boot. GPU workloads on Jetson don't need them, and they were the trigger.
- **A health check must generate.** Each model server is now checked by asking for one real token every minute. It costs about 10 ms, and it can't be fooled by a server that answers but can't think.
- **Not every service restarted on its own.** The speech synthesis container had no restart policy, so after the reboot Barbara was silent until I started it by hand. It restarts by itself now.

**The decision, revised:** the background model is Qwen3-32B in its official 4-bit build, the model already teaching the reply model. It's slower, about 8.5 tokens/s for one request, and its context memory grows faster (about 4 GB at 16k). But it has run on this Orin for weeks without trouble, it comes from Qwen's own repository, and as the teacher it's already the reference everything else is judged against. Background work doesn't need speed. The service starts only after a memory check and after checking that the small models still generate, and it's stopped during every training.

The service is in the code but switched off. Before I turn it on, I want its memory and speed measured beside production, and those measurements are paused for now. Until then, the digest and news translation keep the 0.6B.

## Fewer, Broader Emotions

Nine emotions asked the model for distinctions that don't matter much at home. The confusions in the test showed it: happy and excited were mistaken for each other in both directions, dance went to excited, loving to coquin. Every one of those mistakes costs training effort that I would rather spend on not inventing facts.

So I merged them:

- **happy** now covers happy, excited and dance;
- **loving** now covers loving and coquin;
- neutral, sad, yes and no stay.

The robot doesn't lose anything. Each merged emotion picks its move at random among all the moves of the old ones, so a happy reply can end in a little dance one time and a bounce the next. That randomness makes her feel more alive, not less. Asking her to dance still starts a real dance with music: that's the router, not an emotion.

The dataset was rebalanced around the six: 3,515 rows, with happy drawn evenly from the old happy, excited and dance rows, so that neither celebrations nor sunny weather take it over.

| emotion | rows |
|---|---|
| happy | 900 (300 each from happy, excited, dance) |
| neutral | 900 |
| sad | 600 |
| loving | 491 (287 loving + 204 coquin) |
| no | 327 |
| yes | 297 |

Old models keep working: a reply that starts with `<excited>`, `<dance>` or `<coquin>` is simply read as the merged emotion.

## Teaching Her Who She Is

I expected to find a description of Barbara in the reply model's prompts and move it into the weights. Checking the code, there was none to remove: chat sends an empty context and the modules send only their facts. Only the old base model's fallback prompts describe her. So the reply model simply didn't know who she was. Asked her name, run 3 could answer "I don't have a name".

Round 3 adds a "Who Barbara is" section to the rules the teacher follows, true to the code: her name, the robot she is, English only, her body and senses, what she can and can't do. The teacher wrote 151 rows from it. 21 were flagged because they slipped in things that aren't true: a battery, a place in the living room, a few French words.

- "what's your name" → *My name is Barbara.*
- "do you have arms or hands" → *I don't have arms or hands, sorry. Just a head, two antennas, and a base that turns!*
- "can you lock the front door for me" → *I can't lock doors, sorry.*

### Round 3's results

Same test rows, same judge, paired with run 3 (95% intervals). Run 3's own scores change from one table to the next: each round changes the rows and how they are judged, so run 3 is scored again on each round's rows. Only the differences within a table count.

| | round 3 | run 3 (served) | difference |
|---|---|---|---|
| invented facts | 13.0% | 11.1% | +1.9 [-2.5, +6.5] |
| denied facts | 2.2% | 4.8% | -2.5 [-5.4, +0.3] |
| emotion macro-F1 (6 emotions) | 0.917 | 0.899 | +0.019 [-0.005, +0.043] |
| whole reply, median | 245 ms | 240 ms | same |

Fewer emotions helped as hoped: the emotion score went up, and she denies facts she was given less often. On questions about herself she is clearly better. But invented facts, the measure I rank first, went up a little. The gap is inside the noise, yet the rule is that a new model must not invent more, so **run 3 stays served**.

The identity answers explain part of it: she now says she speaks "English, Spanish and French" or comes "from the United States". That set the plan for round 3b: contrast rows on exactly those points, and a second seed to tell noise from a real gap.

### Round 3b: two seeds and a closer look

Round 3b added 150 rows where she can't do what's asked (lights she doesn't have), 300 identity rows, 80 of them contrast questions on the facts round 3 got wrong (English only, a robot and not a speaker, no wheels), and trained two seeds. Scored against run 3 on the same rows:

| | run 3 | seed 2 | seed 3 |
|---|---|---|---|
| invented facts, test | 13.8% | 11.7% | 11.1% |
| denied facts, eval | 5.7% | -3.1 points | -3.4 points |
| emotion macro-F1, eval | 0.904 | +0.034 | +0.028 |

Both seeds agreed, so round 3's small rise in invented facts was mostly noise. On paper seed 3 passed the rule. Then an independent review read the replies instead of the averages:

- **The invented-facts gain wasn't real.** On eval it was one row out of 353, and the intervals were wide.
- **The other gains came from round 3's data, not from 3b.** Almost all of the better emotions and fewer denied facts were outside the identity rows.
- **A new fault, and a visible one.** Asked "can you dance?", run 3 said "Let's dance!". Both new seeds said "I can't dance, sorry." Same for the weather. The teacher had labelled most "can you…" questions as refusals, so the model learned that "can you" means no.
- **A rule fighting its own example.** I had added "she doesn't talk about batteries" to the rules, but the teacher's own examples still contained "I'm battery-powered". It obeyed the examples. The new check that rejected battery words was also too blunt: it would have thrown out "AA batteries" on a shopping list and "Wheels on the Bus".

**Not promoted.** A model that refuses to dance is worse at home than one that invents a fact a little more often. Round 3c fixes the data: rows for what she *can* do, the battery joke removed from the teacher's examples, a check that ignores words the user or the context already said, and a count of refusals of her real abilities as a new promotion criterion.

### Round 3c: what she can do

Round 3c added 246 identity rows about her abilities, what she can and can't do, so that "can you…" no longer means no. A body question is now neutral, and `<no>` is kept for a real refusal. It also added a loving top-up: 256 social rows, which took the usable loving rows from 366 to 505. Same settings as run 3, two seeds, and run 3 scored again on the same rows:

| | run 3 | seed 2 | seed 3 |
|---|---|---|---|
| invented facts, test | 14.5% | -1.5 points | -1.2 points |
| invented facts, eval | 11.6% | +1.1 points | +0.6 points |
| denied facts, test | 10.4% | -5.6 points | -5.0 points |
| emotion macro-F1, test | 0.871 | +0.022 | +0.047 |
| refuses something she can do, test | 10 of 12 | 2 of 12 | 0 of 12 |
| same, eval | 6 of 6 | 2 of 6 | 1 of 6 |

The refusals are fixed. Asked whether she can do something she really can, run 3 says no almost every time: it was never taught what she can do. Both new seeds rarely refuse. The counts are small, but the gap is wide. On the questions about herself, invented facts on test fall from 47% to 15–24%. She denies fewer facts she was given, and the emotion score goes up.

But the drop in invented facts on test comes only from the identity rows. Everywhere else, she invents a little more: from 10.9% to 12.2–12.8% on test, and from 9.5% to 11.6% on eval. The gap is inside the noise, but on the wrong side, and invented facts come first. **Not promoted:** run 3 stays served.

## Narrower Models?

One model writes every reply today, from chat to the weather and the calendar. Would models trained on a smaller scope do better: one for chat and weather, another for calendar and reminders, or even one per feature? Even if serving several models costs memory and routing, it's worth knowing whether the gain is real. The experiment trains scoped models on exactly the same data, split and settings as run 3 and compares them domain by domain on the same test rows, with invented facts first. A second run of run 3's recipe with a different seed shows how big a gap must be to mean anything.

I trained three kinds of models, each on the Orin's GPU in 1.5 to 13 minutes:

```mermaid
flowchart TB
    D[Run 3's data and split<br/>2,931 train rows, 340 test rows] --> G[Four groups covering everything<br/>talk · home · organizer · info]
    D --> F[One feature each<br/>chat · calendar · weather]
    D --> C[Controls<br/>another seed · 700 random rows · more epochs]
    G --> J[Same test rows, judged by the teacher<br/>paired with run 3, row by row]
    F --> J
    C --> J
```

- **Four groups** together make a "routed system": talk (chat, social, music, what she can't do), home (weather, indoor), organizer (calendar, reminders, shopping) and info (news, metro).
- **One model per feature** for the three biggest features: chat, calendar and weather.
- **Controls**:
  - run 3's recipe with another seed, to measure noise;
  - all domains with only 700 random rows, to separate "fewer topics" from "fewer rows";
  - two groups trained for as many steps as run 3, because a small scope at 2 epochs gets few training steps.

Invented facts on the test rows, each model against run 3 on exactly the same rows (lower is better; the brackets are 95% intervals):

| model | rows | run 3 | scoped | difference |
|---|---|---|---|---|
| routed system (4 groups) | 340 | 8.8% | 13.5% | **+4.7 [+0.3, +9.6]** |
| organizer | 101 | 7.9% | 16.8% | +8.9 [-1.1, +17.2] |
| calendar only | 51 | 9.8% | 19.6% | +9.8 [-5.6, +25.0] |
| weather only | 37 | 5.4% | 16.2% | +10.8 [-2.8, +26.5] |
| organizer, more epochs | 101 | 7.9% | 25.7% | +17.8 [+7.8, +27.3] |
| all domains, 700 rows | 340 | 8.8% | 20.0% | +11.2 [+5.7, +16.4] |
| run 3's recipe, another seed | 340 | 8.8% | 10.0% | +1.2 [-2.7, +5.3] |

No scoped model invents fewer facts, and most invent more. One caveat makes the gap look bigger than it is: run 3 was picked as the best of four runs on these same test rows. Against the two runs that weren't picked (the other seeds), the routed system invents about 2 to 4 points more, a gap at the edge of the noise. So the fair summary is: no better, probably a little worse. The other scores (emotions, checks, denied facts) stay within the noise overall, with a few telling differences:
- **Weather alone** fails the checks 24 points more often. A sad forecast must not end with "!". The full model learns that rule mostly from sad news; a weather-only model never sees enough of it. In exchange it never denies a fact it was given, but it invents twice as often: a bad trade.
- **More epochs make it worse.** Small scopes trained longer overfit: the organizer invents 18 points more, and home denies facts it was given more often.
- **Data matters more than focus.** 700 random rows over every domain lose 11 points. Most groups do better than that, because they keep all their own rows, but they still miss what the other domains teach: style rules, grounding, refusals.

The seed control was a useful warning: another seed alone moves a single feature by up to 8–11 points. Per-feature differences mean little; the pooled numbers count.

The cost would be real, too:

| | one model (today) | 4 groups | one per feature (11) |
|---|---|---|---|
| serving memory | ~2.8 GB | ~11 GB | ~31 GB |
| first word | 65 ms | 67–75 ms | same |
| to maintain | 1 training, 1 report | 4 of each, routing per module | 11 of each |

The only advantages: a module can be retrained alone in a few minutes, and a bad data top-up in one domain can't hurt the others. That isn't worth no gain in quality and four times the memory. **One model stays.** To invent less, the next steps are more grounded rows and a better teacher, not narrower models.

## Small Helpers for Real Time

Beside the reply model, a plain Qwen3-0.6B does a few small jobs, and only when code finds nothing:
- finding the words to search the calendar for;
- pulling the items out of "add flour and eggs";
- the title of a reminder;
- picking which item the user means when they tick one off;
- a fallback reply when the reply model fails.

Each job has its own prompt, and the model was never trained for any of them. I wrote small test sets in the shape speech-to-text produces, and scored them end to end through the real module code.

The untrained model turned out to be weak. It copies the example in its prompt ("crackers, soy sauce"), answers in full sentences, and picks every item or none. Then I tried four ways to do better:

```mermaid
flowchart LR
    T[Teacher Qwen3-32B<br/>writes and double-checks<br/>~1,200 rows per job] --> A[A: one 0.6B<br/>trained on all jobs]
    T --> B[B: one 0.6B<br/>+ one adapter per job]
    T --> C[C: smaller models<br/>Gemma 270M, LFM 350M]
    R[D: plain code rules<br/>before any model] --> A
    R --> B
    R --> C
```

| | calendar | shopping add | shopping pick | reminder title | reminder pick |
|---|---|---|---|---|---|
| code alone | 100%* | 46% | 55% | 31% | 83% |
| code + untrained 0.6B (today) | 80% | 74% | 72% | 37% | 85% |
| code rules + untrained 0.6B | 100% | 86% | 68% | 84% | 85% |
| **rules + one trained 0.6B (A)** | **100%** | **93%** | **88%** | **92%** | **87%** |
| rules + adapters (B) | 100% | 92% | 88% | 93% | 87% |
| rules + trained Gemma 270M (C) | 100% | 91% | 85% | 93% | 85% |

\* Code alone answers only the short searches; the long ones go to the model.

| | first word | whole answer (median) | slowest 5% | memory |
|---|---|---|---|---|
| untrained 0.6B (today) | 50 ms | 87 ms | 167 ms | 5.0 GB |
| one trained 0.6B (A) | 51 ms | 78 ms | 118 ms | 3.8 GB |
| adapters (B) | 113 ms | 153 ms | 224 ms | 4.2 GB |
| trained Gemma 270M (C) | 45 ms | 64 ms | 95 ms | 3.1 GB |

What I learned:
- **Plain code first.** A few rules lift calendar searches from 80% to 100% and reminder titles from 37% to 78% with no model at all, 84% with the untrained model behind them. For example, the rules catch "I have to ..." and trim "for the cake" off a shopping item. They are the cheapest win, so they shipped first.
- **Training wins, size doesn't matter much.** Once trained, the 0.6B, the 270M and the 350M all land within a few points of each other, and far above the untrained model.
- **One model for all the jobs.** Five separate models would cost 15–19 GB for no gain, since each vLLM server carries about 2.4 GB of fixed overhead. Adapters cost little memory (about 0.4 GB) but double the time to the first word on the Jetson.
- **Most of the memory was waste.** The 5 GB the untrained model took was mostly a cache sized for prompts it never gets. Sizing that cache by hand freed about 7.5 GB across the two small servers.
- **The catch:** a trained helper can't do general jobs any more, so news translation and the digest have to move to the background model first.

### One model instead of two

A trained helper beside the reply model still means two models in a turn: the helper pulls "flour, eggs" out of my sentence, then the reply model writes "Flour and eggs, on the list!". Two calls, two servers, two trainings. And the experiments above kept pointing the same way: one model trained on everything did as well as specialists, both for the helper jobs and for the replies.

So the real-time path becomes **router, then reply, and nothing else**. The module gives the reply model everything it knows, the list, the events, the reminders, and the reply model writes, in one go, what the module needs and then what she says:

```text
<add>flour|eggs</add><yes>Flour and eggs, on the list!
<find>dentist</find><neutral>The dentist is on Tuesday at 9:30 am.
<done>2</done><yes>Eggs, checked off!
```

```mermaid
flowchart LR
    S[What I said] --> R[Router]
    R --> M[Module<br/>gathers the facts]
    M --> Q[Reply model<br/>field + emotion + words]
    Q -- field --> A[Module checks it<br/>against its own data, acts]
    A -- matches --> V[She says the model's words]
    A -- doesn't match --> F[She says the module's fixed line]
```

Safety comes from the module, not the model. A field acts only if it checks out: items must be words I said, a checked-off item must be on the list. Her reply is spoken only if its first sentence says what the module did; otherwise the module's own fixed sentence replaces it, and a later sentence that claims more than was done ends the reply there. Code keeps what code does exactly: times, timers, "already on the list". The field costs about four tokens, around 30 ms, less than the separate helper call it replaces.

The code for this is merged behind a switch, off, so Barbara behaves as before. The next step is the joint training rows, written by the teacher, then the training and the comparison.

<!-- TODO: results of the joint model against the helper scores and run 3. -->

## What's Next

- **Invented facts outside identity:** find which of round 3c's rows make her invent more, then try again.
- **One model for real time:** write the joint rows, train the reply model on the helper jobs too, and compare it with the trained helper and with run 3.
- **The background model:** measure Qwen3-32B beside production, then switch it on, move the digest and news translation to it, and let it write the training data.
- **Where the second goes:** each voice turn now logs the time of every stage, to find what keeps her from answering in under a second.
- **A token for questions:** let the reply model say when she's waiting for an answer, in the modules where a follow-up makes sense.

Next, [part 6](/barbara/part-6-wake-word/): a wake word of her own.
