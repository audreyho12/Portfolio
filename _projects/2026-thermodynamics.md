---
layout: project
title: Thermodynamics Problem
description: An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, a complete R-134a baseline is specified. You will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system. The purpose is to determine what changes when the refrigerant is changed, even though the required cooling service remains the same technologies
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo1.pdf
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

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
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +0.105 bar (+2.9%) |
| Condenser pressure (bar abs) | 13.189 | 13.02 | −0.166 bar (−1.3%) |
| Compressor pressure ratio | 3.64 | 3.49 | −0.15 (−4.0%) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.067 | +33.1% |
| Compressor power (kW) | 1.79 | 1.978 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.37% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |
| Compressor inlet volume flow (m³/s) | 0.002830 | 0.00324 | +14.5% |
| Required compressor displacement ratio, V_d,yf / V_d,134a | 1.00 | 1.145 | +14.5% |

![Calculations page 1](/assets/images/thermo1.pdf)

![Calculations page 2](/assets/images/thermo2.pdf)