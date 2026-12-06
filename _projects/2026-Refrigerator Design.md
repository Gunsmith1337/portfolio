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
<img src="{{ "/assets/26refrigerator/given_diagram.svg" | relative_url }}" width="500">{: .diagram}  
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
Since we assume that saturated vapor enters the compressor and no pressure is lost in the connecting lines, the vapor exiting the evaporator should also be a saturated vapor. So, from looking in the tables, I found that (**A.1**{: .text-cyan}) $P_1 = P_4 = P_{sat}\left(5^\circ C\right) = 3.73$ bar.

Using a similar method as before, we can also find the condenser pressure to be (**A.2**{: .text-cyan}) $P_2 = P_3 = P_{sat}\left(50^\circ C\right) = 13.02$ bar.

Now that we have both the compressor and evaporator pressure, we can find the compressor pressure ratio (**A.3**{: .text-cyan}) $r_p = \frac{P_2}{P_1} = \frac{13.02}{3.73} = 3.49061662198 \approx 3.491$. Comparing this with $r_{p134a} = 3.64$, we can see that these pressures are very similar, with only a 
$\frac{\|r_{p134a}-r_{p}\|}{r_{p134a}} = \frac{\|3.64-3.491\|}{3.64} = 0.04104 = 4.10\% $ decrease in pressure ratio.

The next step in this analysis is to find the four thermodynamic states during each process. For states 1 and 3, we can just look them up on the table since we know $x_1 = 1.00$ and $x_3 = 0.00$. Therefore, state 1 has (**B.1**{: .text-cyan}):
* $h_1 = h_g\left(5^\circ C\right) = 366.5200 \frac{\text{kJ}}{\text{kg}}$,
* $s_1 = s_g\left(5^\circ C\right) = 1.5987 \frac{\text{kJ}}{\text{kgK}}$,
* $v_1 = v_g\left(5^\circ C\right) = 0.0482 \frac{\text{m}^3}{\text{kg}}$.

and state 3 has (**B.2**{: .text-cyan}) $h_3 = h_f\left(50^\circ C\right) = 269.8500 \frac{\text{kJ}}{\text{kgK}}$. 

Since the expansion valve is isenthalpic, we also end up with (**B.3**{: .text-cyan}) $h_4 = h_3 = 269.8500 \frac{\text{kJ}}{\text{kg}}$. We can then use $P_4 = P_1$ to find $h_f\left(5^\circ C\right) = 206.5100 \frac{\text{kJ}}{\text{kg}}, h_g\left(5^\circ C\right) = 366.5200 \frac{\text{kJ}}{\text{kgK}}$. Then, we can use $x_{4}=\frac{h_{4}-h_{f}\left(5^\circ C\right)}{h_{g}\left(5^\circ C\right)-h_{f}\left(5^\circ C\right)} = \frac{\left(296.85\right)-\left(206.51\right)}{\left(366.52\right)-\left(206.51\right)} = 0.564589713143 \approx 0.5646$.

