---
layout: project
title: Torque Wrench 
description: 
image: /assets/images/page-001-image-01.png
technologies: Ansys Mechanical, Matlab 
category: class
---
## 5.1 The Baseline Design
For this project I was asked to design a torque wrench to meet these requirements and checked them with each design change via a matlab script I wrote:

* **Design Requirements:** Static safety factor `Xo >= 2.0`, fracture safety factor `XK >= 2.0`, fatigue safety factor `XS >= 1.5`, and minimum tip deflection `delta >= 1.0 in` using normalized 4340 low alloy steel (`E = 29.7e6 psi`, `nu = 0.29`, `Su = 167 ksi`, `KIC = 51.9 ksi*sqrt(in)`, `S_fatigue = 68.5 ksi`, `rho = 0.285 lb/in^3`, cost = `$0.889/lb`) at baseline parameters `M = 600 in-lbf`, `L = 19 in`, `h = 0.33 in`, `b = 0.80 in`, crack depth `a = 0.04 in`, and geometry factor `Y = 1.12`.
* **Beam Mechanics:** Computed tip load (`P = M/L`), moment of inertia (`I = b*h^3/12`), maximum bending stress (`sigma_max = M*(h/2)/I`), and tip deflection (`delta = P*L^3/(3*E*I)`) for a rectangular cantilever beam.
* **Static, Fracture, and Fatigue Checks:** Evaluated static safety factor (`Xo = Su / sigma_max`), edge-crack stress intensity factor (`KI = Y * sigma_max * sqrt(pi * a)`) and fracture safety factor (`XK = KIC / KI`), and fatigue safety factor (`XS = S_fatigue / sigma_a` with `sigma_a = sigma_max`).
* **Weight, Cost, and Dimension Search:** Calculated beam volume (`L*b*h`), weight (`volume * rho`), and material cost (`weight * cost`), checked pass/fail criteria, and swept handle length (`10:0.5:30 in`), beam depth (`0.10:0.01:0.60 in`), and beam width (`0.80:0.05:2.00 in`).

### 5.1.1 Results

Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point:

* **Deflection:** `1.130 in`
* **Stress:** `45.06 ksi`

Results from FEM calculation of base design. From the FEM, find the maximum normal stress (anywhere) and deflection of the load point:

![Total Deformation FEM](/fa25-portfolio-Lydia754/assets/images/page-001-image-01.png){: style="max-width: 350px; height: auto;" }

* **Deflection at loading point:** `0.196 in`
* **Max Normal Stress:** `1.3295e8 Pa` (`19.283 ksi`)

![Stress FEM](/fa25-portfolio-Lydia754/assets/images/page-001-image-02.png){: style="max-width: 350px; height: auto;" }

### 5.1.2 Questions

1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?
The FEA maximum normal stress (19.28 ksi) is significantly lower than the hand-calculated bending stress (45.06 ksi). This happens because applying the force across the bottom face and modeling the 3D drive head and fillets reduces the effective bending moment and increases local cross-sectional stiffness compared to a uniform beam with a tip load.

2. How do the FEM and hand calculated displacements compare? If they differ, why?

The FEA deflection at the load point (0.196 in) is much smaller than the hand-calculated deflection (1.130 in). Fixing all non-fillet drive faces and stiffening or shortening the effective lever arm increases stiffness relative to the simplified beam formula. There could also be oversimplifications from creating a custom material in ansys as alloy steel 4340 was not an option in premade material profiles.

**5.2 Your Design**
*5.2.1 Results*
1. Image(s) of CAD model. Must show all key dimensions.

%% 2. DESIGN PARAMETERS

<table> <tbody> <tr><td>M = 600;</td><td>% Applied torque (in-lbf)</td></tr> <tr><td>L = 19;</td><td>% Handle length (in)</td></tr> <tr><td>h = 0.33;</td><td>% Beam depth (in)</td></tr> <tr><td>b = 0.80;</td><td>% Beam width (in)</td></tr> </tbody> </table>
![Figures]({{ "/assets/images/page-003-image-01.png" | relative_url }}){: style="max-width: 350px; height: auto;" }
![Figures]({{ "/assets/images/page-003-image-02.png" | relative_url }}){: style="max-width: 350px; height: auto;" }
![Figures]({{ "/assets/images/page-004-image-01.png" | relative_url }}){: style="max-width: 350px; height: auto;" }


2. Describe material used and its relevant mechanical properties.

Material used is Low Alloy Steel AlSl 4340, Normalized - from Granta

E = 29.7e6;% Young's modulus (psi)

nu = 0.29;% Poisson's ratio

su = 167e3;% Tensile strength (psi)

KIC = 51.9e3;% Fracture toughness (psi*sqrt(in))

sfatigue = 68.5e3;% Fatigue strength (psi)

rho = 0.285;% Density (lb/in^3)

cost = 0.889;% Material cost ($/lb)

Diagram communicating how loads and boundary conditions were applied to your FEM model.
Fixed support on all faces of drive not including fillets, force applied on bottom face
![Figures]({{ "/assets/images/page-005-image-01.png" | relative_url }}){: style="max-width: 350px; height: auto;" }
![Figures]({{ "/assets/images/page-006-image-01.png" | relative_url }}){: style="max-width: 350px; height: auto;" }


4. Contour plot of maximum normal stress from FEM
![Figures]({{ "/assets/images/page-006-image-02.png" | relative_url }}){: style="max-width: 350px; height: auto;" }
Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection

![Figures]({{ "/assets/images/page-007-image-01.png" | relative_url }}){: style="max-width: 350px; height: auto;" }


Deflection at loading point: 0.196 in

Max Normal Stress: 1.3295e8 Pa : 19.283 Ksi
![Figures]({{ "/assets/images/page-007-image-02.png" | relative_url }}){: style="max-width: 350px; height: auto;" }


Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.
Volume: 5.016 in^3

Weight: 1.430 lb

Material cost: $1.27

Recyclability: fully recyclable (40% currently recycled)

Machining: average (slower cutting speeds than aluminum, standard tools)

Corrosion resistance: slightly susceptible

5.2.2 Reflection
What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?
Cost of manufacturing processes

Comfort of use particularly if the handle design should be changed to better fit hand shape

Speed to manufacture (include labor costs beyond current raw material costs)

Cost to set up manufacturing at large scale

What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?
I would like to learn more about costs to manufacture at scale, how much demand there is (because amount to be manufactured could impact what manufacturing method is chosen), and more about different manufacturing choices at large scale.

Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?
I would look through ASTM standards and Granta for additional details on testing and material properties.

As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?
I plan to continue to study through online courses to keep up with advancements in technologies as well as reading news of industry changes.
