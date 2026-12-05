# Cooper Station // Orbital Trajectory Telemetry
### [Launch Live Interactive Cooper Station Simulator](https://mudgal-mayank.github.io/Interstellar/)

An interactive, *Interstellar*-themed physics simulator and telemetry dashboard modeling baseball trajectories inside **Cooper Station**—a rotating cylindrical O'Neill habitat.

This repository contains:
- **`cooper_station_telemetry.html`** — A standalone, zero-dependency, HiDPI interactive web application with dual rotating/inertial reference frames, live force vectors, synced telemetry sparklines, and a dedicated **Opposite Roof Window Strike** demonstration.
- **`Cooper_Station.ipynb`** — The original Python/SciPy Jupyter Notebook exploring the 9-case speed/angle trajectory matrix.

---

## 1. Station Geometry & Physical Constants

Cooper Station is modeled as a cylindrical cross-section of radius $R$ rotating clockwise at angular velocity $\omega$ to generate $1\text{ G}$ of artificial gravity along its outer hull:

| Parameter | Symbol | Formula / Value |
| :--- | :---: | :--- |
| Cylinder Radius | $R$ | $50.0\text{ m}$ |
| Total Diameter (Floor to Opposite Roof) | $H$ | $2R = 100.0\text{ m}$ |
| Rotation Axis Height | $y_{\text{axis}}$ | $50.0\text{ m}$ |
| Target Rim Artificial Gravity | $g$ | $9.81\text{ m/s}^2$ |
| Angular Velocity (Clockwise) | $\omega$ | $\sqrt{g / R} \approx 0.4429\text{ rad/s}$ |
| Rim Tangential Speed | $v_{\text{rim}}$ | $\omega R \approx 22.15\text{ m/s}\;(79.73\text{ km/h})$ |
| Full Rotation Period | $T_{\text{rot}}$ | $2\pi / \omega \approx 14.19\text{ s}$ |

**Coordinate System (Rotating Habitat Frame):**
- **Home Plate (Launch Origin):** $(x, y) = (0, 0)$ at the bottom of the cylinder.
- **Zero-G Rotation Axis:** $(x, y) = (0, R) = (0, 50\text{ m})$.
- **Opposite Roof Farmhouse Window:** $(x, y) = (0, 2R) = (0, 100\text{ m})$.

---

## 2. Equations of Motion in the Rotating Frame

Inside a frame rotating clockwise with angular velocity $\vec{\omega} = (0, 0, -\omega)$, a free-flying projectile experiences two fictitious accelerations: **Coriolis acceleration** and **Centrifugal acceleration**.

### A. Exact Cylindrical Physics (Recommended)
Let the cylinder-centered coordinates be $x_c = x$ and $y_c = y - R$. The exact equations of motion in the rotating frame are:

$$a_x = \underbrace{-2\omega v_y}_{\text{Coriolis}} + \underbrace{\omega^2 x}_{\text{Centrifugal}}$$

$$a_y = \underbrace{2\omega v_x}_{\text{Coriolis}} + \underbrace{\omega^2 (y - R)}_{\text{Centrifugal}}$$

- At the floor ($y = 0$), centrifugal acceleration is $-\omega^2 R = -g$ (downward).
- At the rotation axis ($y = R = 50\text{ m}$), centrifugal acceleration smoothly passes through $0\text{ G}$.
- At the opposite roof ($y = 2R = 100\text{ m}$), centrifugal acceleration is $+\omega^2 R = +g$ (upward, pinning the upside-down farmhouse to the ceiling).

### B. Original `Cooper_Station.ipynb` Model (Diagnostic Mode)
The original notebook approximates artificial gravity with a piecewise step function at $y = 50\text{ m}$:

$$g_{\text{eff}}(y) = \begin{cases} -g, & y < 50\text{ m} \\ +g, & y \ge 50\text{ m} \end{cases}$$

$$a_x = -2\omega v_y + \omega^2 x, \qquad a_y = 2\omega v_x + \omega^2 y + g_{\text{eff}}(y)$$

Because $\omega^2 y$ is already positive above the floor, adding $+g$ above $y = 50\text{ m}$ introduces a discontinuous $+2g$ jump at the axis and double-counts gravity in the upper hemisphere. The web app includes a **Ghost Diff** toggle to overlay both models side-by-side in real time.

---

## 3. Rotating vs. Inertial Frame Transformation

In the **Inertial (Space) Frame**, there are no fictitious forces—once the ball leaves the bat, it travels in a **perfectly straight line** at constant velocity while the station rotates clockwise around it by angle $\theta(t) = \omega t$.

Converting cylinder-centered rotating coordinates $(x_c, y_c) = (x, y - R)$ to inertial coordinates $(X_c, Y_c)$:

$$\begin{pmatrix} X_c \\ Y_c \end{pmatrix} = \begin{pmatrix} \cos(\omega t) & \sin(\omega t) \\ -\sin(\omega t) & \cos(\omega t) \end{pmatrix} \begin{pmatrix} x_c \\ y_c \end{pmatrix}$$

