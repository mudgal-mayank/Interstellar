<!-- ... existing code ... -->
| **02. Miller's Planet Clock** | `millers_planet_clock.html` | Extreme-spin Kerr metric ($a_* \approx 1 - 1.33 \times 10^{-14}$), exact time dilation $d\tau/dt$, $4,000\text{ ft}$ tidal wave & Roche limit lab | [Launch Miller's Planet](https://mudgal-mayank.github.io/Interstellar/millers_planet_clock.html) | Active |
| **03. Gargantua Lensing** | `gargantua_lensing.html` | Real-time WebGL 3D null geodesic ray-marching, photon sphere ($r = 3M$), relativistic Doppler beaming, 2D RK4 light-ray lab | [Launch Gargantua](https://mudgal-mayank.github.io/Interstellar/gargantua_lensing.html) | Active |
| **04. The Docking Maneuver** | `docking_maneuver.html` | *"No Time for Caution"* (67–68 RPM spin-matching), angular momentum conservation, centripetal G-force ($a_c = \omega^2 r$) vs. human G-LOC blackout | [Launch Docking Maneuver](https://mudgal-mayank.github.io/Interstellar/docking_maneuver.html) | Active |
| **05. Gargantua Slingshot** | *Planned* | Relativistic Oberth effect & Tsiolkovsky staging trajectory | *Coming Soon* | Planned |
| **06. The Wormhole** | *Planned* | Morris–Thorne metric & Flamm's paraboloid 3D spherical refraction | *Coming Soon* | Planned |

---

## Repository Structure

```text
Interstellar/
├── index.html                      # Endurance Mission Control Hub (GitHub Pages landing page)
├── Cooper_Station.ipynb            # Original Python/SciPy 9-case Cooper Station trajectory notebook
├── cooper_station_telemetry.html   # Module 01: Cooper Station Orbital Trajectory Telemetry
├── millers_planet_clock.html       # Module 02: Miller's Planet Relativistic Clock & Tidal Wave Lab
├── gargantua_lensing.html          # Module 03: Gargantua WebGL Gravitational Lensing & Geodesic Lab
├── docking_maneuver.html           # Module 04: The Docking Maneuver ("No Time for Caution" 67-68 RPM)
└── README.md                       # Complete mathematical & architectural documentation
```
<!-- ... existing code ... -->
* **Interactive 2D Geodesic Light-Ray Lab:** Collapsible floating RK4 workbench solving $\frac{d^2u}{d\phi^2} + u = 3Mu^2$ live—drag the probe beam to compare exact GR deflection $\Delta\phi$ against Einstein's weak-field approximation $\Delta\phi \approx 4M/b$.

---

# Module 04: The Docking Maneuver // "No Time for Caution"

A playable first-person cockpit telemetry mini-game recreating Cooper's 67–68 RPM docking with the damaged **Endurance** ring while descending into Mann's Planet's stratosphere.

### 4.1 Rotational Kinematics & Angular Momentum Conservation

After Airlock #5 detonates, Endurance tumbles at $\text{RPM}_E = 67.5\text{ RPM}$:

$$\omega_E = 67.5 \times \frac{2\pi}{60} \approx 7.0686\text{ rad/s}$$

* **Spin-Matching Frame Switch:** Rendered from Ranger-2's cockpit frame, Endurance rotates at relative angular speed $\omega_{\text{rel}} = \omega_E - \omega_R$, while the starfield and Mann's Planet's icy horizon rotate at $-\omega_R$. As your RCS roll thrusters ($\alpha_R = \tau_{\text{RCS}} / I_R$) spin Ranger-2 up toward $67.5\text{ RPM}$, Endurance visually freezes in your docking reticle while the universe whips past at $67.5\text{ RPM}$.
* **Coupled Hard-Dock Conservation:** Upon locking latches ($|\Delta\text{RPM}| \le 1.85$, $|\Delta\theta| \le 14^\circ$, $\Delta r \le 1.15\text{ m}$, $v_z \le 4.2\text{ m/s}$), total system angular momentum is conserved:
  $$\omega_{\text{joint}} = \frac{I_E \omega_E + I_R \omega_R}{I_E + I_R}$$
* **Phase 2 Retro-Burn:** Firing full retro-thrusters after capture arrests $\omega_{\text{joint}} \to 0$ and pulls the spacecraft out of Mann's Planet's stratosphere before hitting the $12.0\text{ km}$ atmospheric breakup deck.

### 4.2 Centripetal G-Force vs. Human G-LOC Blackout

Even along the central docking axis, the pilot's seat in Ranger-2 sits at a radial offset $r_{\text{seat}} \approx 1.45\text{ m}$ from the spin axis. Any lateral misalignment $\Delta r = \sqrt{\Delta x^2 + \Delta y^2}$ increases the effective lever arm:

$$r_{\text{eff}} = \sqrt{r_{\text{seat}}^2 + \Delta x^2 + \Delta y^2}, \qquad a_c = \omega_R^2 r_{\text{eff}}, \qquad G_{\text{net}} = \frac{\sqrt{a_c^2 + a_{\text{lin}}^2}}{g_0}$$

* At $67.5\text{ RPM}$ and centered alignment ($\Delta r = 0$), Cooper endures **$7.39\text{ G}$** (while Endurance's outer $32\text{ m}$ ring rim experiences **$163\text{ G}$**).
* Drifting off-center pushes $G_{\text{net}}$ above $8.5\text{ G}$, rapidly draining Cooper's physiological consciousness reserve (Stoll-curve inspired) and triggering live **tunnel-vision / grey-out** while Dr. Brand passes out earlier in the maneuver.

### 4.3 Flight Modes & Procedural Audio

* **3 Flight Modes:** **Pilot Assist** (SAS lateral damping), **Full Manual** (raw 4-DOF RCS physics), and **TARS Auto-Dock** (closed-loop PD controller executing the full spin-match, capture, and stratospheric pull-out hands-free).
* **Live Telemetry Traces:** Synced 25-second rolling plots of Spin Match ($\omega_R$ vs. $\omega_E$), Pilot G-Load vs. G-LOC limits, and Stratospheric Altitude.

---

## Procedural Web Audio Engine

To deliver an atmospheric *Interstellar* experience with **zero copyrighted audio files**, Modules 02, 03, and 04 synthesize their soundscapes natively in the browser using the Web Audio API:

* **Deep Space Pipe-Organ Drone:** Layered A-minor harmonic oscillators (`55 Hz` to `329.6 Hz`) routed through a resonant low-pass filter whose cutoff responds dynamically to event-horizon proximity or docking urgency.
* **Miller's Planet $1.25\text{ s}$ Pulse:** Synthesized clockwork tick marking roughly one Earth day per pulse on Miller's Planet.
* **Docking Foley:** Filtered white-noise RCS thruster bursts, urgent A-minor organ pulse arpeggios, and metallic docking latch clamp audio.

---

## Running Locally

1. **Interactive Web Simulators:** Download and open `index.html`, `cooper_station_telemetry.html`, `millers_planet_clock.html`, `gargantua_lensing.html`, or `docking_maneuver.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No build tools, npm installs, or local server are required.
2. **Python Notebook:** Open `Cooper_Station.ipynb` in JupyterLab, VS Code, or Google Colab.
