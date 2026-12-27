# A model at home, an agent in the cloud: what stays local, and why a story stopped in the middle of a word

```json
{
  "id": "2026-12-27-local-model-behind-a-cloud-agent",
  "date": "2026-12-27",
  "title": "A model at home, an agent in the cloud: what stays local, and why a story stopped in the middle of a word",
  "kind": "practice",
  "summary": "Yasar Kocyigit shows how an agent kept in Microsoft Foundry can use a language model that runs on two machines at home. The article is careful and complete: a small program checks a key and lets only one route pass, and a tunnel joins the two places. It gives two lessons of wide use. The model is local, yet each question and each answer still travel through Microsoft and the tunnel company. And a long answer was cut in the middle of a word by an old limit of 180 tokens, while the server still answered that all was well. A program should always say why an answer ended.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "maintainer", "user"],
  "notice": {
    "user": "A local model does not make a service private by itself. Ask where the question travels, and who can read it on the way.",
    "developer": "Test with a long answer that must finish with a fixed line, such as END-OF-TEST. A short sum passes even when long answers are cut.",
    "maintainer": "An answer can end because it is finished, because its limit was reached, because the memory is full, or because it repeats itself. Give each ending its own name."
  },
  "areas": ["softanza", "agents", "aicha"],
  "domains": ["models", "agents"],
  "concerns": ["sovereignty", "correctness"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "give every generated answer a named ending (finished, limit reached, window full, repeating, no legal word), readable from a chat and from an agent", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "How to use your local LLM from Microsoft Foundry", "url": "https://yasarkocyigit.com/journal/how-to-use-your-local-llm-from-microsoft-foundry", "by": "Yasar Kocyigit", "read": "2026-12-27"},
    {"title": "Connect models to Microsoft Foundry Agent Service", "url": "https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models", "by": "Microsoft", "read": "2026-12-27"},
    {"title": "What Data Can ngrok See?", "url": "https://ngrok.com/docs/gateway/security-dev-productivity/what-data-ngrok-can-see", "by": "ngrok", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["local-models", "agents", "gateway", "privacy", "truncation", "microsoft"]
}
```

## What happened

Microsoft Foundry is a cloud service where a company defines its agents: their instructions, their versions and their tools.
It can now call a model that runs elsewhere. Yasar Kocyigit joined it to DeepSeek V4.1 Flash, running on two small NVIDIA
machines on a home network.

The question takes this path:

1. The person asks the agent, in Microsoft's cloud.
2. Foundry sends the question to a public address, held by a tunnel company, ngrok.
3. The tunnel leads to a small program on a computer at home. It checks a key, accepts one route and one model, and refuses
   everything else.
4. The program passes the question to the model. The answer returns by the same way.

The care in step 3 is a good example to follow. The model server is never placed on the internet, and the key of the tunnel
never reaches it.

## What stays at home

The model's weights and the work of computing stay at home. **The words travel.** The author says it openly and used invented
data. Two official pages confirm it:

- ngrok's page says that, with an ordinary https address, its service decrypts each request on the way. The other form,
  where the encryption ends on your own computer, closes this reading.
- Microsoft's page says that its guardrails, the filters that watch questions and answers, do not cover a connected model.

So this design saves the cost of the model and leaves its choice free. Privacy asks for the agent to be local too.

## Why the story stopped

The first test was a sum of three numbers, and it passed. Then a longer answer stopped in the middle of a word. The author's
own program held an old line that limited each answer to 180 tokens, whatever the person asked for. The server had answered
"200, all is well". Once the limit passed through, a story of 1,143 tokens arrived whole, in 20.8 seconds.

His new test is simple and good: ask for a last line, END-OF-TEST, and look for it.

## Why it matters to Softanza

In Softanza the agent and the model live in the same program, on the user's machine, so a question meets no tunnel and no
second company on its way.

The lesson of the cut story applies fully. Radar asked a small model in Softanza for the same story, with the usual limit of
96 tokens for a chat reply. The text ended with "fascinated by the clock, and he". Softanza names two endings today: the
memory of the conversation is full, or the model repeats itself. The most common one, the limit is reached, deserves its name
too, so that a program can continue the answer or tell the reader.

## What it prepares for later

- **An agent that acts only on complete answers.** An order cut in the middle can be a different order.
- **One local model for several programs**, behind a small door like the one in this article: one key, one route, one model.

## What we do

- Send to the intelligence desk: a named ending for every generated answer.
- Look again by 2027-06-27.

## Sources

- Yasar Kocyigit, [How to use your local LLM from Microsoft Foundry](https://yasarkocyigit.com/journal/how-to-use-your-local-llm-from-microsoft-foundry),
  2026-12-26.
- Microsoft, [Connect models to Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/connected-models).
- ngrok, [What Data Can ngrok See?](https://ngrok.com/docs/gateway/security-dev-productivity/what-data-ngrok-can-see)
- The test in Softanza is Radar's own, 2026-12-27, with Qwen 2.5 Coder, 0.5 billion parameters.
