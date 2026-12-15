# DeepSeek V4.1 Flash: an open model of 552 billion parameters, MIT, with a revision served from December 14

```json
{
  "id": "2026-12-15-deepseek-v41-flash",
  "date": "2026-12-15",
  "title": "DeepSeek V4.1 Flash: an open model of 552 billion parameters, MIT, with a revision served from December 14",
  "kind": "release",
  "summary": "DeepSeek V4.1 Flash, released on 2026-09-10 and served in a revision of 2026-12-14, is a mixture-of-experts model of 552 billion parameters, of which 8 to 16 billion work on each token, with a context of one million tokens, weights under MIT. By DeepSeek's own tables it scores 90.6 on Terminal-Bench 2.1 and 74.2 on DeepSWE, level with the large closed models, at $0.30 per million input tokens and $1.20 per million output tokens. A post of 2026-12-14 praises it for radiology; DeepSeek's pages make no medical claim. At 2 bits a token, the weights alone are about 138 GB, so no build fits a 32 GB laptop.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "An open model level with the closed leaders on coding tasks, at a low price through an interface, and far too large for the machines Softanza runs models on. A medical use needs its own evidence; the post gives none."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models"
  ],
  "concerns": [
    "cost",
    "sovereignty"
  ],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {
      "title": "DeepSeek V4.1 Flash (news)",
      "url": "https://api-docs.deepseek.com/news/news260910",
      "by": "DeepSeek",
      "read": "2026-12-15"
    },
    {
      "title": "DeepSeek-V4.1-Flash (model card)",
      "url": "https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash",
      "by": "DeepSeek",
      "read": "2026-12-15"
    },
    {
      "title": "Models and pricing",
      "url": "https://api-docs.deepseek.com/quick_start/pricing",
      "by": "DeepSeek",
      "read": "2026-12-15"
    },
    {
      "title": "DeepSeek V4.1 Flash and radiology (post)",
      "url": "https://www.linkedin.com/posts/elie-toubiana-93a39213_deepseek-v41-flash-just-dropped-and-im-activity-7538362768672903168-YKou",
      "by": "Toubiana",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "deepseek",
    "open-weights",
    "mixture-of-experts",
    "pricing"
  ]
}
```

## What happened

DeepSeek released **V4.1 Flash** on 2026-09-10 and has served a revision of it, V4.1-Flash-1214, since
2026-12-14. It is a mixture-of-experts model: 552 billion parameters in all, of which 8 billion work on each token
while it reads and 16 billion while it writes. It reads up to one million tokens and understands images. Its weights
are under the MIT licence.

| DeepSeek's own tables | V4.1 Flash | Opus 5.0 | GPT-5.6 Sol |
|---|---|---|---|
| Terminal-Bench 2.1 | 90.6 | 89.1 | 88.8 |
| DeepSWE 1.1 | 74.2 | 74.0 | 73.0 |
| GPQA Diamond | 90.9 | 93.4 | 94.1 |

Through DeepSeek's interface it costs $0.30 per million input tokens and $1.20 per million output tokens, half that
outside peak hours.

A post of 2026-12-14 praises the model for radiology and asks why hospitals do not run such models themselves. DeepSeek's
pages make no medical claim.

## Why it matters to Softanza

An open model under MIT is level with the closed leaders on DeepSeek's coding tables. It is far beyond the machines
Softanza runs models on: at 2 bits a parameter its weights alone are about 138 GB. A medical use, as the post
suggests, needs its own measured evidence.

## What we do

- Watch it; look again by 2027-03-15.

## Sources

- DeepSeek, [V4.1 Flash](https://api-docs.deepseek.com/news/news260910), its
  [model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) and
  [prices](https://api-docs.deepseek.com/quick_start/pricing).
- Toubiana, [post on radiology](https://www.linkedin.com/posts/elie-toubiana-93a39213_deepseek-v41-flash-just-dropped-and-im-activity-7538362768672903168-YKou), 2026-12-14.
