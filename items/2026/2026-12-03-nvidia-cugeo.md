# NVIDIA cuGeo: geospatial queries, coordinate transforms and raster processing on the GPU, in developer preview

```json
{
  "id": "2026-12-03-nvidia-cugeo",
  "date": "2026-12-03",
  "title": "NVIDIA cuGeo: geospatial queries, coordinate transforms and raster processing on the GPU, in developer preview",
  "kind": "release",
  "summary": "NVIDIA published cuGeo, an Apache 2.0 set of three geospatial libraries for its GPUs, in developer preview. cugeo-geometry runs planar spatial queries, such as which points fall inside which buildings, through spatial SQL or Python dataframes, with a CUDA SDK for other engines. cugeo-proj transforms batches of coordinates between reference systems named by their EPSG codes, for example from longitude and latitude to UTM: PROJ chooses the operation on the host, cugeo-proj checks it against the profiles it supports and runs it on the GPU, or on the processor for NumPy input, and returns a status for every point. cugeo-raster reads and writes GeoTIFF and JPEG 2000 imagery and resamples, reprojects and orthorectifies it. Under the Python interfaces a Rust layer plans and validates each operation over CUDA kernels. The repository ships an onboarding skill for coding agents, keeps a Markdown issue tracker, and takes ideas and bug reports but no outside code.",
  "stance": "watch",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "learner"],
  "notice": {
    "maintainer": "Softanza's geo plane runs on the processor: sixteen map projections with their inverses, distances and areas on the ellipsoid, GeoJSON and TopoJSON features, spatial joins and map layers. cuGeo adds two things to weigh: transforms between reference systems named by EPSG code, the form in which field and navigation data arrive, and a pattern for moving such work to the GPU: plan on the host, run only checked profiles on the GPU, fall back to the processor, and give every point a status.",
    "learner": "A coordinate reference system says what a pair of numbers on the Earth means: degrees of longitude and latitude, or metres east and north in a zone such as UTM. EPSG codes number these systems, so 4326 is longitude and latitude on the WGS 84 datum. A spatial join pairs records by where they are, for example each taxi pickup with the building it falls in."
  },
  "areas": ["softanza"],
  "domains": ["data", "devices"],
  "concerns": ["speed", "correctness"],
  "actions": [
    {"area": "stzlib.gpu", "do": "measure first: the processor time of the engine's geo work at scale (projecting one and ten million points, and joining a million points to polygons); if it is large, move it to the vendor-neutral GPU plane in cuGeo's pattern: the operation planned on the host, only checked profiles run on the GPU, the processor as fallback, a status per point", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}},
    {"area": "softanza", "do": "Compass: weigh transforms between coordinate reference systems by EPSG code, datums and UTM zones for Softanza's geo plane, for field and navigation data, beside the map projections it holds", "state": "routed", "dates": {"proposed": "2026-12-03", "routed": "2026-12-03"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "cuGeo documentation", "url": "https://nvidia.github.io/cugeo/", "by": "NVIDIA", "read": "2026-12-03"},
    {"title": "NVIDIA/cugeo", "url": "https://github.com/NVIDIA/cugeo", "by": "NVIDIA", "read": "2026-12-03"}
  ],
  "review_by": "2027-03-01",
  "tags": ["geospatial", "gis", "gpu", "cuda", "coordinate-systems", "raster", "nvidia"]
}
```

## What happened

NVIDIA published cuGeo, a set of three geospatial libraries for its GPUs under the Apache 2.0 licence, as a developer
preview whose interfaces may still change.

| library | what it does |
|---|---|
| cugeo-geometry | planar spatial queries: intersects, contains, within a distance, with joins and grouping, through spatial SQL (`ST_Intersects`) or Python dataframes (`sjoin`), and a CUDA SDK for other engines |
| cugeo-proj | transforms batches of coordinates between reference systems named by EPSG code, for example longitude and latitude (4326) to UTM zone 31 north (32631); CuPy arrays run on the GPU, NumPy arrays on the processor through PROJ |
| cugeo-raster | reads and writes GeoTIFF and JPEG 2000 imagery; resampling, reprojection, orthorectification and compositing over time |

**How a transform runs.** PROJ, the standard open library for coordinate systems, resolves the two systems and
chooses the operation on the host. cugeo-proj checks that operation against the profiles it supports, prepares a GPU
plan, and returns a status for every point. Its CUDA paths are described as implemented and awaiting qualification, and
each build records its capabilities and qualification, with the machine it ran on.

**Layers.** Python interfaces on top; a Rust layer that plans each operation, validates it and manages resources;
C and C++ interfaces for other engines; CUDA kernels at the bottom. NVIDIA plans to move to cuda-rust when it reaches
1.0.

**Agents.** The repository ships an `onboard` skill that a coding agent runs to choose interfaces, check
prerequisites, build and test, keeps an issue tracker in Markdown, and states its working rules in `AGENTS.md`. It
takes ideas, bug reports and requests, and its maintainers write the code.

## Why it matters to Softanza

Softanza's geo plane runs on the processor, in its own engine:

| Softanza holds | cuGeo adds |
|---|---|
| sixteen map projections with their inverses, rotation, fitting and distortion | transforms between reference systems by EPSG code, with datums and UTM zones |
| distances, areas and paths on the ellipsoid | the same work on GPU batches |
| GeoJSON and TopoJSON features, spatial joins, map layers and atlases | spatial SQL over joins of millions of records |
| GeoTIFF decoding | orthorectification and compositing of imagery |

Two lessons follow. First, field and navigation data arrive in reference systems named by EPSG code, GPS in WGS 84
and surveys in UTM; Softanza's projections draw maps, and a transform between systems is a separate capability to
weigh. Second, cuGeo's pattern for moving such work to a GPU fits Softanza's own GPU plane, which runs on any vendor's
card: plan on the host, run only checked profiles on the GPU, fall back to the processor, and return a status for
every point. Softanza's practice is to measure the cost on the processor first.

cuGeo is the third project this week, after Laravel Rust and Declare, to ship a skill that tells coding agents how to
build and extend it.

## What we do

- Send to Softanza's GPU desk: measure the processor time of the engine's geo work at a million and ten million
  points, and move it to the GPU plane in cuGeo's pattern if the measurement calls for it.
- Send to Compass: weigh transforms between reference systems by EPSG code for Softanza's geo plane.
- Look again by 2027-03-01.

## Sources

- NVIDIA, [cuGeo documentation](https://nvidia.github.io/cugeo/), read on 2026-12-03.
- NVIDIA, [cuGeo repository](https://github.com/NVIDIA/cugeo), README and the three libraries' READMEs.
