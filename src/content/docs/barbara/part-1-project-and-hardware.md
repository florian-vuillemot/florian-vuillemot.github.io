---
title: Barbara - The Project and the Hardware
description: Barbara, a home-made, small and kind home assistant based on Reachy Mini, fully local, and the three machines she runs on.
---

## A Small, Kind Robot at Home

**Summary:**
Barbara is a small home assistant I am building on a Reachy Mini Lite robot. You talk to her, she answers with her voice, and she moves to show how she feels. This series is my journal of what I built and why.

## Why I Started This Project

I wanted an assistant at home that doesn't send every word to a server far away: something small and friendly that I can change myself. It is also a way to learn how voice assistants work, from the microphone to the answer, and how a robot and a human interact when every answer must come in real time.

Barbara had several earlier versions. In them, I tested agentic frameworks such as smolagents and the Microsoft Agent Framework, with several orchestration patterns. None fitted real-time performance: they run loops internally and make too many requests, and making them faster was too complex. So the current version runs its loop and routes requests by itself. Its emotions and its gentle motor timings carried over from the earlier versions. I rebuilt it in November with a dedicated router model, a small classifier that returns one fixed action in a single pass (an LLM choosing the module was too slow and unreliable), a simulation of everything, and an automated deployment.

## The Goal of Barbara

Her job: a home-made, small and kind assistant you talk to like a person.

### Everything stays at home

Privacy is the first rule. Every model runs on my own machines: there is no cloud language model, and what Barbara hears is turned into text at home. Some modules fetch facts from the internet (Paris metro times, news, my calendar); my voice never leaves the house.

- **The exchange log stays at home.** For each request she acted on, the Pi keeps the audio, the transcript, a crop of the caller and a voice fingerprint, so I can label her mistakes and turn them into training data. Nothing is copied off the Pi, and unlabelled exchanges are deleted after 30 days.
- **The phone service is optional.** I first built a Telegram bot to debug: it tells me what Barbara heard and did. Now I also use it to talk to her when I'm away, with a voice message to add to the shopping list or set a reminder. Those messages go through Telegram's servers.

The camera opens only when she looks for the person who called her.

### A real-time conversation

A voice assistant that thinks for five seconds is not fun to talk to, and some models of the earlier versions couldn't answer quickly on my Orin. So speed drives most choices, within what the Orin can do:

- She knows I have finished from my words and pauses: a short pause after "what time is it", a longer one after "turn on the...".
- The speech recognition writes while I speak, so the text is ready about 0.1 s after I stop.
- She speaks her first sentence while the language model still writes the rest, and answers stay under 60 tokens.
- Many answers are written by code alone (the time, the calendar, the lists): instant, and never invented.
- When I switch on a light, she says nothing. The light is the answer.

### A cozy, happy character

Barbara is happy, cozy and a bit cute. She shows her emotions with the robot: happy, sad, loving, shy at a compliment, a yes or a no with her head. She dances to her own music-box tune and plays a soft waltz when she wakes me up. After five minutes of quiet she says "Well, no one needs me. I'll take a nap." and lies down; her name wakes her with a small "Hm?".

The module decides the emotion, not the language model: the weather module picks sad for rain and happy for sun, and the model only writes the sentence. A small model is fast but gets emotions wrong. Chat stays neutral for now.

### English only

The speech models, the routing dataset and the voices are English-first. French could come later. The routing data includes the speech-recognition errors a French accent causes ("the" heard as "de", "is" as "his").

### What she can do

- **Home:** lights, a bedtime mood, the indoor temperature and humidity.
- **Out there:** the weather, the next Paris metro, a news digest.
- **Organizing:** the calendar and a day briefing, reminders, timers, wake-ups, the shopping list.
- **Fun:** a dance, greetings and kind words, a Christmas mode.
- **Chat** for everything else, and **health**: ask "how are you?" and she says honestly if a service is down.

## The Hardware

### Reachy Mini Lite, driven by a Raspberry Pi

Reachy Mini is a small open-source desktop robot: a head that tilts and turns, a rotating body, two antennas, a camera, microphones and a speaker.

The **Lite** version has no computer inside. It is tethered over USB, so its daemon must run on a computer next to it: for me, a Raspberry Pi. The daemon runs without media and only drives the motors; Barbara owns the microphones, the speaker and the camera directly. The Pi runs the real-time loop and must never wait for heavy work.

The microphone array gives the direction of a voice, so Barbara turns towards me before the camera even opens.

I prefer the SDK's standard options over my own code: its sleep and wake-up moves, its sounds, and its makers' libraries of recorded emotions and dances.

### NVIDIA Jetson AGX Orin, for every model

