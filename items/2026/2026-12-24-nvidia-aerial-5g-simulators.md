# NVIDIA puts its 5G simulators on PyPI, with a model of a base station that senses drones

```json
{
  "id": "2026-12-24-nvidia-aerial-5g-simulators",
  "date": "2026-12-24",
  "title": "NVIDIA puts its 5G simulators on PyPI, with a model of a base station that senses drones",
  "kind": "release",
  "summary": "On 2026-12-22 NVIDIA published the first full versions of two 5G simulators as Python packages, beside a library of radio channels already there. aerial-lls simulates one radio link, aerial-sls a network of many cells and users, and gpu3gppchan computes how radio waves travel between them, following the models of 3GPP, the body that writes mobile network standards. The source is under Apache 2.0. The channel library also models a base station used as a radar, on selected cases with a drone as the target, and that part runs on an ordinary processor. NVIDIA publishes how its results compare with reference curves, with the gaps named case by case.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer", "developer", "learner"],
  "notice": {
    "maintainer": "Softanza's radar simulation plan has a step for the scene: the target, its echo and the background. NVIDIA's drone-sensing cases follow a public standard and run on a processor, so they can serve as an outside comparison for that step.",
    "developer": "The link simulator runs on a CPU or an NVIDIA GPU: pip install aerial-lls, with Python 3.12 to 3.14. The channel library's GPU functions need an NVIDIA card of the Ampere generation or newer.",
    "learner": "A simulator is believed when its results are compared with results obtained by others. These packages publish the comparison, including the cases still open."
  },
  "areas": ["softanza"],
  "domains": ["devices", "code"],
  "concerns": ["correctness", "sovereignty"],
  "actions": [],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    {"title": "5G simulation in PyTorch is now a pip install away", "url": "https://www.linkedin.com/posts/jmoraispk_5g-simulation-in-pytorch-is-now-a-pip-install-share-7541350577557884928-kX-W/", "by": "João Morais, NVIDIA", "read": "2026-12-24"},
    {"title": "aerial-lls on PyPI", "url": "https://pypi.org/project/aerial-lls/", "by": "NVIDIA", "read": "2026-12-24"},
    {"title": "aerial-sls on PyPI", "url": "https://pypi.org/project/aerial-sls/", "by": "NVIDIA", "read": "2026-12-24"},
    {"title": "gpu3gppchan on PyPI", "url": "https://pypi.org/project/gpu3gppchan/", "by": "NVIDIA", "read": "2026-12-24"},
    {"title": "gpu3GPPChan documentation: capabilities and calibration results", "url": "https://docs.nvidia.com/aerial/gpu3gppchan/capabilities", "by": "NVIDIA", "read": "2026-12-24"},
    {"title": "Simulators, Aerial CUDA-Accelerated RAN", "url": "https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/simulator_architecture.html", "by": "NVIDIA", "read": "2026-12-24"}
  ],
  "review_by": "2027-03-24",
  "tags": ["nvidia", "5g", "simulation", "radar", "sensing", "test-vectors"]
}
```

## What happened

NVIDIA develops **Aerial**, software that runs a 5G mobile network on its graphics cards. It has now published the
simulators used beside it as Python packages, which install with one command.

| package | what it simulates |
|---|---|
| aerial-lls 0.1.0 | one radio link: how a signal is sent, disturbed and read again |
| aerial-sls 0.1.0 | a network of many cells and users: interference, and who is served when |
| gpu3gppchan 0.1.7 | the **channel**, the path of the radio waves between antennas, with buildings and movement |

The two simulators appeared in version 0.1.0 on 2026-12-22; this version of the channel library dates from November.
The source is under Apache 2.0, and the channel package also carries NVIDIA's CUDA components under their own licence.
The link simulator runs on a processor or an NVIDIA card. The channel library needs an NVIDIA card for its link
functions, and can use a processor for its network functions.

Two parts are worth a closer look:

- **A base station used as a radar.** Recent mobile standards describe how one antenna can both carry calls and sense
  objects from their echoes. The channel library covers selected cases of this, with a drone as the target and its
  surroundings as the background, on a processor.
- **A reference that tests the product.** The link simulator writes files holding a case, its inputs and the expected
  outputs. NVIDIA's production software reads the same files, and its answers are compared with the reference.

The documentation compares its channels with reference curves gathered from several contributors, and names each case
that is skipped or still open, with the reason.

## Why it matters to Softanza

Softanza has a plan in eight steps for radar simulation, and its first step, the transmitted pulse and its
compression, is approved to start. A later step builds the scene: the target, its echo, the noise and the background.
A drone seen by one antenna, defined by a public standard, is a case both programs can compute, so NVIDIA's results
can serve as an outside check of Softanza's own model.

The test files are a second useful idea. Softanza is moving parts of its engine from one language to another and
compares both versions on the same inputs. A case stored with its inputs and expected outputs lets a third program,
written later or by someone else, take the same test.

Softanza's own GPU plane runs on cards of any maker, so these packages are a source of comparison and stay outside
its dependencies.

## What we do

- Tell Compass, which holds the radar simulation plan, that the drone-sensing cases exist as an outside comparison.
- Look again by 2027-03-24.

## Sources

- João Morais, NVIDIA, [announcement](https://www.linkedin.com/posts/jmoraispk_5g-simulation-in-pytorch-is-now-a-pip-install-share-7541350577557884928-kX-W/),
  2026-12-23.
- PyPI pages of [aerial-lls](https://pypi.org/project/aerial-lls/), [aerial-sls](https://pypi.org/project/aerial-sls/)
  and [gpu3gppchan](https://pypi.org/project/gpu3gppchan/), read 2026-12-24.
- NVIDIA documentation: [capabilities](https://docs.nvidia.com/aerial/gpu3gppchan/capabilities),
  [calibration results](https://docs.nvidia.com/aerial/gpu3gppchan/calibration/results) and
  [simulators](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/simulator_architecture.html). Radar read the
  documentation and ran none of the packages.
- Radar, [cuRF, radar simulation on NVIDIA GPUs](2026-12-02-nvidia-curf-radar-simulation.md).
