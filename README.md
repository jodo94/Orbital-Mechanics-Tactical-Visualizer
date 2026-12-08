# WB-001 // Orbital Mechanics & Stationary-Opponent Tactical Advantage Visualizer

**Reference:** `[Insert WB-001 Spreadsheet Link]`  
**Core Research Question:** *Does gravity create tactically advantageous energy states in space combat?*

---

## 1. Overview

**WB-001** is a self-contained, event-driven 2D astrodynamics and space combat tactical visualizer. Rather than running a continuous real-time game loop, the engine acts as an analytical snapshot solver: whenever you reposition an entity, place a celestial mass, or alter your ship's velocity vector, the solver instantaneously recalculates Newtonian trajectories, specific mechanical energy contours, and bilateral missile intercept envelopes across a $10 \times 10\text{ AU}$ combat sector.

Specifically, the map evaluates **Stationary-Opponent Tactical Advantage**: given your placed **Ownship ($\alpha$)** at position $\mathbf{r}_A$ and velocity $\mathbf{v}_A$, the 2D field solver highlights every spatial coordinate $\mathbf{r}_B$ where an opposing **stationary** spaceship ($\mathbf{v}_B = \mathbf{0}$) holds a unilateral range advantage, time-to-intercept superiority, or higher total specific mechanical energy.

---

## 2. Baseline Entity Specifications

All combatant parameters adhere to the **WB-001** baseline specification:

| Entity / Parameter | Specification | Physical Value |
| :--- | :--- | :--- |
| **Combat Arena** | $10 \times 10\text{ AU}$ 2D Newtonian Sector | $-5.0\text{ AU}$ to $+5.0\text{ AU}$ ($1\text{ AU} = 1.496 \times 10^{11}\text{ m}$) |
| **Spaceships ($\alpha$ & Probe $B$)** | Identical modern spacecraft mass baseline | $120,000\text{ kg}$ |
| **Spaceship Propulsion** | $10\times$ modern thrust baseline | $15.0\text{ m/s}^2$ ($\approx 1.53\,g$) |
| **Guided Missiles / Rockets** | $10\times$ spaceship thrust ($100\times$ modern baseline) | $150.0\text{ m/s}^2$ ($\approx 15.3\,g$) |
| **Default Missile $\Delta v$** | $600\text{ s}$ boost duration at $150.0\text{ m/s}^2$ | $90.0\text{ km/s}$ (adjustable $22.5\text{–}225.0\text{ km/s}$) |
| **Celestial Presets** | Real-world Newtonian point/softened masses | **Asteroid (Ceres):** $9.38 \times 10^{20}\text{ kg}$<br>**Moon (Luna):** $7.34 \times 10^{22}\text{ kg}$<br>**Earth (Terra):** $5.97 \times 10^{24}\text{ kg}$<br>**Saturn:** $5.68 \times 10^{26}\text{ kg}$ |

---

## 3. Physics & Mathematical Model

### 3.1 Newtonian Gravitation & Specific Mechanical Energy
At any coordinate $\mathbf{r}$ in the sector, the net gravitational potential $\Phi(\mathbf{r})$ and gravitational acceleration $\mathbf{g}(\mathbf{r})$ from $N$ placed celestial bodies are computed using softened Newtonian gravitation:

$$\Phi(\mathbf{r}) = -\sum_{i=1}^{N} \frac{G_{\text{eff}} M_i}{\sqrt{\|\mathbf{r} - \mathbf{r}_i\|^2 + \epsilon_i^2}}$$

$$\mathbf{g}(\mathbf{r}) = -\sum_{i=1}^{N} \frac{G_{\text{eff}} M_i (\mathbf{r} - \mathbf{r}_i)}{\left(\|\mathbf{r} - \mathbf{r}_i\|^2 + \epsilon_i^2\right)^{3/2}}$$

Each ship's **specific mechanical energy** $\varepsilon$ (total mechanical energy per unit mass, in $\text{J/kg}$) is:

$$\varepsilon_A = \frac{1}{2}\|\mathbf{v}_A\|^2 + \Phi(\mathbf{r}_A), \qquad \varepsilon_B = \Phi(\mathbf{r}_B) \quad (\text{since } \mathbf{v}_B = \mathbf{0})$$

The **dashed gold contour** ($\varepsilon_B = \varepsilon_A$) marks the exact equipotential boundary where a stationary opponent sitting higher up a gravity well possesses greater total mechanical energy than a moving Ownship deeper inside the well:

$$\Phi(\mathbf{r}_B) = \Phi(\mathbf{r}_A) + \frac{1}{2}\|\mathbf{v}_A\|^2$$

### 3.2 Bilateral Guided Missile Intercept Solver
For every grid cell $\mathbf{r}_B$ across the viewport:
1. **Ownship Ballistic Propagation:** Ownship's future gravity-curved trajectory $\mathbf{r}_A(t)$ is integrated via 4th-order Runge-Kutta (**RK4**) over the engagement window $T_{\max}$.
2. **Ownship $\to$ Stationary Opponent ($\alpha \to B$):** Evaluates boost-and-coast kinematics toward fixed coordinate $\mathbf{r}_B$, accounting for inherited launch velocity $\mathbf{v}_A$ (requiring $\Delta v$ expenditure to cancel cross-track velocity $v_{\perp}$), path-integrated gravitational acceleration, and potential energy climb/drop $\Delta\Phi = \Phi(\mathbf{r}_B) - \Phi(\mathbf{r}_A)$.
3. **Stationary Opponent $\to$ Moving Ownship ($B \to \alpha(t)$):** Iteratively solves the self-consistent lead-intercept time $t_{B\to A}$ against Ownship's future orbital position $\mathbf{r}_A(t_{B\to A})$, including downhill gravitational acceleration and terminal relative closing speed.
4. **10× Ship Evasion Allowance:** Optionally deducts terminal kinematic margin corresponding to $15.0\text{ m/s}^2$ evasive ship maneuvers.

### 3.3 Tactical Advantage Zone Classifications
* **Zone A — Unilateral Stationary-Opponent Strike Zone (Crimson):** A stationary opponent at $\mathbf{r}_B$ can reach and intercept $\mathbf{r}_A(t)$, whereas Ownship's return shot falls short (stalled climbing uphill against $\Delta\Phi$ or penalized by an unfavorable velocity vector $\mathbf{v}_A$).
* **Zone B — Mutual-Range Opponent Superiority (Amber/Orange):** Both ships can reach one another within $T_{\max}$, but the stationary opponent achieves an earlier intercept ($t_{B\to A} < t_{A\to B}$) and/or higher terminal impact kinetic energy.
* **Ownship Advantage (Cyan):** Ownship holds either unilateral reach or superior time-to-intercept / terminal energy over a stationary target at $\mathbf{r}_B$.

---

## 4. Interactive Controls & Features

### Map Viewport Interactions
* **Reposition Ownship ($\alpha$):** Drag the cyan **Ownship $\alpha$** chevron anywhere in the sector, or use **Click-Place $\alpha$** in the sidebar.
* **Adjust Velocity Vector ($\mathbf{v}_A$):** Drag the cyan **$\mathbf{v}_A$ knob** directly out from Ownship on the canvas, or use the Speed ($|\mathbf{v}_A|$), Heading ($\theta_A$), or Cartesian ($v_{Ax}, v_{Ay}$) inputs.
* **Inspect Specific Opponent Coordinates (`Probe B`):** Drag the orange **Opp. Probe B ($\mathbf{v}=0$)** diamond to visualize explicit **RK4** guided missile flight paths ($\alpha \to B$ in cyan, $B \to \alpha(t)$ in rose/red) and read exact head-to-head metrics. Hovering anywhere on the map also updates live cursor telemetry.
* **Place & Move Celestial Masses:** Select **Asteroid**, **Moon**, **Earth**, or **Saturn** in the sidebar and click anywhere on the map to place it. Existing masses can be dragged freely or deleted individually.
* **Zoom & Pan:** Scroll the mouse wheel (or use `+` / `−` / `FOCUS α` / `10×10 AU`) to zoom from the full $10\text{ AU}$ sector down to a $0.05\text{ AU}$ planetary neighborhood. Drag empty space to pan.