A Raspberry Pi can't run these models in real time. The Jetson AGX Orin was already part of my home setup, running NVIDIA Riva, so Barbara moved in. Its CPU and GPU share 64 GB of memory. It runs:

- **Speech to text:** Nemotron streaming. Measured against Riva's recognizer on accented English, it made about a third fewer mistakes, for about 50 ms more.
- **Text to speech:** NVIDIA Riva.
- **The router:** Gemma 3 270M with a classifier instead of its output layer. In one pass, it returns one of 46 actions, like `<weather>` or `<lights_living_room_on>`, with about 93% macro-F1 on its test set. Below 0.8 confidence, it hands the sentence over to chat.
- **The language model:** Qwen3-0.6B on vLLM. Today it writes the chat, greeting, weather and indoor answers from a short prompt per module, and translates headlines.
- **Vision:** YOLO11n, to find the caller.
- **Voice fingerprints:** to label who spoke.

The reply model is Qwen3-0.6B fine-tuned to choose its own emotion and to carry Barbara's character in its weights. It is trained and about to replace the per-module prompts.

Training generally happens on the Orin's GPU: a router run takes 15 to 30 minutes there, each step about 1.7 times faster than on my laptop's CPU, so I iterate faster, and the run publishes the router right where it is served. When I can't use the GPU, training runs fully on my laptop instead: that is why everything can also be simulated there. Retraining a model doesn't touch the Pi; when the router's actions change, the models and Barbara are deployed together, the Pi first.

### A development PC

My laptop has an Intel Core Ultra processor and no NVIDIA GPU. I work in WSL: code, tests, the simulation, and Ansible to deploy to the Pi and the Orin. Nothing at home needs it to be on.

## What Runs Where

```mermaid
flowchart LR
    subgraph pc["Development PC (WSL)"]
        code["Code, tests, simulation"]
        ansible["Ansible + vault"]
    end
    subgraph robot["Reachy Mini Lite"]
        media["Microphones, speaker, camera"]
        motors["Motors"]
    end
    subgraph pi["Raspberry Pi"]
        barbara["Barbara: listen, route, modules, speak, move"]
        daemon["Reachy Mini daemon, motors only"]
        log["Exchange log, for labelling"]
        phone["Phone service, optional"]
    end
    subgraph orin["Jetson AGX Orin"]
        stt["Speech to text"]
        tts["Text to speech"]
        router["Router"]
        llm["Language model"]
        vision["Person detector"]
        voices["Voice fingerprints"]
        train["Training"]
    end
    ha["Home Assistant: lights, sensors, weather, shopping list"]
    online["Online data: metro, news, calendar, reminders"]
    telegram["Telegram servers"]

    media <-->|USB| barbara
    motors <-->|USB| daemon
    barbara --> daemon
    barbara --> log
    barbara <--> phone
    phone <--> telegram
    barbara <-->|home network| orin
    barbara <--> ha
    barbara --> online
    ansible -.->|deploy| pi
    ansible -.->|deploy| orin
```

*Solid arrows are what Barbara uses at runtime; dotted arrows are deployments. Home Assistant is my home automation system.*

### One voice round trip

```mermaid
sequenceDiagram
    actor Me
    participant Pi as Raspberry Pi (Barbara)
    participant STT as Speech to text (Orin)
    participant Router as Router (Orin)
    participant Module as Weather module (Pi)
    participant LLM as Language model (Orin)
    participant TTS as Text to speech (Orin)
    participant Robot as Reachy Mini Lite

    Me->>Pi: "Barbara, what's the weather tomorrow?"
    Pi->>STT: audio, streamed while I speak
    STT-->>Pi: text, about 0.1 s after I stop
    Note over Pi: her name heard, end of question detected
    Pi->>Router: "what's the weather tomorrow"
    Router-->>Pi: #lt;weather#gt;
    Pi->>Module: run #lt;weather#gt;
    Note over Module: forecast from Home Assistant, sun, so #lt;happy#gt;
    Module->>LLM: the forecast + my words
    LLM-->>Pi: "Sunny all day..." (streamed)
    Pi->>TTS: first sentence as soon as it is written
    TTS-->>Pi: audio
    Pi->>Robot: voice on the speaker + a happy move
```

She acts only when she hears her name, at the start or the end of the sentence. The robot's move is fitted to the length of its sentence. While she speaks, she doesn't listen, so she never answers herself.

## What's Next

- **Part 2:** training the router.
- **Part 3:** build, simulate and deploy.
- **Part 4:** the reply model: teaching it its emotions, by distillation from a bigger local model.
- **Part 5:** the reply model, round two: fewer facts invented, real-time helpers.
- **Part 6:** architecture and modules.

See you in part 2!
