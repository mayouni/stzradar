# A voice assistant that remembers what you heard

```json
{
  "id": "2026-12-30-voice-assistant-remembers-what-was-heard",
  "date": "2026-12-30",
  "title": "A voice assistant that remembers what you heard",
  "kind": "release",
  "summary": "Hugging Face's speech-to-speech runs a complete voice assistant on your own computer: it hears, thinks and answers aloud, under the Apache 2.0 licence. Its best idea concerns the moment you interrupt it. The assistant then keeps in memory only the words you had time to hear, so it does not believe that it told you the rest. Softanza measured what this asks of its own voices: guessing the place from the length of the text finds the exact word less than half the time.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["developer", "user", "learner"],
  "notice": {
    "developer": "When a person interrupts a spoken answer, cut the text in the conversation's memory at the same place as the sound. Keep the server on your own machine: it answers without asking who calls.",
    "user": "The whole assistant works on your computer, and offline after the first start. Plan for a Mac with 16 GB of memory, or a graphics card with 24 GB.",
    "learner": "A voice assistant is four programs in a row: one notices that somebody speaks, one writes the words, one prepares the answer, one says it."
  },
  "areas": ["softanza", "foundry", "aicha", "agents", "zindara"],
  "domains": ["models", "agents", "interfaces"],
  "concerns": ["correctness", "sovereignty", "speed"],
  "actions": [
    {"area": "softanza", "do": "give the place of each word together with the spoken sound, so that a program knows which words were heard when the sound stops", "state": "routed", "dates": {"proposed": "2026-12-30", "routed": "2026-12-30"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "speech-to-speech, the repository", "url": "https://github.com/huggingface/speech-to-speech", "by": "Hugging Face", "read": "2026-12-30"},
    {"title": "Realtime engine: interrupted replies and false interruptions", "url": "https://github.com/huggingface/speech-to-speech/blob/main/src/speech_to_speech/api/openai_realtime/README.md", "by": "Hugging Face", "read": "2026-12-30"},
    {"title": "Response latency logs", "url": "https://github.com/huggingface/speech-to-speech/blob/main/docs/response-latency.md", "by": "Hugging Face", "read": "2026-12-30"},
    {"title": "Echo cancellation", "url": "https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md", "by": "Hugging Face", "read": "2026-12-30"}
  ],
  "review_by": "2027-06-30",
  "tags": ["voice", "speech-recognition", "speech-synthesis", "local-models", "open-source"]
}
```

## What happened

Hugging Face publishes a program that turns open models into a voice assistant. One command installs it, one command starts it, and you talk. Four parts work one after the other:

1. Silero VAD notices when somebody speaks and when they stop;
2. Parakeet, from NVIDIA, writes the words;
3. Qwen3.5-4B prepares the answer;
4. Qwen3-TTS says it aloud.

Each part can be replaced by another model. The project dates from 2024; version 1.1.0 was published on October 24, 2026. The authors say that it also serves as the voice of thousands of Reachy Mini robots.

It speaks the main part of OpenAI's Realtime protocol. An application written for that service can therefore call your own machine by changing the address.

## What to know before installing it

- **The machine.** The authors advise 16 GB of memory on an Apple Silicon Mac, and a graphics card with 24 GB on Linux or Windows. On an ordinary processor the replies are slow.
- **Windows.** Their automatic tests run on Linux and on Mac.
- **Languages.** Parakeet, the part that listens, knows 25 European languages, French among them. For Arabic, choose Whisper for listening and a voice that speaks Arabic.
- **The door.** The server accepts calls from your own machine by default. It asks no caller for a key. Before opening it to a network, put a door with a key in front of it.

## Three ideas about interruption

**Remember what was heard.** You ask for directions. The assistant prepares five steps, and you stop it after the second. An ordinary program keeps the five steps in its memory, then continues as if you knew them. This one cuts the text where the sound stopped. The next answer starts from what you really heard.

**A cough is a small interruption.** With one setting, the assistant stops at once when it hears a noise, but holds its answer ready. If the noise contained no word, it goes back a little, to a silence between two words, and continues. The authors describe the difficulty honestly: if two words are required, a cough written as "Oh" is ignored, and so is a person who says "Stop!".

**Measure each wait.** The assistant writes, for every answer, how long each part took: deciding that you had finished, writing the words, preparing the answer, starting the sound. The total runs from the end of your sentence to the first sound. This is the wait that a person feels.

## Radar's small measure

To cut the text at the right place, a program must know which word was being said. One simple way is a proportion: at half of the sound, take half of the letters. Radar tested it with Softanza's voices on Windows, on one message of 27 words in English and one of 25 words in French. The message was rendered word by word to find where each word ends, then the guess was compared with the truth at 199 moments.

| | exact word | within one word | largest error |
|---|---|---|---|
| English | about 44% | about 86% | 3 words |
| French | about 21% | about 68% | 3 words |

The pauses are the likely reason: the voice rests about a second between two sentences, and the proportion counts letters during that silence. The measure is small, and the silence at the end of each sound was estimated at 0.75 seconds. The lesson is firm enough: the place of a word should come from the voice itself, which knows it when it speaks.

## Why it matters to Softanza

Softanza already has the pieces around this idea. Its voices give a sound that a program can hold, its player says at which second it is, and it can stop in the middle. Its instruction listener accepts a closed list of phrases, and tells an instruction from ordinary talk.

What Softanza can learn now is to join them. If the voice gives the place of each word with the sound, the program can say in one line which words the person heard.

The closed list also gives a good answer to the cough. A declared word such as "stop" always counts, even alone. Any other short noise lets the message continue.

## What it prepares for later

A guide that speaks while a person works with their hands will be interrupted often. For safety, it matters to know whether the person heard "switch off the power" before they started. The guide can then repeat the one step that was cut, and nothing else.

## What we do

We propose to the sound desk that the engine gives the place of each word with the spoken sound. We keep the rest as an idea for the day when a Softanza assistant holds a spoken conversation.

## Sources

- [speech-to-speech, the repository](https://github.com/huggingface/speech-to-speech), Hugging Face, Apache 2.0.
- [Realtime engine: interrupted replies and false interruptions](https://github.com/huggingface/speech-to-speech/blob/main/src/speech_to_speech/api/openai_realtime/README.md), Hugging Face.
- [Response latency logs](https://github.com/huggingface/speech-to-speech/blob/main/docs/response-latency.md), Hugging Face.
- [Echo cancellation](https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md), Hugging Face.
