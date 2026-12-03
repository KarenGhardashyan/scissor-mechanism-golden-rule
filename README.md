да # Sim-to-Real Verification of the Golden Rule of Mechanics
### Experimental Multi-Stage Pantograph Kinematics, Coulomb Joint Dynamics, and 400 Hz Symplectic Simulation

[![Live Demo](https://img.shields.io/badge/Live%20Simulation-WebAssembly%20400Hz-0071E3?style=flat-square&logo=googlechrome&logoColor=white)](https://karenghardashyan.github.io/scissor-mechanism-golden-rule/)
[![DOI Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24758704-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24758704)
[![YouTube Walkthrough](https://img.shields.io/badge/Video%20Walkthrough-4%20Min%20YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/1wlYCyv7dW8)
[![Download Windows Binary](https://img.shields.io/badge/Standalone%20App-Windows%20x64%20(ZIP)-34C759?style=flat-square&logo=windows&logoColor=white)](build/ScissorPantograph_Windows_x64.zip)
[![Godot Engine](https://img.shields.io/badge/Engine-Godot%204.5%20Custom%20Solver-478CBF?style=flat-square&logo=godotengine&logoColor=white)](https://godotengine.org)
[![CAD](https://img.shields.io/badge/CAD-SolidWorks%20Parametric-D32F2F?style=flat-square)](cad/)
[![CAM Slicing](https://img.shields.io/badge/CAM-Ultimaker%20Cura%200.10mm-005BBB?style=flat-square)](slicer_profiles/)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray.svg?style=flat-square)](LICENSE)

---

> [▶ Launch Interactive Browser Simulation](https://karenghardashyan.github.io/scissor-mechanism-golden-rule/)  
> Runs client-side in-browser via WebAssembly (Godot 4.5) without installation.
>
> ### 🎮 Web Simulation Quickstart Guide
> - **Select Mechanism Topology:** Switch between **Rig A** ($n=3$ uniform), **Rig B** ($n=5$ uniform), and **Rig C** (1:2:3 progressive scale) using the top navigation bar.
> - **Sweep Suspended Mass:** Drag the mass slider $m$ to inspect real-time kinematic extension and joint force vector scaling ($\mathbf{F}_y, \mathbf{R}$).
> - **Inspect Coulomb Stiction Deadband:** Toggle **OSCILLATIONS: OFF** and adjust joint friction $\mu$ to inspect static friction holding and deadband envelopes without waiting for oscillations to settle.
> - **Toggle Force Vectors & Decomposition:** Click the bottom-dock buttons (`Upper`, `Lower`, `Friction fs`, `ΣF = 0`, `Fx / Fy`) to visualize 3D joint reaction vectors and free-body balance on the active rig.
> - **Read Real-Time 2D Telemetry Scope:** Track dynamic stroke trajectories on `LiveGraph.gd`, comparing numerical simulation data directly against theoretical regression curves and empirical error corridors.
> - **Camera & Viewport Controls (Desktop, Laptop & Trackpad):**
>   - **Rotate / Orbit:** Left-Click Drag (or single-finger drag on touchscreens).
>   - **Pan / Move Viewport:** Right-Click Drag, Middle-Click Drag, or **Shift + Left-Click Drag** (ideal for laptop touchpads). Also pans smoothly with **`W` / `A` / `S` / `D`** or Arrow keys ($\leftarrow \uparrow \downarrow \rightarrow$).
>   - **Zoom:** Mouse Scroll Wheel, on-screen **`+` / `-`** top-bar buttons, **`E`** (zoom in) / **`Q`** (zoom out), or pinch-to-zoom on touchscreens.
>   - **Reset Camera:** Press **`R`** or click **`RESET VIEW`** on the top bar.

### 🎥 Sim-to-Real Verification: Physical Bench vs. 400 Hz Digital Twin

<video src="docs/media/sim_to_real_preview.mp4" controls autoplay loop muted playsinline width="100%"></video>

> **Side-by-Side Comparison:** Empirical 3D-printed Rig B ($n=5$) oscillating and locking under dry Coulomb friction (left) vs. the $400\text{ Hz}$ Velocity Verlet digital twin in Godot 4.5 (right).  
> **Full 4-Minute Video Breakdown:** [▶ Watch the complete explanation & physical-to-simulation comparison on YouTube](https://youtu.be/1wlYCyv7dW8)  
> *(If your Markdown viewer does not render inline `<video>`, [open sim_to_real_preview.mp4 directly](docs/media/sim_to_real_preview.mp4).)*

![Digital Twin Simulation Benchmark](simulation_render.png)
*Figure 1:* Digital twin in Godot 4.5: real-time vector decomposition, telemetry scope, and $400\text{ Hz}$ Velocity Verlet kinematic solver.

---

## 1. Research Context & Overview

I initiated this research in 10th grade (Spring 2024) at the A. Shahinyan Special Phys-Math School under Yerevan State University. The objective was to build an empirical bench apparatus to verify the classical **Golden Rule of Mechanics** (*Goldene Regel der Mechanik*) and the **Principle of Virtual Work** using multi-stage 3D-printed linkages. 

In standard physics laboratory demonstrations, mechanical advantage is typically taught using static levers or pulleys. When evaluating multi-body scissor linkages on an empirical testbench, the mechanism departs from ideal kinematic textbook models. FDM 3D-printed revolute joints introduce Coulomb dry friction, pin clearance backlash, structural self-weight sag, and out-of-plane torsional compliance. Under static loading, joint friction creates a displacement deadband envelope where the linkage maintains equilibrium at a range of heights under constant mass.

In 12th grade (2025–2026), I expanded the empirical data into a **Sim-to-Real research pipeline**. I developed an interactive 3D digital twin in Godot 4.5 using a custom 400 Hz Velocity Verlet numerical integrator. Rather than relying on rigid-body physics engine heuristics, the solver evaluates:
- Exact joint force vector decomposition for upper and lower stage reaction vectors ($\vec{R}_1, \vec{R}_2$),
- Load-dependent Coulomb stiction threshold criteria ($F_{\text{friction}} \le \mu N$),
- Distributed structural link mass compensation,
- Quasistatic deadband envelopes matching benchtop empirical trials.

```mermaid
flowchart TD
    subgraph Physical["Physical Experimental Rig"]
        direction LR
        CAD["SolidWorks CAD"] --> Slicing["Ultimaker Cura Slicing"]
        Slicing --> Printing["FDM 3D Printing (Gyroid)"]
        Printing --> Bench["Benchtop Load Testing"]
        Bench --> Regression["Desmos Empirical Regression"]
    end

    subgraph Discrepancies["Sim-to-Real Discrepancies"]
        direction TB
        Disc["Coulomb Joint Friction<br/>Fastener Mass Distribution<br/>Structural Sag & Flat Singularity"]
    end

    subgraph DigitalTwin["Digital Twin Pipeline (Godot 4.5)"]
        direction LR
        Statics["Vector Decompositions (R_upper, R_down)"] --> Stiction["Coulomb Friction Solver (F_s,max = μ R_down)"]
        Stiction --> Verlet["400 Hz Velocity Verlet Integrator"]
        Verlet --> Telemetry["Realtime Live Oscilloscope & Data Overlays"]
    end

    Bench --> Discrepancies
    Discrepancies --> Statics
```

---

## 2. Theoretical Framework & Non-Ideal Mechanics

### Principle of Virtual Work and Kinematic Amplification

Consider an ideal $n$-stage planar scissor pantograph suspended vertically from a fixed ceiling pivot. An upper extension spring with stiffness $k$ is mounted across the first stage, providing restoring tension $T$ over vertical stage extension $H$. A mass $m$ is suspended from the terminal pivot, undergoing total vertical stroke $L$.

For a frictionless linkage in static equilibrium, the net virtual work performed during an infinitesimal virtual displacement $\delta H$ must equal zero:

$$
\delta W = \delta W_{\text{in}} - \delta W_{\text{out}} = 0
$$

$$
T \cdot \delta H = P_{\text{eff}} \cdot \delta L
$$

Where $P_{\text{eff}}$ is the effective gravitational load. Defining the kinematic transmission ratio $\lambda \equiv \frac{\delta L}{\delta H}$:

$$
\lambda = \frac{\delta L}{\delta H} = n \implies T_{\text{ideal}} = n \cdot P_{\text{eff}}
$$

For a linear Hookean spring with rest height $H_0$, spring elongation is $\Delta H = H - H_0 = \frac{T}{k}$. Substituting $\lambda$:

$$
\Delta L = n \cdot \Delta H = \frac{n^2 \cdot P_{\text{eff}}}{k}
$$

The mechanism acts as a displacement multiplier ($\lambda = n$), but requires an $n$-fold increase in spring tension to support the same external payload.

---

### Effective Load Formulation (Compensating Structural Self-Weight)

In theoretical derivations, links are frequently assumed massless. In the physical prototypes, high-precision laboratory weighing of the full physical assemblies (including PLA links, steel M4 pivot bolts, and jam nuts) established exact structural masses:
- **Rig A** (3-stage uniform, $n = 3$): $M_A = 111\text{ g}$ ($0.111\text{ kg}$) $\implies m_{\text{stage}} \approx 0.037\text{ kg}$
- **Rig B** (5-stage uniform, $n = 5$): $M_B = 210\text{ g}$ ($0.210\text{ kg}$) $\implies m_{\text{stage}} \approx 0.042\text{ kg}$
- **Rig C** (progressive 3-stage 1:2:3 cascade): $M_C = 194\text{ g}$ ($0.194\text{ kg}$) $\implies m_{\text{unit}} \approx 0.0323\text{ kg}$ per unit length link

The unstretched resting length of the calibrated steel extension spring is:
$$H_0 = 4.0\text{ cm} \quad (40\text{ mm})$$
Because the distributed linkage mass acts at the mechanism centroid ($z_{\text{cm}} = L/2$), exactly half the structural weight acts as an equivalent baseline load at the bottom payload hook:

$$
P_{\text{eff}} = \left(m + m_{\text{struct}}\right) g = \left(m + \frac{1}{2} M_{\text{rig}}\right) g
$$

For each physical assembly:
- **Rig A** ($n = 3$): $P_{\text{eff}} = (m + 0.0555\text{ kg}) \cdot g$
- **Rig B** ($n = 5$): $P_{\text{eff}} = (m + 0.105\text{ kg}) \cdot g$
- **Rig C** (1:2:3): $P_{\text{eff}} = (m + 0.097\text{ kg}) \cdot g$

This structural self-weight, combined with initial installation pre-tension from $H_0 = 40\text{ mm}$, fully explains the measured static resting sag at zero payload ($m = 0.00\text{ kg}$): $H = 5.0\text{ cm}$ for Rig A/B, and $H_1 = 6.0\text{--}6.6\text{ cm}$ for Rig C.

---

### Joint Statics and Vector Resolution

At each lateral joint (knee pivot), two links meet at angle $\theta$ relative to the horizontal plane. The vertical load transmitted through stage $s$ is partitioned equally between the left and right scissor arms:

$$
F_{y,\text{down}} = \frac{P_{\text{stage, down}}}{2}
$$

$$
F_{x,\text{down}} = \frac{F_{y,\text{down}}}{\tan\theta}, \qquad R_{\text{down}} = \frac{F_{y,\text{down}}}{\sin\theta}
$$

As the linkage flattens ($\theta \to 0^\circ$), $\sin\theta \to 0$, causing an asymptotic surge in internal axial load ($R \propto 1/\sin\theta$). The joint pin must transfer these large axial reactions without yielding in shear or binding under friction.

---

### Coulomb Stiction Deadband Theory

In physical revolute joints fastened with bolts, friction is governed by Coulomb dry friction:

$$
F_{s,\max} = \mu \cdot N
$$

The normal force $N$ pressing the bolt shank radially against the inside wall of the linkage hole equals the internal transmitted load $R_{\text{down}}$:

$$
N \approx R_{\text{down}} = \frac{P_{\text{stage, down}}}{2 \sin\theta}
$$

Consequently, **the maximum static holding capacity $F_{s,\max}$ scales proportionally with suspended load $m$**:

$$
F_{s,\max} = \mu \cdot \frac{P_{\text{eff}}}{2 \sin\theta}
$$

The two lateral pins at each stage resist vertical motion by projecting their friction along the vertical axis:

$$
F_{\text{hold, vert}} = 2 \cdot (F_s \sin\theta) \le 2 \cdot \left(\mu \cdot \frac{P_{\text{eff}}}{2 \sin\theta}\right) \sin\theta = \mu \cdot P_{\text{eff}}
$$

The $\sin\theta$ term cancels identically, yielding a total vertical force deadband:

$$
\Delta P_{\text{hold}} = \mu \cdot P_{\text{eff}}
$$

Translating this load difference into stage displacement $\Delta H$ via spring stiffness $k$:

$$
\Delta H_{\text{deadband}} = \frac{n \cdot \mu \cdot P_{\text{eff}}}{k}
$$

The total stroke deadband across $n$ stages is:

$$
\Delta L_{\text{deadband}} = n \cdot \Delta H_{\text{deadband}} = \frac{n^2 \cdot \mu \cdot P_{\text{eff}}}{k}
$$

#### Physical Implication of the Deadband
Because of this deadband, the mechanism does not possess a single static equilibrium position for a given mass $m$. Instead, it possesses an entire continuum of possible resting heights within the envelope:

$$
\left[L_{\text{ideal}}(m) - \Delta L_{\text{deadband}}(m), \quad L_{\text{ideal}}(m) + \Delta L_{\text{deadband}}(m)\right]
$$

During dynamic oscillations, whenever the linkage velocity approaches zero ($v \to 0$ at the apex or dip of a cycle), if the net restoring force falls within $\mu \cdot P_{\text{eff}}$, the linkage locks prematurely. To collect true equilibrium data experimentally, I developed a quasistatic relaxation procedure to isolate the critical boundary without inertial overshoot.

---

## 3. Parametric CAD & FDM Additive Manufacturing

All linkage geometry was modeled in SolidWorks 2024 and prepared for fabrication with calibrated hole tolerances and low rotational friction.

![Physical Pantograph Prototypes](docs/images/hardware/pantograph_rigs_comparison.jpg)
*Figure 2:* Fabricated physical pantograph prototypes. Left: 5-stage uniform linkage ($n = 5$). Center: 3-stage progressive scale linkage ($1:2:3$ ratio, Rig C). Right: 3-stage uniform linkage ($n = 3$).

![SolidWorks Parametric Link](docs/images/hardware/cad_link_fillet.png)
*Figure 3:* Parametric SolidWorks CAD model of the $60.0\text{ mm}$ primary scissor arm, incorporating $5.0\text{ mm}$ stress-relieving corner fillets and calibrated $4.0\text{ mm}$ pivot holes.

![Cura Gyroid Infill Slicing](docs/images/hardware/cura_gyroid_slice.png)
*Figure 4:* Ultimaker Cura toolpath preview highlighting the 35% Gyroid infill cross-section for isotropic shear modulus and torsional stability.

### Mechanical Design Details
- **Primary Scissor Bars** ($60.0\text{ mm} \times 10.0\text{ mm} \times 3.6\text{ mm}$): Features three precision pivot holes ($\varnothing = 4.0\text{ mm}$) centered at $0.0\text{ mm}$, $30.0\text{ mm}$, and $60.0\text{ mm}$.
- **Fillet Radii** ($R = 5.0\text{ mm}$): Added to all bar extremities. This geometry prevents link collision when the pantograph compresses to acute angles ($\theta < 20^\circ$) and reduces stress concentrations around the pivot holes.
- **Material Selection:** Generic Polylactic Acid (PLA) was chosen for its high tensile modulus ($E \approx 3.5\text{ GPa}$) and low thermal shrinkage compared to ABS or PETG, ensuring hole roundness.
- **Gyroid Infill Topology:** Unlike standard rectilinear or grid infill, the triply periodic minimal surface (TPMS) of gyroid infill provides isotropic shear modulus. This prevented slender scissor arms from twisting under out-of-plane torsional loads when carrying masses $m > 1.0\text{ kg}$.

### Additive Manufacturing Specifications

| Parameter | Sliced Value | Engineering Rationale |
| :--- | :--- | :--- |
| **Layer Height** | $0.10\text{ mm}$ | Yields smooth bearing surfaces, minimizing layer-line ridges that cause Coulomb stick-slip. |
| **Perimeter Walls** | $3\text{ shells } (1.2\text{ mm})$ | Carries tensile stresses around pivot holes; isolates infill from bearing contact. |
| **Infill Density & Pattern** | 35% Gyroid | Provides isotropic shear resistance and prevents out-of-plane link twisting. |
| **Horizontal Expansion** | $-0.08\text{ mm}$ | Compensates for FDM bore shrinkage; achieves sliding clearance fit for M4 bolts. |
| **Print Speed** | $50\text{ mm/s}$ | Low speed prevents corner over-extrusion and maintains hole circularity. |
| **Nozzle / Bed Temperature** | $205^\circ\text{C} \,/\, 60^\circ\text{C}$ | Maximizes interlayer adhesion strength on small cross-sections. |

---

## 4. Hardware Troubleshooting & Assembly Constraints

During benchtop testing, several mechanical failure modes were identified and systematically resolved:

| Issue | Root Cause | Initial Attempt | Engineering Resolution |
| :--- | :--- | :--- | :--- |
| **1. Joint Binding & Friction** | Filament expansion caused $4.0\text{ mm}$ CAD holes to print at $\approx 3.88\text{ mm}$, binding M4 bolts. | Forcing bolts into undersized holes stripped plastic; hand-reaming caused $+0.15\text{ mm}$ wobble. | Calibrated Cura `Horizontal Hole Expansion` to $-0.08\text{ mm}$, achieving a sliding clearance fit directly from the build plate. |
| **2. Nut Backing-Off & Loosening** | Cyclic rotation generated alternating friction torques on single M4 nuts, backing them off after 10–15 cycles. | Overtightening prevented loosening but clamped the links, freezing joint rotation. | Implemented a dual-nut **Jam Nut System**. The primary nut sets clearance; the secondary nut counter-locks against it. |
| **3. Center-of-Mass Out-of-Plane Sag** | Concentrating steel nuts on one side of the planar linkage induced an asymmetric gravity moment, causing lateral tilt. | Adding counterweights increased total parasitic mass and linkage inertia. | Alternated bolt insertion directions across successive stages (Left-Right-Left), balancing fastener mass about the symmetry plane. |
| **4. Measurement Hysteresis & Overshoot** | Joint stiction created a multi-valued resting height envelope. Abrupt weight release caused inertial overshoot. | Single dynamic releases gave high scatter in resting heights. | Implemented a **Quasistatic Critical Point Protocol**: supported and gently tapped loads to record true upper/lower breakaway bounds. |

### Assembly Implementation Details

The physical test assembly incorporates two primary hardware solutions to eliminate rotational binding and parasitic out-of-plane bending:

- **The Jam Nut Locking System:** The primary nut is tightened until axial end-play is less than $0.05\text{ mm}$ while permitting free rotation. A second thin M4 nut is counter-torqued against the primary nut using two wrenches. This locks the thread pitch in shear without transferring clamping pressure to the plastic links.
- **Alternating Fastener Assembly:** To eliminate the out-of-plane bending moment caused by steel hardware ($m_{\text{fasteners}} \approx 12\text{ g}$ per joint), bolt insertion directions were reversed at each consecutive stage (Left-Right-Left). The parasitic moment from Stage $k$ is cancelled by Stage $k+1$, maintaining vertical planar alignment.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/hardware/jam_nut_detail.jpg" width="400" alt="Dual Jam Nut Locking Mechanism" /><br />
      <em>Figure 5: Macro close-up of the dual jam nut locking system isolating thread pre-tension from scissor link bearing surfaces.</em>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/hardware/alternating_bolts.jpg" width="400" alt="Alternating Fastener Pattern" /><br />
      <em>Figure 6: Alternating Left-Right-Left fastener arrangement along vertical scissor arms to balance fastener mass.</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/hardware/teststand_n3_spring.jpg" width="400" alt="Physical Test Stand Apparatus" /><br />
      <em>Figure 7: Physical benchtop test stand showing vertically suspended pantograph with calibrated slotted masses and upper extension spring.</em>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/hardware/deadband_demonstration.gif" width="400" alt="Coulomb Stiction Deadband Demonstration" /><br />
      <em>Figure 8: Empirical demonstration of Coulomb static holding: linkage maintains equilibrium across multiple static heights without motion.</em>
    </td>
  </tr>
</table>

---

## 5. Experimental Data & Regression Modeling

All physical trials were conducted on a rigid test stand with calibrated steel masses ($m \in [0.0\text{ kg}, 1.15\text{ kg}]$) and Vernier height gauges ($\pm 0.1\text{ mm}$ precision). Statistical analysis and linear regressions were conducted using Desmos. High-precision laboratory scales established the total weighed mass for each complete physical assembly:
- **Rig A (3-stage uniform, $n = 3$):** $M_{\text{rig}} = 111\text{ g}$ ($0.111\text{ kg}$)
- **Rig B (5-stage uniform, $n = 5$):** $M_{\text{rig}} = 210\text{ g}$ ($0.210\text{ kg}$)
- **Rig C (progressive 1:2:3 cascade):** $M_{\text{rig}} = 194\text{ g}$ ($0.194\text{ kg}$)
- **Unloaded Linear Steel Spring Free Length:** $H_0 = 4.0\text{ cm}$ ($40\text{ mm}$), fully explaining baseline static sag under mechanism self-weight at zero payload ($m = 0.00\text{ kg}$): $H = 5.0\text{ cm}$ for Rigs A & B; $H_1 = 6.0\text{--}6.6\text{ cm}$ for Rig C.

### Series 1: Five-Stage Uniform Pantograph (n = 5, Steel Coil Spring)
Theoretical ratio: $\lambda = 5.000\times$. Empirical average: $\overline{\lambda} = 4.94 \pm 0.12$.

| Mass $m$ [kg] | Suspended Weight $P$ [N] | Total Stroke $L$ [cm] | Spring Height $H$ [cm] | Measured Ratio $\lambda = L/H$ |
| :---: | :---: | :---: | :---: | :---: |
| **0.00** | 0.00 | 26.0 | 5.0 | **5.20** |
| **0.10** | 0.98 | 27.5 | 5.5 | **5.00** |
| **0.20** | 1.96 | 30.0 | 6.0 | **5.00** |
| **0.25** | 2.45 | 30.4 | 6.2 | **4.90** |
| **0.30** | 2.94 | 32.5 | 6.5 | **5.00** |
| **0.35** | 3.43 | 32.8 | 6.7 | **4.89** |
| **0.40** | 3.92 | 34.3 | 7.0 | **4.90** |
| **0.50** | 4.91 | 36.1 | 7.4 | **4.87** |
| **1.15** | 11.28 | 43.5 | 9.2 | **4.73** |

![Desmos Regression Plot n=5](docs/images/desmos/plot_n5_regression.png)
*Figure 9:* Desmos linear regression of total stroke $L$ and spring stage extension $H$ versus suspended mass $m$ for the $n = 5$ uniform pantograph ($R^2 = 0.996$).

- **Extracted Spring Stiffness:** From regression slope $\frac{\partial(\Delta H)}{\partial m} \approx 0.045\text{ m/kg}$, $k_{\text{eff}} \approx \mathbf{1090\text{ N/m}}$ ($R^2 = 0.996$).
- **Geometric Invariance:** Plotting $L$ versus $H$ yields a straight line with slope $5.0$, confirming kinematic stroke amplification is decoupled from load magnitude.

---

### Series 2: Three-Stage Uniform Pantograph (n = 3, Steel Coil Spring)
Theoretical ratio: $\lambda = 3.000\times$. Empirical average: $\overline{\lambda} = 3.04 \pm 0.10$.

| Mass $m$ [kg] | Suspended Weight $P$ [N] | Total Stroke $L$ [cm] | Spring Height $H$ [cm] | Measured Ratio $\lambda = L/H$ |
| :---: | :---: | :---: | :---: | :---: |
| **0.00** | 0.00 | 15.6 | 5.0 | **3.12** |
| **0.10** | 0.98 | 17.0 | 5.3 | **3.20** |
| **0.20** | 1.96 | 17.5 | 5.6 | **3.13** |
| **0.30** | 2.94 | 18.0 | 6.0 | **3.00** |
| **0.40** | 3.92 | 19.0 | 6.5 | **2.92** |
| **0.50** | 4.91 | 20.0 | 6.8 | **2.94** |
| **1.00** | 9.81 | 23.9 | 8.0 | **2.99** |

![Desmos Regression Plot n=3](docs/images/desmos/plot_n3_regression.png)
*Figure 10:* Desmos linear regression of stage extension $H$ and total stroke $L$ versus load $m$ for the $n = 3$ pantograph ($R^2 = 0.998$).

- **Extracted Spring Stiffness:** From regression slope $\frac{\partial(\Delta H)}{\partial m} \approx 0.030\text{ m/kg}$, $k_{\text{eff}} \approx \mathbf{981\text{ N/m}}$ ($R^2 = 0.998$).

---

### Series 3: Non-Linear Constitutive Test (Hyperelastic Latex Band, n = 5)
To test whether kinematic amplification remains invariant when Hooke's Law is violated, the steel coil spring was replaced with a latex polymer band exhibiting non-linear strain-hardening ($m \in [0, 800\text{ g}]$).

| Load $m$ [g] | Total Stroke $L$ [cm] | Band Height $H$ [cm] | Measured Ratio $\lambda = L/H$ |
| :---: | :---: | :---: | :---: |
| **0** | 17.4 | 3.5 | **4.97** |
| **100** | 23.3 | 4.7 | **4.96** |
| **200** | 25.5 | 5.0 | **5.10** |
| **300** | 28.4 | 5.7 | **4.98** |
| **400** | 36.5 | 7.0 | **5.21** |
| **500** | 38.7 | 8.0 | **4.84** |
| **600** | 41.5 | 8.5 | **4.88** |
| **700** | 43.5 | 8.8 | **4.94** |
| **800** | 44.5 | 9.3 | **4.78** |

![Desmos Rubber Band Non-Linear Fit](docs/images/desmos/plot_rubber_cubic.png)
*Figure 11:* Desmos 3rd-order polynomial regression for hyperelastic polymer band. Kinematic transmission ratio $\lambda \approx 4.96 \pm 0.13$ remains invariant despite non-linear Hookean departure.

- **Regression Finding:** While the elongation curves $H(m)$ and $L(m)$ depart from linear behavior (requiring a 3rd-order polynomial fit in Desmos), the ratio $\lambda = L/H \approx 4.96 \pm 0.13$ remains invariant. This empirically proves that **kinematic mechanical advantage is governed strictly by linkage topology, independent of constitutive material linearity**.

---

### Series 4: Progressive Scale Pantograph (1:2:3 Linkage Ratio, Rig C)
To investigate non-uniform geometric scaling, I manufactured Rig C with arm lengths scaling progressively across stages:
- **Stage 1 (Upper):** $l_1 = 1\ell = 60\text{ mm} \implies H_1 = 2(1\ell)\sin\theta = H_1$,
- **Stage 2 (Middle):** $l_2 = 2\ell = 120\text{ mm} \implies H_2 = 2(2\ell)\sin\theta = 2H_1$,
- **Stage 3 (Lower):** $l_3 = 3\ell = 180\text{ mm} \implies H_3 = 2(3\ell)\sin\theta = 3H_1$.

Total theoretical vertical stroke $L_C$:

$$
L_C = H_1 + H_2 + H_3 = (1 + 2 + 3)H_1 = 6H_1 \implies \lambda_C = \frac{\delta L_C}{\delta H_1} = \mathbf{6.00}
$$

#### Physical Assembly Parameters
- **Measured Assembly Mass:** $M_{\text{rig}} = 194\text{ g}$ ($0.194\text{ kg}$)
- **Unloaded Linear Spring Free Height:** $H_0 = 4.0\text{ cm}$ ($40\text{ mm}$)
- **Static Resting Sag ($m = 0.00\text{ kg}$):** $H_1 \in [6.0, 6.6]\text{ cm}$, $L_C \in [35.0, 35.5]\text{ cm}$ under structural self-weight ($m_{\text{struct}} = 97\text{ g}$)

#### Laboratory Load-Displacement Measurements (11 Calibrated Test Points)
Measurements were conducted on the rigid gantry test stand across $m \in [0.0\text{ kg}, 1.0\text{ kg}]$. Both lower ($\min$) and upper ($\max$) equilibrium boundaries were recorded to quantify Coulomb dry friction hysteresis:

| Mass $m$ [kg] | $H_{1,\min}$ [cm] | $H_{1,\max}$ [cm] | $L_{C,\min}$ [cm] | $L_{C,\max}$ [cm] | Measured Ratio $\lambda_{\min} = L_{C,\min}/H_{1,\min}$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0.0** | 6.0 | 6.6 | 35.0 | 35.5 | **5.83** |
| **0.1** | 6.5 | 7.0 | 38.0 | 39.0 | **5.85** |
| **0.2** | 6.9 | 7.7 | 38.7 | 40.5 | **5.61** |
| **0.3** | 7.0 | 8.0 | 39.5 | 46.0 | **5.64** |
| **0.4** | 7.3 | 8.2 | 42.0 | 46.0 | **5.75** |
| **0.5** | 7.5 | 8.1 | 43.0 | 46.0 | **5.73** |
| **0.6** | 7.5 | 8.0 | 44.3 | 46.0 | **5.91** |
| **0.7** | 7.7 | 8.0 | 45.0 | 46.0 | **5.84** |
| **0.8** | 7.9 | 8.0 | 45.5 | 46.0 | **5.76** |
| **0.9** | 8.0 | 8.0 | 46.0 | 46.0 | **5.75** |
| **1.0** | 8.0 | 8.0 | 46.0 | 46.0 | **5.75** |

![Rig C Statistical Regression and Deadband Envelope](docs/images/desmos/plot_rig_c_regression.png)
*Figure 12:* Linear regression analysis of total stroke L_C and top-stage height H_1 versus suspended payload for Rig C (1:2:3 progressive scale pantograph) on the operational range (m <= 0.8 kg), showing experimental data points and convergence to the mechanical hard stop at 46.0 cm / 8.0 cm.

![Rig C 1:2:3 Progressive Scale Test Stand](docs/images/hardware/teststand_progressive_123.jpg)
*Figure 13:* Physical prototype of Rig C ($1:2:3$ progressive scale pantograph) mounted to the vertical retort stand for out-of-plane deflection, deadband corridor, and stroke limit evaluation.

#### Key Empirical Findings & Physical Phenomena
1. **Kinematic Transmission Ratio:** The empirical mean transmission ratio is $\overline{\lambda}_C = \mathbf{5.77 \pm 0.09}$, matching the theoretical prediction of $6.00$ within a deviation of only **3.9%**. This confirms that non-uniform progressive scaling multiplies kinematic stroke with 40% fewer joints than uniform architectures.
2. **Coulomb Stiction Deadband Corridor:** Across $m \in [0.0\text{ kg}, 0.8\text{ kg}]$, dry joint friction creates an empirical hysteresis corridor: $\Delta H_1 = H_{1,\max} - H_{1,\min}$ spans from $0.1\text{ cm}$ up to $0.8\text{ cm}$, while $\Delta L_C = L_{C,\max} - L_{C,\min}$ reaches up to $6.5\text{ cm}$ (notably at $m = 0.3\text{ kg}$). Within this envelope, Coulomb static friction balances the net restoring force, maintaining static equilibrium without motion.
3. **Mechanical Hard Stop Limit:** At $H_1 = 8.0\text{ cm}$ and $L_C = 46.0\text{ cm}$, the linkage geometry reaches the physical mechanical limit of the 3D-printed link fillets. The upper deadband boundary ($H_{1,\max}, L_{C,\max}$) reaches this mechanical stop early starting from $m \ge 0.3\text{ kg}$, while increasing payload pulls the lower boundary until complete closure and full contact occurs across both boundaries at $m \ge 0.9\text{ kg}$ ($H_1 = 8.0\text{ cm}$, $L_C = 46.0\text{ cm}$ invariant).

#### Assembly Constraints Specific to Rig C
- **Slender Arm Bending:** The lowest arms ($3\ell = 180\text{ mm}$) experience three times the bending moment of stage 1 arms ($M_b \approx P \cdot 3\ell$). Stage 3 arms were sliced with 4 perimeter walls ($1.6\text{ mm}$) and 40% gyroid infill to eliminate out-of-plane buckling under load.
- **Clearance Runout:** Because joint clearance wobble scales linearly with link length, Stage 3 pivots demanded strict $-0.08\text{ mm}$ horizontal hole expansion to prevent angular slop.
- **Planar Alignment:** Dual jam nuts on the middle and bottom pivots were counter-torqued with $< 0.05\text{ mm}$ axial end-play to ensure all three stages expand in a single vertical plane.

---
## 6. Digital Twin Architecture (Godot 4.5)

To bridge my physical findings with dynamic simulation, I developed a 3D digital twin in Godot 4.5. Rather than using Godot's built-in 3D rigid-body physics (which uses impulse approximations for games), I built a custom numerical solver in GDScript running at 400 Hz.

```mermaid
flowchart TD
    subgraph UI["UI & Telemetry Hub (Main.gd & MainHUD.gd)"]
        In["User Inputs: Mass m, Spring k, Friction &mu;, Gravity g, Damping &zeta;"]
        Scope["Realtime 2D Scope (LiveGraph.gd)"]
        Vectors["3D Force Vector Visualizer"]
    end

    subgraph Solver["400 Hz Numerical Core (PantographRig.gd)"]
        VV["Velocity Verlet Integrator (sub_dt = 2.5 ms)"]
        Fric["Coulomb Stiction & Sliding Solver"]
        Geom["Trigonometric Rhombus Kinematics"]
    end

    In --> VV
    VV --> Fric
    Fric --> Geom
    Geom --> Scope
    Geom --> Vectors
```

### Numerical Implementation Details

#### 1. Sub-Stepped Velocity Verlet Integrator
The stage coordinate $H$ is updated using 400 Hz sub-steps ($\Delta t = 2.5\text{ ms}$) to prevent energy drift during un-damped oscillations:

$$
H_{t + \Delta t} = H_t + v_t \Delta t + \frac{1}{2} a_t \Delta t^2
$$

$$
v_{t + \Delta t} = v_t + \frac{1}{2} (a_t + a_{t + \Delta t}) \Delta t
$$

#### 2. Physically Derived Coulomb Stiction Logic
The solver checks both kinetic velocity and static restoring acceleration against the physical threshold:

$$
a_{\text{stiction}} = \frac{n \cdot \mu \cdot P_{\text{eff}}}{m_{\text{eff}}}
$$

If velocity $|v| < 2.5\text{ mm/s}$ and restoring acceleration $|a| \le a_{\text{stiction}}$, the mechanism locks instantly, zeroing velocity and acceleration.

#### 3. Pure Static Glide Mode
I implemented an `OSCILLATIONS: OFF` toggle. In this mode, inertial accelerations are bypassed, allowing the mechanism to glide directly to static equilibrium with Coulomb deadband holding. This enables direct inspection of static friction limits without waiting for oscillations to settle.

#### 4. Synchronized 2D Oscilloscope (`LiveGraph.gd`)
The real-time graph receives telemetry directly from the simulated rigs. It plots the theoretical regression curve alongside the shaded Coulomb uncertainty corridor ($\pm \Delta L_{\text{deadband}}$), showing students exactly where the physical linkage rests relative to ideal equilibrium.

---

## 7. Limitations & Model Boundaries

To maintain scientific integrity, I have documented the physical boundaries where the current simulation and physical models lose accuracy:

- **Singularity at Flat Angles** ($\theta < 10^\circ$): As $\theta \to 0^\circ$, the axial load $R = F_y / \sin\theta$ approaches infinity. In physical hardware, pin binding and link flexure prevent operation below $\theta \approx 8^\circ$. The simulation clamps $\theta \ge 3^\circ$ to prevent division-by-zero singularities.
- **Viscoelastic Polymer Creep:** Under sustained loads exceeding $1.0\text{ kg}$ for periods $> 48\text{ hours}$, PLA exhibits room-temperature viscoelastic creep, causing a permanent baseline elongation of $\approx 0.5\text{ mm}$ per stage. The current numerical model assumes elastic behavior and does not model long-term plastic deformation.
- **Out-of-Plane Torsional Compliance:** The simulation assumes strict 2D planar motion ($z = 0$). In physical testing, high lateral disturbances can excite out-of-plane torsional twisting modes that are not captured in the 1-DOF differential equation.

---

## 8. Repository Structure

```text
├── cad/                     # SolidWorks 2024 parametric parts & assembly files
├── slicer_profiles/         # Cura 0.10 mm slicing profiles (.3mf / .curaprofile)
├── experimental_data/       # Raw physical measurement CSV datasets
│   ├── spring_n5_measurements.csv
│   ├── spring_n3_measurements.csv
│   ├── progressive_123_measurements.csv
│   └── rubber_band_measurements.csv
├── docs/                    # Supporting documentation & measurement plots
│   ├── images/hardware/     # Testbench setup and physical component photos
│   │   ├── pantograph_rigs_comparison.jpg
│   │   ├── teststand_n3_spring.jpg
│   │   ├── teststand_progressive_123.jpg
│   │   ├── cad_link_fillet.png
│   │   ├── cura_gyroid_slice.png
│   │   ├── jam_nut_detail.jpg
│   │   ├── alternating_bolts.jpg
│   │   └── deadband_demonstration.gif
│   └── images/desmos/       # Statistical regression graphs exported from Desmos
│       ├── plot_n5_regression.png
│       ├── plot_n3_regression.png
│       ├── plot_rig_c_regression.png
│       └── plot_rubber_cubic.png
├── scenes/                  # Godot 4.5 scene files (Main.tscn, PantographRig.tscn)
├── scripts/                 # Core GDScript source code
│   ├── Main.gd              # Central coordinator, vector visualizer, and telemetry bus
│   ├── PantographRig.gd     # 400 Hz Velocity Verlet solver and kinematic engine
│   ├── LiveGraph.gd         # Real-time 2D oscilloscope and deadband envelope renderer
│   ├── OrbitCamera.gd       # 3D orbital inspection camera
│   ├── SpringMeshGenerator.gd # Procedural helical spring geometry generator
│   └── ui/                  # Telemetry UI panels and ThemeManager
├── web/                     # WebAssembly build deployed directly to GitHub Pages
├── build/                   # Standalone pre-compiled Windows x64 binary
├── simulation_render.png    # Digital twin benchmark render
├── project.godot            # Godot 4.5 engine configuration
├── LICENSE                  # MIT License
└── README.md                # Technical documentation and experimental log
```

---

## 9. Running the Project

### Live In-Browser Web Simulation
Access the WebAssembly deployment directly at:  
**[https://karenghardashyan.github.io/scissor-mechanism-golden-rule/](https://karenghardashyan.github.io/scissor-mechanism-golden-rule/)**

### Standalone Desktop Executable (Windows x64)
1. Download [`build/ScissorPantograph_Windows_x64.zip`](build/ScissorPantograph_Windows_x64.zip).
2. Extract the archive and execute `ScissorPantograph.exe`.

### Running from Source (Godot 4.5)
1. Install [Godot Engine 4.5 (Standard Edition)](https://godotengine.org/download).
2. Clone this repository:
   ```bash
   git clone https://github.com/KarenGhardashyan/scissor-mechanism-golden-rule.git
   ```
3. Open Godot, choose **Import**, select `project.godot`, and press **Run Project** (`F5`).

---

## 10. References & Educational Sources

### Classical & Educational Problem References
1. Butikov, E. I., Bykov, A. A., & Kondratyev, A. S. *Physics in Examples and Problems* (Бутиков Е. И., Быков А. А., Кондратьев А. С. *Физика в примерах и задачах*). Section: "The Golden Rule of Mechanics in Multi-Hinge Linkage Systems and Pantographs", pp. 256–257.
2. Scientific-Methodological Physics Journal Archive (Журнал методики преподавания физики): Statics of Rhombic Linkages and Virtual Work Formulations in Secondary and Specialized Physics Education.
3. Specialized Physics-Mathematics Curriculum: *Kinematic Transmission and Statics of Scissor Pantographs*, A. Shahinyan Special Phys-Math School under Yerevan State University (Yerevan, Armenia).

### Engineering Mechanics & Numerical Methods
4. Meriam, J. L., & Kraige, L. G. (2012). *Engineering Mechanics: Statics and Dynamics* (7th ed.). John Wiley & Sons. (Formulation of multi-body equilibrium and the Principle of Virtual Work).
5. Coulomb, C. A. (1785). *Théorie des machines simples, en ayant égard au frottement de leurs parties et à la roideur des cordages*. (Classical Amontons-Coulomb dry friction law and normal force scaling in revolute pins).
6. Hairer, E., Lubich, C., & Wanner, G. (2006). *Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations*. Springer. (Symplectic integration and phase-space preservation in Velocity Verlet solvers).
7. Norton, R. L. (2011). *Design of Machinery: An Introduction to the Synthesis and Analysis of Mechanisms and Machines* (5th ed.). McGraw-Hill. (Planar linkages, pin clearances, and transmission angles).

---

## License
This project is open-source under the [MIT License](LICENSE).
