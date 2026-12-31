---
title: Barbara - A Wake Word of Her Own
description: Teaching Barbara to hear her own name faster - a tiny keyword spotter trained on a month of real requests, cut out with word timings, padded with synthetic voices, tested without fooling myself, run in shadow mode, then rebuilt on openWakeWord with open data.
---

## Faster to Hear Her Name

**Summary:**
Barbara notices her name late. Today speech recognition transcribes everything it hears, and code looks for her name in the text. That works, but when I say "Barbara", pause, and wait for her, she reacts about a second after I stop talking. This part is my journal of the fix: a tiny model that listens for one word only, trained on the requests Barbara already keeps, with synthetic voices to fill the gaps. It hears the end of her name in about 60 ms, but two days in shadow mode showed it firing far too often for nothing. So I rebuilt it on openWakeWord with openly licensed public audio, and both now run side by side in shadow mode before either is allowed to wake her.

## Where the Second Goes

Barbara has no wake-word model. Every time someone speaks, the Pi streams the audio to Nemotron, the speech recognizer on the Orin. Code then checks whether one of the words is close enough to "barbara": "barbra" and "barbera" count, "barber" only where a request starts, and "did you talk to Barbara" doesn't, because it is about her, not to her.

The timings Barbara logs with each request show two ways of calling her:

- **Name, pause, request** (70% of the requests she kept). After her name she waits for 0.9 s of silence, then the recognizer's final transcript (about 0.2 s), and only then pings and rises. I wait for that ping before I speak, so that second is lost on every request.
- **Name in the same breath** ("Barbara, turn off the radio"). The recognizer's partial transcript names her 2.1 s after I start speaking (median). That only delays the robot rising and turning to me: her answer waits for the end of my sentence anyway.

A keyword spotter reads the sound itself, not a transcript, and can fire a fraction of a second after the name ends.

```mermaid
flowchart LR
    A["'Barbara'"] --> B{Today}
    B --> C[0.9 s of silence]
    C --> D[final transcript]
    D --> E[ping, she rises]
    A --> F{Spotter}
    F --> G[~0.1 s after the name]
    G --> E
```

## The Data I Already Had

Barbara keeps every request she acted on, the audio and what she understood, for 30 days, so I can label them and improve her. After a month that was 410 recordings, 344 of them with her name in the transcript. Most of them start with someone calling her.

This data has three weaknesses, and they shaped everything after:

- **Only the successes.** A call the recognizer missed was never recorded, and those are exactly the cases a spotter must learn.
- **No negatives.** Talk that isn't for her is never written down, so there is no recording of the house simply talking.
- **Mostly my voice.** Barbara groups the recordings by voice: 52 groups, the largest with 180 recordings. Groups aren't people (one person in a different mood or room can land in several), but the largest is almost certainly me.

These are recordings of my home, so the rules came first:
- the recordings are kept on Barbara's own hardware, out of reach of the 30-day deletion;
- the training copy on the Orin is deleted after each run, and the run checks that it is gone;
- the copy from the Pi to the Orin streams through my PC's memory, never its disk;
- the training container has no network;
- nothing but numbers goes into git: no audio, no transcript, no list of clips.

## Cutting Out the Name

To train a spotter I need the name alone, so I need to know when each word starts and ends. Nemotron's service returns text only. Riva, the speech service that gives Barbara her voice, also has a streaming recognizer, and it returns a time for every word, to the nearest 40 ms.

So each recording goes through both. A name counts only when Nemotron's transcript names her **and** Riva's words contain it:
- 310 names cut, from 297 recordings;
- 47 recordings where Riva's words miss the name: those are not used for training, only counted in the evaluation;
- none where only Riva hears it.

The rest of each recording becomes negatives for free: the request after the name ("turn off the radio"), in the same voices and the same room, about 24 minutes in all. The quiet parts become background noise for augmentation.

## Voices That Aren't Mine

Riva also speaks, in several voices. I used it for two things:
- **More voices saying her name:** 360 clips, 12 speaking styles of 2 speakers, with lead-ins like "hey Barbara" and "Barbara?".
- **Near misses:** 1,200 clips of words that sound like her name but aren't: "barber", "barbecue", "banana", "carbonara", "Barbie", "rubber". "Barbara's" is kept for evaluation only, since a possessive is about her, not to her.

Every clip is then varied: faster, slower, louder, softer, mixed with the room's own background.

This helps, but it is no substitute for real people. Two synthetic speakers are not a household, and testing on Riva's voices flatters the model, because it trained on the same two speakers saying the same words.

## A Tiny Model

The spotter is a small convolutional network. Every 0.1 s it looks at the last second of sound as a log-mel spectrogram (40 frequency bands, 100 frames) and says how sure it is that this second ends with her name.