### Analytical Overlays & Modes
* **Advantage Map Display Modes:** Switch the 2D spatial heatmap between *Composite View (Zone A + Zone B)*, *Zone A Unilateral Only*, *Time-to-Intercept Differential ($t_{A\to B} - t_{B\to A}$)*, *Terminal Impact Kinetic Energy Differential ($\Delta KE_{\text{imp}}$)*, and *Specific Mechanical Energy Surplus ($\varepsilon_B - \varepsilon_A$)*.
* **Gravitational Well Regime:** Because real planetary gravity wells are localized near planetary radii on a $10\text{ AU}$ macro-chart, **AU Tactical Well Scaling ($G \times 10^5$)** is active by default to visualize multi-AU gravitational curvature clearly. Select **Strict SI Planetary Scale ($G \times 1$)** to auto-zoom into a tight $0.12\text{ AU}$ planetary neighborhood around the primary mass using exact unscaled SI constants.
* **4-Corner Salvo Batteries:** Toggle $100\times$-thrust guided missile salvos firing from the four corners of the combat sector ($\pm 4.85\text{ AU}$) to inspect large-scale gravitational lensing of ordnance trajectories.
* **Predictive Possibility Graph & Orbit Stepping:** Displays Ownship's future ballistic path and $10\times$-thrust ($15\text{ m/s}^2$) kinematic reachability bubbles at $+5\text{m}$, $+10\text{m}$, $+30\text{m}$, and $+60\text{m}$. Click **Step Ownship Along Orbit** (`+10m`, `+30m`, `+60m`) to advance Ownship along its gravity-curved trajectory and re-evaluate the tactical map.

---

## 5. Built-In WB-001 Benchmark Scenarios

Use the one-click benchmark loaders in **Section 1** of the sidebar to test key astrodynamic hypotheses:

1. **A. Gravity-Well High Ground (Stationary $\alpha$ Deep in Well):** Places a stationary Ownship ($\mathbf{v}_A = \mathbf{0}$) deep inside Saturn's potential well. Demonstrates how stationary opponents positioned along the exterior potential rim hold a crimson **Zone A** unilateral downhill range ring around the well.
2. **B. High-Velocity Flyby Ambush ($|\mathbf{v}_A| = 45\text{ km/s}$):** Ownship dives at high speed past Saturn and Earth. Demonstrates how high forward momentum creates an asymmetric ahead-of-track ambush pocket where stationary ships can fire short-lead intercepts into Ownship's path while Ownship must expend massive $\Delta v$ to engagements off-axis or up-well.
3. **C. Two-Body Saddle Point (Binary Saturn–Saturn Ridge):** Places twin gas giants separated by $2.7\text{ AU}$, creating a gravitational potential saddle/ridge ($L_1$-like equilibrium corridor) that warps the $\varepsilon_B = \varepsilon_A$ contour and missile reachability envelopes into twin lobes.

---

## 6. Running Locally

No build tools, bundlers, or servers are required:

1. Download or save `wb001_orbital_tactical_map.html`.
2. Open `wb001_orbital_tactical_map.html` directly in any modern desktop or mobile web browser (Chrome, Firefox, Safari, Edge).
   *(Note: Requires an internet connection on initial load only to fetch Tailwind CSS CDN and Google Fonts `Inter` / `JetBrains Mono`; all physics and canvas rendering run 100% locally in vanilla JavaScript.)*