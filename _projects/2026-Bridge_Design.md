---
layout: project
title: Bridge Design
description: Simple truss bridge design bending problem.
technologies: [Microsoft Paint]
image: /assets/26bridge/initial_fbd.png
---
In 2026, I was tasked with designing a bridge. To start, I drew the initial diagram (seen on the left) for a hypothetical bridge after reading the given parameters and requirements:

* $L=12$m, $h=2.0-3.0$m, $w=2.0$m
* Maximum vertically distributed load of $F_{people}=30 \mathrm{kN}$, $\eta_{min}=2.0$, $y_{max}=0.025 \mathrm{m}$, pin & roller, and planar, pin-jointed truss. 
* Loading must be symmetrical to two longitudinal trusses. 
* Self weight of truss must be included in final design. 
* Design is rigid, constructed from straight members connected by idealized pin joints, and symmetrical about the centerline. 

I decided that a simpler bridge with more easily analyzable components would be ideal for this task. Therefore, I drew up this altered diagram (with $+y$ in the upwards direction, $+x$ in the rightwards direction, and $+z$ being a counterclockwise moment). This design is known as a Warren truss. For this problem, we will select $h = 2.0\mathrm{m}$:
<img src="{{ "/assets/26bridge/initial_truss_fbd.png" | relative_url }}" width="550">  
With our bridge design set, it would now be time to analyze the actual bridge.
The first step is to draw a free body diagram of the overall bridge. This will allow us to find the forces located at the ends of the bridge. Since we are analyzing the overall FBD for just the reactions at the supports, we can also simplify the distributed load to a single point force ($F = \int_{0}^{L}w\left(x\right)dx=L\left(w_{0}+w_{g}\right)$) located at the center of the bridge. However, we need to account for the fact that there are actually two trusses (and that I only drew the side view of a single truss), with a second one sharing the distributed load on the other side of the bridge. Therefore, we let $2F = \int_{0}^{L}w\left(x\right)dx=L\left(w_{0}+w_{g}\right)$, or $F = \left(\frac{1}{2}\right) \int_{0}^{L}w\left(x\right)dx= \frac{L}{2}\left(w_{0}+w_{g}\right)$ in:
<img src="{{ "/assets/26bridge/second_truss_fbd.png" | relative_url }}" width="550">
From here, we can see that $\sum F_{x}=0=A_{x}$ and $\sum F_{y}=0=A_{y}+C_{y}-F$, so $A_{y} = F - C_{y}$. 

Furthermore, analyzing the moment at $A$ yields $\sum M_{A}=0=\left(\frac{L}{2}\right)F-LC_{y}\to C_{y}=\frac{F}{2}$. 

Therefore, we also get $A_y = F - C_y = F - \frac{F}{2} = \frac{F}{2}$, and that $A_y = C_y$.

The next step is to perform method of joints. In order to do this, the distributed load must be converted into point loads acting on each of the joints on the bottom of the truss bridge. This looks something like:
<img src="{{ "/assets/26bridge/third_truss_fbd.png" | relative_url }}" width="550">  

In this case, $f = \left(\frac{L}{6}\right)w = \frac{F}{6}$. Each force also only acts on the bottom layer, intended to be the "walkway" of the bridge. Adding in our external supports, we get a free body diagram like:
<img src="{{ "/assets/26bridge/fourth_truss_fbd.png" | relative_url }}" width="550">  

Method of joints is a tedious and bothersome process. Instead of fully going into the details here, we will cover some cases, then skip to the results.

Starting at pin A, we observe a sum of forces $\sum F_{Ay}=\frac{F}{2}-\frac{f}{2}+F_{AH}\sin\left(\theta\right)=0$. This gives us $\frac{6f}{2}-\frac{f}{2}+F_{AH}\left(\frac{2}{\sqrt{5}}\right)=\frac{5f}{2}+F_{AH}\left(\frac{2}{\sqrt{5}}\right)$, which then gives us $F_{AH}=-\frac{5\sqrt{5}}{4}f$, which we immediately apply in $\sum F_{Ax}=A_{x}+F_{AG}+F_{AH}\cos\left(\theta\right)=0=\left(0\right)+F_{AG}+\left(-\frac{5\sqrt{5}}{4}f\right)\left(\frac{1}{\sqrt{5}}\right)$, giving us $F_{AG}=\frac{5}{4}f$.