In **Split View**, the left viewport shows the curved Coriolis arc inside the habitat, while the right viewport shows the ball moving along a straight dotted chord as the upside-down farmhouse rotates clockwise to intercept it.

---

## 4. Closed-Form Solver: Opposite Roof Window Strike $(0, 100\text{ m})$

To recreate the iconic *Interstellar* scene where a baseball hit from Home Plate $(0, 0)$ shatters the window of the farmhouse directly overhead at $(0, 100\text{ m})$, we solve the exact boundary-value problem in the inertial frame.

Let $\phi = \omega T$ be the angle through which the station rotates during the ball's flight time $T$:
1. At $t = 0$, the ball launches from $(X_c(0), Y_c(0)) = (0, -R)$.
2. At $t = T$, the opposite roof farmhouse—originally at $(0, +R)$—has rotated clockwise by $\phi$ to:
   $$X_c(T) = R\sin\phi, \qquad Y_c(T) = R\cos\phi$$
3. Since the ball moves in a straight line in the inertial frame, its required inertial velocity is:
   $$V_X = \frac{R\sin\phi}{T}, \qquad V_Y = \frac{R(1 + \cos\phi)}{T}$$
4. Subtracting the rim's initial velocity at Home Plate, $(V_{\text{rim},X}, V_{\text{rim},Y}) = (-\omega R, 0)$, yields the exact **launch velocity in the rotating frame**:

$$v_{x0} = \omega R \left(1 + \frac{\sin\phi}{\phi}\right)$$

$$v_{y0} = \omega R \left(\frac{1 + \cos\phi}{\phi}\right)$$

### Singularity at $\phi = \pi$
When $\phi = \pi$ ($180^\circ$ rotation), $1 + \cos\pi = 0 \implies v_{y0} = 0$. Physically, the opposite roof rotates $180^\circ$ down to Home Plate's inertial position, requiring a flat horizontal launch along the hull. The interactive $\phi$ slider automatically guards against the region $\phi \in [2.95, 3.35]\text{ rad}$.

### Featured Presets
| Preset | Station Spin ($\phi$) | Launch Speed ($v_0$) | Launch Angle ($\theta_0$) | Flight Time ($T$) | Behavior |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Interstellar Strike** | $1.55\text{ rad}$ | $141.1\text{ km/h}$ ($87.7\text{ mph}$) | $21.8^\circ$ | $3.50\text{ s}$ | Realistic hard-hit baseball curving overhead into the window. |
| **2. High Pop-Fly (MLB)** | $1.20\text{ rad}$ | $168.1\text{ km/h}$ ($104.5\text{ mph}$) | $32.6^\circ$ | $2.71\text{ s}$ | Steep, high-velocity arc across the cylinder. |
| **3. Zero-G Axis Bullseye** | $2\pi\text{ rad}$ | $83.7\text{ km/h}$ ($52.0\text{ mph}$) | $17.7^\circ$ | $14.19\text{ s}$ | Passes dead-center through $(0, 50\text{ m})$ over 1 full revolution. |
| **4. Minimum-Speed Floor** | $4.35\text{ rad}$ | $63.7\text{ km/h}$ ($39.6\text{ mph}$) | $10.7^\circ$ | $9.82\text{ s}$ | Lowest physically possible exit velocity to reach $(0, 100\text{ m})$. |

---

## 5. Numerical Integration & Simulation Architecture

- **4th-Order Runge-Kutta (RK4):** Integrates the 4D state vector $[x, y, v_x, v_y]$ at a fixed timestep $\Delta t = 0.005\text{ s}$, achieving sub-centimeter verification error ($|\Delta r| < 0.01\text{ m}$) against the closed-form analytical solution.
- **Exact Hull Impact Interpolation:** When the radial distance $r = \sqrt{x^2 + (y - R)^2}$ crosses $R$, the solver linearly interpolates the exact impact timestamp, coordinates, and velocity onto the cylindrical wall.
- **Optional Damped Bounce:** Reflects the velocity vector across the inward surface normal $\hat{n} = (-x/r, -(y-R)/r)$ with restitution coefficient $e = 0.62$.
- **Deterministic Timeline-Scrubbable Shatter FX:** When the ball impacts within $1.5\text{ m}$ of $(0, 100\text{ m})$, 28 deterministic glass shards and gold/cyan shockwave rings are computed as a pure function of $\Delta t = t - t_{\text{impact}}$, allowing smooth forward and reverse timeline scrubbing.

---

## 6. Running Locally

1. **Web Telemetry Simulator:** Open `cooper_station_telemetry.html` directly in any modern browser (Chrome, Firefox, Safari, Edge). No build step or local server is required.
2. **Jupyter Notebook:** Open `Cooper_Station.ipynb` in JupyterLab, VS Code, or Google Colab.
