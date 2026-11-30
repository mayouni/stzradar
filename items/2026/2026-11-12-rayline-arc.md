# Rayline's ARC: an open model of 0.8 billion weights picks which model handles each step of an agent; Softanza learns its rule of trying the local model first

```json
{
  "id": "2026-11-12-rayline-arc",
  "date": "2026-11-12",
  "updated": "2026-11-30",
  "title": "Rayline's ARC: an open model of 0.8 billion weights picks which model handles each step of an agent; Softanza learns its rule of trying the local model first",
  "kind": "release",
  "summary": "On November 11, 2026 Rayline Labs announced ARC 1.0, a routing model, a model that chooses which other model handles a request. Its weights are open (Apache 2.0) and it is built on Qwen3.5-0.8B. An agent is a program in which a model works through a task in steps. For each step ARC predicts, for each candidate model, the chance of success and the number of tokens (pieces of words) the step will be billed for. A policy, a rule of choice, then weighs that success against the prices the application supplies. A question head, an added output of the model, answers yes/no, choice and score questions that the application's programmers write, each with a probability. On six benchmarks (standard test sets) Rayline reports that ARC, choosing between Opus 5.5 and a DeepSeek model run on the user's own hardware, keeps 97.5% of Opus 5.5's quality at 92.9% lower cost.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer"],
  "notice": {
    "developer": "A small model can decide which model answers each step. ARC predicts success and cost for each candidate, and its prefer-local policy keeps a step on your own machine whenever the local model is predicted to succeed.",
    "maintainer": "Softanza's model court, its bench that tests models side by side on the same questions, picks one local model per task from evidence. ARC shows a choice made for each call on top of that. Softanza measures sending a question from a 1B model to a larger local model only when the small model gives low probability to its own chosen answer."
  },
  "areas": ["softanza", "aicha"],
  "domains": ["models", "agents"],
  "concerns": ["cost", "speed", "correctness", "sovereignty"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "measure local escalation (sending a question on to a stronger local model) on the support-desk golden sets, the question sets with known answers: Granite-4.0-1b answers by StzOptionProbabilities, which gives the probability of each allowed answer, and a question whose top probability falls below a threshold goes to the support-quality pack, a larger set of local models; first check on the same sets that the top probability is calibrated (that it matches how often the answer is right), then record accuracy and seconds per question against each model alone, across thresholds", "state": "done", "dates": { "proposed": "2026-11-12", "routed": "2026-11-12", "done": "2026-11-12" } }
  ],
  "status": "done",
  "confidence": "claimed",
  "sources": [
    { "title": "rayline-ai/ARC-1.0 (model card)", "url": "https://huggingface.co/rayline-ai/ARC-1.0", "by": "Rayline", "read": "2026-11-12" },
    { "title": "ARC: Learned Model Routing for Long-Horizon Agentic Workflows", "url": "https://rayline.ai/research/report", "by": "Rayline Team", "read": "2026-11-12" },
    { "title": "Rayline", "url": "https://rayline.ai/", "by": "Rayline", "read": "2026-11-12" }
  ],
  "review_by": "2027-02-12",
  "tags": ["rayline", "arc", "model-routing", "decision-models", "slm", "local-first"]
}
```

## What happened

Rayline Labs announced ARC 1.0, the Adaptive Routing Controller, on November 11, 2026. It published the model's
weights, the numbers learned in training, on Hugging Face under Apache 2.0, with a technical report. ARC is a decision
model: its output is a choice or an estimate, not text. It is built on Qwen3.5-0.8B, a model of 0.8 billion weights.
A model like this is a stack of layers. One backbone, the shared model, carries several specialised heads, small added parts that each predict one thing. They read its lower twelve
layers. A general question head also uses the upper twelve, which were fine-tuned, trained further for this purpose.

