---
layout: project
title: "Automobile A/C Redesign: R-134a to R-1234yf"
permalink: /r1234yf-ac-redesign/
image: /assets/images/Refrigeration-cycle.png
---

MAE 2210 portfolio project

## Objective

Convert an automobile air-conditioning system from R-134a to R-1234yf while keeping 6.50 kW of cooling, a 5 °C evaporator and a 50 °C condenser. Compressor isentropic efficiency is 0.75. There is no superheat or subcooling.

## Cycle processes

- **1→2, compressor:** raises the vapor to condenser pressure.
- **2→3, condenser:** rejects heat at constant pressure, leaving saturated liquid.
- **3→4, expansion valve:** drops pressure at constant enthalpy.
- **4→1, evaporator:** boils the refrigerant, absorbing cabin heat.

## Pressures

- P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = 3.731 bar
- P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = 13.023 bar
- Pressure ratio = 13.023 / 3.731 = 3.49

## State calculations

- x<sub>4</sub> = (269.85 − 206.51) / 160.01 = 0.396
- s<sub>2s</sub> = s<sub>1</sub> = 1.5987 < s<sub>g</sub> = 1.6092, so state 2s is inside the dome
- x<sub>2s</sub> = (1.5987 − 1.2312) / 0.3780 = 0.9722
- h<sub>2s</sub> = 269.85 + 0.9722 × 122.13 = 388.59 kJ/kg
- h<sub>2</sub> = 366.52 + (388.59 − 366.52) / 0.75 = 395.94 kJ/kg
- T<sub>2</sub> = 50 + 5 × (395.94 − 392.0) / (398.3 − 392.0) ≈ 53.1 °C (13 bar table)

| State | Description       | P (bar) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|-------|-------------------|---------|--------|-----------|-------------|-----------|
| 1     | Saturated vapor   | 3.731   | 5      | 366.52    | 1.5987      | 0.048235  |
| 2s    | Mixture x=0.972   | 13.023  | 50     | 388.59    | 1.5987      | -         |
| 2     | Superheated       | 13.023  | 53.1   | 395.94    | 1.621       | -         |
| 3     | Saturated liquid  | 13.023  | 50     | 269.85    | 1.2312      | -         |
| 4     | Mixture x=0.3959  | 3.731   | 5      | 269.85    | -           | -         |

## Performance

- q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 96.67 kJ/kg
- Mass flow = 6.50 / 96.67 = 0.06724 kg/s
- Compressor power = 0.06724 × (395.94 − 366.52) = 1.978 kW
- COP<sub>R</sub> = 6.50 / 1.978 = 3.29
- Condenser heat rejection = 6.50 + 1.978 = 8.48 kW
- Inlet volume flow = 0.06724 × 0.048235 = 0.003243 m³/s = 11.68 m³/h

## Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| COP | 3.63 | 3.29 | −9.6% |
| Heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

Discharge enthalpies are 286.22 (R-134a) and 395.94 kJ/kg (R-1234yf). The tables use different reference points, so these should not be compared directly.

## Engineering discussion

At equal speed and volumetric efficiency, the compressor needs about 14.6% more displacement. R-1234yf has a smaller refrigeration effect, so about 34% more mass must circulate. Its denser suction vapor only partly offsets this. The expansion valve must pass the larger flow with a slightly smaller pressure drop (9.29 vs. 9.56 bar), so it needs resizing or retuning. Compressor power rises, COP falls, and the condenser should be checked for the slightly higher heat load.

## Note on the baseline

The R-134a values are those supplied with the assignment. The evaporator-side values appear to correspond to 6 °C rather than 5 °C, which would affect the comparison.
