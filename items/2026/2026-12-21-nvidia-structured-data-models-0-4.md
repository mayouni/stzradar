# NVIDIA Structured Data Models 0.4: a table model paired with a small language model, explanations for each prediction, and 8-bit attention

```json
{
  "id": "2026-12-21-nvidia-structured-data-models-0-4",
  "date": "2026-12-21",
  "updated": "2026-12-29",
  "title": "NVIDIA Structured Data Models 0.4: a table model paired with a small language model, explanations for each prediction, and 8-bit attention",
  "kind": "release",
  "summary": "NVIDIA released Structured Data Models (SDM) 0.4.0 on 2026-12-16, its Apache 2.0 Python library of foundation models for tables, related tables and time series, which predict from example rows given with the question, with no training (in-context learning). It adds KumoLabsTLP, which pairs the KumoTabular model with Nemotron 3 Nano 4B so that a classification of up to 8 classes can use descriptions of the table, its columns and its classes, and text columns; sdm.explain, explainers for each prediction (gradients, Shapley values) and for the whole model (permutation, leave-one-column-out, response curves); 8-bit (FP8) attention, which by NVIDIA's figures makes KumoTabular Large up to 1.6 times faster and cuts its peak GPU memory from 37.2 to 19.2 GiB at one million context rows, with a median error change of 0.01 per cent; CPU offloading of the row table for tables larger than GPU memory; and KumoForecast that handles missing observations. The library is the reference path for Kumo Relational, which Softanza's intelligence desk decided on 2026-12-01 to run on a client's related tables when they arrive.",
  "stance": "watch",
  "relevance": "low",
  "level": "info",
  "audiences": ["maintainer", "developer"],
  "notice": {
    "maintainer": "SDM is the reference path for Kumo Relational (RADAR-KUMOREL-01, decided and waiting on a client's tables). Version 0.4 adds Shapley explanations per prediction, which a run on a client's tables can report beside each predicted value.",
    "developer": "A model that predicts from example rows can now say which columns moved each prediction: sdm.explain gives Shapley values per row and permutation importance for the whole table."
  },
  "areas": ["softanza"],
  "domains": ["models", "data"],
  "concerns": ["clarity", "cost"],
  "actions": [
    { "area": "stzlib.intelligence", "do": "when the Kumo Relational run decided under RADAR-KUMOREL-01 takes place, use SDM 0.4 or later and report each prediction with its Shapley explanation (sdm.explain), so a client sees which columns decided it", "state": "routed", "dates": { "proposed": "2026-12-21", "routed": "2026-12-21" } }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "SDM 0.4.0 release notes", "url": "https://github.com/NVIDIA/structured-data-models/releases/tag/v0.4.0", "by": "NVIDIA", "read": "2026-12-21" },
    { "title": "NVIDIA/structured-data-models (README)", "url": "https://github.com/NVIDIA/structured-data-models", "by": "NVIDIA", "read": "2026-12-21" }
  ],
  "review_by": "2027-03-21",
  "tags": ["nvidia", "sdm", "kumo", "tabular", "time-series", "explainability", "fp8"]
}
```

## What happened

On 2026-12-16 NVIDIA released version 0.4.0 of Structured Data Models (SDM), an open-source Python library (Apache
2.0) of foundation models for structured data: single tables (KumoTabular, TabICLv2, TabFM and others), related
tables (KumoRelational) and time series (Chronos-2, KumoForecast, TimesFM 3, KumoAnomaly). These models predict a
value from example rows given with the question, with no training, which is called in-context learning. The release
has 146 commits from 12 contributors.

What 0.4 adds:

- **KumoLabsTLP**, a tabular-language predictor. It pairs KumoTabular with Nemotron 3 Nano 4B, a small language model,
  so that a classification of up to 8 classes can use a description of the table, of its columns and of its classes,
  and text columns, beside the numbers.
- **sdm.explain**, explainers for each prediction (gradients and Shapley values, which share a prediction among the
  columns that produced it) and for the whole model (permutation importance, leaving one column out, and response
  curves).
- **8-bit attention.** With FP8 attention, KumoTabular Large at one million context rows on an RTX PRO 6000 Blackwell
  runs up to 1.6 times faster and peaks at 19.2 GiB of GPU memory instead of 37.2, by NVIDIA's figures. On 21 real
  datasets the median error changes by 0.01 per cent.
- **CPU offloading**, which keeps the table of rows in host memory and streams it through the GPU for tables larger
  than GPU memory, and compiled predictions for repeated calls.
- **KumoForecast** handles missing observations itself.

## Why it matters to Softanza

On 2026-12-01 Radar proposed running Kumo Relational, a model of this library, on related tables; the intelligence
desk decided to run it beside a simple baseline when a client's set of related tables arrives (RADAR-KUMOREL-01). SDM
is that model's reference path. Version 0.4 adds what such a run can show a client: for each predicted value, the
columns that decided it.

## What we do

- Note for the intelligence desk's Kumo Relational run: use SDM 0.4 or later and report each prediction with its
  explanation.
- Look again by 2027-03-21.

## Sources

- NVIDIA, [SDM 0.4.0 release notes](https://github.com/NVIDIA/structured-data-models/releases/tag/v0.4.0), read
  2026-12-21.
- NVIDIA, [NVIDIA/structured-data-models](https://github.com/NVIDIA/structured-data-models), read 2026-12-21.
- First seen in a LinkedIn post by Ramona Bendias, 2026-12-17.
