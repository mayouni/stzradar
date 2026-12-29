# The Model Hardware Standard reaches Arm: one interface for agents to operate devices, each with its own safety limits

```json
{
  "id": "2026-12-20-model-hardware-standard-arm",
  "date": "2026-12-20",
  "updated": "2026-12-29",
  "title": "The Model Hardware Standard reaches Arm: one interface for agents to operate devices, each with its own safety limits",
  "kind": "release",
  "summary": "On 2026-12-16 Anthropic announced that Arm is joining it and HHMI's Janelia Research Campus in developing the Model Hardware Standard, a specification in research preview that lets AI agents operate physical devices through one interface, with safety limits set for each device. Arm helped build its networking features. Infineon is making its chips compatible and NXP is exploring it; Universal Robots has used it so agents can program its arms within each robot's own limits; AWS is adding it to its open-source Strands Agents toolkit and Oracle is exploring it. The three partners are preparing to publish the standard as open source; the post names no licence, no date and no specification repository, and does not describe how an agent is authorised.",
  "stance": "watch",
  "relevance": "medium",
  "level": "info",
  "audiences": ["maintainer"],
  "notice": {
    "maintainer": "When the specification is published, Harobanda and Maqeen read how it declares a device's limits and authorises an agent, and compare it with how Harobanda declares a machine's devices."
  },
  "areas": ["harobanda"],
  "domains": ["devices", "agents"],
  "concerns": ["trust", "sovereignty"],
  "actions": [
    { "area": "harobanda", "do": "when the Model Hardware Standard's specification is published, read how it declares a device, its safety limits and an agent's authorisation, compare it with how Harobanda declares a machine's devices and their permissions, and say whether Maqeen should speak it", "state": "routed", "dates": { "proposed": "2026-12-20", "routed": "2026-12-29" } }
  ],
  "status": "analysed",
  "confidence": "read",
  "sources": [
    { "title": "Advancing the Model Hardware Standard with Arm", "url": "https://www.anthropic.com/news/model-hardware-standard-arm", "by": "Anthropic", "read": "2026-12-20" }
  ],
  "review_by": "2027-03-20",
  "tags": ["anthropic", "arm", "model-hardware-standard", "devices", "robots", "agents"]
}
```

## What happened

On December 16, 2026, Anthropic announced that Arm is working with it and with HHMI's Janelia Research Campus, a
research institute, on the Model Hardware Standard. The standard is a specification, in research preview, that lets AI
agents operate physical devices through one interface, from a temperature sensor's chip to a robot arm, with safety
limits set for each device. Authorised agents can find and operate devices across a network; Arm helped build those
networking features.

The post names who is taking it up:

- **chips**: Infineon is making its chips compatible; NXP is exploring it;
- **robots**: Universal Robots has used it so that agents can program its arms, each within its own safety limits;
- **cloud**: AWS is adding it to Strands Agents, its open-source agent toolkit; Oracle is exploring it.

Anthropic, Arm and Janelia are preparing to publish the standard as open source. The post gives no licence, no date and
no repository, and it does not say how an agent is authorised or how a device's limits are enforced.

## Why it matters to Softanza

Harobanda is Softanza's declared machine: it states what a machine holds and what each program may touch. Maqeen is
Softanza's appliance. A common way for agents to reach devices, with limits declared per device, lands on both. Until
the specification is public there is nothing to compare, so the entry watches.

## What we do

- Watch for the published specification, then propose the comparison above to Harobanda.
- Look again by 2027-03-20.

## Sources

- Anthropic, [Advancing the Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm),
  2026-12-16, read 2026-12-20.
