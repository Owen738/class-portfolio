---
layout: project
title: Automobile Air-Conditioning Redesign
description: Thermodynamic Analysis
technologies:
featured: True   # change to true to always show this project on your home page
image: /assets/images/AC-system-diagram.png
imagealt: Diagram of AC system thermodynamic cycle.
---
## Introduction

The objective of this project was to evaluate the effects of changing the refrigerant in an automobile air-conditioning system, while preserving the opperating requirements of the original system listed below:

- Evaporator cooling capacity: 6.5Kw
- Evaporator saturation temperature: 5C
- Condenser saturation temperature: 50C
- Compressor inlet superheat: 0K
- Condenser outlet subcooling: 0K
- Compressor isentropic efficiency: 0.75
- Expansion valve: Isenthalpic

The following assumptions are made for the analysis:

- Steady state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated vapor enters the compressor (zero suction superheat).
- The expansion valve is isenthalpic: h4 = h3.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.


## Pressure Calculations:

Evaporator pressure (Pe): Saturated R-1234yf at 5C, use saturated-temperature table.
- Pe = 3.72bar

Condensor pressure (Pc): Saturated R-1234yf at 50C, use saturated-temperature table.
- Pc = 13.02bar

Compressor ratio (rc):
- rc = Pc/Pe = 3.491


## R-1234yf State Table

![R-1234yf thermodynamic state table]({{ '/assets/images/Thermo-State-Table.png' | relative_url }})

*Table 1. Thermodynamic properties of R-1234yf at each state. State 2s is the ideal isentropic compressor outlet.*


## Property Calculations

![Handwritten calculations for refrigerant mass flow, compressor power, cooling COP, condenser heat rejection, and compressor inlet volumetric flow]({{ '/assets/images/Thermo-calculations.jpg' | relative_url }})

*Figure 1. R-1234yf performance calculations.*


## Refrigerant Comparison

The R-1234yf results are compared with the supplied R-134a baseline below. Percentage changes are calculated relative to the original R-134a system.


![Performance comparison of R-134a and R-1234yf, including net and percentage changes]({{ '/assets/images/Thermo-quantity-comp.png' | relative_url }})

*Table 2. Performance comparison between the original and redesigned refrigeration systems.*


## Engineering Discussion

The R-1234yf air conditioning system has the same cooling capacity as the R-134a system, several differences must by made to the system to preserve this. The refrigeration effect decreases by 25.18%, meaning that the mass flow rate of refrigerant must increase by 33.65% in order to preserve the fixed performance quantities. This means that the volumetric flow rate must increase by 14.52% and corespondingly, the compressor displacement increases by 14.52%. Additionally, the compressor must be supplied 10.61% more power and must reject 2.29% more heat, which may mean the condenser needs to be physically redesigned to better accommodate heat transfer. Finally, the evaporator will experience 2.87% more pressure, so physical design changes may be necessary for the stability of the evaporator.