# NVIDIA cuRF: an open GPU library and simulator for radar signal processing

```json
{
  "id": "2026-12-02-nvidia-curf-radar-simulation",
  "date": "2026-12-02",
  "title": "NVIDIA cuRF: an open GPU library and simulator for radar signal processing",
  "kind": "release",
  "summary": "NVIDIA published cuRF, a CUDA library and simulator for radar signals, under the Apache 2.0 licence. Its core gives GPU operations on data the application owns: pulse compression (turning a long transmitted pulse into a sharp echo), range-Doppler processing (measuring each target's distance and speed), beamforming (steering an antenna array in software), detection, and synthetic aperture radar (SAR) imaging. Its simulator models radar scenes, waveforms and returns, runs scenarios from a command line or inside a C++20 program, and calls the same core operations. The interface is C11 with the DLPack buffer convention, with C++20 wrappers; it builds on Linux with CUDA 13 and an NVIDIA GPU. It sits beside NVIDIA's open wireless tools, Sionna and Aerial.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Radar processing is built from operations Softanza's engine already performs: the fast Fourier transform on the processor and on the GPU, complex numbers, map projections and plots such as the spectrogram. cuRF shows, under an open licence, how each radar step is composed from them. It runs on CUDA and Linux, while Softanza's GPU plane runs on any vendor's card through wgpu, so cuRF is read as a reference for the steps rather than used as a dependency.",
    "learner": "A radar sends a pulse and listens to its echoes. Pulse compression sharpens each echo, a Fourier transform across many pulses gives each target's distance and speed, beamforming points the antenna in software, and detection separates targets from noise. cuRF implements each of these steps on a GPU."
  },
  "areas": ["softanza"],
  "domains": ["devices", "code"],
  "concerns": ["sovereignty", "speed"],
  "actions": [
    {"area": "softanza", "do": "Compass: write a readiness page for radar simulation and display in Softanza, rating the parts the engine holds (fast Fourier transform on processor and GPU, complex numbers, map projections and geodesy, plots and the 3D scene) and the radar layer a plan would add (waveforms, range-Doppler processing, beamforming, detection, scene and clutter model, radar screens such as the rotating plan view), with cuRF as the reference for the processing steps", "state": "routed", "dates": {"proposed": "2026-12-02", "routed": "2026-12-02"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "cuRF: a CUDA library and simulator for radar signal processing and data generation", "url": "https://github.com/NVIDIA/cuRF", "by": "NVIDIA", "read": "2026-12-02"},
    {"title": "cuRF documentation", "url": "https://nvidia.github.io/cuRF/", "by": "NVIDIA", "read": "2026-12-02"},
    {"title": "vsRAD, radar visualizer toolkit in C code", "url": "https://www.virtualsim.com/products/vsrad/", "by": "VirtualSim", "read": "2026-12-02"}
  ],
  "review_by": "2027-03-01",
  "tags": ["radar", "signal-processing", "cuda", "gpu", "simulation", "sar", "nvidia"]
}
```

## What happened

NVIDIA published cuRF on GitHub, a library and simulator for radar signals that runs on its GPUs, under the Apache 2.0
licence. A radar sends a pulse of radio waves and listens to the echoes. cuRF has two parts:

| part | what it does |
|---|---|
| core library | GPU operations on data the application owns: pulse compression, range-Doppler processing, beamforming, detection, synthetic aperture radar (SAR) imaging |
| simulator | radar scenes, transmitted waveforms and their returns, run from a command line or inside a C++20 program, calling the core operations |

The terms, in order of a radar's work:

- **Pulse compression** turns a long transmitted pulse into a short, sharp echo by correlating the received signal with
  the pulse sent. On a computer this is a convolution, done fastest with the fast Fourier transform (FFT).
- **Range-Doppler processing** measures each target's distance (range) and speed (from the Doppler shift of its
  echoes), with a Fourier transform across many pulses.
- **Beamforming** points an array of antennas in a chosen direction by delaying and adding their signals, in software.
- **Detection** decides which echoes are targets and which are noise or clutter (echoes from ground, sea or rain).
- **Synthetic aperture radar (SAR)** builds an image of the ground from the echoes of a radar that moves.

The interface is in C (C11), with the DLPack convention for sharing GPU buffers and C++20 wrappers. It builds on Linux
with CUDA 13 and an NVIDIA GPU. NVIDIA names it beside its open tools for wireless networks, Sionna and Aerial. The
repository is new, with two commits at the time of reading.

For comparison, vsRAD, a commercial toolkit from the French company VirtualSim, draws radar screens (a rotating plan
view and two others) from data produced by a separate simulation, over charts, coastlines and terrain.

## Why it matters to Softanza

The steps of radar processing are built from operations Softanza's engine already performs:

| radar needs | Softanza's engine holds |
|---|---|
| pulse compression | the fast Fourier transform on the processor, and FFT convolution on the GPU, measured 19 to 23 times faster than the processor on one laptop GPU |
| complex samples (a radar receiver's output) | complex arithmetic |
| GPU computing | a GPU plane that runs on any vendor's card through wgpu (Vulkan or DirectX) |
| maps under a radar screen | map projections and geodesy, the measures of positions and distances on the Earth |
| pictures of the results | a 2D canvas, plots including the spectrogram, which has the form of a range-Doppler map, and a 3D scene |

The radar layer itself is the part a plan would add: waveforms, range-Doppler processing, beamforming, detection, a
model of targets and clutter, and radar screens drawn at the radar's own pace. cuRF shows how each step is composed,
under a licence that allows reading and reuse. It runs on CUDA and Linux, and Softanza's GPU plane runs on any
vendor's card, so cuRF is a reference for the steps, not a dependency.

## What we do

- Send to Compass, the role that says where Softanza stands on a subject and where it can go: write a readiness page
  for radar simulation and display, rating the parts the engine holds and the radar layer a plan would add, with cuRF
  as the reference for the processing steps.
- Look again by 2027-03-01.

## Sources

- NVIDIA, [cuRF](https://github.com/NVIDIA/cuRF), repository and README, read on 2026-12-02.
- NVIDIA, [cuRF documentation](https://nvidia.github.io/cuRF/).
- VirtualSim, [vsRAD, radar visualizer toolkit in C code](https://www.virtualsim.com/products/vsrad/), read on
  2026-12-02.
