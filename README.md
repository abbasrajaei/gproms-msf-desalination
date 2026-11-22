# Modelling and Simulation of Multi-Stage Flash Desalination Using gPROMS

**Abbas Rajaei** · MSc Advanced Chemical Engineering · University of Bradford · **January 2024**  
**Coursework:** Desalination Technology (CPE7004-B), Individual Coursework 2

**[Read the complete submitted coursework report (PDF)](report/MSF_Desalination_gPROMS_Coursework.pdf)**

## Overview

This coursework investigated the modelling and operating behaviour of a **once-through multi-stage flash (OT-MSF) desalination process** using gPROMS. The main work involved steady-state mass and energy balances, analysis of stage number and heat-transfer area, assessment of annualised costs, and dynamic simulation of temperature disturbances. A separate task compared reverse-osmosis model predictions with experimental laboratory results.

The report contains the calculation methods, simulation results, model assumptions and references. This repository presents the submitted PDF and selected figures; the original executable gPROMS model files are **not available here**.

## 1. Steady-state MSF model

The work defined mass and energy balance equations for the flash stages, condenser and brine heater, with relationships for distillate production, brine salinity and heat-transfer driving force. A degrees-of-freedom analysis gave **N + 13** remaining specifications for N stages under the equation-and-variable count used in the report; the three-stage example therefore required **16 specifications**.

The gPROMS model was used to analyse the influence of **stage count (N = 1–6)** on heat recovery and steam consumption for a nominal fixed freshwater production of **1.2 kg/s**. The performance ratio (PR, equivalent to gain output ratio in this context) was defined as freshwater mass flow divided by heating-steam mass flow.

![Simulation result: performance ratio increases with number of stages](assets/performance-ratio-vs-stages.png)

*Figure 4 of the submitted report (page 8): relationship between stage count and performance ratio.*

| Number of stages | Performance ratio | Steam consumption (kg/s) | Total heat-transfer area (m²) | Total annualised cost (reported units) |
|---:|---:|---:|---:|---:|
| 1 | 0.840 | 1.416 | 372.22 | 2.03 × 10⁶ |
| 2 | 0.960 | 1.247 | 244.10 | 2.56 × 10⁶ |
| 3 | 1.136 | 1.055 | 211.06 | 3.18 × 10⁶ |
| 4 | 1.399 | 0.857 | 203.80 | 3.60 × 10⁶ |
| 5 | 1.824 | 0.657 | 214.11 | 4.26 × 10⁶ |
| 6 | 2.620 | 0.456 | 253.38 | 4.76 × 10⁶ |

*Values reproduced from Table 2 of the coursework (page 11). The report does not clearly identify a currency for the cost values, so none is assigned here.*

## 2. Stage-number assessment and engineering trade-off

The simulation indicated that greater stage count improved heat recovery and reduced heating-steam demand, but it also increased the **total annualised cost** under the selected costing assumptions. The minimum reported total heat-transfer area was at **four stages (203.8 m²)**. Moving from four to five stages increased the performance ratio from **1.399 to 1.824 (about 30%)**, while the total area rose from **203.8 to 214.11 m² (about 5%)**.

![Simulated total heat-transfer area versus number of stages](assets/heat-transfer-area-vs-stages.png)

*Figure 8 of the report (page 11): total surface area as a function of stage count.*

On this performance-versus-area basis, the report selected **five stages**. This was **not** the minimum-TAC choice: the reported annualised cost increased from 3.60 × 10⁶ at four stages to 4.26 × 10⁶ at five stages. The conclusion therefore depends on the selected design objective and assumptions rather than establishing a universal optimum.

## 3. Dynamic simulations and process behaviour

Dynamic gPROMS simulations were used to investigate the response of a one-stage system to temperature changes:

- **Seawater temperature:** a 24 °C base case was changed to **18 °C after 30 minutes** and **28 °C after 60 minutes**, representing colder and warmer inlet conditions. The reported responses included brine and cooling-water flow, steam requirement, temperatures and performance ratio.
- **Top-brine temperature (TBT):** a separate disturbance increased TBT from **90 °C to 92 °C**, and the transient responses of flow, temperature and performance ratio were examined.

![Dynamic response of brine flow to seawater temperature changes](assets/seawater-temperature-dynamic-response.png)

*Figure 12 of the coursework (page 17): simulated brine-flow response to changes in seawater temperature.*

The report also discusses why fouling and non-condensable gases reduce heat-transfer performance in MSF equipment, and reviews published comparisons of control strategies such as PID and Generic Model Control. **These literature comparisons are not presented as controllers developed or implemented in this coursework.**

## 4. Additional reverse-osmosis modelling task

The coursework's first question compares gPROMS predictions of permeate flow and salinity changes against laboratory measurements for a reverse-osmosis system. The report discusses reduced permeate flow with increasing feed concentration and notes discrepancies between the simulated and measured permeate-side quantities. This is an additional part of the coursework, separate from the OT-MSF simulations.

## Software, deliverables and boundaries

**Software used:** gPROMS.  
**Analysis covered:** steady-state process balances, parametric stage studies, techno-economic trade-offs based on the report's assumptions, dynamic disturbance simulation and comparison with laboratory observations.

```text
gproms-msf-desalination/
├── README.md
├── report/
│   └── MSF_Desalination_gPROMS_Coursework.pdf
└── assets/
    ├── performance-ratio-vs-stages.png
    ├── heat-transfer-area-vs-stages.png
    └── seawater-temperature-dynamic-response.png
```

**Document note:** This is an academic coursework submission, not a journal publication or a fully reproducible software repository. The public-facing PDF retains the submitted technical content but has the university student number removed from its cover page for privacy. The report includes the original coursework analysis and clearly cited literature figures.