For state 2, we must use the isentropic efficiency of $\eta_c = 0.75$. First, we find the isentropic enthalpy,(**B.4**{: .text-cyan}) $h_{2s}$, by setting $s_{2s} = s_1 = 1.5987 \frac{\text{kJ}}{\text{kgK}}$. $P_{2s} = P_2$, so we take $h_f\left(50^\circ C\right) = 269.8500 \frac{\text{kJ}}{\text{kg}}, h_g\left(50^\circ C\right) = 391.9800 \frac{\text{kJ}}{\text{kg}}$ and $s_f\left(50^\circ C\right) = 1.2312 \frac{\text{kJ}}{\text{kgK}}, s_g\left(50^\circ C\right) = 1.6092 \frac{\text{kJ}}{\text{kgK}}$. Using linear interpolation, we find that $h_{2s}=\frac{h_{g}\left(50^\circ C\right)-h_{f}\left(50^\circ C\right)}{s_{g}\left(50^\circ C\right)-s_{f}\left(50^\circ C\right)}\left(s_{2s}-s_{f}\left(50^\circ C\right)\right)+h_{f}\left(50^\circ C\right)$
$=\frac{\left(391.9800\right)-\left(269.8500\right)}{\left(1.6092\right)-\left(1.2312\right)}\left(s_{2s}-\left(1.2312\right)\right)+\left(269.8500\right)=388.5875\frac{\text{kJ}}{\text{kg}}$.
The isentropic efficiency of the compressor $\eta_c = 0.75 = \frac{h_{2s}-h_{1}}{h_{2}-h_{1}}$, so (**B.5**{: .text-cyan}) $h_{2}=h_{1}+\frac{h_{2s}-h_{1}}{\eta_{c}} =\left(366.52\right)+\frac{\left(388.5875\right)-\left(366.52\right)}{\left(0.75\right)} = 395.943333333 \approx 395.94 \frac{\text{kJ}}{\text{kg}}$

Now that we have the enthalpies at each state, we can calculate the performance of the system. The refrigeration effect, or our specific heat removed from the evaporator is (**C.1**{: .text-cyan}) $q_e = h_1 - h_4 = =\left(366.52\right)-\left(296.85\right)=69.67 \frac{\text{kJ}}{\text{kg}}$. Then, we can find our (**C.2**{: .text-cyan}) mass flow rate with $\dot{m}=\frac{ \dot{Q}\_e}{q_{e}}=\frac{\left(6.5\right)}{\left(69.67\right)}=0.0932969714368\approx0.0933 \frac{\text{kg}}{\text{s}}$. Next, we can find our power input for the compressor using (**C.3**{: .text-cyan}) $\dot{W}\_c = \dot{m}w_c = \dot{m}\left(h_{2}-h_{1}\right) = \left(0.0933\right)\left(\left(395.94\right)-\left(366.52\right)\right) = 2.745 \text{kW}$.

With both $\dot{Q}\_e$ and $\dot{W}\_e$, we can now take our (**C.4**{: .text-cyan}) coefficient of performance, $\beta = \frac{\dot{Q}\_e}{\dot{W}\_e}=\frac{\left(6.5\right)}{\left(2.745\right)}=2.368$.

Our condensor has a (**C.5**{: .text-cyan}) heat rejection rate of $\dot{Q}\_{c}=\dot{Q}\_{e}+\dot{W}\_{c} = \left(6.5\right)+\left(2.745\right) = 9.245 \text{kW}$.

The (**C.6**{: .text-cyan}) inlet volumetric flow rate of the compressor is $\dot{V}\_1 = \dot{m}v_1 = \left(0.0933\right)\left(0.0482\right)=0.004497 \frac{\text{m}^3}{s}$.

With all of our state values and system performances calculated, we can compare them with the R-134a values:
* (**D.1**{: .text-cyan}) $\frac{\left\|m_{r134a}-m_{r1234yf}\right\|}{mr_{134a}}=\frac{\left\|\left(0.05031\right)-\left(0.0933\right)\right\|}{\left(0.05031\right)}=0.8545=85.45\%$ increase in refrigerant mass flow rate.
* (**D.2**{: .text-cyan}) $\frac{\left\|V_{r134a}-V_{r1234yf}\right\|}{Vr_{134a}}=\frac{\|\left(10.19\right)-\left(0.004497\right)\left(3600\right)\|}{\left(10.19\right)}=\frac{\|\left(10.19\right)-\left(16.1892\right)\|}{\left(10.19\right)}=0.5887$$=58.87\%$ increase in volumetric flow rate.
* (**D.3**{: .text-cyan}) 
* (**D.4**{: .text-cyan}) 
* (**D.5**{: .text-cyan}) 
* (**D.6**{: .text-cyan}) 
* (**D.7**{: .text-cyan}) 
(**D.8**{: .text-cyan}) 


