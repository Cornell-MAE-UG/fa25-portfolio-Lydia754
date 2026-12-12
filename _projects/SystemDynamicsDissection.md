---
layout: project
title: "SHOCKing Discoveries: Investigating the System Dynamics of a Shock Absorber"
course: "MAE 3260: System Dynamics"
authors: "Lydia Woodall & Emely Benavides"
image: /assets/images/mae3260-shock-page-003-image-01.png
category: class
---

**Course:** MAE 3260: System Dynamics  
**Authors:** Lydia Woodall & Emely Benavides  
**Topic of Interest:** Dissection of a Shock Absorber

## Abstract

In our final group work, we will be investigating the dynamics of a shock absorber and its role in controlling the oscillations of a vehicle's suspension system through a dissection. We chose this topic because of how critical its responsibilities are in passenger comfort, vehicle stability, and overall suspension performance. We will first be disassembling a shock absorber, identifying its major components, and examining how its internal mechanisms dissipate energy through damping. Using these observations, we will develop a mathematical model of the system using a second-order mass-spring-damper model, deriving its governing ODE, block diagram, and transfer function. From there, we will be investigating how different damping coefficients affect the system's dynamic response, looking at settling time, overshoot, and oscillations. We will finally be exploring the frequency response of the system and discussing how different parameters affect its performance when subjected to external disturbances, giving a comprehensive view of how shock absorbers work and what influences their design.

---

## Students & Roles

| Student | Task / Role |
| :--- | :--- |
| **Lydia** | Primarily focuses on detailing the dissection of the shock absorber, including documentation, identifying internal components, and explaining how they contribute to the system's damping behavior. Also explores the physical parameters relevant to the mathematical model and analyzes how its design influences performance. |
| **Emely** | Primarily focuses on the mathematical model and dynamic analysis of the shock absorber, including developing the governing ODE, deriving the transfer function and block diagram, and analyzing the effects of different damping coefficients through step and frequency responses. Also explores how the system's dynamic behavior relates to its mechanical design. |

### MAE 3260 Concepts & Skills Used

* Ordinary Differential Equations (ODEs)
* Transfer Functions (TFs)
* Block Diagrams
* Bode Plots
* Parameter Estimation
* Passive Design
* Feedback Control
* Step and Frequency Response

---

## Mechanical Dissection & System Overview

### Assembly Overview

![Image 1: Shock Absorber Before Disassembly](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-003-image-01.png){: style="max-width: 350px; height: auto;" }  
*Image 1: Shock Absorber Before Disassembly*

