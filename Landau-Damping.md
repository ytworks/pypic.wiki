**English** · [日本語](Landau-Damping-ja) · source: [`examples/landau_damping`](https://github.com/ytworks/pypic/tree/main/examples/landau_damping)

# Langmuir oscillations: Landau damping, Dawson oscillation, wave breaking

Electron plasma (Langmuir) oscillations are the simplest collective motion of a plasma, and several of
their properties are known exactly. This example checks five of them: the collisionless (Landau)
damping of a small wave in a warm plasma, the nonlinear damping and trapping of a large one, the exact
cold oscillation of Dawson, the moment a cold wave breaks, and the period of a relativistic
oscillation. The linear Landau damping rate comes out +4.6% from the kinetic
root, and the three exact cold solutions are reproduced to between
0.07% (relativistic period) and 1.2%
(wave-breaking time).

## Physics

| config | set-up | exact or theoretical result |
|---|---|---|
| `landau` | warm electrons (θ_e = 0.001), n = n₀(1 + α cos kx), α = 0.02, kλ_De = 0.5 | kinetic root of the Maxwellian dielectric function: ω = 1.4157 ω_pe, γ = -0.1534 ω_pe |
| `nonlinear` | the same with α = 0.5 | strong-damping benchmark (Cheng & Knorr 1976): the envelope first decays at γ₁ ≈ −0.29, then grows again by particle trapping at γ₂ ≈ +0.08 |
| `dawson` | cold electrons, velocity v = v₀ sin kx₀, kv₀ = 0.5 ω_pe | every electron sheet oscillates as x = x₀ + (v₀/ω_pe) sin(kx₀) sin(ω_pe t), exactly |
| `wavebreaking` | cold, kv₀ = 1.2 ω_pe | the sheets first cross (the wave breaks) at ω_pe t = arcsin(ω_pe/kv₀) = 0.985 |
| `relativistic` | cold, β_max = 0.30 | exact relativistic sheet period from the invariant γ + ω_pe²ξ²/(2c²) = const; T ≈ (2π/ω_pe)(1 + 3β²/16) |

**Landau damping.** In a warm plasma the wave exchanges energy with the electrons moving at its phase
velocity. With a Maxwellian there are more slower electrons than faster ones, so the wave loses energy
and decays even without collisions. The complex frequency is the root of

```math
\varepsilon(k,\omega) = 1 - \frac{1}{2k^2\lambda_{De}^2}\, Z'\!\left(\frac{\omega}{\sqrt{2}\,k v_{te}}\right) = 0 ,
```

where Z is the plasma dispersion function (Fried & Conte).

**Dawson's cold oscillation.** In a cold plasma every electron sheet is a harmonic oscillator at ω_pe as
long as the sheets do not cross, whatever the amplitude. If kv₀ > ω_pe, neighbouring sheets overtake
each other: the density becomes infinite and the wave breaks.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, θ = T/(m c²). The box is one
wavelength long; ions are a fixed neutralising background (m_i/m_e = 1836).

| case | `landau` | `nonlinear` | `dawson` | `wavebreaking` | `relativistic` |
|---|---|---|---|---|---|
| **data** | fresh run | fresh run | fresh run | fresh run | fresh run |
| **solver** | explicit | explicit | explicit | explicit | explicit |
| **grid (cells)** | 32 × 16 × 16 | 32 × 16 × 16 | 64 × 8 × 8 | 64 × 8 × 8 | 64 × 8 × 8 |
| **box [c/ω_pe]** | 0.3974 × 0.1987 × 0.1987 | 0.3974 × 0.1987 × 0.1987 | 1.25 × 0.1563 × 0.1563 | 0.521 × 0.0651 × 0.0651 | 6.283 × 0.7854 × 0.7854 |
| **Δx [c/ω_pe]** | 0.01242 | 0.01242 | 0.01954 | 0.008141 | 0.09818 |
| **Δt [1/ω_pe]** | 0.006811 | 0.006811 | 0.01072 | 0.004465 | 0.05 |
| **steps** | 7,659 | 14,682 | 3,733 | 3,360 | 1,200 |
| **t_end [1/ω_pe]** | 52.17 | 100 | 40 | 15 | 60 |
| **particles per cell** | 1,024 | 512 | 64 | 64 | 64 |
| **macro-particles** | 16,777,216 | 8,388,608 | 524,288 | 524,288 | 524,288 |
| **species** | electron (q=-1, m=1): n=1, θ=0.001, perturbation: density=0.02 (mode 1 along x)<br>ion (q=+1, m=1836.15): n=1, θ=0 | electron (q=-1, m=1): n=1, θ=0.001, perturbation: density=0.5 (mode 1 along x)<br>ion (q=+1, m=1836.15): n=1, θ=0 | electron (q=-1, m=1): n=1, θ=0, perturbation: velocity=0.1 (mode 1 along x)<br>ion (q=+1, m=1836.15): n=1, θ=0 | electron (q=-1, m=1): n=1, θ=0, perturbation: velocity=0.1 (mode 1 along x)<br>ion (q=+1, m=1836.15): n=1, θ=0 | electron (q=-1, m=1): n=1, θ=0, perturbation: velocity=0.3145 (mode 1 along x)<br>ion (q=+1, m=1836.15): n=1, θ=0 |
| **boundaries** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | none | none | none | none | none |
| **current filter** | none | none | none | none | none |
| **GPUs** | 4 | 4 | 4 | 4 | 4 |
| **wall time** | 98 s | 125 s | 23 s | 21 s | 10 s |

<details><summary>Planner parameters</summary>

| planner parameter | `landau` | `nonlinear` | `dawson` | `wavebreaking` | `relativistic` |
|---|---|---|---|---|---|
| `case` | landau | nonlinear | dawson | wavebreaking | relativistic |
| `k_lambda_D` | 0.5 | 0.5 | — | — | — |
| `alpha` | 0.02 | 0.5 | — | — | — |
| `theta_e` | 0.001 | 0.001 | — | — | — |
| `cells_per_wavelength` | 32 | 32 | 64 | 64 | 64 |
| `n_transverse` | 16 | 16 | 8 | 8 | 8 |
| `ppc` | 1,024 | 512 | 64 | 64 | 64 |
| `t_end` | — | 100 | — | — | — |
| `k_v0` | — | — | 0.5 | 1.2 | 0.3 |
| `u0` | — | — | 0.1 | 0.1 | 0.3145 |

</details>

**Initial state.** The density perturbation is made by moving the loaded electrons; the move is
deposited as a current with the charge-conserving scheme, so the initial E_x satisfies Gauss's law to
round-off. For the explicit scheme the momenta are then pushed back by Δt/2. The cold cases start at
equilibrium with a velocity perturbation and no field.

## Animations

### Nonlinear Landau damping and trapping (`nonlinear`)

![nonlinear Landau damping](images/landau_damping/nonlinear.gif)

- **Top left, electron phase space (x, u_x)**: the large wave first damps; electrons near the phase
  velocity are caught by the wave and form vortices (holes) that rotate at the bounce frequency.
- **Top right, E_x(x, t)**: the wave decays in the first ω_pe t ≈ 15, then partially recovers as the
  trapped electrons give energy back.
- **Bottom left, energy spectrum** and **bottom right, energies**: electric energy flows into the
  electrons and partly back.

### Wave breaking (`wavebreaking`)

![wave breaking](images/landau_damping/wavebreaking.gif)

Drawn from 1,500 tracked electrons (sheets), coloured by their initial position x₀.

- **Left, phase space (x, u_x)**: the cold electrons lie on one curve. With kv₀ = 1.2 ω_pe the curve
  steepens until it becomes vertical and then folds over: faster sheets overtake slower ones.
- **Middle, Lagrangian map x₀ → x**: while the sheets keep their order the map is monotonic. It stops
  being monotonic at the moment the wave breaks; theory puts this first crossing at
  ω_pe t = 0.985.
- **Right, electron density**: where the sheets cross the density spikes (it would be infinite for
  ideal sheets).

The sheet orbits are no longer the Dawson solution after the crossing: the oscillation is destroyed
and the electrons mix in phase space.

## Comparison with theory

### Errors against the tolerances

![error of every comparison](images/landau_damping/errors.png)

Each marker is |PIC − theory|/theory of one quantity; the vertical tick is its gate tolerance. Hollow
markers are the nonlinear benchmark, which is reported without a tolerance.

| config | quantity | PIC | theory | error | gate |
|---|---|---|---|---|---|
| `landau` | damping rate γ [ω_pe] | -0.1604 | -0.1534 | +4.6% | ±10 % |
| `landau` | frequency ω [ω_pe] | 1.4141 | 1.4157 | -0.11% | ±2 % |
| `nonlinear` | early damping γ₁ | -0.249 | −0.29 (Cheng & Knorr) | — | reported |
| `nonlinear` | trapping growth γ₂ | 0.082 | +0.08 (Cheng & Knorr) | — | reported |
| `dawson` | sheet frequency (median over 304 sheets) | — | ω_pe | 0.31% | 1 % |
| `dawson` | sheet amplitude (median) | — | v₀ \|sin kx₀\|/ω_pe | 0.39% | 2 % |
| `wavebreaking` | first sheet crossing [1/ω_pe] | 0.973 | 0.985 | -1.2% | ±5 % |
| `relativistic` | sheet frequency (median over 304 sheets) | — | exact period | 0.075% | 0.5 % |

In the relativistic case the frequency shift itself is 1.5%
(the median of 1 − ω/ω_pe over the sheets), so the measured period resolves the relativistic correction
with a large margin. Gauss's law holds to round-off in every run (max |∇·E − ρ|: `landau` 5.1e-13, `nonlinear` 8.8e-13, `dawson` 1.4e-13, `wavebreaking` 1.0e-13, `relativistic` 3.7e-13).

### Linear Landau damping

![damped mode, linear](images/landau_damping/landau-mode.png)

|E_x(k)| of the perturbed mode on a log axis. The oscillation decays along the dashed line, whose slope
is the kinetic damping rate γ = -0.1534 ω_pe, until the thermal noise floor is
reached.

### Nonlinear damping and trapping

![damped mode, nonlinear](images/landau_damping/nonlinear-mode.png)

The large-amplitude wave first decays faster than linear theory predicts (dashed), at a rate close to
Cheng & Knorr's γ₁ (dotted). Trapped electrons then make the envelope grow again at a rate close to
γ₂ (dash-dot).

### Cold sheets: Dawson oscillation, wave breaking, relativistic oscillation

![Dawson sheets](images/landau_damping/dawson-sheets.png)
![wave-breaking sheets](images/landau_damping/wavebreaking-sheets.png)
![relativistic sheets](images/landau_damping/relativistic-sheets.png)

Positions x(t) of tracked electrons (sheets). In `dawson` every sheet is a pure sinusoid at ω_pe; in
`wavebreaking` the trajectories cross shortly after ω_pe t ≈ 1; in `relativistic` the period is longer
than 2π/ω_pe, as the exact solution predicts.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/landau_damping/run.py --config examples/landau_damping/configs/landau.yaml \
    --out output/wiki/landau_damping/landau
python examples/landau_damping/analyze.py output/wiki/landau_damping/landau --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `landau` | fresh run | `a8caa8f69` | 5dafbd51 | 2026-11-10T02:09:54+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/landau_damping/landau` | — |
| `nonlinear` | fresh run | `a8caa8f69` | f99bfa06 | 2026-11-10T02:11:37+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/landau_damping/nonlinear` | — |
| `dawson` | fresh run | `a8caa8f69` | ebb6b7ff | 2026-11-10T02:13:46+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/landau_damping/dawson` | — |
| `wavebreaking` | fresh run | `a8caa8f69` | 5cc8fca9 | 2026-11-10T02:14:14+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/landau_damping/wavebreaking` | — |
| `relativistic` | fresh run | `a8caa8f69` | ba89a79a | 2026-11-10T02:14:40+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/landau_damping/relativistic` | — |

## References

- L. D. Landau, "On the vibrations of the electronic plasma", J. Phys. USSR 10, 25 (1946).
- J. M. Dawson, "Nonlinear electron oscillations in a cold plasma", Phys. Rev. 113, 383 (1959).
- C. Z. Cheng and G. Knorr, "The integration of the Vlasov equation in configuration space",
  J. Comput. Phys. 22, 330 (1976).
- B. D. Fried and S. D. Conte, *The Plasma Dispersion Function* (Academic Press, 1961).

---
*Numbers, charts and animations of this article: analysis commit `4c2c58602`, 2026-11-10.*
