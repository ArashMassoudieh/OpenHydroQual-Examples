---
title: Modified Rational Method for Detention Pond Design
track: storm
level: 2
status: ready
summary: Sizes a detention pond with the modified rational method. Five ponds, each fed by a trapezoidal rational-method hydrograph for a different storm duration and drained by the method's triangular release, give the required storage against duration in one run; the largest, 7,275 m³ (5.90 ac-ft) at 91.6 minutes, matches the textbook answer. Two more ponds route the same storms through a real orifice and need about 18% less storage.
plugins: [Pond_Plugin]
features: [Modified rational method, Critical storm duration, Detention storage sizing, Imposed release hydrograph, Orifice routing comparison]
keywords: [modified rational method, mrm, rational method, detention, detention basin, detention pond, storage volume, critical duration, storm duration, idf curve, intensity duration frequency, time of concentration, runoff coefficient, allowable release, pre-development peak, trapezoidal hydrograph, triangular hydrograph, orifice, level pool routing, stormwater management]
components:
  Pond_30min: "Detention pond for a 30-minute storm. Its inflow is the trapezoidal hydrograph `inflow_30min.csv` with a peak of 4.473 m³/s (157.97 cfs). The stage-storage relation (S = 2,500·d, a 2,500 m² vertical-walled basin) only sets the reported depth: the release is imposed, so it does not affect the stored volume."
  Pond_60min: "Detention pond for a 60-minute storm, peak inflow 3.062 m³/s (108.14 cfs). Same geometry as Pond_30min."
  Pond_92min: "Detention pond for the critical 91.6-minute storm, peak inflow 2.354 m³/s (83.12 cfs). Its maximum storage is the design volume of the modified rational method."
  Pond_120min: "Detention pond for a 120-minute storm, peak inflow 1.971 m³/s (69.61 cfs). Same geometry as Pond_30min."
  Pond_150min: "Detention pond for a 150-minute storm, peak inflow 1.695 m³/s (59.85 cfs), just above the allowable release. Same geometry as Pond_30min."
  Routed_60min: "A pond with an outlet structure: a 2,500 m² vertical-walled basin (S = 2,500·d) with its floor at 0 m, receiving the 60-minute inflow hydrograph and draining through Orifice_60min. Close to the critical storm for this outlet."
  Routed_92min: "The same pond and orifice, receiving the 91.6-minute inflow hydrograph that is critical for the modified rational method."
  Outfall: "Receiving channel: a fixed-head boundary at 0 m, the elevation of the pond floors. All seven ponds discharge to it."
  Release_30min: "User flow link that imposes the modified rational method release on Pond_30min: a triangle that rises linearly from zero to the allowable release Q_A = 1.673 m³/s (59.08 cfs) at the end of the storm (30 min) and falls back to zero at t_D + t_c = 51.2 min. Read from `release_30min.csv`."
  Release_60min: "Imposed triangular release for Pond_60min: peak Q_A at 60 min, zero at 81.2 min."
  Release_92min: "Imposed triangular release for Pond_92min: peak Q_A at 91.6 min, zero at 112.8 min."
  Release_120min: "Imposed triangular release for Pond_120min: peak Q_A at 120 min, zero at 141.2 min."
  Release_150min: "Imposed triangular release for Pond_150min: peak Q_A at 150 min, zero at 171.2 min."
  Orifice_60min: "Outlet of Routed_60min: an orifice of area 0.407 m² (4.38 ft², 0.720 m diameter) with discharge coefficient 0.6. Its size makes the largest routed peak outflow over all storm durations equal to Q_A."
  Orifice_92min: "Outlet of Routed_92min: the same 0.407 m² orifice."
inputs:
  inflow_30min.csv: "Inflow to the 30-minute pond: time (day), flow (m³/day). Trapezoid: zero at t = 0, rising linearly to Q_p = 386,478 m³/day (4.473 m³/s) at t_c = 21.2 min, constant to t_D = 30 min, falling linearly to zero at t_D + t_c = 51.2 min, zero to the end of the run (6 h)."
  inflow_60min.csv: "Same shape for t_D = 60 min: Q_p = 264,562 m³/day (3.062 m³/s). Also drives Routed_60min."
  inflow_92min.csv: "Same shape for t_D = 91.6 min: Q_p = 203,365 m³/day (2.354 m³/s). Also drives Routed_92min."
  inflow_120min.csv: "Same shape for t_D = 120 min: Q_p = 170,302 m³/day (1.971 m³/s)."
  inflow_150min.csv: "Same shape for t_D = 150 min: Q_p = 146,421 m³/day (1.695 m³/s)."
  release_30min.csv: "Imposed release for the 30-minute pond: time (day), flow (m³/day). Zero at t = 0, rising linearly to Q_A = 144,544 m³/day (1.673 m³/s) at t_D = 30 min, falling linearly to zero at 51.2 min."
  release_60min.csv: "Same triangle with its peak at 60 min and its end at 81.2 min."
  release_92min.csv: "Same triangle with its peak at 91.6 min and its end at 112.8 min."
  release_120min.csv: "Same triangle with its peak at 120 min and its end at 141.2 min."
  release_150min.csv: "Same triangle with its peak at 150 min and its end at 171.2 min."
