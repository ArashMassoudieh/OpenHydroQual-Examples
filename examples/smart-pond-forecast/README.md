---
title: 'Smart Pond: Forecast-Based Release'
track: storm
level: 3
status: ready
summary: Two identical ponds receive runoff from identical 1 ha catchments through a wet summer. The smart pond opens a valve when rain is forecast for the next four days and holds its water otherwise; the passive pond drains continuously through a fixed extended-detention orifice. Both spill about 1,000 m³, but the smart pond keeps six times as much water in storage.
plugins: [precipitation_forcast, Pond_Plugin]
features: [Rainfall forecast, Flow control device, Real-time control, Smart vs passive comparison, Fixed orifice baseline, Observed hourly rainfall]
keywords: [real-time control, rtc, smart pond, smart stormwater, forecast, rainfall forecast, predictive control, pre-release, predictive release, active control, valve, flow control, gaussian kernel, overflow, spillway, detention pond, retention pond, rainwater harvesting, cmac, continuous monitoring and adaptive control]
components:
  Rain: "Observed hourly rainfall, June to October 2010 (484 mm in 152 days). It falls on both catchments and directly on both pond surfaces."
  Catchment_A: "1 ha paved surface (parking lot or roof) draining to the smart pond: kinematic sheet flow with 100 m flow width, slope 0.01, Manning n = 0.015 and 1 mm of depression storage."
  Catchment_B: "Identical to Catchment_A, draining to the passive pond."
  Smart_Pond: "Pond with storage S = 133.3·d² (300 m³ and 400 m² at the 1.5 m spillway crest). It drains through the forecast-controlled valve and, when full, over its spillway. Starts at 150 m³."
  Passive_Pond: "Identical pond with a conventional fixed outlet instead of a valve: a small orifice near the bottom plus the same spillway. This is the baseline a real passive pond would actually give you."
  Stream: "Fixed-head receiving water at −1 m, below both pond bottoms, so neither outlet is affected by tailwater."
  Runoff_A: "Catchment_link: sheet flow from Catchment_A to the smart pond."
  Runoff_B: "Catchment_link: sheet flow from Catchment_B to the passive pond."
  Forecast_Valve: "Flow_control_device_(Gaussian_Kernel): a controlled outlet whose release is set by a kernel-weighted rainfall forecast for the next 4 days (mean lead 2 days, spread 1 day). Closed when no rain is forecast, fully open (200 m³/day) when the forecast indicator reaches 5 mm/day."
  Smart_Spillway: "Emergency spillway of the smart pond: weir Q = 290,000·(h − 1.5)^1.5 m³/day, crest at 1.5 m."
  Passive_Orifice: "Fixed extended-detention orifice, 0.00049 m² (25 mm diameter) with a head-loss coefficient of 0.6. Q = 86400·0.6·A·√(19.6·Δh): 178 m³/day at the spillway crest, falling as the pond empties. It drains a full pond in about 1.6 days, the usual extended-detention drawdown, and its maximum release is close to the valve's 200 m³/day cap, so the two ponds have comparable release capacity."
  Passive_Spillway: "Spillway of the passive pond, identical to Smart_Spillway."
inputs:
  rainfall.csv: "Hourly rainfall, three columns, no header: interval start (day), interval end (day), rain depth in the interval (m). Day 0 is 1 June 2010 00:00. Observed data from a Baltimore/Washington airport gauge, regridded to complete hourly intervals; it runs to 11 November 2010 so that the 4-day forecast window is filled until the end of the run. The record was distributed with earlier OpenHydroQual examples; its likely origin is the NOAA hourly precipitation archive."
plots:
  - title: Rainfall
    ylabel: Intensity (m/day)
    series:
      - {column: "Rain_Intensity", label: "Rain intensity"}
    caption: "Observed rainfall from 1 June (day 0) to 31 October 2010 (day 152). The largest events are 47 mm on day 42 (13 July) and 118 mm on day 121 (30 September)."
  - title: Forecast indicator seen by the valve
    ylabel: F (m/day)
    series:
      - {column: "Forecast_Valve_kernel_smoothed_forcast", label: "Kernel-weighted forecast F"}
    caption: "F rises about two days before each storm and falls as the storm arrives. The valve is fully open whenever F exceeds 0.005 m/day."
  - title: Pond water depth
    ylabel: Depth (m)
    series:
      - {column: "Passive_Pond_depth", label: "Passive pond"}
      - {column: "Smart_Pond_depth", label: "Smart pond"}
    caption: "The passive pond empties through its orifice after every storm and is below 50 mm for 83 % of the record. The smart pond is drawn down before a forecast storm, refills during it, and then holds the water until the next forecast: it is empty only 28 % of the time. Both start every large storm with room."
  - title: Release through the outlet of each pond
    ylabel: Flow (m³/day)
    series:
      - {column: "Forecast_Valve_flow", label: "Forecast valve (smart)"}
      - {column: "Passive_Orifice_flow", label: "Fixed orifice (passive)"}
    caption: "The valve releases 3,780 m³ over the run, in blocks at up to 200 m³/day ahead of forecast rain; the orifice releases 4,090 m³, as a decaying curve after every storm, peaking at 178 m³/day. Neither sends more than about 2.3 L/s downstream. The difference is when the water leaves, not how fast."
  - title: Spillway overflow
    ylabel: Flow (m³/day)
    series:
      - {column: "Passive_Spillway_flow", label: "Passive pond"}
      - {column: "Smart_Spillway_flow", label: "Smart pond"}
    caption: "Once the passive pond has a working orifice the two are almost indistinguishable: 1,006 m³ over three events for the passive pond, 1,025 m³ over five for the smart pond. Both are dominated by the 118 mm storm on day 121."
