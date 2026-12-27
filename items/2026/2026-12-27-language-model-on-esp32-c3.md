# A language model inside a chip with 400 KB of memory, and the table beside it

```json
{
  "id": "2026-12-27-language-model-on-esp32-c3",
  "date": "2026-12-27",
  "title": "A language model inside a chip with 400 KB of memory, and the table beside it",
  "kind": "practice",
  "summary": "Sergiu-Dan Stan, of the Technical University of Cluj-Napoca, ran a language model of 2.8 million parameters on an ESP32-C3, a small chip with 400 KB of memory, with the network off. It wrote a children's story at 1.84 tokens a second, and its 32 test tokens matched a computer's. The project then became a tutor of mechatronics in English and Romanian, with 64 topics and a smaller model. Each answer is compared with an approved text before it is shown. The engineering is careful and openly reported. The approved texts are themselves on the chip, so a table would give the same 128 answers.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": ["learner", "developer", "maintainer"],
  "notice": {
    "learner": "A language model can run on a very small chip. Ask next what it adds there: this tutor's answers are 128 sentences known in advance.",
    "developer": "Two habits to copy: compare the chip's output with a computer's, token by token, and show a generated answer only when it agrees with an approved one.",
    "maintainer": "When the good answers can be listed, a table gives them at once and exactly. A model earns its place where the answers cannot be listed."
  },
  "areas": ["harobanda-edge", "zindara"],
  "domains": ["devices", "models", "learning"],
  "concerns": ["correctness", "sovereignty", "cost"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "llama2mcu-esp32c3: Mechatronics on ESP32-C3", "url": "https://github.com/sergiudanstan/llama2mcu-esp32c3", "by": "Sergiu-Dan Stan", "read": "2026-12-27"},
    {"title": "llama2mcu, a compiler for small language models on a microcontroller", "url": "https://github.com/OmarAzizi/llama2mcu", "by": "Omar Azizi", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["esp32", "microcontroller", "risc-v", "language-model", "tutor", "offline"]
}
```

## What happened

A **microcontroller** is a complete small computer in one chip, the kind found in a toy or a thermostat. The ESP32-C3 used
here has one RISC-V processor at 160 MHz, 400 KB of working memory and 4 MB of storage. Sergiu-Dan Stan made two programs
for it on 26 December 2026.

| | first version | present version |
|---|---|---|
| what it does | continues a children's story | answers questions on 64 topics of mechatronics |
| the model | 2.8 million parameters, 4 bits each | 380,832 parameters, 8 bits each, in English |
| what was measured on the chip | 1.84 tokens a second; 32 test tokens equal to a computer's | 128 answers of 128 exact; 1.85 seconds for a middle answer |

Both rest on **llama2mcu**, a compiler by Omar Azizi. It turns a model into a program made for one chip. On its first
target, an STM32U585 at the same 160 MHz, the 2.8 million model writes 11.9 tokens a second.

## How the tutor stays correct

1. The program recognises the topic, and whether the question asks for a definition or an example.
2. The model writes the answer word by word.
3. The program compares it with the approved answer. If one word differs, it tries once more with a standard question, then
   declines to answer.

So a wrong sentence never reaches the screen. The page says plainly that this is a tutor with a fixed set of answers.

## What the model adds

Radar read the program. The approved answers are on the chip, as a table of 128 rows that takes about 10 KB. The model takes
about 380 KB. The program chooses the row before the model starts, so showing the row would give the same words, at once.

As a demonstration, the work is worth its effort: it proves that a model runs, exactly, in a very small place. For a product,
the question comes first: can the good answers be listed? If so, a table is enough. If not, a model can help, and this check
by comparison cannot follow it, because there is no approved text to compare with.

## Why it matters to Softanza

**Harobanda Edge** puts a declared program on chips of this size, and its charter leaves models outside the chip. This
example supports the choice: sensors, rules and fixed texts come first. The habit of comparing the chip with a computer, on
the same input, is one that Harobanda Edge has planned for its own calculations.

**Zindara**, for learning, can keep the other lesson. A small device that answers from approved texts, with the network off,
is within reach of a school, and it can say "I do not know".

## What we do

- Keep the example beside Harobanda Edge's charter.
- Look again by 2027-06-27.

## Sources

- Sergiu-Dan Stan, [the project](https://github.com/sergiudanstan/llama2mcu-esp32c3), read 2026-12-27, with its first version
  of 2026-12-26. The sizes of the table and of the model are Radar's calculation from the code.
- Omar Azizi, [llama2mcu](https://github.com/OmarAzizi/llama2mcu).
