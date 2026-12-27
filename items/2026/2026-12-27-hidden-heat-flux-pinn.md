# Finding a hidden heat flow: a neural network that obeys physics, and the short calculation beside it

```json
{
  "id": "2026-12-27-hidden-heat-flux-pinn",
  "date": "2026-12-27",
  "title": "Finding a hidden heat flow: a neural network that obeys physics, and the short calculation beside it",
  "kind": "practice",
  "summary": "Mohammed Bouziane Belbekri, a doctoral researcher, shows a physics-informed neural network (PINN) that finds the heat entering a solid from noisy temperatures at its surface. The network is graded on the measurements and on the heat equation together, and the author reports an error of about 3% after 4,000 steps of training. Radar rebuilt the example from the picture and solved it with least squares, a classical method: about 5% of error at 1% of noise and 3% at 0.5%, in about a millisecond. The idea of a network that obeys an equation is sound, and its place is where the short calculation stops.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["learner", "developer", "maintainer"],
  "notice": {
    "learner": "Physics can stand in for measurements. If you know the law, a few noisy values at the surface tell you what happened out of sight.",
    "developer": "Before training a network on an equation, ask whether the unknown enters it in a linear way. If so, least squares gives the answer at once, and it is the figure that the network has to beat.",
    "maintainer": "Softanza's least squares solved this example, with the same answer as NumPy. A named form that chooses the smoothing from the data would open this class of problems to every user."
  },
  "areas": ["softanza"],
  "domains": ["models", "learning"],
  "concerns": ["correctness", "speed"],
  "actions": [
    {"area": "stzlib.math", "do": "weigh a smoothed least-squares form on the matrix, where the amount of smoothing is given or is chosen from the data, for problems that look for a hidden cause", "state": "routed", "dates": {"proposed": "2026-12-27", "routed": "2026-12-27"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "What if a neural network had to obey the laws of physics?", "url": "https://www.linkedin.com/posts/mohammed-bouziane-belbekri-600217214_physicsinformedneuralnetworks-pinn-machinelearning-share-7542614669979611136-KsFV/", "by": "Mohammed Bouziane Belbekri", "read": "2026-12-27"}
  ],
  "review_by": "2027-06-27",
  "tags": ["physics-informed", "pinn", "inverse-problem", "heat", "least-squares", "scientific-ml"]
}
```

## What happened

You touch a wall and it is warm. How much heat entered it, and when? The temperature is easy to measure, and the heat flow
is hidden. Going back from an effect to its cause is called an **inverse problem**. It is delicate, because a small error in
the measurement can become a large error in the cause.

A **physics-informed neural network**, or PINN, is a network trained on two things at once: the measurements, and the law of
physics, here the heat equation. Each time its answer breaks the law, its mark goes down. Mohammed Bouziane Belbekri uses
one network for the temperature and a second one for the hidden flow. The animation shows both peaks of the flow recovered
after 4,000 steps, with an error of about 3%. He applies the method in his doctorate, on temperatures measured by an infrared
camera.

## The same example by a classical method

In this example the temperature follows the heat flow in a **linear** way: twice the heat gives twice the rise. Such a problem
can be written as a table of numbers and solved by **least squares**, a method two centuries old. A small amount of smoothing
holds the noise down, and the data themselves tell how much.

Radar rebuilt the example from the picture: two peaks of heat, 40 measurements, a wall of thickness 1. The computed
temperatures agree with those of the picture. Each line below is the middle result of 20 draws of noise.

| noise in the measurements | error of the heat flow found |
|---|---|
| 0.5% | 3.1% |
| 1% | 4.8% |
| 2% | 8.0% |
| 5% | 15.2% |

One solution takes about a millisecond, the choice of smoothing included. The post leaves the amount of noise unsaid; the
picture suggests about 1%. So the two methods come close to each other here.

## Where each one belongs

- **The classical method** comes first when the law is linear and the shape is simple.
- **A PINN** becomes interesting when the wall's properties change with its temperature, when the shape is complicated, or
  when several unknowns are mixed. Classical methods exist there too, and they are the ones to compare with.

## Why it matters to Softanza

Softanza's matrix solves least squares. Radar gave it one of these cases, at 1% of noise: an error of 4.7%, the same as
NumPy's, in less than a millisecond. The smoothing was added by hand, as extra rows in the table. A named form would make it
one call, useful whenever a program looks for a hidden cause: a leak from a pressure, a source from a noise level.

It is also a good lesson for students. The same problem, two methods, and a figure to compare them.

## What we do

- Send to the mathematics desk: weigh a smoothed form of least squares.
- Look again by 2027-06-27, with the author's results on real measurements.

## Sources

- Mohammed Bouziane Belbekri, [the post and its animation](https://www.linkedin.com/posts/mohammed-bouziane-belbekri-600217214_physicsinformedneuralnetworks-pinn-machinelearning-share-7542614669979611136-KsFV/),
  2026-12-26.
- The table is Radar's own calculation, made 2026-12-27 on a case rebuilt from the picture.
- Radar's entry on [PILNO, a network graded on the equation](2026-12-20-pilno-physics-informed-laplace-neural-operator.md).