---

## What this model represents

A conventional stormwater pond is passive: its outlet is a fixed orifice sized to drain the design storage over a day or two, so the pond cannot tell a dry week from the day before a hurricane. It empties at the same rate whatever is coming, and it empties whether or not anyone wanted the water kept.

A **smart pond** (also called real-time control, or continuous monitoring and adaptive control, CMAC) adds an actuated valve and a rule that uses a rainfall forecast. When rain is expected, the valve opens and the pond releases water slowly, at a rate the receiving stream can take, so that the pond has room when the storm arrives. When no rain is expected, the valve stays closed and the pond keeps its water.

This example runs two identical 1 ha paved catchments, each draining to an identical 300 m³ pond, through five months of observed hourly rainfall (June to October 2010). The only difference is the outlet:

- **Smart_Pond** has a forecast-controlled valve plus a spillway.
- **Passive_Pond** has a fixed 25 mm extended-detention orifice plus the same spillway.

The two outlets are deliberately matched in capacity: the orifice passes 178 m³/day at the crest, the valve at most 200 m³/day. So this is not a comparison against a pond that cannot drain at all — it is a comparison against a competently designed passive pond, which is the comparison worth making.

## How it works

**Runoff.** Each catchment is a single paved surface. Rain enters its storage and leaves by kinematic sheet flow (`Catchment_link`):

  Q = 86400 · (W/n) · S^½ · (d − d_s)₊^(5/3)

with width W = 100 m, slope S = 0.01, n = 0.015, depth d = storage/area and depression storage d_s = 1 mm. Q is in m³/day.

**Ponds.** Both ponds have the power-law stage-storage relation S = α·d^β with α = 133.3 and β = 2, so

  d ≈ (S/α)^(1/β),  surface area = α·β·d^(β−1)

(The code evaluates d = (S²/(α(S + 0.1)))^(1/β), which equals (S/α)^(1/β) except for a smoothing below about 0.1 m³.) At the crest depth of 1.5 m each pond holds 300 m³ (30 mm of runoff from its catchment) and has a 400 m² water surface. Rain also falls directly on the pond surface, at a rate equal to intensity × surface area. There is no evaporation or seepage.

**Passive outlet.** The passive pond drains through an `orifice` link,

  Q = 86400 · C · A · (19.6 · (h_pond − h_stream))₊^½

with C = 0.6 and A = 0.00049 m² (a 25 mm orifice). The stream is a fixed head 1 m below the pond bottom, so the driving head is depth + 1 m and the orifice still passes about 107 m³/day as the pond empties; the solver limits the outflow of an empty pond to what is flowing in. At the 1.5 m crest the orifice passes 178 m³/day, and a full pond drains in about 1.6 days. That is the standard extended-detention drawdown, and it puts the passive pond's maximum release within 11 % of the valve's 200 m³/day cap.

**Spillways.** Each pond spills over a weir, Q = α_w · (h − z_c)₊^β_w with α_w = 290,000 m³/day per m^1.5, β_w = 1.5 and crest z_c = 1.5 m. This is a broad-crested weir with a discharge coefficient of about 1.7 m^0.5/s and a length of 2 m.

**Forecast indicator.** The valve reads the rainfall file directly and computes a kernel-weighted rainfall intensity over the coming days (`kernel_smoothed_forcast`):

  F(t) = ∫ i(τ) · (1/(σ√(2π))) · exp(−(τ − t − μ)² / (2σ²)) dτ,  τ from t + μ − 2σ to t + μ + 2σ

where i is the rain intensity (m/day), μ is the `kernel_delay_parameter` (2 days) and σ the `kernel_spread_parameter` (1 day). The integral is evaluated with the trapezoidal rule on the rainfall series and truncated at ±2σ, so it covers 95 % of the kernel weight. With μ = 2σ the window runs from now to 4 days ahead: F never looks at past rain. F has the units of an intensity. For example, 12.5 mm of rain falling exactly 2 days ahead gives F = 0.0125 m × 0.399 day⁻¹ = 0.005 m/day; the same rain 3.5 days ahead counts for about a third as much.

