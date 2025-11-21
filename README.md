# WCSPH Free-Surface Flow Simulation — Impact & Splash Modelling

This repository presents a numerical project focused on simulating free-surface flows using the **WCSPH** (Weakly Compressible Smoothed Particle Hydrodynamics) method in **Julia**, via the [`TrixiParticles.jl`](https://github.com/trixi-framework/TrixiParticles.jl) library.

The main objective is to model the **splash of a water droplet impacting a thin liquid layer**, after validating the SPH implementation through viscosity and surface-tension benchmark cases.

---

## 📌 Project Overview

This project was carried out as part of the **ENSEEIHT / INP Toulouse** numerical methods module, in collaboration with **Elouen Barillere** and **Macéo Antigny**, under the supervision of **Ghislain Blanchard**.

The goal is to study and implement:

- WCSPH formulation for weakly compressible flows  
- Modelling of viscosity (Morris, Adami)  
- Surface tension using [Akinci et al. (2013)](https://doi.org/10.1145/2487228.2487236)  
- Validation cases:
  - viscous inclined-plane flow  
  - Rayleigh–Taylor instability  
- Final application: **splash formation during droplet impact**

---

# 1️⃣ Theoretical Background

## 🔧 WCSPH Fundamentals

WCSPH is a **Lagrangian**, particle-based method. Fields are reconstructed from discrete particles via:

$$
A(\mathbf x) = \sum_j \frac{m_j}{\rho_j}\, A_j\, W(|\mathbf x - \mathbf x_j|, h)
$$

where:

- $W$ : SPH kernel (here, Wendland $C^2$)  
- $h$ : smoothing length  
- $m_j$, $\rho_j$ : particle mass and density  
<p align='center'>
<img width="503" height="278" alt="Capture d’écran 2025-11-21 à 15 40 04" src="https://github.com/user-attachments/assets/51a342c0-f008-467a-b1ca-47dd77edcc48" />
</p>
---

## 🟦 Governing Equations

### Mass conservation

$$
\frac{d\rho_a}{dt} = \sum_b m_b\, (\mathbf v_a - \mathbf v_b) \cdot \nabla W_{ab}
$$

### Momentum conservation

$$
\frac{d\mathbf v_a}{dt} = -\sum_b m_b \left(\frac{P_a}{\rho_a^2} + \frac{P_b}{\rho_b^2}\right) \nabla W_{ab} + \mathbf g
$$

### Equation of state (Cole)

$$
P = B \left[ \left(\frac{\rho}{\rho_0}\right)^\gamma - 1 \right], \quad \gamma = 7
$$

---

# 2️⃣ Viscosity Models

## ✔ Morris et al. (1997)

$$
\mathbf f_{ab} = \frac{m_a m_b (\eta_a + \eta_b)\, (\mathbf r_{ab} \cdot \nabla W_{ab})}{\rho_a \rho_b \left(|\mathbf r_{ab}|^2 + \varepsilon h^2\right)} (\mathbf v_a - \mathbf v_b)
$$

## ✔ Adami et al. (2012)

Symmetrized viscosity and velocity formulation (stable for WCSPH).

---

# 3️⃣ Surface Tension — Akinci et al. (2013)

Surface tension =  
1. **Cohesion force**  
2. **Curvature force**  
3. **Adhesion force with walls**

Allows realistic capillary effects and smooth droplet shapes.

---

# 4️⃣ Simulation Tests

## 🧪 Validation 1 — Viscous Inclined Plane

Setup:

- Inclination: $3^\circ$  
- Fluid: honey  
- $\rho = 1420\ \mathrm{kg/m^3}$  
- $\eta = 10\ \mathrm{Pa\,s}$  
- Gravity along slope  

Analytical solution:

$$
v(z) = \frac{\rho g}{\eta} \left(h z - \frac{z^2}{2}\right) \sin\alpha
$$

Result: Numerical profiles converge as resolution increases.
<img width="853" height="352" alt="Capture d’écran 2025-11-21 à 15 41 14" src="https://github.com/user-attachments/assets/9da1701b-ba46-4b7e-aab8-14860a2cc951" />

---

## 🧪 Validation 2 — Rayleigh–Taylor Instability

Setup:

- Upper fluid: $\rho = 1800\ \mathrm{kg/m^3}$  
- Lower fluid: $\rho = 1000\ \mathrm{kg/m^3}$  
- Sinusoidal initial interface  
- $g = 1\ \mathrm{m/s^2}$  

Observations:

- Boundary conditions difficult  
- Pressure init overwritten by WCSPH  
- Very sensitive to kernel radius $h$  
- Memory limitations for fine spacing  

Outcome: **partial validation**

---

# 5️⃣ Final Application — Droplet Splash Simulation

Goal: simulate impact of a water droplet on a thin liquid film.

Initial conditions:

- Impact angle: $45^\circ$  
- Impact velocity: $1\ \mathrm{m/s}$  
- Droplet/film thickness ratio: $3.33$  

Simulation captures:

- **Initial Time**
 <img width="481" height="259" alt="Capture d’écran 2025-11-21 à 15 42 16" src="https://github.com/user-attachments/assets/46b4638a-3271-42fd-a047-22752d26aba9" />

- **Propagation**
 <img width="439" height="251" alt="Capture d’écran 2025-11-21 à 15 41 54" src="https://github.com/user-attachments/assets/e4aba518-906a-42c8-a5e1-7b8e1b9fd54d" />

- **Splash crown formation**
<img width="481" height="259" alt="Capture d’écran 2025-11-21 à 15 42 06" src="https://github.com/user-attachments/assets/d46e09fb-5241-4fd8-a6ee-c5a6de90bf9c" />

Comparison with literature ([Guo & Lian 2020](https://doi.org/10.1016/j.jcp.2020.109566), [Thibault 2020](https://doi.org/10.1007/s40571-020-00354-9)) is **qualitatively good**.
<img width="481" height="398" alt="Capture d’écran 2025-11-21 à 15 43 51" src="https://github.com/user-attachments/assets/15307349-8b09-47dc-b2d9-947cc602edd1" />

---

# 6️⃣ Skills & Contributions

## 🚀 Technical Skills

- Implementation of WCSPH in **Julia**  
- Use of [`TrixiParticles.jl`](https://github.com/trixi-framework/TrixiParticles.jl)  
- Parameter tuning (viscosity, surface tension, smoothing radius)  
- **ParaView** visualization  
- Benchmark validation  

## 🧠 Scientific Knowledge

- Lagrangian discretization of Navier–Stokes  
- Modeling viscosity and capillarity at particle scale  
- Understanding SPH numerical stability constraints  
- Reproducing reference physical behaviors  

---

# 📁 Repository Structure
---

# 🧾 References

- Akinci, N. et al. (2013). *Versatile surface tension and adhesion for SPH fluids*. ACM TOG.  
- Cole, R. H. (1948). *Underwater Explosions*. Princeton University Press.  
- Cummins, S. J. & Rudman, M. (1998). *An SPH projection method*. JCP.  
- Morris, J. P. et al. (1997). *Modeling low Reynolds number incompressible flows using SPH*. JCP.  
- Monaghan, J. J. (1992). *Smoothed particle hydrodynamics*. ARA&A.  
- Adami, S. et al. (2012). *A generalized wall boundary condition for smoothed particle hydrodynamics*. JCP.  
- Wendland, H. (1995). *Piecewise polynomial, positive definite and compactly supported radial functions*. APNUM.  
- Thibault, A. (2020). *Modélisation SPH d’impacts de gouttes*. PhD thesis, INP Toulouse.
