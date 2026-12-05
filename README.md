# ENDURANCE // Interstellar Physics & Relativistic Visualizations

An interactive collection of *Interstellar*-themed physics simulations, telemetry dashboards, and analytical notebooks exploring the orbital mechanics, rotating reference frames, and general relativity featured in Christopher Nolan's *Interstellar* (guided by Kip Thorne's *The Science of Interstellar*).

All web simulations are built as zero-dependency, single-file HTML/Canvas/WebGL applications with real-time numerical solvers and procedural Web Audio soundscapes.

---

## Mission Modules

| Module | File | Core Physics & Math | Live Interactive Demo | Status |
| :--- | :--- | :--- | :--- | :---: |
| **01. Cooper Station Telemetry** | `cooper_station_telemetry.html` & `Cooper_Station.ipynb` | Rotating O'Neill cylinder, Coriolis & centrifugal forces, closed-form opposite-roof window strike solver | [Launch Cooper Station](https://mudgal-mayank.github.io/Interstellar/cooper_station_telemetry.html) | Active |
| **02. Miller's Planet Clock** | `millers_planet_clock.html` | Extreme-spin Kerr metric ($a_* \approx 1 - 1.33 \times 10^{-14}$), exact time dilation $d\tau/dt$, $4,000\text{ ft}$ tidal wave & Roche limit lab | [Launch Miller's Planet](https://mudgal-mayank.github.io/Interstellar/millers_planet_clock.html) | Active |
| **03. Gargantua Lensing** | `gargantua_lensing.html` | Real-time WebGL 3D null geodesic ray-marching, photon sphere ($r = 3M$), relativistic Doppler beaming, 2D RK4 light-ray lab | [Launch Gargantua](https://mudgal-mayank.github.io/Interstellar/gargantua_lensing.html) | Active |
| **04. The Docking Maneuver** | *Planned* | 67–68 RPM spin-matching kinematics, angular momentum & human G-force blackout limits | *Coming Soon* | Planned |
| **05. Gargantua Slingshot** | *Planned* | Relativistic Oberth effect & Tsiolkovsky staging trajectory | *Coming Soon* | Planned |
| **06. The Wormhole** | *Planned* | Morris–Thorne metric & Flamm's paraboloid 3D spherical refraction | *Coming Soon* | Planned |

---

## Repository Structure

```text
Interstellar/
├── Cooper_Station.ipynb            # Original Python/SciPy 9-case Cooper Station trajectory notebook
├── cooper_station_telemetry.html   # Module 01: Cooper Station Orbital Trajectory Telemetry
├── millers_planet_clock.html       # Module 02: Miller's Planet Relativistic Clock & Tidal Wave Lab
├── gargantua_lensing.html          # Module 03: Gargantua WebGL Gravitational Lensing & Geodesic Lab
└── README.md                       # Complete mathematical & architectural documentation
```

---

# Module 01: Cooper Station // Orbital Trajectory Telemetry

Models baseball trajectories inside **Cooper Station**, a rotating cylindrical O'Neill habitat, recreating both the 9-case speed/angle matrix from `Cooper_Station.ipynb` and the iconic scene where a hit baseball curves overhead to shatter the window of the upside-down farmhouse directly above home plate.

### 1.1 Station Geometry & Physical Constants

| Parameter | Symbol | Formula / Value |
| :--- | :---: | :--- |
| Cylinder Radius | $R$ | $50.0\text{ m}$ |
| Total Diameter (Floor to Opposite Roof) | $H$ | $2R = 100.0\text{ m}$ |
| Rotation Axis Height | $y_{\text{axis}}$ | $50.0\text{ m}$ |
| Rim Artificial Gravity | $g$ | $9.81\text{ m/s}^2$ |
| Angular Velocity (Clockwise) | $\omega$ | $\sqrt{g / R} \approx 0.4429\text{ rad/s}$ |
| Rim Tangential Speed | $v_{\text{rim}}$ | $\omega R \approx 22.15\text{ m/s}\;(79.73\text{ km/h})$ |
| Full Rotation Period | $T_{\text{rot}}$ | $2\pi / \omega \approx 14.19\text{ s}$ |

* **Home Plate (Launch Origin):** $(x, y) = (0, 0)$
* **Zero-G Rotation Axis:** $(x, y) = (0, 50\text{ m})$
* **Opposite Roof Farmhouse Window:** $(x, y) = (0, 100\text{ m})$

### 1.2 Equations of Motion (Exact vs. Original Notebook)

In a frame rotating clockwise at $\vec{\omega} = (0, 0, -\omega)$, a free-flying projectile experiences **Coriolis** and **Centrifugal** accelerations:

* **Exact Cylindrical Physics (Smooth Radial Gravity):**
  $$a_x = -2\omega v_y + \omega^2 x, \qquad a_y = 2\omega v_x + \omega^2 (y - R)$$
  This produces $-g$ at the floor ($y = 0$), smoothly passes through $0\text{ G}$ at the axis ($y = 50\text{ m}$), and yields $+g$ at the opposite roof ($y = 100\text{ m}$).

* **Original `Cooper_Station.ipynb` Model (Diagnostic Comparison):**
  $$g_{\text{eff}}(y) = \begin{cases} -g, & y < 50\text{ m} \\ +g, & y \ge 50\text{ m} \end{cases}, \qquad a_y = 2\omega v_x + \omega^2 y + g_{\text{eff}}(y)$$
  This introduces a discontinuous $+2g$ jump at $y = 50\text{ m}$ and double-counts gravity in the upper half. The simulator includes a **Ghost Diff** toggle to compare both curves simultaneously.

### 1.3 Rotating vs. Inertial Coordinate Transform

In the **Inertial (Space) Frame**, the ball moves in a perfectly straight line while the station rotates clockwise by $\theta(t) = \omega t$. Cylinder-centered rotating coordinates $(x_c, y_c) = (x, y - R)$ map to inertial coordinates $(X_c, Y_c)$ via:

$$\begin{pmatrix} X_c \\ Y_c \end{pmatrix} = \begin{pmatrix} \cos(\omega t) & \sin(\omega t) \\ -\sin(\omega t) & \cos(\omega t) \end{pmatrix} \begin{pmatrix} x_c \\ y_c \end{pmatrix}$$

### 1.4 Closed-Form Opposite Roof Window Strike Solver $(0, 100\text{ m})$

Let $\phi = \omega T$ be the angle through which Cooper Station rotates during flight time $T$. Launching from $(0, -R)$ and intercepting the opposite roof window after it rotates clockwise by $\phi$ to $(R\sin\phi, R\cos\phi)$ gives the exact rotating-frame launch velocity:

$$v_{x0} = \omega R \left(1 + \frac{\sin\phi}{\phi}\right), \qquad v_{y0} = \omega R \left(\frac{1 + \cos\phi}{\phi}\right)$$

* **Singularity Guard ($\phi = \pi$):** At $\phi = \pi$ ($180^\circ$), $v_{y0} \to 0$ as the opposite roof rotates down to home plate's inertial position. The interactive $\phi$ slider automatically skips the singular window $\phi \in [2.95, 3.35]\text{ rad}$.
* **4 Analytical Presets:** *Interstellar Strike* ($\phi = 1.55\text{ rad}$, $141.1\text{ km/h}$), *High Pop-Fly* ($\phi = 1.20\text{ rad}$, $168.1\text{ km/h}$), *Zero-G Axis Bullseye* ($\phi = 2\pi\text{ rad}$, passes dead-center through $(0, 50\text{ m})$), and *Minimum-Speed Floor* ($\phi = 4.35\text{ rad}$, $63.7\text{ km/h}$).
* **Numerical Solver & FX:** Integrated via 4th-Order Runge-Kutta ($\Delta t = 0.005\text{ s}$, verification error $|\Delta r| < 0.01\text{ m}$), featuring exact hull impact interpolation, optional damped bounce ($e = 0.62$), synced height/speed/Coriolis sparklines, and a timeline-scrubbable 28-shard glass shatter animation.

---

# Module 02: Miller's Planet // Relativistic Clock & Tidal Wave Lab

Demonstrates how a planet orbiting a supermassive, nearly maximally spinning Kerr black hole (**Gargantua**, $M = 10^8\,M_\odot$) can experience **"1 hour here is 7 years on Earth"** while surviving tidal forces that drive $4,000\text{-ft}$ mountain waves.

### 2.1 Extreme-Spin Kerr Metric & Cancellation-Free Time Dilation

In geometric units ($G = c = M = 1$), the outer event horizon and prograde Innermost Stable Circular Orbit (**ISCO**, Bardeen–Press–Teukolsky 1972) for dimensionless Kerr spin $a_* = a/M$ and spin deficit $\varepsilon = 1 - a_*$ are:

$$r_+ = 1 + \sqrt{1 - a_*^2} = 1 + \sqrt{\varepsilon(2 - \varepsilon)}$$

$$Z_1 = 1 + (1 - a_*^2)^{1/3}\left[(1 + a_*)^{1/3} + (1 - a_*)^{1/3}\right], \qquad Z_2 = \sqrt{3a_*^2 + Z_1^2}$$

$$r_{\text{ISCO}} = 3 + Z_2 - \sqrt{(3 - Z_1)(3 + Z_1 + 2Z_2)}$$

For a planet in a prograde equatorial circular geodesic orbit at Boyer–Lindquist radius $r$, the ratio of proper surface time $d\tau$ to far-observer Earth coordinate time $dt$ is:

$$\frac{d\tau}{dt} = \frac{\sqrt{r^2 - 3r + 2a_*\sqrt{r}}}{r^{3/2} + a_*}$$

**Zero-Cancellation Float64 Reformulation:** Because Miller's Planet requires $\varepsilon = 1 - a_* \approx 1.3327 \times 10^{-14}$ ($a_* \approx 0.9999999999999867$) and $r_{\text{ISCO}} \approx 1.00003764\,M$, direct subtraction of $r^2 - 3r + 2a_*\sqrt{r}$ suffers catastrophic cancellation in 64-bit floating point. The simulator uses the exact algebraic substitution:

$$s = \frac{r - 1}{\sqrt{r} + 1}, \qquad \frac{d\tau}{dt} = \frac{\sqrt{s^2(3 + 4s + s^2) - 2\varepsilon(1 + s)}}{(1 + s)^3 + a_*}$$

At canonical calibration, this yields $\frac{dt}{d\tau} \approx 61,364$, giving **$1\text{ Miller hour} = 7.000\text{ Earth years}$** ($1\text{ tick every } 1.25\text{ s} \approx 21.31\text{ Earth hours}$).

### 2.2 Tidal Gradient, $4,000\text{-ft}$ Wave Scaling & Roche Limit

The radial tidal gravity gradient generated by Gargantua at orbital radius $r_{\text{phys}} = r \cdot \frac{GM}{c^2}$ is:

$$\mathcal{T} = \frac{2GM}{r_{\text{phys}}^3}$$

* For a super-Earth with surface gravity $g_p = 1.30\,g$ and radius $R_p \approx 8.28 \times 10^6\text{ m}$, tidal stress scales as $\propto M^{-2} r^{-3} g_p^{-1}$.
* At $M = 10^8\,M_\odot$ and $r = r_{\text{ISCO}}$, tidal stress reaches **$\sim 86\%$ of the planetary Roche limit**—keeping the rocky crust intact while periodic planetary rocking (libration) drives solitary **$4,000\text{ ft}$ ($1,219\text{ m}$)** walls of water every $\sim 1.25\text{ hours}$.
* Lowering Gargantua's mass toward $3.5 \times 10^7\,M_\odot$ pushes tidal stress past $100\%$ of the Roche limit, triggering live crustal disruption and debris-ring rendering.

### 2.3 Interactive Features

* **Live Side-by-Side Clocks:** Synchronized analog & digital proper time ($\tau$) vs. Earth coordinate time ($t$) displays with $1\times$ to $1\text{ hr/s}$ speed controls.
* **One-Click `3h 17m` Mission Simulation:** Fast-forwards Cooper's surface stay to watch $23\text{ years, } 4\text{ months, } 8\text{ days}$ pass on Earth while tracking **Cooper**, **Murph**, and **Romilly's** biological ages.
* **Log-Radial Orbit & Dilation Profile:** Real-time Gargantua gravity well showing $r_+$, $r_{\text{ISCO}}$, ergosphere ($2M$), Endurance parking orbit ($10M$), tidal elongation, and a live $\log_{10}(dt/d\tau)$ curve.
* **Tidal Wave Scale Visualizer:** Renders the approaching wave silhouette alongside **Ranger-1**, the **Empire State Building** ($1,454\text{ ft}$), and the **Burj Khalifa** ($2,717\text{ ft}$).

---

# Module 03: Gargantua // Relativistic Gravitational Lensing

A real-time WebGL general-relativistic black hole renderer that traces curved photon paths around Gargantua, warping the far side of the glowing accretion disk over the top and beneath the bottom of the black hole shadow as you drag the camera.

### 3.1 Null Geodesic Ray-Marching Mathematics

In Schwarzschild/effective-Kerr spacetime ($r_s = 2M$, $M = 1$), photons follow null geodesics governed by the exact relativistic Binet equation ($u = 1/r$):

$$\frac{d^2 u}{d\phi^2} + u = 3Mu^2$$

In 3D Cartesian coordinates for GPU ray-marching, with conserved specific angular momentum squared $h^2 = |\mathbf{r} \times \mathbf{v}|^2$, the photon equation of motion is:

$$\frac{d^2 \mathbf{r}}{d\lambda^2} = -\frac{3}{2}\frac{r_s h^2}{r^5}\,\mathbf{r}$$

* **Integration:** Evaluated per-pixel in GLSL via **Velocity Verlet** with adaptive step sizes near the **photon sphere** ($r_{\text{ph}} = 3M$) and exact sub-step equatorial plane intersection ($y = 0$) to eliminate marching-ring artifacts.
* **Black Hole Shadow:** Rays with impact parameter $b < b_c = 3\sqrt{3}\,M \approx 5.196\,M$ spiral into the event horizon ($r \le 2M$), while rays grazing $b \approx b_c$ orbit near $r = 3M$ to create the razor-sharp incandescent **photon ring**.
* **Kerr Spin Asymmetry:** Prograde inner disk edge follows the exact Bardeen–Press–Teukolsky ISCO from spin parameter $a_* \in [0, 0.998]$ with subtle frame-dragging asymmetry.

### 3.2 Relativistic Doppler Beaming & Spectral Modes

At every equatorial accretion disk intersection, the shader computes the combined gravitational redshift and special-relativistic Doppler factor:

$$g = \frac{\sqrt{1 - r_s/r}\,\sqrt{1 - \beta^2}}{1 + \boldsymbol{\beta} \cdot \hat{\mathbf{d}}}, \qquad \beta = \sqrt{\frac{M}{r}}$$

Three live rendering modes highlight cinema vs. pure astrophysics:

1. **Interstellar Cinema:** Softened beaming ($g^{1.45}$) with a Planck blackbody ramp from cream-white inner filaments to golden-amber outer plasma—matching Nolan's artistic look.
2. **True Relativistic Doppler:** Full $I_{\text{obs}} \propto g^3$ relativistic beaming where the approaching side blazes incandescent blue-white while the receding side dims to deep crimson.
3. **Redshift Telemetry Map:** False-color iso-redshift contour visualization across the warped accretion sheet.

### 3.3 Visual Pipeline, Cinema Reel & 2D Geodesic Lab

* **6-Pass Dual-Scale IMAX Bloom Pipeline:** Separates tight hot inner bloom from a wide golden atmospheric halo and horizontal IMAX anamorphic lens flare, finished with ACES Filmic tone mapping, edge chromatic aberration, and 70mm film grain.
* **2048$\times$1024 Procedural Space Skybox + Custom Upload:** Generates a 360-degree equirectangular Milky Way with dust lanes, 5,400+ stars, diffraction-spiked hero stars, and background spiral galaxies that distort into Einstein arcs—plus an **Upload Space BG** button for any custom JPG/PNG/WebP/GIF backdrop.
* **Looping 5-View Cinema Mode (`H`):** Automatically cycles through **IMAX Hero**, **Edge-On Arch**, **Miller's Orbit**, **Polar View**, and **Photon Ring** with choreographed dolly push-ins/pull-outs, tilts, off-center pans, Dutch camera rolls, anamorphic letterbox bars, and smooth crossfades.
* **Interactive 2D Geodesic Light-Ray Lab:** Collapsible floating RK4 workbench solving $\frac{d^2u}{d\phi^2} + u = 3Mu^2$ live—drag the probe beam to compare exact GR deflection $\Delta\phi$ against Einstein's weak-field approximation $\Delta\phi \approx 4M/b$.

---

## Procedural Web Audio Engine

To deliver an atmospheric *Interstellar* experience with **zero copyrighted audio files**, Modules 02 and 03 synthesize their soundscapes natively in the browser using the Web Audio API:

* **Deep Space Pipe-Organ Drone:** Layered A-minor harmonic oscillators (`55 Hz` to `329.6 Hz`) routed through a resonant low-pass filter whose cutoff responds dynamically to your distance from the event horizon.
* **Miller's Planet $1.25\text{ s}$ Pulse:** Synthesized clockwork tick marking roughly one Earth day per pulse on Miller's Planet.

---

## Running Locally

1. **Interactive Web Simulators:** Download and open `cooper_station_telemetry.html`, `millers_planet_clock.html`, or `gargantua_lensing.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No build tools, npm installs, or local server are required.
2. **Python Notebook:** Open `Cooper_Station.ipynb` in JupyterLab, VS Code, or Google Colab.