At pin F, we use vertical equilibrium $\sum F_{Fy} = F_{AH}\sin\left(\theta\right)-F_{HG}\sin\left(\theta\right) = 0$ to get $F_{HG}=-F_{AH}=\frac{5\sqrt{5}}{4}f$. Horizontal equilibrium then gives us $F_{HF} = -\frac{5}{2}f$.

We can continue iterating down this line and also observing that we can use symmetry to reduce our work; member $AH$ has the same dimensions and loading conditions as $MB$, so $F_{AM} = F_{MB}$, and so on. We eventually get a results outcome that looks like:
$F_{AG} = \frac{5}{4}f $, 
$F_{GE} = \frac{13}{4}f $, 
$F_{EC} = \frac{17}{4}f $, 
$F_{CJ} = \frac{17}{4}f $, 
$F_{JL} = \frac{13}{4}f $, 
$F_{LB} = \frac{5}{4}f $, 
$F_{HF} = -\frac{5}{2}f $, 
$F_{FD} = -4f $, 
$F_{DI} = -\frac{9}{2}f $, 
$F_{IK} = -4f $, 
$F_{KM} = -\frac{5}{2}f $, 
$F_{AH} = -\frac{5\sqrt{5}}{4}f $, 
$F_{HG} = \frac{5\sqrt{5}}{4}f $, 
$F_{GF} = -\frac{3\sqrt{5}}{4}f $, 
$F_{FE} = \frac{3\sqrt{5}}{4}f $, 
$F_{ED} = -\frac{\sqrt{5}}{4}f $, 
$F_{DC} = \frac{\sqrt{5}}{4}f $, 
$F_{CI} = \frac{\sqrt{5}}{4}f $, 
$F_{IJ} = -\frac{\sqrt{5}}{4}f $, 
$F_{JK} = \frac{3\sqrt{5}}{4}f $, 
$F_{KL} = -\frac{3\sqrt{5}}{4}f $, 
$F_{LM} = \frac{5\sqrt{5}}{4}f $, 
$F_{MB} = -\frac{5\sqrt{5}}{4}f$

Most of these forces are not particularly important. The main ones of importance are $F_{DI} = -\frac{9}{2}f$, which is the largest compression force, and $F_{EC} = F_{CJ} = \frac{17}{4}f$, which are the largest tension forces. We will keep in mind that $\sigma = \frac{F}{A}$, with $T_{max} = \frac{17}{4}f$.

The next step in this process is to perform virtual work to find the maximum bridge deflection. This is performed with the formula $1 \times \Delta = \sum_{i=1}^{n}\left(n_i\left(\delta L_i\right)\right)$. For truss members, $\delta L_i = \frac{N_iL_i}{A_iE_i}$, so $\Delta = \sum_{i=1}^{n}\left(n_i\left(\frac{N_iL_i}{A_iE_i}\right)\right)$, where 
* $1 =$ external vertical virtual unit load applied at the target joint, 
* $n =$ internal axial virtual force in each truss member due to the virtual unit load, $P_v = 1$,
* $N =$ axial force in each truss member due to the real loads $\sum P_i$,
* $\Delta =$ external joint displacement caused by the real loads.
* $\delta L =$ deformation of each truss member caused by the real loads.