**Video 1:** [Shock Absorber Function Before Disassembly (`20261130_101850.mp4`)](https://drive.google.com/file/d/1TjM-sKeiVwxCe9fDu3tl9eriCy91Q6ua/view?usp=drive_link)

---

### Disassembled View & System Description

![Image 2: Exploded View (Disassembled)](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-004-image-01.png){: style="max-width: 350px; height: auto;" }  
*Image 2: Exploded View (Disassembled)*

**Video 2:** [Video of Piston Insides (`20261130_103358.mp4`)](https://drive.google.com/file/d/1N_e8fMCnyanveySluf9cpVkWteF5ylKT/view?usp=sharing)

This system primarily relies on a large spring (Component 7) running from the threaded ring (Component 8) to the bottom stopper where it sits in a recessed gap (Component 11). The threaded ring can be threaded up and down the threaded tube (Component 3) to adjust preload by restricting the resting length of the large spring. Inside the tube, a piston works to provide viscous damping. The piston stopper (Component 6) goes on one end of the threaded rod (Component 12), which is then held in place by a nut (Component 5).

As the ring is tightened by threading it down the threaded tube, the spring's initial compression increases, leading to a stiffer suspension preload—meaning the equilibrium point of the system and the spring force change due to preload, while the damping coefficient remains unchanged. The piston's range of motion is not limited since the lower side of the assembly is unconstrained; it simply takes more force to complete that same range of motion due to increased resistance from the compressed spring. The piston's damping is maintained by rubber gaskets preventing leakage of the internal lubricant at the edges of the threaded tube, along with threaded ends that maintain internal pressure.

---

### Internal Sealing & Piston Connection

![Gasket and threaded ring on threaded tube](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-005-image-01.png){: style="max-width: 350px; height: auto;" }  
*Gasket and threaded ring on threaded tube*

![Opened damper](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-005-image-02.png){: style="max-width: 350px; height: auto;" }  
*Opened damper*

The spring force is maintained by the bottom stopper interfacing with the ball joint attachment point on the end via a rectangular cutout and bump that fit closely together with a hinge to pry them apart. This keeps the piston and spring securely connected to each other and to the attachment point for the larger assembly that this shock is applied to.

![Piston connection to bottom ball joint](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-006-image-01.png){: style="max-width: 350px; height: auto;" }  
*Piston connection to bottom ball joint*

The overall system has variable spring preload by changing the position of the threaded ring, while overall damping stays constant because the damper is unchanged internally and pressure is maintained by gaskets and threaded ends. The spring preload can be described mathematically with Hooke's law:

> **F<sub>s</sub> = k(x + x<sub>0</sub>)**

where x<sub>0</sub> is the initial compression caused by tightening the threaded ring, and k remains constant since the spring itself is not swapped out. The damping force F<sub>D</sub> = b·ẋ has a constant damping coefficient b determined by the internal pressure maintained by the gaskets and threaded ends, the fluid lubricant viscosity, and the internal geometry of the damper.

---

## Mathematical Modeling & Dynamic Analysis

### Overview & Assumptions

To analyze the dynamic behavior of the shock absorber, the vehicle's suspension system is modeled as a second-order spring-mass-damper system. It consists of the effective mass of the vehicle (m), the suspension spring (k), and the hydraulic shock absorber (b). The spring provides a restoring force when the vehicle is displaced, while the shock absorber dissipates energy through hydraulics, reducing oscillations that would affect the driver. The vertical displacement of the road is represented by d(t), the vertical displacement of the vehicle is represented by x(t), and the system's forward velocity is represented by V.

Key modeling assumptions:
* The vehicle's effective mass m remains constant
* The spring behaves linearly with constant stiffness k
* The damping coefficient b remains constant
* Nonlinear effects and mechanical losses are neglected
* The system is modeled as a single-degree-of-freedom (SDOF) system

---

### Governing Ordinary Differential Equation (ODE)

![Governing ODE Derivation](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-007-image-01.png){: style="max-width: 350px; height: auto;" }  
*Governing ODE Derivation*

The governing ODE is derived using Newton's Second Law. According to Hooke's Law, the spring force is proportional to the relative displacement between the vehicle and the road:

> **F<sub>s</sub> = -k(x - d)**

Likewise, the damping force is proportional to the relative velocity between the vehicle and the road:

> **F<sub>b</sub> = -b(ẋ - ḋ)**

Substituting these forces into Newton's Second Law (ΣF = m·ẍ) yields the governing differential equation:

> **m·ẍ = -k(x - d) - b(ẋ - ḋ)**  
> **m·ẍ + b·ẋ + k·x = b·ḋ + k·d**

This equation describes the vertical motion of the vehicle in response to changes in road elevation. The mass term (m·ẍ) represents the vehicle's inertia, the damping term (b·ẋ) represents the energy dissipation provided by the shock absorber, and the spring term (k·x) represents the restoring force. The right-hand side (b·ḋ + k·d) represents the external forcing effects of the road's displacement and vertical velocity on the suspension system.

In relation to forward velocity V, if the road's profile is described as a function of horizontal position r = V·t, then d(t) = d(V·t). Using the chain rule, ḋ = V·(dd/dr) and d̈ = V<sup>2</sup>·(d<sup>2</sup>d/dr<sup>2</sup>). For a repeating road pattern with wavelength λ, the excitation frequency is:

> **f = V / λ**

This illustrates that increasing the vehicle's forward velocity directly increases the frequency at which it encounters road disturbances.

---

### Transfer Function & Block Diagram

![Transfer Function Derivation](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-008-image-01.png){: style="max-width: 350px; height: auto;" }  
*Transfer Function Derivation*

To obtain the transfer function for the system, the Laplace transform is applied to the governing ODE assuming zero initial conditions:

> **m·s<sup>2</sup>·X(s) + b·s·X(s) + k·X(s) = b·s·D(s) + k·D(s)**

Factoring out the displacement terms gives:

> **X(s)·(m·s<sup>2</sup> + b·s + k) = D(s)·(b·s + k)**

Dividing by D(s) yields the transfer function G(s):

> **G(s) = X(s) / D(s) = (b·s + k) / (m·s<sup>2</sup> + b·s + k)**

For a step road input of magnitude D<sub>0</sub> (D(s) = D<sub>0</sub> / s), the output response in the Laplace domain is:

> **X(s) = D<sub>0</sub>·(b·s + k) / [s·(m·s<sup>2</sup> + b·s + k)]**

The transfer function G(s) describes how changes in road displacement are transmitted to the vehicle body. The numerator (b·s + k) represents the combined contribution of the damper and spring, while the denominator (m·s<sup>2</sup> + b·s + k) governs the characteristic dynamics of the suspension system.

![Block Diagram Illustration](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-008-image-02.png){: style="max-width: 350px; height: auto;" }  
*Block Diagram Illustration*

---

### Step Response Analysis

![Step Response Calculation](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-009-image-01.png){: style="max-width: 350px; height: auto;" }  
*Step Response Calculation*

To further understand how the suspension responds to sudden changes in road elevation, the natural frequency (ω<sub>n</sub>) and damping ratio (ζ) are determined by normalizing the denominator of G(s) into standard second-order form:

> **G(s) = [(b/m)·s + (k/m)] / [s<sup>2</sup> + (b/m)·s + (k/m)]**  
> **Denominator Form: s<sup>2</sup> + 2·ζ·ω<sub>n</sub>·s + ω<sub>n</sub><sup>2</sup>**

Comparing coefficients gives:

> **ω<sub>n</sub> = √(k / m)**  
> **2·ζ·ω<sub>n</sub> = b / m  ⇒  ζ = b / (2·√(m·k))**

Depending on the values of b, m, and k, the system response falls into one of three regimes:
* **Underdamped (ζ < 1):** Oscillatory response before settling
* **Critically Damped (ζ = 1):** Fastest return to equilibrium without oscillation
* **Overdamped (ζ > 1):** Sluggish, non-oscillatory return to equilibrium

Applying the Final Value Theorem to a step input of amplitude D<sub>0</sub> yields the steady-state vehicle displacement:

> **x<sub>ss</sub> = lim<sub>s → 0</sub> s·X(s) = lim<sub>s → 0</sub> [D<sub>0</sub>·(b·s + k) / (m·s<sup>2</sup> + b·s + k)] = D<sub>0</sub>**

Once transient oscillations decay, the vehicle settles at the new road elevation D<sub>0</sub>. Comparing damping coefficients demonstrates the critical role of the shock absorber: insufficient damping causes excessive bouncing, whereas excessive damping produces a harsh, slow response. Selecting an intermediate damping coefficient balances responsiveness and passenger comfort.

---

### Frequency Response Analysis

![Frequency Response Calculation](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-010-image-01.png){: style="max-width: 350px; height: auto;" }  
*Frequency Response Calculation*

Frequency response analysis determines how the suspension reacts to periodic road disturbances across different excitation frequencies ω. Substituting s = j·ω (with j<sup>2</sup> = -1) into G(s) gives:

> **G(jω) = (k + j·b·ω) / [(k - m·ω<sup>2</sup>) + j·b·ω]**

Taking the magnitude |a + j·b| = √(a<sup>2</sup> + b<sup>2</sup>) yields the frequency response magnitude:

> **|G(jω)| = √[(k<sup>2</sup> + b<sup>2</sup>·ω<sup>2</sup>) / ((k - m·ω<sup>2</sup>)<sup>2</sup> + b<sup>2</sup>·ω<sup>2</sup>)]**

* When |G(jω)| = 1, vehicle displacement matches road displacement
* When |G(jω)| > 1, road disturbances are amplified
* When |G(jω)| < 1, road disturbances are attenuated

At low frequencies (ω ≪ ω<sub>n</sub>), |G(jω)| ≈ 1 and the vehicle tracks gradual changes in road elevation. Near the natural frequency (ω ≈ ω<sub>n</sub>), resonance occurs and amplifies vehicle motion. At high frequencies (ω ≫ ω<sub>n</sub>), |G(jω)| < 1 and road roughness is isolated from the chassis. Increasing the damping coefficient b suppresses resonant amplification by dissipating more energy, though excessive damping increases high-frequency vibration transmission—requiring a design trade-off between resonant control and high-frequency ride comfort.

---

### Conclusions & Influence on Design

The mathematical model captures the combined behavior of the spring and damper observed during the physical dissection. The external helical spring provides the restoring force k (with adjustable preload x<sub>0</sub> via the threaded collar), while the internal hydraulic piston mechanism provides viscous resistance b as lubricant flows through the piston orifices inside the sealed aluminum body. Using a linear second-order model provides direct insight into how physical design choices—such as spring stiffness, hydraulic fluid viscosity, piston orifice sizing, and seal integrity—govern vehicle stability, disturbance rejection, and passenger comfort.

---

## Component Identification Reference Table

| Component # | Name of Component | Material | Picture |
| :---: | :--- | :--- | :---: |
| **1** | Metal threaded cap with ball joint | Aluminum + Brass around ball joint | ![Component 1: Metal threaded cap with ball joint](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-011-image-01.png){: style="max-width: 350px; height: auto;" } |
| **2** | Larger gasket | Rubber | ![Component 2: Larger gasket](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-011-image-02.png){: style="max-width: 350px; height: auto;" } |
| **3** | Threaded Tube | Aluminum | ![Component 3: Threaded Tube](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-011-image-03.png){: style="max-width: 350px; height: auto;" } |
| **4** | Smaller Gasket | Rubber | ![Component 4: Smaller Gasket](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-012-image-01.png){: style="max-width: 350px; height: auto;" } |
| **5** | Nut | Aluminum | ![Component 5: Nut](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-012-image-02.png){: style="max-width: 350px; height: auto;" } |
| **6** | Piston Stopper | Plastic | ![Component 6: Piston Stopper](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-012-image-03.png){: style="max-width: 350px; height: auto;" } |
| **7** | Spring | Steel with plastic coating | ![Component 7: Spring](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-012-image-04.png){: style="max-width: 350px; height: auto;" } |
| **8** | Threaded ring | Aluminum | ![Component 8: Threaded ring](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-013-image-01.png){: style="max-width: 350px; height: auto;" } |
| **9** | Ball Joint End | Plastic with Aluminum for Ball Joint | ![Component 9: Ball Joint End](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-013-image-02.png){: style="max-width: 350px; height: auto;" } |
| **10** | Threaded cap insert | Aluminum | ![Component 10: Threaded cap insert](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-013-image-03.png){: style="max-width: 350px; height: auto;" } |
| **11** | Bottom Stopper | Plastic | ![Component 11: Bottom Stopper](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-013-image-04.png){: style="max-width: 350px; height: auto;" } |
| **12** | Threaded rod | Steel | ![Component 12: Threaded rod](/fa25-portfolio-Lydia754/assets/images/mae3260-shock-page-014-image-01.png){: style="max-width: 350px; height: auto;" } |