Because F is computed from the observed record, this is a **perfect forecast blurred in time**. The kernel spreads each storm over several days, which mimics uncertainty in timing but not in amount. (The plugin also provides `Flow_control_device (function uncertain)` variants that blend the real record with a corrupted one to represent forecast error.)

**Valve rule.** The release is a piecewise-linear function of F:

| Condition | Release |
|---|---|
| F < S_min | c·Q_min |
| S_min < F < S_max | c·(Q_min + (F − S_min)/(S_max − S_min) · (Q_max − Q_min)) |
| F > S_max | c·Q_max |

with S_min = 0, S_max = 0.005 m/day, Q_min = 0, Q_max = 200 m³/day and flow coefficient c = 1. At full opening the valve can empty a full pond in 1.5 days. The conditions are strict inequalities, so a value of F exactly equal to S_min or S_max matches no branch and gives zero release. With Q_min = 0 this has no effect here; with a nonzero Q_min and S_min = 0 the valve would close completely whenever no rain at all is forecast.

The release does not depend on the water level: the device behaves like a pump or a flow-regulating valve. When the pond runs dry, the solver limits the outflow of the empty pond so its storage cannot become negative, and the reported valve flow drops to whatever is flowing in.

**Time step.** `max_timestep_increase_factor = 1` keeps every step at the initial 0.01 day (14.4 minutes), so the hourly rainfall, the sheet-flow runoff and the valve response are all resolved. The run takes about 10 seconds.

## What to look for in the results

- **Both ponds now start every large storm with room.** The orifice empties the passive pond in about a day and a half, so it is below 50 mm of depth for 83 % of the record. The smart pond is drawn down only when F rises, one to three days before a storm, and is empty 28 % of the time. Pre-release is no longer the only way to have capacity.
- **Overflow is essentially the same.** Over the 152 days about 4,830 m³ of runoff reaches each pond. The passive pond spills 1,006 m³ in three events; the smart pond spills 1,025 m³ in five. The two large events dominate both: 198 and 808 m³ for the passive pond, 235 and 776 m³ for the smart pond, with peaks of 3,430 and 4,340 m³/day against 3,760 and 4,320 m³/day. Neither design attenuates the peak of a storm that exceeds the pond.
- **This is the result that matters.** Against a pond with no outlet, forecast control appears to cut overflow by 80 %. Against a pond with a correctly sized orifice, it cuts overflow by nothing. The flood benefit claimed for real-time control is largely the benefit of having a working low-flow outlet, and a passive design gets it for free.
- **What the control actually buys is retention.** The passive pond holds on average 17 m³, 6 % of its capacity, because it is throwing water away between storms whether or not any is coming. The smart pond holds 99 m³, 33 % of capacity — about six times as much — for the same spillway performance. If the pond exists to keep water (irrigation, a permanent pool for settling, reuse, or simply not sending water downstream) the valve delivers that at no cost in flood protection.
- **Where the water leaves is different too.** The orifice releases 4,090 m³ as a long tail after every storm; the valve releases 3,780 m³ in blocks ahead of forecast rain, so the receiving stream gets the water before the storm rather than during its recession. Whether that helps depends on what is downstream, which this model does not represent.
- **Tuning the trade-off.** Raising S_max, shortening the forecast window or adding a nonzero Q_min moves the smart pond toward the passive one. Enlarging the orifice moves the passive pond toward a pond that is always empty: more room, less water, no change in spill once the drawdown is faster than the storm spacing.

## Assumptions and limitations

- The forecast is the observed rainfall, smoothed by the kernel. Real forecasts also miss or overstate storms; this model gives an upper bound on the benefit of forecast-based control.
- The valve release is imposed and independent of head, so it behaves like a pump; the orifice on the passive pond is head-driven, as a real outlet is. That difference favours the smart pond slightly at low water levels.
- The orifice is sized for a 1.6-day drawdown. A slower orifice (a 3- or 5-day drawdown, also common) would keep more water in the passive pond and move its spill volume up; a faster one would empty it sooner and change nothing. The conclusion that forecast control buys retention rather than flood capacity holds across that range, but the numbers do not.
- No evaporation, infiltration or water withdrawal from the ponds. In a real pond, evaporation and seepage would draw both down further between storms.
- The catchments are fully paved, with no infiltration, so all rain except depression storage becomes runoff.
- Downstream effects are not modelled: the stream is a fixed head, so the benefit of releasing water at 200 m³/day in place of spilling at over 4,000 m³/day is visible only in the flow rates.
