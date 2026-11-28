---
title: Barbara - The Project and the Hardware
description: Why I am building Barbara, a small and kind home assistant on a Reachy Mini Lite robot, fully local, and the three machines she runs on.
---

## A Small, Kind Robot at Home

**Summary:**
This is the first post of a new series about Barbara, a small home assistant on a Reachy Mini Lite robot. You talk to her, she answers with her voice, and she moves to show how she feels. Everything runs at home. In this post, I explain the goal, the hardware and why I chose it, and what runs where. I write it as a journal, so I remember later what I built and why.

## Why I Started This Project

I wanted an assistant at home, but not the kind that sends every word to a server far away. I wanted something small and friendly that I could change myself, and that would teach me how a voice assistant works, from the microphone to the answer.

Barbara had an earlier version. Its emotions and its motor timings carried over into this one. In November, I rebuilt her with a plan: a dedicated router model, a simulation of everything, and an automated deployment. This series is about that version.

## The Goal of Barbara

Barbara has a simple job: be a small, kind home assistant that you talk to like you talk to a person.

### Everything stays at home

Privacy is the first rule. Speech recognition, the voice, the router, the language model, vision and training all run on my own machines. There is no cloud language model, and what Barbara hears is turned into text at home.

Some modules need facts from the internet: the metro times, the news headlines, my calendar and reminders. Barbara fetches those facts; she doesn't send my voice to get them.

A few things do leave the house or stay on disk:

- **The phone service (optional).** A small Telegram bot tells me on my phone what Barbara heard and did, and I can send her requests from it. Those messages go through Telegram's servers, like any message to a bot.
- **The exchange log.** For each request she acted on, the Pi keeps the audio, the transcript, a crop of the caller from the camera and a voice fingerprint. This is how I find and label her mistakes, to turn them into training data. It stays on the Pi, and the exchanges I haven't labelled are deleted after 30 days.

The camera opens only when she looks for the person who called her.

### A real-time conversation

A voice assistant that thinks for five seconds is not fun to talk to. So speed drives most choices:

- She knows I have finished from my words and pauses: a short pause after a question that sounds complete ("what time is it"), a longer one after a word that announces more ("turn on the...").
- The speech recognition writes while I speak, so the text is ready about a tenth of a second after I stop.
- A small router picks the action in a single pass.
- She starts speaking her first sentence while the language model still writes the rest, and answers stay short: 60 tokens at most.
- When I switch on a light, she says nothing. The light is the answer.

### A cozy, happy character

Barbara is happy, cozy and a bit cute. She shows her emotions with the robot: happy, excited, sad, loving, a little shy at a compliment, a yes or a no with her head. She dances to her own music-box tune, sways to a carol at Christmas, and plays a soft waltz when she wakes me up. After five minutes of quiet she says something like "Well, no one needs me. I'll take a nap." and lies down. When I call her name, she wakes with a small "Hm?" and turns towards my voice.

Who decides the emotion? The module, not the language model. The weather module knows the forecast, so it picks sad for rain and happy for sun. The language model only writes the sentence. A small model is fast, but it gets emotions wrong, so I keep the decision in code. Chat stays neutral for now.

### English only

The speech models, the routing dataset and the voices are English-first. French could come later. The routing data also includes the speech-recognition errors a French accent causes ("the" heard as "de", "is" as "his").

### What she can do

- **Home:** lights on and off, a dimmer bedroom, a bedtime mood.
- **Weather and indoor climate:** the forecast, and the temperature and humidity in the rooms.
- **Getting around:** the next metro departures.
- **News:** a short digest of the headlines, prepared in the background.
- **Organizing:** the calendar, a briefing for today or tomorrow, reminders, timers and the shopping list.
- **Wake-ups:** an alarm with music and moves.
- **Fun:** a dance, greetings and kind words, a Christmas mode.
- **Chat:** a short, friendly conversation for everything else.
- **Health:** ask "how are you?" and she checks her services and says honestly if one is down.

## The Hardware

| Machine | Its job |
|---------|---------|
| Reachy Mini Lite + Raspberry Pi | The body, and Barbara herself |
| NVIDIA Jetson AGX Orin | Every model, for inference and training |
| Development PC (WSL) | Code, tests, simulation and deployment |

### Reachy Mini Lite, driven by a Raspberry Pi