plots:
  - title: Inflow hydrographs for the five storm durations
    ylabel: Flow (m³/s)
    xlim: [0, 0.13]
    series:
      - {column: "Pond_30min_inflow", label: "t_D = 30 min", scale: 1.157407e-5}
      - {column: "Pond_60min_inflow", label: "t_D = 60 min", scale: 1.157407e-5}
      - {column: "Pond_92min_inflow", label: "t_D = 91.6 min", scale: 1.157407e-5}
      - {column: "Pond_120min_inflow", label: "t_D = 120 min", scale: 1.157407e-5}
      - {column: "Pond_150min_inflow", label: "t_D = 150 min", scale: 1.157407e-5}
    hlines: [{y: 1.673, label: "Q_A = 1.673 m³/s"}]
    caption: "Each storm gives a trapezoid that rises over t_c = 21.2 min (0.0147 day), holds C·i·A until t_D and recedes over t_c. Longer storms have lower intensity, so their peak is lower but their volume larger."
  - title: Stored volume under the modified rational method
    ylabel: Storage (m³)
    xlim: [0, 0.13]
    series:
      - {column: "Pond_30min_Storage", label: "t_D = 30 min"}
      - {column: "Pond_60min_Storage", label: "t_D = 60 min"}
      - {column: "Pond_92min_Storage", label: "t_D = 91.6 min"}
      - {column: "Pond_120min_Storage", label: "t_D = 120 min"}
      - {column: "Pond_150min_Storage", label: "t_D = 150 min"}
    hlines: [{y: 7275, label: "V_s = 7,275 m³ (5.90 ac-ft)"}]
    caption: "Every pond fills until the end of its release, t_D + t_c. The 91.6-minute storm leaves the most water in storage; shorter and longer storms need less."
  - title: Critical storm, inflow and imposed release
    ylabel: Flow (m³/s)
    xlim: [0, 0.1]
    series:
      - {column: "Pond_92min_inflow", label: "Inflow, t_D = 91.6 min", scale: 1.157407e-5}
      - {column: "Release_92min_flow", label: "Modified rational method release", scale: 1.157407e-5}
      - {column: "Orifice_92min_flow", label: "Orifice release (routed)", scale: 1.157407e-5, style: dashed}
    hlines: [{y: 1.673, label: "Q_A"}]
    caption: "The area between the inflow and the triangular release is the design volume. The orifice releases water much earlier in the storm, so less of the inflow is held back."
  - title: Storage with a real outlet
    ylabel: Storage (m³)
    xlim: [0, 0.2]
    series:
      - {column: "Pond_92min_Storage", label: "Modified rational method, 91.6 min"}
      - {column: "Routed_60min_Storage", label: "Orifice, 60-min storm"}
      - {column: "Routed_92min_Storage", label: "Orifice, 91.6-min storm"}
    caption: "Routed through the 0.407 m² orifice, the critical storm is shorter (about an hour) and the peak storage is 5,974 m³, 18% below the modified rational method volume. After the storm the orifice empties the routed ponds."
  - title: Outflow through the orifice
    ylabel: Flow (m³/s)
    xlim: [0, 0.2]
    series:
      - {column: "Routed_60min_inflow", label: "Inflow, 60-min storm", scale: 1.157407e-5}
      - {column: "Orifice_60min_flow", label: "Orifice, 60-min storm", scale: 1.157407e-5}
      - {column: "Orifice_92min_flow", label: "Orifice, 91.6-min storm", scale: 1.157407e-5}
    hlines: [{y: 1.673, label: "Q_A = 1.673 m³/s"}]
    caption: "The routed outflow peaks where it crosses the falling inflow: 1.671 m³/s (59.02 cfs) for the 60-minute storm and 1.638 m³/s (57.84 cfs) for the 91.6-minute storm, both within Q_A."
---

## What this model represents

A detention pond for a developed site must limit the post-development peak flow to an allowable release Q_A, usually the pre-development peak. Sizing it needs a volume, and the rational method gives only a peak flow. The rational method uses the storm whose duration equals the time of concentration t_c, because that storm gives the highest peak. For detention, longer storms matter more: their intensity is lower, but they last longer, and with the release capped at Q_A they leave more water in storage, up to the point where the falling intensity wins. The **modified rational method** therefore repeats the rational method for storm durations t_D ≥ t_c, computes the storage each one needs, and keeps the duration that needs the most (the critical duration).