To find the components of this equation, we now need to remove all external loads (our $f$'s) on the real system and apply a virtual unit load ($1$) on joint C directly downards.
Then, we need to run method of joints again to determine the internal virtual forces ($n_i$'s).
This new diagram looks like:
<img src="{{ "/assets/26bridge/fifth_truss_fbd.png" | relative_url }}" width="550">  

First, we find our reaction forces under the unit load, $1 \mathrm{kN}$. $\sum F_{x}=0=A_{x}\to A_{x}=0$. Next, $\sum M_{C}=0=\frac{L}{2}\left(C_{y}-A_{y}\right)$, so $C_{y}=A_{y}$. Then, $\sum F_{y}=0=C_{y}+A_{y}-1$$=2A_{y}-1$, so $A_{y}=\frac{1}{2} \mathrm{N},C_{y}=A_{y}=\frac{1}{2} \mathrm{N}$.

Now that we have our reactions, we can get started again on method of joints. Starting at point A (but also remembering that this applies to point B due to symmetry), $\sum F_{Ay}=A_{y}+F_{AH}\left(\frac{2}{\sqrt{5}}\right)=0$, so $F_{AH}=-A_{y}\left(\frac{\sqrt{5}}{2}\right)=-\frac{\sqrt{5}}{4}=F_{MB}$. $\sum F_{Ax}=F_{AH}\left(\frac{1}{\sqrt{5}}\right)+F_{AG}=0$, so $F_{AG}=-\left(-\frac{\sqrt{5}}{4}\right)\left(\frac{1}{\sqrt{5}}\right)=\frac{1}{4}=F_{LB}$.

Moving on to point H, we have $\sum F_{Hy}=-F_{AH}\sin\left(\theta\right)-F_{HG}\sin\left(\theta\right)=0$, so $F_{HG}=-F_{AH}=\frac{\sqrt{5}}{4}=F_{ML}$. $\sum F_{Hx}=-F_{AH}\left(\frac{1}{\sqrt{5}}\right)+F_{HG}\left(\frac{1}{\sqrt{5}}\right)+F_{HF}=0$, so $F_{HF}=\left(\frac{1}{\sqrt{5}}\right)\left(F_{AH}-F_{HG}\right)=\left(\frac{1}{\sqrt{5}}\right)\left(\left(-\frac{\sqrt{5}}{4}\right)-\left(\frac{\sqrt{5}}{4}\right)\right)=-\frac{1}{2}=F_{MK}$

For point G, we have $\sum F_{Gy}=F_{HG}\left(\frac{2}{\sqrt{5}}\right)+F_{GF}\left(\frac{2}{\sqrt{5}}\right)=0$, $F_{GF}=-F_{HG}=-\frac{\sqrt{5}}{4}=F_{LK}$. Then, $\sum F_{Gx}=-F_{AG}-F_{HG}\left(\frac{1}{\sqrt{5}}\right)+F_{GF}\left(\frac{1}{\sqrt{5}}\right)+F_{GE}=0$$=-\left(\frac{1}{4}\right)-\left(\frac{\sqrt{5}}{4}\right)\left(\frac{1}{\sqrt{5}}\right)+\left(-\frac{\sqrt{5}}{4}\right)\left(\frac{1}{\sqrt{5}}\right)+F_{GE}$, so $F_{GE}=\frac{3}{4}=F_{LJ}$.

At point F, $\sum F_{Fy}=-F_{GF}\left(\frac{2}{\sqrt{5}}\right)-F_{FE}\left(\frac{2}{\sqrt{5}}\right)=0$, so $F_{FE}=-F_{GF}=\frac{\sqrt{5}}{4}=F_{JK}$. $\sum F_{Fx}=-F_{HF}-F_{GF}\left(\frac{1}{\sqrt{5}}\right)+F_{FE}\left(\frac{1}{\sqrt{5}}\right)+F_{FD}$, so $F_{FD}=\left(-\frac{1}{2}\right)+\left(-\frac{\sqrt{5}}{4}\right)\left(\frac{1}{\sqrt{5}}\right)-\left(\frac{\sqrt{5}}{4}\right)\left(\frac{1}{\sqrt{5}}\right)=-1=F_{KI}$.

Skipping points E and D for brevity's sake because typing this is annoying, we have $F_{ED\ }=\ -\frac{\sqrt{5}}{4}=F_{JI}$, $F_{EC}=\frac{5}{4}=F_{JC}$, $F_{DC}=\frac{\sqrt{5}}{4}=F_{IC}$, and $F_{DI}=-\frac{3}{2}N$.

Now that we have our $n_i$ values, we can begin to calculate $\Delta$ in terms of $A_i$, $E_i$, and $f$. However, we will add on the additional assumption that the entire bridge is of a single uniform material ($\forall E_i, E_i = E$) and each member has the same cross sectional area ($\forall A_i, A_i = A$). The parameterization of this problem would be significantly more complex if these assumptions are not made. Running the summation on every force gave $\delta = \left(\frac{22.875f}{AE}\right)$. $f = \frac{F}{6} = \frac{15}{6} = 2.5 \mathrm{kN}$, so $\delta = \left(\frac{57.1875}{AE}\right) \leq y_{max}$.


For this task, we will parameterize the cross sectional area of the members. Therefore, we need to solve for $A$. Let $\Delta = y_{max} = 0.025 \mathrm{m}$: $A = \left(\frac{57.1875}{0.025E}\right) = \left(\frac{57187.5}{0.025E}\right)$ (converting kN to N). Now, we can choose a material. For this first calculation, we will use Structural Steel (ASTM-A36), with $\rho = 7860 \mathrm{\frac{kg}{m^3}}$, $\sigma_y = 400 \mathrm{mPa} = 400 \cdot 10^6 \mathrm{Pa}$, and $E = 200 \mathrm{GPa} = 200 \cdot 10^9 \mathrm{Pa}$. This gives us $A = 1.144 \cdot 10^{-5} \mathrm{m}^2$. Checking for maximum stress below $\frac{1}{\eta_{min}}$ of yield stress shows us that, with $T_{max} = \frac{17}{4}f$, $\sigma_{max} = \frac{\left(\frac{17}{4}f\cdot1000\mathrm{\frac{N}{kN}}\right)}{A} = 6.193 \cdot 10^8 \mathrm{Pa}$, which is significantly greater than $\sigma_y = 4 \cdot 10^8 \mathrm{Pa}$. Therefore, we need to determine our area based on stress instead of deflection if our material is structural steel. 

Stress is $\sigma = \frac{F}{A} = \frac{17}{4A}f$. With our $\eta_{min} = 2.0 = \frac{\sigma_y}{\sigma_{max}}$, we need a $\sigma_{max} = \frac{\sigma_y}{\eta_{min}} = 2.00 \cdot 10^8 \mathrm{Pa}$. However, what I didn't account for before was that $f$ is not constant; it also is based on area, because the weight of the bridge needs to be accounted for in the formula for the force exerted on the bridge. I will make the assumption that the weight of the bridge is constant and uniform across the entire length of the bridge in order to simplify the calculation. To find the weight of the bridge per unit length, $w_g$, we will start with the formula $\rho = \frac{m}{V}$. $V = A\sum l = A\left(12\sqrt{5}+11\left(2\right)\right) = AL_V$ and $F_g = mg \to m = \frac{F_g}{g}$, so $\rho = \left(\frac{F_{g}}{g}\right)\frac{1}{AL_V}$. We want $w_g = \frac{F_g}{L}$, so we rearrange the equation to find $F_{g}=AL_Vg\rho$, $w_g = \frac{F_g}{L} = \frac{AL_Vg}{L}$. Next, $F = \left(\frac{1}{2}\right)L\left(w_{0}+w_{g}\right) = \left(\frac{1}{2}\right)L\left(\frac{30}{L}\cdot10^{3}+AL_Vg\rho\right)$, and $f = \frac{F}{6}$, so $f = \frac{\left(\left(15\cdot10^{3}\right)+\left(\frac{L}{2}\right)\left(AL_Vg\rho\right)\right)}{6}$. Then, $\sigma_{max} = \frac{17f}{4A} =\frac{17\frac{\left(15\cdot10^{3}\right)+\left(\frac{L}{2}\right)\left(AL_Vg\rho\right)}{6}}{4A}$ $= \frac{17\frac{\left(15\cdot10^{3}\right)+\left(\frac{12}{2}\right)\left(A \left(48.83\right) \left(9.81\right)\left(7860\right)\right)}{6}}{4A}$ $=\frac{\left(\frac{17}{4}\left(15937.5+22590691.668A\right)\right)}{4A} = \frac{15937.5}{A}+16001739.9315$
Therefore, $A_{1}=\frac{15937.5}{\sigma_{max}-1.6\cdot 10^7} = 8.662 \cdot 10^{-5} m^2$, so the minimum cross sectional area for the critical members of the truss are $8.662 \cdot 10^{-5} m^2$.

Summary: For Structural Steel (ASTM-A36) on a Warren truss of height = 2.0 meters, the limiting factor is the yield stress of the steel under heavy pedestrian loading. Therefore, a cross sectional area of $8.662 \cdot 10^{-5} m^2$ is recommended for the members of the truss.