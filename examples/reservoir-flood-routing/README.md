---
title: Reservoir Flood Routing Through an Ogee Spillway
track: hyd
level: 2
status: ready
summary: A flood hydrograph peaking at 566 m³/s (20,000 cfs) passes through a level-pool reservoir with an uncontrolled ogee spillway. The reservoir stores part of the flood, so the spillway peak is 26 % lower and about 6 hours later, matching storage-indication (modified Puls) routing by hand within 1 %.
plugins: [Reservoir_operation]
features: [Level-pool routing, Ogee spillway rating, Power-law elevation-storage curve, Peak attenuation and lag, Modified Puls check]
keywords: [reservoir, flood routing, level pool routing, storage routing, modified puls, storage indication, spillway, ogee spillway, overflow spillway, weir, discharge coefficient, elevation storage curve, stage storage, attenuation, peak reduction, lag, dam, inflow hydrograph, outflow hydrograph, flood control]
components:
  Reservoir: "A Level_Pool_Reservoir: one pool with a level water surface. Bottom (lowest point) at 274.32 m (900 ft). Its elevation-storage curve passes through 9.87 million m³ (8,000 acre-ft) at a depth of 12.19 m (40 ft) with exponent 2.5. It starts full to the spillway crest, at 9.87 million m³, and receives the inflow hydrograph from `inflow.csv`. No precipitation, evaporation or seepage."
  River: "Fixed-head boundary for the river below the dam, water level 256.03 m (840 ft), well below the spillway crest, so the spillway discharges freely."
  Spillway: "Overflow_Spillway link from Reservoir to River: an uncontrolled ogee crest at 286.51 m (940 ft), effective length 30.48 m (100 ft), discharge coefficient Cd = 0.73 (a weir coefficient C = 3.9 ft^0.5/s in US units). Flow is positive from the reservoir to the river."
inputs:
  inflow.csv: "Hourly inflow hydrograph over 4 days. Two columns, no header: time (day), inflow (m³/day). 489,000 m³/day (5.66 m³/s, 200 cfs) base flow, rising linearly from hour 4 to 48.9 million m³/day (566 m³/s, 20,000 cfs) at hour 12, and falling linearly back to the base flow at hour 36. Synthetic design flood; converted from the hourly cfs file used in the video tutorial."
plots:
  - title: Inflow and spillway outflow
    ylabel: Flow (m³/s)
    series:
      - {column: "Reservoir_inflow", label: "Inflow", scale: 1.157407e-5}
      - {column: "Spillway_flow", label: "Spillway outflow", scale: 1.157407e-5}
    xlim: [0, 3]
    caption: "The inflow peaks at 566 m³/s (20,000 cfs) at hour 12; the spillway peaks at 420 m³/s (14,828 cfs) at hour 18.2, where the outflow curve crosses the falling limb of the inflow."
  - title: Water level in the reservoir
    ylabel: Elevation (m)
    series:
      - {column: "Reservoir_head", label: "Water surface"}
    hlines: [{y: 286.512, label: "Spillway crest, 286.51 m (940 ft)"}]
    xlim: [0, 3]
    caption: "The pool rises 3.44 m (11.3 ft) above the crest to 289.96 m (951.3 ft) at the time of the outflow peak, then falls slowly back toward the crest."
  - title: Storage
    ylabel: Storage (million m³)
    series:
      - {column: "Reservoir_Storage", label: "Reservoir storage", scale: 1.0e-6}
    xlim: [0, 3]
    caption: "Storage grows from 9.87 to 18.38 million m³ (8,000 to 14,900 acre-ft). It is largest when the outflow equals the inflow."
---

## What this model represents

A reservoir does not pass a flood straight through. While the inflow is larger than what the spillway can release at the current level, water is stored and the pool rises; the rising pool increases the spillway flow until it catches up with the inflow. The flood that leaves the dam therefore has a lower and later peak than the flood that arrives. Computing this reduction (level-pool or storage routing) is a standard step in spillway design and in flood studies downstream of a dam.

The model routes a single synthetic flood, 566 m³/s (20,000 cfs) at its peak, through a reservoir that starts full to the crest of an uncontrolled ogee spillway, and checks the result against storage-indication (modified Puls) routing done by hand. It is the model built in the OpenHydroQual video tutorial on reservoir flood routing, which works in US customary units (ft, acre-ft, cfs); this copy is in SI units, with the US values in parentheses.

