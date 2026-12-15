# FormalGen: agents turn mechanisms read in papers into typed laws that Lean checks before they are combined

```json
{
  "id": "2026-12-15-formalgen-verified-mechanisms",
  "date": "2026-12-15",
  "title": "FormalGen: agents turn mechanisms read in papers into typed laws that Lean checks before they are combined",
  "kind": "paper",
  "summary": "Lee Marom and Markus Buehler of MIT describe FormalGen (arXiv 2611.41809, 2026-11-30; code under Apache 2.0). Agents read 2,225 papers on materials, record each physical mechanism as laws between typed interfaces, each interface a set of quantities with their units and allowed values, and accept a combination of laws only when Lean proves that every allowed input gives an allowed output and that the units agree. From 32 mechanisms, 59,653 chains of two to four mechanisms are proved by reusing the proofs already made. A link proposed because two quantities share a name passes these checks in 3.0% of cases (1,013 of 33,631 pairs); ranking by the typed interfaces finds 100 of the 220 valid links within 455 candidates, against 15,166 for ranking by name links alone, 97% fewer. A design combining a sunflower and a bamboo mechanism was predicted 2.46 times as stiff, and a finite-element simulation gave 2.45. The authors bound it: Lean checks the model against its stated assumptions, not the physics against reality, and the design is tested by simulation, with a physical part as the authors' next step.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": [
    "maintainer",
    "developer"
  ],
  "notice": {
    "maintainer": "A link drawn between two facts because their names match is wrong far more often than right: 3.0% passed in FormalGen. Softanza's graphs and knowledge base can type each link's two ends by units and allowed values, and check the pair before the link is accepted.",
    "developer": "FormalGen's method is a list of checks a prover runs on a combination of formulas: units agree, every allowed input gives an allowed output, no division by zero, two paths declared equal give the same result. Softanza's mathematics module and its vendored Z3 can run the same checks."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "data",
    "code",
    "agents"
  ],
  "concerns": [
    "correctness",
    "trust"
  ],
  "actions": [
    {
      "area": "stzlib.math",
      "do": "weigh a check of a composed formula as FormalGen runs it: units agree at each joint, every allowed input of a step gives an allowed input of the next, no denominator reaches zero, and two routes declared equal give the same value; the vendored Z3 proves the linear part, as FormalGen's own screen does, and a counterexample is returned when the check fails",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    },
    {
      "area": "aicha",
      "do": "measure, in the knowledge base, how many links proposed because two items share a name survive a check of what each end is (its unit, its kind, its allowed values): FormalGen kept 3.0% of such links, and found 100 valid ones in 455 candidates ranked by typed ends against 15,166 ranked by name links",
      "state": "routed",
      "dates": {
        "proposed": "2026-12-15",
        "routed": "2026-12-15"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "FormalGen: Agentic formalization and verification of physical mechanisms for compositional design",
      "url": "https://arxiv.org/abs/2611.41809",
      "by": "Marom, Buehler",
      "read": "2026-12-15"
    },
    {
      "title": "FormalGen (code)",
      "url": "https://github.com/lamm-mit/FormalGen",
      "by": "MIT LAMM",
      "read": "2026-12-15"
    },
    {
      "title": "FormalGen (post)",
      "url": "https://www.linkedin.com/posts/markus-j-buehler-2245682_an-exciting-breakthrough-at-mit-ai-moves-ugcPost-7538560710113652737-ed40",
      "by": "Buehler",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-03-15",
  "tags": [
    "formal-verification",
    "lean",
    "composition",
    "knowledge-graph",
    "agents"
  ]
}
```

## What happened

Lee Marom and Markus Buehler, of the Massachusetts Institute of Technology, published **FormalGen** on arXiv on
2026-11-30, the paper under CC BY-NC-ND 4.0 and the code under Apache 2.0. A post by Buehler and a video brought it to
wider notice on 2026-12-15.

FormalGen is a loop of agents with four stages:

- **Corpus**: an agent picks papers from 2,225 (1,362 on materials inspired by living things, 863 on materials that
  respond to a stimulus).
- **Compose**: an agent writes each physical mechanism as **laws** between **interfaces**. An interface is a set of
  quantities, each with its unit and its allowed values. A combination of laws is accepted only when a source review
  and a proof in **Lean**, a language whose compiler checks mathematical proofs, both pass.
- **Discover**: the agents add, replace or cross laws between mechanisms, and each new combination is checked the same
  way.
- **Test**: a finite-element simulation, which divides a part into small cells and computes how it deforms, checks
  the predictions.

Lean checks that the units agree, that every allowed input of a law gives an allowed output, that no denominator
reaches zero, and that two routes declared equal give the same value. One model, which the paper names, does the
reading, writing, review and repair of failed proofs.

| measured by the authors | result |
|---|---|
| links proposed because two quantities share a name | 1,013 of 33,631 pairs pass the checks, 3.0% |
| candidates examined to find 100 of the 220 valid links | 455 ranked by typed interfaces; 3,148 by matching fields; 15,166 by name links alone (97% fewer) |
| 30 faulty variants planted in 4 mechanisms | a connection check caught 0; unit checks 5; checks of laws and allowed values 28 |
| chains proved from 32 mechanisms by reusing proofs | 59,653 (4,766 of two, 14,872 of three, 40,015 of four); 27 times more two-mechanism chains than from 8 |
| stiffness of the sunflower and bamboo design, fibres turned from 53 to 0 degrees | 2.46 times predicted, 2.45 simulated (2.447) |

The authors bound their result. Lean checks the model against its stated assumptions; whether those assumptions hold
in nature rests on the source review. The joint screen is linear, and nonlinear conditions are checked later. In a
strip test the fibres stopped at 16 to 18 degrees and the material passed its strength limit; at those angles the wall
was 2.12 to 2.18 times as stiff. A physical part must still show that light can turn the fibres that far.

The post adds figures the paper does not carry: theorem counts of 112 and 123, a competing system with 400,000 links,
and a projection to 100 million and billions of chains. Radar takes the paper's figures.

## Why it matters to Softanza

FormalGen measures what a link is worth when two things are joined by their names: 3 links in 100 survive a check of
what each end is. Softanza joins things by name in many places, in its graphs, in Aïcha's knowledge base and in the
links its agents propose. The same check fits: type each end by its unit, its kind and its allowed values, and prove
the pair before the link is kept. Softanza's mathematics module and the Z3 solver vendored in its engine already prove
statements of this kind, and FormalGen's own first screen is a Z3 screen.

## What we do

- Send to Softanza's mathematics module: weigh a check of a composed formula, by units, allowed values, denominators
  and equal routes, proved by the vendored Z3 with a counterexample on failure.
- Send to the Aïcha desk: measure how many name-matched links survive a check of their two ends in the knowledge base.
- Look again by 2027-03-15.

## Sources

- Marom, Buehler, [FormalGen](https://arxiv.org/abs/2611.41809), 2026-11-30, and [its code](https://github.com/lamm-mit/FormalGen).
- Buehler, [post](https://www.linkedin.com/posts/markus-j-buehler-2245682_an-exciting-breakthrough-at-mit-ai-moves-ugcPost-7538560710113652737-ed40), 2026-12-15.