An agent works through a task in steps, keeping a conversation with the model. The specialised heads read that
conversation so far and predict, for the next step: whether a candidate model will succeed; how many tokens the step
will be billed for (fresh input, cache reads, cache writes, output); how much reasoning it needs; whether the input
holds personal data; and what kind of request it is. A token is a piece of a word, the unit models read and are billed
by. The question head answers yes/no, choice and score questions that a programmer writes, each with a probability.

A policy, a rule of choice, turns those predictions into a choice. Prices, available models and devices, and the state
of the cache come from the application at run time. So the same weights serve public prices, negotiated rates or the
company's own hardware. Rayline ships two presets that weigh success against expected cost: Sage values success
highly, Swift values cost. It also ships a prefer-local policy. That policy keeps a step on the local model whenever
its predicted success clears a threshold (0.85 in the report), and sends it to a cloud model otherwise. Rayline also
offers services: generation run on its own servers; a routes API (a service that programs call) that returns only
the choice; a decisions API for structured answers; and Raydock, an open-source gateway that passes requests between a
device and the cloud.

The report tests ARC on six benchmarks, standard sets of tasks with known answers, among them DeepSWE, Terminal-Bench
2.1 and GPQA Diamond. ARC Sage matches or beats Opus 5.5 on five of them at 7% to 58% of its cost. Prefer-local, with
DeepSeek V4.1 Flash run on NVIDIA DGX Spark systems, keeps 97.5% of Opus 5.5's quality at 92.9% lower cost. The same
card also reports a chance-corrected Decision Index, a score that discounts answers a model could get right by guessing;
on it, a general decision model scores higher than ARC's question head. All figures are Rayline's own.

## Why it matters to Softanza

Softanza runs its models on the user's machine. Its model court, a bench that tests models side by side on the same
questions, decides which local model serves each task. It decides from paired evidence on golden sets, question sets
whose right answers are known. A new model is compared with the current one, which may be a larger pack of models or a
hand-written floor, the result a simple program reaches without any model. That choice is made once per task. ARC adds
a choice made for each call, from a prediction of success and cost. The application supplies the prices and devices at
run time, as Softanza's placement reports, which say which models suit a machine, already take an operating system, a
memory size and packs.

Its prefer-local policy is the part Softanza can use. Softanza reads a small model's answer through the probability
the model gives each allowed answer, and that probability is itself a prediction of success. A model of one billion
weights (1B) that puts 0.95 on one answer is likely right; one that spreads its weight across three answers is likely to
need help. Sending only those questions on to a larger local model would give most of the larger model's accuracy at
close to the small model's speed, with every step staying on the machine. The first thing to measure is whether the
small model's probabilities are calibrated, that is, whether a probability of 0.9 means right about nine times in ten.
The golden sets already hold the answers to measure it against.

ARC also matches two directions Softanza already follows. One pass of a model answers several typed questions at
once, as in LFM3's d1 models. And prices count cache reads apart from fresh input: text the model has already read
and saved costs less, which is what a saved prompt cache earns.

## What we do

- Send to the intelligence part of Softanza's library a measured local escalation from Granite-4.0-1b to the
  support-quality pack, started by the small model's own answer probability, after a calibration check on the golden
  sets.
- Look again by 2027-02-12.

## Sources

- Rayline, [rayline-ai/ARC-1.0](https://huggingface.co/rayline-ai/ARC-1.0), read 2026-11-12.
- Rayline Team, [ARC: Learned Model Routing for Long-Horizon Agentic Workflows](https://rayline.ai/research/report),
  read 2026-11-12. Benchmark figures are Rayline's own.
- Rayline, [rayline.ai](https://rayline.ai/), read 2026-11-12.

## Corrections

- 2026-11-13: the proposal is measured. On 204 support-desk questions Granite-4.0-1b answers 167 right and Bolt E4B
  195. Sending Granite's answers below 85% confidence to Bolt gives 182 right in 77% of Bolt's time. Granite is
  over-sure: above 99% confidence it is right 92.4% of the time, so a threshold recovers about half of the difference.
  Bolt costs 1.8 times Granite per question on this machine, which sets the limit of what sending questions
  from one local model to another can save.