## How it works

**Level-pool reservoir.** The `Level_Pool_Reservoir` block stores a volume S (m³) and assumes a level water surface. Its depth comes from a power-law elevation-storage curve through one reference point (S_ref, h_ref) with exponent b:

  S = S_ref · (h/h_ref)^b,  so  h = h_ref · (S/S_ref)^(1/b)

with S_ref = 9.87 million m³, h_ref = 12.19 m and b = 2.5. (The block evaluates h = h_ref·(S²/(S_ref·(S + 1)))^(1/b), which equals the expression above for any storage much larger than 1 m³.) The water surface elevation is the bottom elevation plus h, and the surface area is the slope of the curve, A = b·S_ref/h_ref·(h/h_ref)^(b−1). The storage changes by inflow minus outflow:

  dS/dt = I(t) − O(h)

Precipitation, evaporation and seepage terms exist in the block but are zero here.

**Ogee spillway.** The `Overflow_Spillway` link discharges over the crest with the weir equation (flow in m³/day):

  O = 86400 · Cd · (2/3) · √(2g) · L · max(H, 0)^1.5,  H = water surface − crest elevation

with Cd = 0.73, L = 30.48 m and g = 9.81 m/s². Cd is dimensionless, so the same value applies in either unit system; in US units it corresponds to the weir coefficient C = Cd·(2/3)·√(2g) = 3.9 ft^0.5/s. The crest is at the elevation of the starting pool (286.51 m), so the spillway starts at zero flow.

**Routing.** Because both the storage and the outflow are set by the water level, the outflow is a single-valued function of storage, which is the condition for level-pool routing. Storage is largest, and so the outflow peaks, at the moment the outflow equals the inflow: the outflow peak lies on the falling limb of the inflow hydrograph. The solver setting `timestep_clamp_series = All time series` makes the solver land on every point of the hourly inflow series; with the default (precipitation series only) it can step over inflow points and the outflow peak comes about an hour late and 3 % low.

**Hand check (storage indication).** With a time step Δt = 1 h, the continuity equation becomes

  2S₂/Δt + O₂ = I₁ + I₂ + (2S₁/Δt − O₁)

and the outflow is read from the curve of O against 2S/Δt + O built from the elevation-storage curve and the spillway equation. The figure below shows the curve, part of the routing table, and the hand-routed hydrograph on top of the model's.

![Storage-indication (modified Puls) routing by hand against OpenHydroQual, in US units](results/routing_check.png)

## What to look for in the results

- **Attenuation and lag.** The spillway peak is 420 m³/s (14,828 cfs) at hour 18.2, against 566 m³/s at hour 12 coming in: the reservoir removes 26 % of the peak and delays it about 6 hours.
- **Peak on the falling limb.** The outflow peaks where its curve crosses the inflow's falling limb, when storage stops increasing.
- **Level and storage.** The pool peaks at 289.96 m (951.3 ft), 3.44 m (11.3 ft) above the crest, with 18.38 million m³ (14,900 acre-ft) stored.
- **Hand check.** Storage indication with Δt = 1 h gives 423 m³/s (14,940 cfs) at hour 18 and 289.99 m (951.4 ft): within 1 % of the model. The small difference comes from the hourly time step of the hand calculation.
- **Recession.** After the inflow returns to base flow at hour 36, the pool drains slowly over the crest; the outflow approaches the base flow as the head over the crest goes to zero.

## Assumptions and limitations

- Level pool: the water surface is horizontal and the reservoir responds instantly; wedge storage and travel time through the reservoir are neglected, which is reasonable for a compact reservoir and a flood lasting a day.
- The elevation-storage relation is a single power law fitted through one point; a real reservoir would use its surveyed stage-storage table.
- Cd is constant. Real ogee crests have a coefficient that varies with head relative to the design head, and piers and abutments reduce the effective length.
- Uncontrolled spillway only: no gates, no outlet works, no emergency spillway, and the starting pool is exactly at the crest.
- The tailwater (River) is fixed and far below the crest, so the spillway is never submerged.
- No precipitation on, evaporation from, or seepage out of the reservoir during the event.
