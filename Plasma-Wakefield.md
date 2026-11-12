**English** · [日本語](Plasma-Wakefield-ja) · source: [`examples/wakefield`](https://github.com/ytworks/pypic/tree/main/examples/wakefield)

# Plasma wakefield of a laser pulse and of an electron bunch

A short driver that crosses a cold plasma leaves a plasma wave behind it: every point oscillates at
ω_pe, and the pattern follows the driver. The driver is a laser pulse sent in by an antenna or a rigid
electron bunch, and the box follows it (moving window). Two weak drivers are compared with the linear
theory: the amplitude of the wake on the axis is 0.987 of the theory
behind the pulse and 1.005 behind the bunch.
A third, strong pulse (a₀ = 4) empties a cavity of electrons behind it and traps electrons
in it: the cavity has the radius 4.69 c/ω_pe (scaling of Lu et al. 2007:
4), and the fastest trapped electrons reach u_x = 457.

## Physics

**Linear wake.** In a cold plasma with ions at rest the electron density answers the driver point by
point as a driven oscillator at ω_pe, so behind a driver of the speed v the wake is a wave with the
wavenumber k_w = ω_pe / v. Fields are in units of m c ω_pe / e.

**Laser pulse.** A pulse with the field envelope a₀ exp(−t²/τ²) exp(−r²/w²) pushes the electrons with
its ponderomotive force. Behind it

```math
E_x = k_w A\, e^{-2r^2/w^2} \cos(t - k_w x) , \qquad
E_r = \frac{4r}{w^2} A\, e^{-2r^2/w^2} \sin(t - k_w x) , \qquad
A = a_0^2\, \frac{\tau}{4} \sqrt{\frac{\pi}{2}}\, e^{-\tau^2/8} ,
```

which is largest for τ = 2 (the resonant Gaussian pulse of Schroeder et al. 2011). a₀ and w are the
local values of the diffracting beam, and a₀² is 1/η larger inside the plasma than in vacuum
(η = √(1 − ω_pe²/ω₀²): the pulse keeps its energy flux through the density ramp). The ratio
E_r / E_x = 4 r v / w² does not depend on a₀.

**Speed of the pulse.** On the Yee grid the pulse travels with the group velocity of the grid,

```math
v_g = \frac{\sin(k\,\Delta x)/\Delta x}{\sin(\omega_0 \Delta t)/\Delta t} , \qquad
\frac{\sin^2(\omega_0 \Delta t/2)}{\Delta t^2} = \frac{\sin^2(k\,\Delta x/2)}{\Delta x^2} + \frac{1}{4} ,
```

which is 0.99142 here, against √(1 − ω_pe²/ω₀²) = 0.99499 without
the grid. The comparison uses the grid value.

**Electron bunch.** A rigid Gaussian bunch of the peak density n_b, the lengths σ_x and σ_r and the
speed β leaves

```math
E_x = n_b \sqrt{2\pi}\, \sigma_x\, e^{-k_w^2 \sigma_x^2/2}\, R(r) \cos(k_w \xi) , \qquad
R(r) = k_w^2 \int_0^\infty r'\, e^{-r'^2/2\sigma_r^2}\, I_0(k_w r_<)\, K_0(k_w r_>)\, dr' ,
```

with ξ = x − βt and k_w = 1/β (Muggli, arXiv:2007.05226, Eqs. 1 and 3, for β = 1).

| quantity | laser pulse | electron bunch |
|---|---|---|
| speed of the driver | 0.99142 c | 0.99499 c |
| E_x amplitude on the axis | 3.853e-03 (at the focus) | 0.0350 |
| radial structure | E_r / E_x = 0.4957 at r = w/2 | R(σ_r) / R(0) = 0.7516 |
| Rayleigh length of the pulse | 79.6 c/ω_pe | — |

**Strong pulse (blowout).** A pulse with a₀ ≳ 2 and the matched waist w = 2√a₀ expels the electrons from
a nearly spherical cavity of the radius R = 2√a₀ behind it; the ions stay. On the axis the field of the
cavity is linear, E_x = (x − x_c)/2 through its centre x_c, so its largest value is √a₀. The wake follows
the pulse at the speed 1 − 3ω_pe²/(2ω₀²); an electron trapped at the back of the cavity stays in the
accelerating half over the dephasing length (2/3)(ω₀/ω_pe)² R and gains (2/3)(ω₀/ω_pe)² a₀ m c² there
(Lu et al. 2007). These are scalings, not a solution, so the strong pulse has no gate.

| quantity (a₀ = 4, ω₀ = 10 ω_pe) | scaling of Lu et al. 2007 |
|---|---|
| radius of the cavity | 4 c/ω_pe |
| slope of E_x on the axis | 0.5 |
| speed of the wake | 0.985 c |
| dephasing length | 267 c/ω_pe |
| energy gain there | 267 m c² |

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, the plasma density n₀ = 1, fields in
m c ω_pe / e. The driver moves along +x.

- **Plasma**: electrons and ions (mass 1836) at 8 particles per cell each, loaded
  at the same places, so the plasma has no field before the driver arrives. The particles of a cell sit
  on a 2 × 2 × 2 lattice, so the plasma also starts without the density noise of random places. The
  density rises over a ramp.
- **Laser pulse** (`laser_linear`): a₀ = 0.1, τ = 2,
  waist w = 4, ω₀ = 10 ω_pe, linearly
  polarised along y. The antenna is a plane of currents in the vacuum before the ramp. The focus is at
  x = 31.42; since the Rayleigh length is not long against the path, a₀²
  on the axis changes by up to 13 % along it and the theory is evaluated at the place of the measurement.
- **Strong pulse** (`laser_bubble`, a recorded run): a₀ = 4, τ = 2,
  w = 4 = 2√a₀, ω₀ = 10 ω_pe, focus at the top of the density ramp
  (x = 8). The box is 40 c/ω_pe wide with transverse cells of
  0.125 c/ω_pe, and the pulse crosses 172 c/ω_pe of plasma with
  8,117 shifts of the window.
- **Electron bunch** (`beam_linear`): n_b = 0.05 n₀,
  σ_x = σ_r = 1, γ = 10. The bunch has the
  mass 10⁶, so it does not slow down, and it is loaded on a partner of the opposite charge at rest, so
  the run starts neutral and without a field. The partner stays behind as a charge that the plasma
  screens.
- **Moving window**: the box starts to move when the driver is 8 c/ω_pe
  behind its upper x face and then moves one cell at a time at the speed of light. The lower x face is
  open; the upper one is a conducting wall behind a vacuum margin of 1 c/ω_pe, and the plasma is loaded
  plane by plane as the box reaches it. Positions and outputs are laboratory values. The pulse run
  shifts the window 2,024 times, the bunch run
  482 times.
- **Transverse faces**: periodic for the pulse, conducting walls for the bunch (between periodic faces
  the charge of the partner would add a uniform E_x of about 2 % of the wake).

| case | `laser_linear` | `beam_linear` | `laser_bubble` |
|---|---|---|---|
| **data** | fresh run | fresh run | recorded production run |
| **solver** | explicit | explicit | explicit |
| **grid (cells)** | 1,152 × 128 × 128 | 384 × 192 × 192 | 1,536 × 320 × 320 |
| **box [c/ω_pe]** | 22.62 × 24 × 24 | 48 × 24 × 24 | 30.16 × 40 × 40 |
| **Δx [c/ω_pe]** | 0.01963 × 0.1875 × 0.1875 | 0.125 | 0.01963 × 0.125 × 0.125 |
| **Δt [1/ω_pe]** | 0.009817 | 0.0625 | 0.009817 |
| **steps** | 6,160 | 1,416 | 19,120 |
| **t_end [1/ω_pe]** | 60.48 | 88.5 | 187.7 |
| **particles per cell** | 8 | 8 | 8 |
| **macro-particles** | 235,274,240 | 233,057,104 | 2,099,609,600 |
| **species** | electron (q=-1, m=1): n=1, θ=0, table along x<br>ion (q=+1, m=1836): n=1, θ=0, table along x | electron (q=-1, m=1): n=1, θ=0, table along x<br>ion (q=+1, m=1836): n=1, θ=0, table along x<br>bunch (q=-1, m=1e+06): n=0.05, u=(9.95, 0, 0), θ=0, gauss along x × gauss along y × gauss along z<br>partner (q=+1, m=1e+06): n=0.05, θ=0, gauss along x × gauss along y × gauss along z | electron (q=-1, m=1): n=1, θ=0, table along x<br>ion (q=+1, m=1836): n=1, θ=0, table along x |
| **boundaries** | x: open/reflecting, y: periodic, z: periodic, moving window: speed c from t = 20.72 | x: open/reflecting, y: reflecting, z: reflecting, moving window: speed c from t = 28.14 | x: open/reflecting, y: periodic, z: periodic, moving window: speed c from t = 28.32 |
| **external / initial fields** | laser antenna at x = 2: a0 = 0.1, ω = 10; waist 4; focus at x = 31.42 | none | laser antenna at x = 2: a0 = 4, ω = 10; waist 4; focus at x = 8 |
| **current filter** | none | none | none |
| **GPUs** | 8 | 8 | 8 |
| **wall time** | 123 s | 28 s | 51.6 min |

<details><summary>Planner parameters</summary>

| planner parameter | `laser_linear` | `beam_linear` | `laser_bubble` |
|---|---|---|---|
| `driver` | laser | bunch | laser |
| `nx` | 1,152 | 384 | 1,536 |
| `window_lead` | 8 | 8 | 8 |
| `focus` | 31.42 | — | 8 |
| `n_perp` | 128 | 192 | 320 |
| `width` | 24 | 24 | 40 |
| `cells_per_wavelength` | 32 | — | 32 |
| `transverse` | periodic | reflecting | periodic |
| `ramp` | 4 × 8 × 58 × 61 | 2 × 5 × 107 × 110 | 4 × 8 × 190 × 194 |
| `x_end` | 54 | 100 | 180 |
| `omega0` | 10 | — | 10 |
| `a0` | 0.1 | — | 4 |
| `duration` | 2 | — | 2 |
| `waist` | 4 | — | 4 |
| `plane_x` | 2 | — | 2 |
| `ppc` | 8 | 8 | 8 |
| `lattice` | 2 × 2 × 2 | 2 × 2 × 2 | 2 × 2 × 2 |
| `dx` | — | 0.125 | — |
| `bunch_density` | — | 0.05 | — |
| `sigma_x` | — | 1 | — |
| `sigma_r` | — | 1 | — |
| `gamma` | — | 10 | — |
| `start` | — | 12 | — |
| `regime` | — | — | blowout |
| `n_out` | — | — | 20 |
| `u_range` | — | — | -20 × 520 |

</details>

## Animation

![wake of a laser pulse](images/wakefield/laser_linear.gif)

The plane through the axis normal to the polarisation, at its laboratory place; the frame follows the
window.

- **Top, E_x**: the wake.
- **Middle, E_z**: the radial field of the wake in this plane.
- **Bottom, E_y**: the laser pulse.

![wake of an electron bunch](images/wakefield/beam_linear.gif)

- **Top, E_x** and **middle, E_z** as above.
- **Bottom, density of the bunch.**

![wake of a strong laser pulse](images/wakefield/laser_bubble.gif)

The strong pulse (`laser_bubble`) in the same plane.

- **Top, electron density**: the cavity behind the pulse and the cavities that follow it.
- **Second, E_x**: electrons are accelerated forward where E_x is negative (blue), in the back half of a
  cavity.
- **Third, E_y**: the laser pulse.
- **Bottom, phase space (x, u_x) of the electrons**: the trapped electrons, from the back of the first
  cavity forward.

## Comparison with the linear theory

![wake of the pulse](images/wakefield/laser_linear-wakefield.png)

![wake of the bunch](images/wakefield/beam_linear-wakefield.png)

E_x in the plane through the axis at the last output, and E_x on the axis with the fit and the amplitude
of the theory. The fit is E_x = c A_th(x) cos(k x + φ) + b with the amplitude A_th of the theory and free
c, k, φ, b, behind the driver and no closer than 1 c/ω_pe to the lower face of the box. The radial
structure is measured on the two lines at r = w/2 (pulse) or r = σ_r (bunch) with the same k and φ.

| quantity | PIC | linear theory | gate |
|---|---|---|---|
| pulse: amplitude of E_x on the axis, PIC / theory | 0.9867 | 1 (amplitude 3.853e-03 at the focus) | within 5 % |
| pulse: wavenumber, k v_g | 0.9998 | 1 | within 2 % |
| pulse: E_r / E_x at r = w/2, PIC / theory | 1.0006 | 1 (ratio 0.4957) | within 10 % |
| bunch: amplitude of E_x on the axis, PIC / theory | 1.0051 | 1 (amplitude 0.0350) | within 5 % |
| bunch: wavenumber, k β | 0.9975 | 1 | within 2 % |
| bunch: amplitude at r = σ_r over the one on the axis | 0.7458 | 0.7516 | within 10 % |
| Gauss's law, max\|∇·E − ρ\| | 1e-13 (pulse), 4e-15 (bunch) | — | ≤ 1e-10 |

The gate criteria were fixed before the first run.

## Strong pulse: the cavity and the trapped electrons

![cavity of the strong pulse](images/wakefield/laser_bubble-wakefield.png)

The last output (t = 187.7). Top: the electron density in the plane through the axis, with
E_x on the axis (orange) and the line fitted at its zero inside the first cavity (dashed). Middle: the
phase space (x, u_x) of the electrons. Bottom: the spectrum of u_x of all electrons of the box; electrons
right of the dashed line (u_x > 20) count as trapped.

| quantity | PIC | scaling of Lu et al. 2007 |
|---|---|---|
| radius of the cavity | 4.69 | 4 |
| slope of E_x at its zero in the cavity | 0.446 | 0.5 |
| a₀ of the pulse | 3.87 (largest of the outputs 5.56, at t = 84) | 4 at the focus |
| electrons with u_x > 20 | 54.4 n₀ (c/ω_pe)³; for a wavelength of 0.8 µm 1.96e+09 electrons, 313 pC | — |
| u_x of these electrons | mean 146, largest 457 | 267 at the dephasing length |
| Gauss's law, max\|∇·E − ρ\| over the run | 3.7e-11 | ≤ 1e-10 (contract of the engine) |

- **The pulse does not keep its shape.** Its a₀ rises to 5.56 at
  t = 84 and falls back to 3.87; the radius of the cavity
  is 3.94 at t = 19 and 4.69 at the last output. The
  slope of E_x stays between 0.41 and 0.46.
- **Electrons are trapped all through the run**, from t = 28 on, so the spectrum is
  broad. The largest u_x is above the 267 of the scaling from
  t = 103 on (275) and still grows when the run ends,
  after 172 of the 267 c/ω_pe of the dephasing length.
- **The extremes of E_x on the axis**, 4.42 and -8.66, are a spike
  0.06 c/ω_pe wide at the trapped electrons, not the field of the cavity, which the slope measures.

## Notes

- **Without the driver** (test runs of this example, recorded in
  [`docs/plans/2026-11-11-wakefield.md`](https://github.com/ytworks/pypic/blob/main/docs/plans/2026-11-11-wakefield.md),
  as are the next two notes) both boxes stay exactly at rest: E_x = 0 on the axis and the density of the
  plateau is n₀ in every sample. The lattice load leaves no noise for the window to move.
- **Window against a box at rest.** The same runs in a box as long as the plasma give the same wake: on
  the same laboratory interval of the last output E_x on the axis of the pulse run differs by at most
  1.9e-9 of its maximum, and the one of the bunch run in no stored bit (float32 output). The box at rest
  holds 2.8 (pulse) and 2.3 (bunch) times the cells.
- **Lattice load.** With 8 particles at random places in the cell both amplitudes fail the gate in the
  box at rest (−8.3 % for the pulse, −6.9 % for the bunch). The loss grows with the age of the
  oscillation and becomes smaller with more particles per cell. Its cause is not established, and
  further behind the driver the wake decays with the lattice load too.
- **The ripple at the front of the E_x curve of the pulse run** is at the place of the laser pulse; the
  fit starts behind it.
- **∇·B in the run of the strong pulse** is 1.6e-11 at most while the pulse enters and 1.7e-12 to 2.7e-12
  afterwards, above the absolute 1e-12 of the engine's contract: one rounding unit of a field of 50 over
  the cell of 0.0196 c/ω_pe is 3.6e-13. The Gauss residual rises through the run (2.0e-11, 2.9e-11,
  3.6e-11 and 3.7e-11 in its four quarters); the cause of its part on the axis is not established.

## Reproduce

```bash
python -m pypic.launch -n 8 examples/wakefield/run.py \
    --config examples/wakefield/configs/laser_linear.yaml --out output/wiki/wakefield/laser_linear
python examples/wakefield/analyze.py output/wiki/wakefield/laser_linear --movie
```

`beam_linear` and `laser_bubble` run the same way. `--set drive=false` runs a box without the driver.

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `laser_linear` | fresh run | `d0317ad3f` | baf9db57 | 2026-11-12T11:27:40+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/wakefield/laser_linear` | — |
| `beam_linear` | fresh run | `d0317ad3f` | 4f332bcb | 2026-11-12T11:29:55+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/wakefield/beam_linear` | — |
| `laser_bubble` | recorded production run | `da4e27e2c` | b738687c | 2026-11-12T10:27:52+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wakefield/laser_bubble` | `bench/results/2026-11-12-da4e27e2c-example-wakefield-laser_bubble-run-b738687c.json` |

## References

- C. B. Schroeder, C. Benedetti, E. Esarey and W. P. Leemans, "Nonlinear pulse propagation and phase
  velocity of laser-driven plasma waves" (2011), [OSTI 1013067](https://www.osti.gov/servlets/purl/1013067).
- P. Muggli, "Beam-driven systems, plasma wakefield acceleration", CERN Accelerator School 2019,
  arXiv:2007.05226.
- W. Lu, M. Tzoufras, C. Joshi, F. S. Tsung, W. B. Mori, J. Vieira, R. A. Fonseca and L. O. Silva,
  "Generating multi-GeV electron bunches using single stage laser wakefield acceleration in a 3D
  nonlinear regime", Phys. Rev. ST Accel. Beams 10, 061301 (2007).

---
*Numbers, charts and animations of this article: analysis commit `d0317ad3f`, 2026-11-12.*