This model follows the worked example of the method in Mays (2010), §15.4.3, Example 15.4.3:

| Quantity | Value |
|---|---|
| Drainage area A | 12.70 ha (31.39 ac) |
| Runoff coefficient C (developed) | 0.95 |
| Time of concentration t_c | 21.2 min |
| Allowable release Q_A (pre-development peak) | 1.673 m³/s (59.08 cfs) |
| IDF curve | i = 97.86 / (t_D + 16.4)^0.76 (i in in/h, t_D in min), that is i = 2,485.6 / (t_D + 16.4)^0.76 in mm/h |

Five ponds each receive the rational-method hydrograph of one storm duration (30, 60, 91.6, 120 and 150 min) and release water as the method assumes, so one run gives the required storage against duration. Two more ponds route two of the storms through an orifice sized for Q_A, to show how the method's assumed release compares with a real outlet.

This example is a different use of the rational method from the [Storm Sewer Network with Modified Rational Method Catchments](../storm-sewer-network/) example. There, the **Catchment (MRM)** block is a nonlinear-reservoir catchment whose outflow approaches the rational peak C·i·A during a long enough storm; it produces runoff hydrographs for a sewer network. It does not size storage. The detention-sizing procedure here uses ordinary Pond blocks and imposed time series.

## How it works

**Inflow hydrograph.** For a storm of duration t_D, the rational method gives a constant peak

  Q_p = C · i(t_D) · A

with Q_p in cfs, i in in/h and A in acres, as in the textbook (which omits the factor 1.008 that converts ac·in/h to ft³/s; the SI form C·i·A/360 with i in mm/h and A in ha gives peaks 0.8% higher). The inflow is a trapezoid: it rises linearly over t_c to Q_p, stays at Q_p until t_D and recedes linearly to zero at t_D + t_c. Its volume is Q_p · t_D. Each `inflow_*.csv` file holds the four corner points, converted to m³/day; OpenHydroQual interpolates linearly between them.

**Release hydrograph.** The method assumes the outflow rises linearly from zero to Q_A at the end of the storm (t = t_D) and falls to zero at t_D + t_c. Each `User_flow` link (from `main_components`) imposes this triangle from a `release_*.csv` file, whatever the water level. Its volume is Q_A · (t_D + t_c)/2.

**Storage.** Each pond is a `Pond` block (from `Pond_Plugin`) with

  dS/dt = Q_in(t) − Q_out(t)

Since Q_p ≥ Q_A for every duration modelled, the inflow is never below the release, and the storage keeps growing until both end at t_D + t_c. The maximum storage is therefore the difference of the two volumes. With Q in cfs and times in minutes:

  V_s(t_D) = 60 · Q_p · t_D − 30 · Q_A · (t_D + t_c)  (ft³)

The critical duration maximizes V_s. Setting dV_s/dt_D = 0 numerically gives t_D = 91.6 min, Q_p = 83.12 cfs (2.354 m³/s) and V_s = 256,914 ft³ = 7,275 m³ (5.90 ac-ft).

**Routed ponds.** `Routed_60min` and `Routed_92min` receive the 60-minute and 91.6-minute inflows, but drain through an `orifice` link to the outfall:

  Q_orifice = 86400 · C_d · A_o · [19.6 · (H − H_out)]₊^0.5  (m³/day)

with C_d = 0.6, A_o = 0.407 m² and H_out = 0 m, the pond floor, so the driving head is the water depth d. The pond is a vertical-walled basin, S = α·d^β with α = 2,500 m² and β = 1; OpenHydroQual computes the depth as d = [S²/(α·(S + 0.1))]^(1/β), which equals S/α except within a fraction of a cubic metre of empty. The orifice area was chosen with a separate scan of storm durations from 30 to 120 min (level-pool routing of the same trapezoidal inflows): with 0.407 m², the highest routed peak outflow, 1.672 m³/s, comes from a storm of about 64 minutes and just equals Q_A. The 60-minute storm in the model is within 0.1% of that peak.

**Time stepping.** The hydrographs have corners every few minutes. The model sets `timestep_clamp_series` to "All time series" so that steps stop at the corners, and keeps the time step fixed at 2 × 10⁻⁵ day (1.7 s) by setting `max_timestep_increase_factor` to 1. With the default growing step, the first-order implicit solver smooths the orifice ponds' peaks by about 0.4%; with this step the storages agree with the hand formula to five figures. The run takes about two seconds.

## What to look for in the results

