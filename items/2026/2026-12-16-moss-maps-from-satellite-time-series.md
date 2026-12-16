# MOSS: maps at 0.2 to 1 metre drawn from 10-metre satellite images taken many times

```json
{
  "id": "2026-12-16-moss-maps-from-satellite-time-series",
  "date": "2026-12-16",
  "title": "MOSS: maps at 0.2 to 1 metre drawn from 10-metre satellite images taken many times",
  "kind": "paper",
  "summary": "Gatien Chenu, Yohann Perron, Ibrahim Fayad, Philippe Ciais and Loic Landrieu (CNRS, ENPC, Université Gustave Eiffel, LSCE/IPSL) published MOSS on 2026-12-15 (arXiv 2612.24898, CC BY 4.0). It reads a series of Sentinel-2 images, free images of the whole Earth at 10 metres per pixel, and draws maps of buildings, roads, fields and land cover at 0.2 to 1 metre: up to 50 times finer than any single input image. Repeated views of the same place carry detail no single view holds: with one date instead of the series, building F1 falls from 80.3 to 59.5. MOSS-Lite predicts the map directly; MOSS-Flow draws sharp maps by refining random labels step by step. On Vermont land cover the 10-metre series scores 63.6 F1 against 58.5 for a model on 0.6-metre aerial photographs; on roads and buildings the aerial model stays ahead (86.6 against 82.6, 81.9 against 82.5). Code, datasets and 14 checkpoints (about 373 MB) are public.",
  "stance": "watch",
  "relevance": "low",
  "level": "advice",
  "audiences": [
    "learner",
    "developer"
  ],
  "notice": {
    "learner": "Many coarse observations of one thing can hold detail that no single observation holds. MOSS draws 1-metre maps from 10-metre images by reading the same place across a season.",
    "developer": "MOSS shows a free satellite series reaching, on some tasks, the accuracy of paid aerial photographs. Softanza measures it when one of its projects maps land from orbit."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "models",
    "data"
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
      "title": "MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series",
      "url": "https://arxiv.org/abs/2612.24898",
      "by": "Chenu, Perron, Fayad, Ciais, Landrieu",
      "read": "2026-12-16"
    },
    {
      "title": "MOSS (code)",
      "url": "https://github.com/gatienc/MOSS",
      "by": "Chenu",
      "read": "2026-12-16"
    },
    {
      "title": "MOSS (checkpoints)",
      "url": "https://huggingface.co/gatienc/MOSS",
      "by": "Chenu",
      "read": "2026-12-16"
    },
    {
      "title": "You don't need high-resolution images to predict high-resolution maps (post)",
      "url": "https://www.linkedin.com/posts/loic-landrieu-235b8533_you-dont-need-high-resolution-images-ugcPost-7538907138111242240-5vax",
      "by": "Landrieu",
      "read": "2026-12-16"
    }
  ],
  "review_by": "2027-06-16",
  "tags": [
    "remote-sensing",
    "sentinel-2",
    "segmentation",
    "flow-matching",
    "time-series"
  ]
}
```

## What happened

Gatien Chenu, Yohann Perron, Ibrahim Fayad, Philippe Ciais and Loic Landrieu, of French public research laboratories
(LIGM, CNRS, ENPC, Université Gustave Eiffel, and LSCE/IPSL), published **MOSS** on arXiv on 2026-12-15, under
CC BY 4.0. Landrieu presented it the same day.

**Sentinel-2** is a European satellite mission whose images are free; each pixel covers 10 metres, too coarse to show
a building, a narrow road or a field's edge. MOSS reads a **series** of these images of one place over a season and
draws a map at 0.2 to 1 metre, up to 50 times finer. Two models share the same reader:

- **MOSS-Lite** predicts the map directly, with no sharper image made first;
- **MOSS-Flow** starts from random labels and refines them step by step (flow matching), which gives sharp maps where
  the answer is uncertain, instead of blurred ones.

| measured by the authors (F1, higher is better) | Chesapeake | Vermont | roads | buildings |
|---|---|---|---|---|
| MOSS-Lite, 10 m series | 52.5 | 63.6 | 81.8 | 80.3 |
| MOSS-Flow, 10 m series | 51.9 | 63.9 | 82.6 | 82.5 |
| aerial photographs at 0.6 m | 52.5 | 58.5 | 86.6 | 81.9 |
| one 10 m model without the series method (U-TAE) | 41.8 | 49.6 | 71.7 | 58.6 |

The time is the cause: with one date instead of the series, building F1 falls from 80.3 to 59.5, and crop parcels
from 66.3 to 14.9 mIoU. On field parcels at 1 metre MOSS-Lite reaches 66.3 mIoU, above every other method compared.
At 0.2 metre, a model on aerial photographs keeps a clear lead (64.1 against 45.9).

The authors bound their result: the fine labels they train on are few and imperfect, and a generative model learns
the habits of the people who drew them, so a realistic map is not always an accurate one. The checkpoints' card states
MIT; the code repository states that its licence follows.

## Why it matters to Softanza

The lesson reaches past satellites: many coarse observations of one thing can hold detail that no single observation
holds. Radar keeps MOSS on watch for Softanza's projects that may map land: free images at 10 metres reaching, on
some tasks, the accuracy of paid aerial photographs matters in agriculture and planning, where aerial photographs are
costly.

## What we do

- Keep it on watch; measure it when a Softanza project maps land, after the code repository's licence is published.
- Look again by 2027-06-16.

## Sources

- Chenu, Perron, Fayad, Ciais, Landrieu, [MOSS](https://arxiv.org/abs/2612.24898), 2026-12-15; [code](https://github.com/gatienc/MOSS); [checkpoints](https://huggingface.co/gatienc/MOSS).
- Landrieu, [post](https://www.linkedin.com/posts/loic-landrieu-235b8533_you-dont-need-high-resolution-images-ugcPost-7538907138111242240-5vax), 2026-12-15.
