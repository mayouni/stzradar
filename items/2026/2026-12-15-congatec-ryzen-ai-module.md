# congatec's rugged computer module with AMD Ryzen AI: up to 16 cores, 128 GB and an NPU, from -40 to +85 degrees

```json
{
  "id": "2026-12-15-congatec-ryzen-ai-module",
  "date": "2026-12-15",
  "title": "congatec's rugged computer module with AMD Ryzen AI: up to 16 cores, 128 GB and an NPU, from -40 to +85 degrees",
  "kind": "release",
  "summary": "congatec announced on 2026-07-23 the conga-HPC/cRX1, a COM-HPC Client Size C computer module (120 by 160 mm) built on AMD's Ryzen AI Embedded X100 series: up to 16 Zen 5 cores, a Radeon graphics processor of up to 59 TOPS at INT8, an XDNA 2 NPU of up to 50 TOPS, and up to 128 GB of soldered LPDDR5X memory. The \"i\" models run from -40 to +85 degrees Celsius. It was developed to IEC 62443-4-1, carries a TPM 2.0, runs Windows and Linux with AMD's ROCm stack, and targets robots, autonomous farm and logistics vehicles, medical devices and factories.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": [
    "maintainer"
  ],
  "notice": {
    "maintainer": "A rugged board with 128 GB of memory shared by processor, graphics and NPU holds models of the size Softanza runs locally, at temperatures an office laptop never sees. The Principal named it on 2026-12-15 as an option for Maqeen, Softanza's appliance: it fits Maqeen's rugged tier, on a carrier board of Maqeen's own design."
  },
  "areas": [
    "softanza"
  ],
  "domains": [
    "devices"
  ],
  "concerns": [
    "sovereignty"
  ],
  "actions": [
    {"area": "maqeen", "do": "consider the conga-HPC/cRX1 for Maqeen's rugged tier (R), on a carrier board of Maqeen's design: confirm that its Ryzen AI X100 is the embedded form of the chip the middle tier (M) favours, so one software image serves both tiers; ask congatec for the price, the date it ships and a carrier board for evaluation; check mainline Linux and the TPM with Harobanda's signed boot; and measure its tokens per second on the models Maqeen allows", "state": "routed", "dates": {"proposed": "2026-12-15", "routed": "2026-12-15"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "High-performance module for physical AI applications at the rugged edge",
      "url": "https://www.congatec.com/en/congatec/press-releases/article/high-performance-module-for-physical-ai-applications-at-the-rugged-edge/",
      "by": "congatec",
      "read": "2026-12-15"
    }
  ],
  "review_by": "2027-06-15",
  "tags": [
    "edge",
    "hardware",
    "amd",
    "npu",
    "rugged"
  ]
}
```

## What happened

congatec, a German maker of computer modules, announced on 2026-07-23 the **conga-HPC/cRX1**, a computer module in the
COM-HPC Client Size C format (120 by 160 mm): the processor, memory and storage on one board that plugs into a carrier
board made for each machine.

- **Processor**: AMD Ryzen AI Embedded X100, 8 to 16 Zen 5 cores.
- **Graphics**: Radeon, up to 59 TOPS (trillions of operations a second) at 8-bit integers.
- **NPU**, a processor built for neural networks: XDNA 2, up to 50 TOPS.
- **Memory**: up to 128 GB of LPDDR5X, soldered, shared by all three; up to 512 GB of storage on the board.
- **Temperature**: -40 to +85 degrees Celsius on the "i" models.
- **Security**: developed to IEC 62443-4-1, the standard for building secure industrial products, with a TPM 2.0 chip.
- **Software**: Windows and Linux, AMD's ROCm stack for computing on the graphics processor, and congatec's hypervisor.
- **Uses named**: robots, autonomous vehicles for farms, logistics and forests, medical devices, factories.

## Why it matters to Softanza

Maqeen is Softanza's appliance: a box an organisation installs in its own building, running the Softanza stack with no
internet. Its plan has three tiers. The middle one (M) favours an AMD Ryzen AI Max box with 128 GB; the rugged one (R),
for factories and the field, a sealed box on a carrier board of Maqeen's own design around a bought x86 module. The
Principal named this module on 2026-12-15 as an option for Maqeen. It fits R as the plan describes it: an x86 module
with a TPM, so the same mainline Linux and signed boot as the other tiers, and memory and graphics of the size M
favours, rated from -40 to +85 degrees.

## What we do

- Send to Maqeen: consider it for the rugged tier; confirm the chip against tier M's, ask congatec for price, date
  and an evaluation carrier board, check Linux and signed boot, and measure tokens per second on Maqeen's models.
- Look again by 2027-06-15.

## Sources

- congatec, [High-performance module for physical AI applications at the rugged edge](https://www.congatec.com/en/congatec/press-releases/article/high-performance-module-for-physical-ai-applications-at-the-rugged-edge/),
  2026-07-23.
