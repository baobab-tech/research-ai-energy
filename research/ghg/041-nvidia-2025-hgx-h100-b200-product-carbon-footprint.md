# One eight-GPU NVIDIA HGX H100 baseboard carries 1,312 kgCO2e cradle-to-gate and an HGX B200 2,274 kgCO2e, with HBM memory the largest share

**Topic:** GHG — embodied (manufacturing) emissions of AI accelerators; hardware lifecycle
**Source:** NVIDIA Corporation, *Product Carbon Footprint (PCF) Summary for NVIDIA HGX H100* and *PCF Summary for NVIDIA HGX B200*, datasheets; PCFs commissioned by NVIDIA and performed by WSP, 2025. Comparison in NVIDIA Technical Blog, "NVIDIA HGX B200 Reduces Embodied Carbon Emissions Intensity", 2025-09
**Type:** corporate disclosure (ISO 14067 product carbon footprint summaries, third-party critically reviewed)
**URL:** https://images.nvidia.com/aem-dam/Solutions/documents/HGX-H100-PCF-Summary.pdf ; https://images.nvidia.com/aem-dam/Solutions/documents/HGX-B200-PCF-Summary.pdf ; blog: https://developer.nvidia.com/blog/nvidia-hgx-b200-reduces-embodied-carbon-emissions-intensity/
**Published:** 2025-07 (datasheets, both dated July 2025); 2025-09 (blog)

## Finding

NVIDIA's PCF summaries put the cradle-to-gate footprint of one HGX H100 baseboard (eight H100 SXM
GPUs, 640 GB HBM3) at 1,312 kgCO2e and one HGX B200 baseboard (eight B200 GPUs, 180 GB HBM3E each)
at 2,274 kgCO2e. Materials and components account for 91% and 94%; high-bandwidth memory is the
largest single contributor, 42% (546 kg) for H100 and 49% (1,123 kg) for B200, followed by
integrated circuits including the GPUs (25% and 28%). The footprints exclude the use phase and end of
life. NVIDIA's blog divides the footprint by lifetime FP16 compute to claim a 24% lower embodied
intensity for B200 (0.50 against 0.66 gCO2e per exaflop); that ratio depends on an undisclosed
lifetime and utilisation assumption.

## Key Data

| Metric | Value | Boundary / method |
|--------|-------|-------------------|
| HGX H100 baseboard | 1,312 kgCO2e | cradle-to-gate; 8 GPUs, NVLink/NVSwitch, thermal components; excludes host server, use, end of life |
| HGX B200 baseboard | 2,274 kgCO2e | same boundary |
| Per GPU, divided evenly | ~164 kgCO2e (H100); ~284 kgCO2e (B200) | my arithmetic: baseboard ÷ 8; not stated per GPU by NVIDIA |
| HBM memory | 546 kg, 42% (H100); 1,123 kg, 49% (B200) | component breakdown |
| ICs (GPUs, network processors, other ICs) | 332 kg, 25% (H100); 643 kg, 28% (B200) | |
| Thermal components | 230 kg, 18% (H100); 267 kg, 12% (B200) | |
| Product assembly | 8.6% (H100); 5.6% (B200) | |
| Transport | 0.4% (H100); 0.3% (B200) | |
| Primary supplier data coverage | >92% (H100); >90% (B200) of product by weight | |
| Embodied intensity per compute | 0.66 gCO2e/exaflop (H100); 0.50 (B200); −24% | NVIDIA blog; FP16; lifetime FLOPs assumption not stated |
| Operational claim | 90% lower operational CO2e per million DeepSeek-R1 tokens for B200 | NVIDIA blog projection; 2023 IEA factors weighted by regional data-centre consumption |

## Methodology

ISO 14067 PCF, aligned with ISO 14040/14044, critically reviewed by a third party and performed by WSP
for NVIDIA. Custom models use primary supplier data (GPU and networking chip fabrication and
packaging, thermals, PCBs, interconnects, key ICs, assembly) combined with imec's net.zero tool for
fabrication emissions and ecoinvent 3.10 and Sphera 2024 databases for materials, transport and
energy. Results are a modelled lifecycle inventory, not metered emissions. The datasheets give totals
and component shares; supplier emission factors, fab locations and electricity assumptions are not
published.

## Limitations and conflicts

Commissioned and published by the manufacturer; the reviewer and the review statement are not
published with the summaries. The baseboard boundary leaves out the host server (CPUs, DRAM, storage,
NICs, chassis, power supplies), networking beyond the board, and the data-centre building, which
Watershed (040) cites the Open Compute Project as adding 25-40%. Fabrication emissions come from
imec's net.zero model, not from foundry-disclosed per-wafer factors, so the GPU die figure inherits
imec's assumptions (042). The blog's per-exaflop intensity and the 90% operational reduction are
NVIDIA marketing calculations with unstated lifetime, utilisation and throughput inputs, and the
operational claim compares a B200 inference projection against H100. No GB200/GB300 rack-scale or
Rubin PCF was found.

## Relation to existing corpus

First accelerator lifecycle disclosure from NVIDIA in the corpus. Google's TPU LCA (027) uses a
wider boundary: 386-692 kgCO2e embodied per TPU chip covers the whole machine (host DRAM included),
transport, data-centre construction and end of life, normalised per chip. NVIDIA's ~164 kgCO2e per
H100 is an even split of a cradle-to-gate baseboard and is lower partly because that boundary is
narrower. Both find memory the largest embodied driver (HBM 42-49% here; HBM plus host DRAM ~38%
in 027). The 164 kgCO2e per
H100 used as Watershed's embodied default (040) is this baseboard total divided by eight.

---
Retrieved: 2026-12-10
Search: Serper web "NVIDIA product carbon footprint Blackwell HGX B200 kgCO2e" (returned the B200 PCF and NVIDIA blog); HGX H100 PCF PDF fetched at the parallel images.nvidia.com path; Serper web "NVIDIA PCF summary GB300 OR GB200 OR \"Vera Rubin\" product carbon footprint 2026" (no newer PCF)