Reachy Mini is a small open-source desktop robot. Its head tilts and turns, its body rotates, and it has two antennas. It has a camera, an array of microphones and a speaker.

The **Lite** version has no computer inside. It is tethered over USB, so its daemon must run on a computer next to it: for me, a Raspberry Pi. The work is split on the Pi too. The daemon runs without media and only drives the motors. Barbara owns the microphones, the speaker and the camera directly.

The microphone array is more useful than I expected: it gives the direction of a voice, so Barbara can turn towards me before the camera even opens.

I prefer the standard options of the robot's SDK over my own code: its sleep and wake-up moves, its sounds, and the libraries of recorded emotions and dances its makers publish.

### NVIDIA Jetson AGX Orin, for every model

A Raspberry Pi can't run speech recognition, a voice and a language model in real time. The Jetson AGX Orin can. It was already part of my home setup, running NVIDIA Riva, so Barbara moved in. Its CPU and GPU share about 61 GB of memory.

It runs:

- **Speech to text:** Nemotron streaming speech recognition. I started with Riva's own recognizer, then measured both on accented English: Nemotron made about a third fewer mistakes, for about 50 ms more.
- **Text to speech:** NVIDIA Riva, for Barbara's voice.
- **The router:** a small Gemma 3 model (270M parameters) with a classifier instead of its output layer. It reads the sentence and returns one of 46 actions, like `<weather>` or `<lights_living_room_on>`. It reaches about 93% macro-F1 on its test set. Below 0.8 confidence, it hands the sentence over to chat.
- **The language model:** Qwen3-0.6B on vLLM. Today it writes the chat, greeting, weather and indoor answers from a short prompt per module, and does small helper tasks like translating a headline.
- **Vision:** a small person detector (YOLO11n) to find the caller.
- **Voice fingerprints:** a speaker model that tells voices apart, for labelling who spoke.
- **Training:** the router and Barbara's own reply model.

That reply model is the next step. It is Qwen3-0.6B, fine-tuned to start each answer with its own emotion and to carry Barbara's character in its weights instead of a prompt. It is trained and about to replace the per-module prompts. A much bigger model running on the Orin teaches it: part 5 tells that story.

Training always happens on the Orin's GPU. A router run takes about 10 to 15 minutes there, against 20 or more on my laptop's CPU, so I iterate faster. And the run publishes the router right where it is served.

### A development PC

My laptop has an Intel Core Ultra processor and no NVIDIA GPU. I work in WSL: code, tests, the simulation, and Ansible to deploy to the Pi and the Orin.

### Why this split

- **The Pi** is next to the robot. It drives the motors, the audio and the real-time loop, and must never wait for heavy work.
- **The Orin** does the heavy work: inference and training.
- **The PC** is where I code and deploy from. Nothing at home needs it to be on.

The machines stay independent most of the time: retraining a model doesn't touch the Pi. When the router's actions change, the models and Barbara are deployed together, the Pi first.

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

*Solid arrows are what Barbara uses at runtime; dotted arrows are deployments.*

Home Assistant is my home automation system: Barbara uses it for the lights, the room sensors, the weather forecast and the shopping list.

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

A few things the diagram doesn't show:

- She acts only when she hears her name, at the start or the end of the sentence.
- When the router isn't sure, the sentence goes to chat.
- Many answers are written by code alone: the time, the calendar, the lists. They are instant and never invent anything. The language model writes only for chat, greetings, the weather and the indoor climate.
- Each sentence goes to the voice as soon as it is complete, and the robot's move is fitted to its length.

While she speaks, she doesn't listen, so she never answers herself.

## What's Next

- **Part 2 - Build, simulate and deploy:** the development setup, the simulations, and the Ansible deployment with its vault.
- **Part 3 - Architecture and modules:** how Barbara is organized on the Pi, and how emotions travel from a module to the robot's moves.
- **Part 4 - Training the router:** the dataset, the labeling rules, the speech-recognition noise, and fine-tuning Gemma 3 as a classifier on the Orin.
- **Part 5 - Teaching the reply model its emotions:** a big local teacher model, and distilling Barbara's character into a 0.6B model.

## Final Thoughts

Barbara started as a small idea: a cute robot that talks to me without sending my life to the cloud. Writing down the choices is my way to remember them. See you in part 2!