- 277,729 parameters, 1.1 MB.
- Trained on the Orin's GPU, in the same container image as the other models.
- About 7 ms of CPU per window, so 7% of one core while someone is speaking.

*For experts:* five conv blocks (32, 64, 64, 128, 128 channels), 25 ms windows every 10 ms with n_fft 512, bands from 20 to 7,600 Hz, natural log of the power. It is exported to ONNX too, for later; the image has no onnxruntime, so that file is checked structurally but has never run.

## Splitting Without Fooling Myself

The same rule as for the router in [part 2](/barbara/part-2-router/): **test decides, eval only reports.**

- **By day.** Recordings from the same day share a mood, a room, a background, so they never sit on both sides. 12 days train, 5 days test, 5 days eval.
- **Held-out voice groups.** Every other voice group except the largest was held out whole, to see how the model does on voices it never trained on.

That second split turned out to say less than I hoped. A review pointed it out:
- the groups come from clustering all the recordings at once;
- their days overlap the test and eval days;
- they score *better* than the other voices in eval.

They are most likely my voice, in pieces.

**The threshold.** One window above a threshold was too twitchy: on test, no threshold kept false triggers under my limit of 2 per hour without losing names. So the model now has to agree with itself: **2 windows in a row at 0.98 or more**, chosen on test only, as the highest recall with no false trigger. It took three training runs; eval was only reported in each.

## Results

On recordings the model never saw:

| | Held-out days (eval) | Held-out voice groups |
|---|---|---|
| Names recognized | 88% (51 of 58) | 91% (80 of 88) |
| — my voice | 95% | – |
| — other voice groups | 71% (12 of 17) | – |
| Reaction after the end of her name (median, p90) | 0.06 s, 0.14 s | 0.07 s, 0.14 s |
| Synthetic near misses accepted | 0 of 200 | – |
| "Barbara's" accepted | 2 of 6 | – |

- **Speed:** what was a second becomes almost nothing.
- **Missed names cost nothing new:** the transcript check stays, so a name the spotter misses wakes her as slowly as today.
- **False triggers are unknown.** Eval has 1 in 3.8 minutes of speech that isn't her name. But there are only a few minutes of such speech, all of it addressed to her, with no TV and no conversation in the room. The 95% interval runs from almost never to dozens of times an hour.
- **Other speakers are unknown too.** 71% on 17 names is all I have, and the interval is wide. My worry going in was that the data is my voice; the numbers confirm it.

## What the Reviews Caught

Every change got an independent review before merging. Some catches worth keeping:

- **Audio left behind.** The copy of the clips staged on the Pi for the transfer was only deleted at the end of the Orin's part of the run. If the Orin had hung, it would have stayed in a temporary folder. It is now deleted whatever happens.
- **An overclaim.** The documentation said the held-out voice groups showed generalization beyond my voice. They don't, as above.
- **A network the training didn't need.** The training container now runs with no network at all.
- **Silent failures.** If Riva was down, data preparation carried on with nothing. It now stops.
- **Barbara's own voice.** Data preparation calls the same Riva that speaks for Barbara, so its calls are paced, one at a time.

## Shadow Mode

The spotter now runs on the Orin, beside Nemotron, on the same audio. It doesn't change anything Barbara does. For each stretch of speech it writes one line of numbers:
- whether and when it fired;
- whether and when the transcript named her.

There is no audio, no words, no time of day. After a week that gives:
- the false triggers: it fired and nobody said her name, per hour of real room speech;
- the misses: the transcript found her name and the spotter didn't;
- the time gained when both agree.

It must never slow recognition down. It scores on its own thread, and if it falls behind it drops windows instead of making the transcript wait.

The reviews caught two more things here:
- **The rate.** The false-trigger rate was divided by all the hours of speech, including the speech that names her, which would have shown it about six times too low.
- **The threads.** Limiting the spotter to one CPU thread turned out to limit the whole process. I measured it: Nemotron runs on the GPU and was unchanged, 98 ms to its final transcript either way, with identical text.

After the deploy, the final transcript came 111 ms after the end of speech (median; 169 ms at p90), against 141 and 168 ms before. Recognition was down for about 20 seconds during the restart.

A quick check with Riva's voice before going live:
- it fired on 3 of 3 sentences with her name;
- it stayed silent on "carbonara sauce";
- it fired on "The barber was closed this morning".

That one is on my watch list for the week.

## Two Days of Shadow

I didn't need the full week. After two days the numbers were clear:

- **Her name:** caught 22 times out of 22, on average 0.7 s before the transcript (p90 about 1 s). The speed is real.
- **False triggers:** 675 in 16 hours of sound that didn't name her, **41 per hour**, against my limit of 2. Had it been in charge, she would have risen about 340 times a day for nothing.
- **A threshold can't fix it.** Even at the strictest setting that still catches all 22 calls, 233 of the 558 false streams remain: the model is as sure about some ordinary sounds as about her name.
- **They come in bursts,** up to a dozen streams in a row. That looks like music, TV or a conversation, but the lines hold no words, so I can't tell which.
- **Recognition didn't suffer:** the final transcript still came about 130 ms after the end of speech, and no window was dropped.

The cause is the first weakness of the data: the model only ever heard people talking *to* her. It never learned what isn't her name.

## Standing on Open Shoulders

Two ways out: record the moments it got wrong, which means keeping speech that wasn't meant for Barbara, or learn from public data. I chose public data, with one rule: **fully open licenses only**.

That rule removed a lot:
- the ready-made wake words of popular kits, licensed for non-commercial use only;
- the big sound collections those kits train on, built from online videos with unclear rights;
- noise datasets with non-commercial clips;
- Common Voice downloaded directly, which now requires an account and extra terms.

What stayed:
- **MUSAN** (CC BY 4.0): about 100 hours of music, speech and noise. I dropped its Free Music Archive tracks, the few files that forbid changes, and the ones its license files don't list.
- **The Multilingual Spoken Words Corpus** (CC BY 4.0): one-second words cut from Common Voice, thousands of speakers. It holds **126 clips of real people saying "Barbara"**, from 112 speakers, and near misses like "barber", "barbecue" and "barbados".

Before training anything, I ran the old spotter on held-out public audio. It explained a lot:

| False triggers per hour | Speech | Single words | Noise | Music |
|---|---|---|---|---|
| Phase 1 spotter | about 1 | 5–7 | about 50 | 211–392 |

And on the new speakers saying "Barbara", it found only 26–35%. My worry about my own voice was right.

**openWakeWord.** Rather than retrain my own model, I used the approach Home Assistant uses: [openWakeWord](https://github.com/dscripka/openWakeWord) (Apache-2.0). A speech model pretrained by Google on a huge amount of audio turns each 80 ms of sound into features; only a small head on top learns "Barbara". The heavy part has already heard far more voices than my house ever will.

One catch: the README calls those feature models Google's Apache-2.0 model, but its license section puts all included models under a non-commercial license. Six questions about it upstream are unanswered. Barbara is personal and non-commercial, so either reading allows it; I accepted the Apache-2.0 reading and wrote the doubt down next to the sources.

The head trained in minutes on the Orin's GPU, on my recordings, the Riva clips, MUSAN and the spoken words, with the same day split and the same rule: test decides, eval reports.

| | openWakeWord head | Phase 1 spotter |
|---|---|---|
| My calls caught (eval days) | 58 of 58 | 51 of 58 |
| Other voice groups (eval) | 17 of 17 | 12 of 17 |
| New speakers saying "Barbara" (eval) | 87% | 35% |
| False triggers per hour, public audio (eval) | 1.0 | 149 |
| — music | 0.9 | 392 |
| Near misses accepted | 3–4% | about 1% |
| Reaction after her name (median) | 0.08 s | 0.06 s |
| CPU per second of audio | about 70 ms | about 70 ms |

It trades a few more near misses ("barber"-like words, and half of the synthetic "Barbara's") for far fewer false triggers and far better generalization. With the transcript still confirming, a near miss costs a robot that rises for nothing.

*For experts:* openWakeWord's melspectrogram model gives slightly different output depending on the loudest clip in a batch, so features computed in batches didn't match its own pipeline. Computing them one clip at a time fixed it, checked to 5e-05.

**What the review caught, again:**
- **The household rate is unproven.** My recordings hold only about 14 minutes of speech that isn't her name, and both models fired 4 times in it. The public-audio drop is partly because the head trained on similar audio. Only the house can tell.
- **A leak in the public split.** MUSAN was split by file, so tracks from the same album landed in both training and test, which makes the music numbers optimistic. Future runs split by album.

## Two Spotters in Shadow

Both models now run side by side in shadow mode, on the same live audio, each on its own thread, each writing its own line of numbers. Together they use about 16% of one CPU core while someone speaks. The final transcript still arrives 128 ms after the end of speech (median), against 125 ms before.

In a few days the shadow will compare them on the same speech: false triggers per hour in my house, missed calls, time gained.

## What's Next

- **The side-by-side shadow,** then the decision: if openWakeWord's false triggers come close to 2 per hour, it gets to wake her.
- **Letting it wake her:** the spotter triggers the ping and the rise, and the transcript still confirms before she does anything.
- **More voices:** guests saying "Barbara" are still the best data.
- **"Barber" and "Barbara's":** watch them in the shadow, and add near misses if they show up.

Next, part 7: architecture and modules.