| Storm duration t_D | Intensity i | Peak inflow Q_p | V_s, hand formula | V_s, OpenHydroQual |
|---|---|---|---|---|
| 30 min | 134.6 mm/h (5.30 in/h) | 4.473 m³/s (157.97 cfs) | 5,482 m³ (4.44 ac-ft) | 5,482 m³ |
| 60 min | 92.1 mm/h (3.63 in/h) | 3.062 m³/s (108.14 cfs) | 6,948 m³ (5.63 ac-ft) | 6,948 m³ |
| **91.6 min** | **70.8 mm/h (2.79 in/h)** | **2.354 m³/s (83.12 cfs)** | **7,275 m³ (5.90 ac-ft)** | **7,275 m³** |
| 120 min | 59.3 mm/h (2.33 in/h) | 1.971 m³/s (69.61 cfs) | 7,105 m³ (5.76 ac-ft) | 7,105 m³ |
| 150 min | 51.0 mm/h (2.01 in/h) | 1.695 m³/s (59.85 cfs) | 6,660 m³ (5.40 ac-ft) | 6,660 m³ |

![Required storage against storm duration: the hand formula of the modified rational method (line) and the maximum storage of each OpenHydroQual pond (points).](results/critical_duration.png)

- **The critical duration.** Storage rises steeply with duration up to about an hour, peaks at 91.6 min and falls slowly after. The curve is flat near its maximum: any duration between 76 and 109 min needs within 1% of the design volume.
- **Model against hand calculation.** Each pond reaches its maximum storage at t_D + t_c (for example 112.8 min for the 91.6-minute storm), and the five maxima match the formula to within 1 m³. The model is a check on the arithmetic, and the same ponds can be reused with a different IDF curve, catchment or release.
- **Where the volume comes from.** For the critical storm, 12,936 m³ flows in and 5,661 m³ leaves under the triangular release; the difference, 7,275 m³, is stored.

**A real outlet needs less storage.** The same storms routed through the orifice:

| | Modified rational method (91.6 min) | Orifice, 60-min storm | Orifice, 91.6-min storm |
|---|---|---|---|
| Peak outflow | 1.673 m³/s (59.08 cfs) | 1.671 m³/s (59.02 cfs) | 1.638 m³/s (57.84 cfs) |
| Maximum storage | 7,275 m³ (5.90 ac-ft) | 5,974 m³ (4.84 ac-ft) | 5,738 m³ (4.65 ac-ft) |
| Maximum depth | | 2.39 m | 2.30 m |
| Time of maximum storage | 112.8 min | 69.6 min | 98.0 min |

- **Earlier release.** The orifice outflow grows with the square root of the depth, so it rises quickly: 20 minutes into the 91.6-minute storm the orifice passes 0.66 m³/s, while the triangular release is at 0.37 m³/s. More of the inflow passes through during the storm, and the pond that limits the peak to Q_A needs 18% less storage (5,974 against 7,275 m³).
- **A shorter critical storm.** For the routed pond the critical storm is about an hour long, shorter than the method's 91.6 min. The 91.6-minute storm gives a lower peak (1.638 m³/s) and less storage. This is why the modified rational method is used for preliminary sizing, with the final outlet checked by routing.
- **Peak storage and peak outflow coincide in the routed ponds** (both at about 69.6 min for the 60-minute storm), when the falling inflow crosses the outflow. In the modified rational method ponds the release peaks at t_D, but the storage keeps rising until t_D + t_c.

## Assumptions and limitations

- The rational method assumptions apply: uniform rainfall intensity in space and time for the whole duration, a runoff coefficient that does not change during the storm, and a small catchment.
- The trapezoidal inflow and triangular release are the textbook idealizations of the method. Variants of the method use other shapes (for example a release that reaches Q_A earlier), which give different volumes.
- The method is meaningful only while Q_p ≥ Q_A. Beyond about 153 min the peak inflow falls below Q_A, the release would exceed the inflow, and the formula no longer gives the maximum storage. The longest storm modelled, 150 min, is just inside this limit.
- The `User_flow` links impose the release whatever the water level. The pond geometry of the five modified rational method ponds therefore affects only the reported depth.
- The orifice is treated as a point outlet at the pond floor, with the driving head measured from the floor and free discharge. A real outlet of 0.72 m diameter would act partly as a weir at low depths, and its head would be measured to its centroid; the routed result is illustrative of the difference in storage, not a final outlet design.
- There is no rainfall on the pond surface, evaporation or infiltration, and the ponds start empty.

## Reference

Mays, L. W. (2010). *Water Resources Engineering*, 2nd ed. John Wiley & Sons, Hoboken, NJ. Section 15.4.3, Example 15.4.3.
