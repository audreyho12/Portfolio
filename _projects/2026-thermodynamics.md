---
layout: project
title: Thermodynamics Problem
description: Redesign an automobile air-conditioning system to use R-1234yf instead of R-134a
technologies: Thermodynamics, Refrigeration cycles, Property tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-cover.jpg
imagealt: schematic
---

**Description**
An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, a complete R-134a baseline is specified. You will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system. The purpose is to determine what changes when the refrigerant is changed, even though the required cooling service remains the same technologies

**R-1234yf state table**

| State | Description | P (bar abs) | T (°C) / Phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) | Quality, x |
|---|---|---|---|---|---|---|---|
| 1 | Compressor inlet | 3.73 | 5, saturated vapor | 366.52 | 1.5987 | 0.0482 | 1 |
| 2s | Isentropic compressor outlet | 13.02 | 50, saturated mixture (inside dome) | 388.58 | 1.5987 | – | 0.972 |
| 2 | Actual compressor outlet | 13.02 | Superheated vapor | 395.93 | – | – | – |
| 3 | Condenser outlet | 13.02 | 50, saturated liquid | 269.85 | – | – | 0 |
| 4 | Expansion-valve outlet | 3.73 | 5, saturated mixture | 269.85 | – | – | 0.396 |


| Quantity | Equation | Result |
|---|---|---|
| Refrigeration effect, qₑ | h₁ − h₄ | 96.67 kJ/kg |
| Mass flow rate, ṁ | Q̇ₑ / qₑ = 6.50 / 96.67 | 0.067 kg/s |
| Compressor power, Ẇc | ṁ(h₂ − h₁) | 1.978 kW |
| Cooling COP | Q̇ₑ / Ẇc | 3.29 |
| Condenser heat rejection, Q̇c | Q̇ₑ + Ẇc | 8.478 kW |
| Compressor inlet volume flow, V̇₁ | ṁv₁ | 0.00324 m³/s (11.66 m³/h) |


**Comparison table containing R-134a and R-1234yf performance quantities**

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure | 3.626 | 3.73 | +0.105 bar (+2.9%) |
| Condenser pressure | 13.189 | 13.02 | −0.166 bar (−1.3%) |
| Compressor pressure ratio | 3.64 | 3.49 | −0.15 (−4.0%) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.067 | +33.1% |
| Compressor power (kW) | 1.79 | 1.978 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.37% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |
| Compressor inlet volume flow (m³/s) | 0.002830 | 0.00324 | +14.5% |
| Required compressor displacement ratio, V_d,yf / V_d,134a | 1.00 | 1.145 | +14.5% |

**Discussion**

Switching from R-134a to R-1234yf keeps the same 6.50 kW of cooling at the same 5 °C evaporator and 50 °C condenser temperatures, but the cycle behaves differently. To have same cooling effect, the refrigerant mass flow rate must increase by about 33% across a slightly smaller pressure difference, so the enterance/exit must be resized.

R-1234yf vapor is denser at the compressor inlet, which offsets part of the mass-flow increase. Even so, the inlet volumetric flow rises by about 14.5%. At the same speed and volumetric efficiency, the compressor needs about 1.145 times the original displacement, which means a higher operating speed. Compressor power rises about 10.5% (1.79 → 1.978 kW), so the cooling COP drops from 3.63 to 3.29 (about −9.4%). The extra power must be supplied.

Condenser heat rejection increases by about 2.3% because of the added compressor work, so the condenser needs slightly more capacity. Operating pressures barely change: evaporator pressure rises 0.105 bar, condenser pressure falls 0.166 bar, and the pressure ratio falls from 3.64 to 3.49. The existing pressure therefore remain similar.


![Calculations page 1]({{ "/assets/images/thermo1.png" | relative_url }})

![Calculations page 2]({{ "/assets/images/thermo2.png" | relative_url }})
