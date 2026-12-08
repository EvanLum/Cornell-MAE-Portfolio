---
layout: project
title: Automobile Air-Conditioning System
description: Class project with thermodynamics
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/toyota-corolla.jpg
imagealt: Front view of a 2020 Toyota Corolla SE.
---

As part of a class project, I redesigned an automobile air-conditioning system to use a different refrigerant. The system is redesigned to use R-1234yf instead of R-134a. It functions as a replacement for the old system as it operates at the same evaporator temperature and provides the same cooling capacity. The results summarize how the system changes while the cooling service remains constant.

## R-1234yf Thermodynamic States

| Property | State 1 | State 2s | State 2 | State 3 | State 4 |
|:---|---:|---:|---:|---:|---:|
| Pressure (bar) | 3.73 | 13.02 | 13.02 | 13.02 | 3.73 |
| Temperature (°C) | 5 | 50 | — | 50 | 5 |
| Enthalpy (kJ/kg) | 366.5200 | 388.59 | 395.95 | 269.8500 | 269.8500 |
| Entropy (kJ/kg·K) | 1.5987 | 1.5987 | — | — | — |
| Specific volume (m³/kg) | 0.0482 | — | — | — | — |
| Quality | 1 | 0.97222 | — | 0 | 0.3958503 |

**State descriptions:**

- **State 1:** Saturated vapor, compressor inlet.
- **State 2s:** Saturated mixture, isentropic compressor outlet.
- **State 2:** Superheated vapor, actual compressor outlet.
- **State 3:** Saturated liquid, condenser outlet.
- **State 4:** Saturated mixture, expansion valve outlet.

All pressures are absolute.

## Performance Metrics

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator temperature (°C) | 5 | 5 | 0% |
| Condenser temperature (°C) | 50 | 50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.73 | +0.104 bar |
| Condenser pressure (bar abs.) | 13.189 | 13.02 | −0.1690 bar |
| Refrigeration effect (kJ/kg) | 129.20 | 96.6700 | — |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.0672 | +33.6% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.95 | — |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling coefficient of performance | 3.63 | 3.28 | −9.64% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.29% |
| Compressor inlet volumetric flow rate (m³/h) | 10.19 | 11.7 | +14.8% |
| Compressor pressure ratio | 3.64 | 3.491 | — |
| Expansion valve outlet quality | 0.329 | 0.3958503 | — |
| Required compressor displacement | — | — | +14.8% |

## Engineering Summary

The new refrigerant has a lower refrigeration effect per unit mass, and therefore it must have a 33.6% higher mass flow rate to keep up with the old design. Consequently, the compressor's volumetric displacement must rise by 14.8% to accommodate the changes, assuming constant rotational speed and volumetric efficiency. Valves must also be checked to ensure they can accommodate the increased flow rate, and the condenser needs to be able to reject 2.29% more heat. Additionally, the compressor requires a 10.6% increase in power. Overall, the design is less efficient, with the COP for cooling reduced by 9.64%.

## Calculations PDF

Calculations to obtain solutions are seen below.

<iframe
    src="{{ '/assets/pdfs/automobile-ac-calculations.pdf' | relative_url }}"
    width="100%"
    height="850"
    style="border: 1px solid #888; border-radius: 6px;"
    title="Automobile Air-Conditioning System Calculations">
</iframe>

[Download calculations (PDF)]({{ '/assets/pdfs/automobile-ac-calculations.pdf' | relative_url }})

---

*Image credit: [2020 Toyota Corolla SE](https://commons.wikimedia.org/wiki/File:2020_Toyota_Corolla_SE,_front_2.29.20.jpg) by [Kevauto](https://commons.wikimedia.org/wiki/User:Kevauto), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*
