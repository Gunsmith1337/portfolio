---
layout: project
title: Refrigerator Design
description: Basic refrigerator refrigerant problem.
technologies: [Desmos]
image: /assets/26refrigerator/r1234yf.png
---
In 2026, I was assigned a thermodynamics problem regarding the performance of a hypothetical refrigerator if it was swapped from R-134a to R-1234yf. 

To start, I was given the values of the refrigerator when working with R-134a. I was also given a copy of the R-1234yf tables found in the 2025 ASHRAE Handbook—Fundamentals (SI Edition) (user-provided spreadsheet). 
I was also provided this diagram:
<img src="{{ "/assets/26refrigerator/given_diagram.svg" | relative_url }}" width="500">  
with the refrigerant following the sequence $1 \to 2 \to 3 \to 4 \to 1$.

This problem also came with multiple assumptions:

* The refrigerator operates in steady state.
* Negligible pressure is lost in the evaporator, condenser, & connecting lines.
* Saturated vapor enters the compressor (zero suction superheat).
* Saturated liquid leaves the condenser (zero liquid subcooling).
* The expansion valve is isenthalpic: $h_4 = h_3$.
* Compressor isentropic efficiency is $75\%$ for both refrigerants.
* Kinetic and potential energy changes are negligible.

With these assumptions in mind, I was given the first task of finding the evaporator pressure ($P_1$) at $T_1 = 5^\circ C$.
Since we assume that saturated vapor enters the compressor and no pressure is lost in the connecting lines, the vapor exiting the evaporator should also be a saturated vapor. So, from looking in the tables, I found that (**A.1**) $P_1 = P_4 = P_{sat}\left(5^\circ C\right) = 3.73$ bar.

Using a similar method as before, we can also find the condenser pressure to be (**A.2**) $P_2 = P_3 = P_{sat}\left(50^\circ C\right) = 13.02$ bar.

Now that we have both the compressor and evaporator pressure, we can find the compressor pressure ratio (**A.3**) $r_p = \frac{P_2}{P_1} = \frac{13.02}{3.73} = 3.49061662198 \approx 3.491$. Comparing this with $r_{p134a} = 3.64$, we can see that these pressures are very similar, with only a 
$\frac{\|r_{p134a}-r_{p}\|}{r_{p134a}} = \frac{\|3.64-3.491\|}{3.64} = 0.04104 = 4.10\% $ decrease in pressure ratio.

The next step in this analysis is to find the four thermodynamic states during each process. For states 1 and 3, we can just look them up on the table since we know $x_1 = 1.00$ and $x_3 = 0.00$. Therefore, state 1 has (**B.1**):
* $h_1 = h_g\left(5^\circ C\right) = 366.5200 \frac{\text{kJ}}{\text{kgK}}$,
* $s_1 = s_g\left(5^\circ C\right) = 1.5987 \frac{\text{kJ}}{\text{kgK}}$,
* $v_1 = v_g\left(5^\circ C\right) = 0.0482 \frac{\text{m}^3}{\text{kg}}$.

and state 3 has (**B.2**) $h_3 = h_f\left(50^\circ C\right) = 269.8500 \frac{\text{kJ}}{\text{kgK}}$. 

Since the expansion valve is isenthalpic, we also end up with (**B.3**) $h_4 = h_3 = 269.8500 \frac{\text{kJ}}{\text{kgK}}$.


