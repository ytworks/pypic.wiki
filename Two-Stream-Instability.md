**English** · [日本語](Two-Stream-Instability-ja) · source: [`examples/two_stream`](https://github.com/ytworks/pypic/tree/main/examples/two_stream)

# Two-stream and Buneman instabilities

Two interpenetrating particle beams are unstable. A small electrostatic wave along the drift bunches
the beams, the bunching charge reinforces the wave, and the wave grows exponentially until it traps
the beam particles. pypic runs this in 3-D for five configurations and measures the growth rate of the
fastest-growing mode, which linear theory predicts exactly. All five measured rates lie within the
±10 % gate: from -4.7% (Buneman) to +3.5%
(implicit scheme).

## Physics

The planner solves the relativistic warm-fluid dispersion relation of all beams s (density n_s, drift
velocity v_s, Lorentz factor γ_s, thermal speed v_ts) for the fastest-growing wavenumber k_max and its
growth rate γ_max:

```math
1 = \sum_s \frac{\omega_{ps}^2 / \gamma_s^3}{(\omega - k v_s)^2 - 3 k^2 v_{ts}^2},
\qquad \omega = \omega_r + i\gamma .
```

The box is four k_max wavelengths long, so the fastest mode is the m = 4 Fourier mode of E_x. Its
amplitude must grow as e^{γ_max t} during the linear phase.

| config | set-up | theory k_max [ω_pe/c] | theory γ_max [ω_pe] | theory ω_r [ω_pe] |
|---|---|---|---|---|
| `ei` | two electron beams at u = ±0.2 c through ions at rest (m_i/m_e = 1836) | 3.032 | 0.3415 | 0 |
| `ep` | pair plasma: electrons and positrons, each in two beams at u = ±0.3 c | 2.828 | 0.4681 | 0 |
| `eip` | electron beams ±0.2 c over ions (m_i/m_e = 100) with a positron fraction 0.3 | 5.588 | 0.3322 | 0.499 |
| `ei_implicit` | `ei` with the energy-conserving implicit scheme | 3.032 | 0.3415 | 0 |
| `buneman` | one electron beam (u = 0.2 c) through ions at rest | 5.002 | 0.0537 | 0.0353 |

- **Symmetric beams** (`ei`, `ep`): the unstable root is purely growing (ω_r = 0), so the wave
  pattern stands still while it grows.
- **Buneman**: the electrons stream through ions at rest. The ion inertia makes the instability slow;
  the cold-plasma limit is γ = (√3/2)(m_e/2m_i)^{1/3} ω_pe = 0.0561 ω_pe for hydrogen. The planner uses the
  warm root above. The wave has a real frequency, so it travels.
- **Implicit scheme** (`ei_implicit`): Crank–Nicolson fields with an implicit-midpoint push conserve the
  total energy exactly. The run uses Δx ≈ 13 λ_De and cΔt/Δx = 1, beyond the explicit stability limits.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, densities in n₀, momenta as u = γv/c,
temperatures θ = T/(m c²).

| case | `ei` | `ep` | `eip` | `ei_implicit` | `buneman` |
|---|---|---|---|---|---|
| **data** | fresh run | fresh run | fresh run | fresh run | fresh run |
| **solver** | explicit | explicit | explicit | implicit | explicit |
| **grid (cells)** | 128 × 32 × 32 | 128 × 32 × 32 | 128 × 32 × 32 | 64 × 16 × 16 | 128 × 8 × 8 |
| **box [c/ω_pe]** | 8.29 × 2.072 × 2.072 | 8.887 × 2.222 × 2.222 | 4.498 × 1.124 × 1.124 | 8.29 × 2.072 × 2.072 | 5.024 × 0.314 × 0.314 |
| **Δx [c/ω_pe]** | 0.06477 | 0.06943 | 0.03514 | 0.1295 | 0.03925 |
| **Δt [1/ω_pe]** | 0.03552 | 0.03808 | 0.01927 | 0.1295 | 0.02153 |
| **steps** | 2,473 | 1,684 | 4,686 | 679 | 10,374 |
| **t_end [1/ω_pe]** | 87.85 | 64.13 | 90.31 | 87.95 | 223.3 |
| **particles per cell** | 16 | 16 | 16 | 16 | 16 |
| **macro-particles** | 6,291,456 | 8,388,608 | 8,388,608 | 786,432 | 262,144 |
| **species** | electron (q=-1, m=1): n=0.5, u=(0.2, 0, 0), θ=0.0001; n=0.5, u=(-0.2, 0, 0), θ=0.0001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=0.5, u=(0.3, 0, 0), θ=0.0001; n=0.5, u=(-0.3, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=0.5, u=(0.3, 0, 0), θ=0.0001; n=0.5, u=(-0.3, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=0.5, u=(0.2, 0, 0), θ=0.0001; n=0.5, u=(-0.2, 0, 0), θ=0.0001<br>ion (q=+1, m=100): n=0.7, θ=1e-06<br>positron (q=+1, m=1): n=0.3, θ=0.0001 | electron (q=-1, m=1): n=0.5, u=(0.2, 0, 0), θ=0.0001; n=0.5, u=(-0.2, 0, 0), θ=0.0001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=1, u=(0.2, 0, 0), θ=0.0001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 |
| **boundaries** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | none | none | none | none | none |
| **current filter** | none | none | none | none | none |
| **GPUs** | 4 | 4 | 4 | 4 | 4 |
| **wall time** | 19 s | 17 s | 45 s | 81 s | 69 s |

<details><summary>Planner parameters (the physics inputs of each config)</summary>

| planner parameter | `ei` | `ep` | `eip` | `ei_implicit` | `buneman` |
|---|---|---|---|---|---|
| `mixture` | e-i | e-p | e-i-p | e-i | e-i |
| `mass_ratio` | 1836 | — | 100 | 1836 | 1836 |
| `Z` | 1 | — | 1 | — | — |
| `mode` | electron | symmetric | electron | electron | buneman |
| `u_drift` | 0.2 | 0.3 | 0.2 | 0.2 | 0.2 |
| `beam_fraction` | 0.5 | — | — | — | — |
| `T_e_eV` | 51.1 | 51.1 | 51.1 | 51.1 | 51.1 |
| `T_i_eV` | 5.11 | — | — | 5.11 | 5.11 |
| `solver` | explicit | explicit | explicit | implicit | explicit |
| `n_wavelengths` | 4 | 4 | 4 | 4 | 4 |
| `transverse_ratio` | 0.25 | 0.25 | 0.25 | 0.25 | 0.0625 |
| `ppc` | 16 | 16 | 16 | 16 | 16 |
| `growth_times` | 30 | 30 | 30 | 30 | 12 |
| `positron_fraction` | — | — | 0.3 | — | — |
| `cells_per_wavelength` | — | — | — | 16 | — |

</details>

## Animations

### Electron–ion two-stream (`ei`)

![ei two-stream animation](images/two_stream/ei.gif)

- **Top left, electron phase space (x, u_x)**: the two beams at u_x = ±0.2 start to
  wiggle at the k_max wavelength. They roll up into vortices, where particles are trapped in the wave,
  and finally merge into a broad plateau.
- **Top right, E_x(x, t)**, averaged over y and z: four wavelengths grow out of the thermal noise. The
  pattern stands still because ω_r = 0.
- **Bottom left, E_x in an x–y plane**: the wavefronts are planes, because the wave is electrostatic
  with k along x.
- **Bottom right, energies**: the electric energy rises as a straight line on the log axis, at 2γ, and
  saturates once the beams are trapped. Some magnetic energy grows too: the 3-D beams are also
  unstable to transverse filamentation, which the planner estimates at γ ≈ 0.19 ω_pe.

### Buneman instability (`buneman`)

![Buneman animation](images/two_stream/buneman.gif)

The growth is about six times slower than in `ei`. The tilted stripes of E_x(x, t) show that the wave
travels (ω_r ≠ 0). At saturation the wave traps the electron beam in large phase-space vortices, and the
ion kinetic energy rises by an order of magnitude: the instability takes energy from the electron drift
and gives part of it to the ions.

## Comparison with linear theory

### Growth of the fastest mode

![growth of the k_max mode in every configuration](images/two_stream/growth.png)

|E_x| of the k_max Fourier mode in every configuration. The dashed line has the slope of the
linear-theory growth rate, and the shaded band is the window of the exponential fit. The measured
exponential phase follows the theory slope over two to three decades, up to saturation.

### Measured against predicted growth rate

![measured over predicted growth rate](images/two_stream/growth_ratio.png)

| config | γ theory [ω_pe] | γ PIC [ω_pe] | error | gate | max \|∇·E − ρ\| | max \|∇·B\| |
|---|---|---|---|---|---|---|
| `ei` | 0.3415 | 0.3516 | +3.0% | ±10 % | 1.6e-12 | 4.3e-15 |
| `ep` | 0.4681 | 0.4602 | -1.7% | ±10 % | 6.0e-13 | 1.0e-14 |
| `eip` | 0.3322 | 0.3247 | -2.3% | ±10 % | 3.0e-12 | 8.5e-15 |
| `ei_implicit` | 0.3415 | 0.3536 | +3.5% | ±10 % | 5.8e-13 | 1.5e-15 |
| `buneman` | 0.0537 | 0.0512 | -4.7% | ±10 % | 1.4e-12 | 1.7e-14 |

Gauss's law and ∇·B hold to round-off in every run (contracts: 1e-10 and 1e-12). The charge
conservation comes from the deposition itself, never from a Poisson correction.

### Energy conservation: explicit and implicit

![total energy error, explicit and implicit](images/two_stream/energy.png)

The implicit scheme keeps the total energy (particles + fields) to 1.9e-10
of its initial value over the whole run, well inside its 1e-8 contract. The explicit scheme drifts by
2.2e-03. Explicit PIC does not conserve energy exactly, so this quantity is only
monitored for it.

<details><summary>Full diagnostic figure of each configuration</summary>

Each figure shows the energy history, the conservation history, all E_x modes with the fit, the
electron phase space at mid-run and at the end, and E_x(x, t).

![ei](images/two_stream/ei-summary.png)
![ep](images/two_stream/ep-summary.png)
![eip](images/two_stream/eip-summary.png)
![ei_implicit](images/two_stream/ei_implicit-summary.png)
![buneman](images/two_stream/buneman-summary.png)

</details>

## Notes

- The fit window is chosen automatically (`pypic.analysis.spectral.fit_growth`). In `eip` the positrons
  break the symmetry, so ω_r ≠ 0, and a two-wave model is fitted.
- `buneman` sets `remove_mean_current`: in a periodic box the net current of the drifting electrons would
  otherwise drive a uniform E_x that decelerates the whole beam. Removing the mean current models a
  return current.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/two_stream/run.py --config examples/two_stream/configs/ei.yaml \
    --out output/wiki/two_stream/ei
python examples/two_stream/analyze.py output/wiki/two_stream/ei --movie
```

All the runs, charts and pages of this wiki: `python scripts/build_wiki.py run`, then `collect` and
`render` (see [`scripts/build_wiki.py`](https://github.com/ytworks/pypic/blob/main/scripts/build_wiki.py)).
`run` makes only the fresh gate-size runs; `collect` also needs the output of the recorded production runs
of the other pages, which is not in git (see [Home](Home#how-the-pages-are-made)). `render` alone works from
the checked-in `docs/wiki/data.json`.

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `ei` | fresh run | `a8caa8f69` | 2e46e170 | 2026-11-10T02:00:00+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/two_stream/ei` | — |
| `ep` | fresh run | `a8caa8f69` | 8fbd39e5 | 2026-11-10T02:00:23+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/two_stream/ep` | — |
| `eip` | fresh run | `a8caa8f69` | b8d4c426 | 2026-11-10T02:00:43+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/two_stream/eip` | — |
| `ei_implicit` | fresh run | `a8caa8f69` | 05e1ac93 | 2026-11-10T02:01:32+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/two_stream/ei_implicit` | — |
| `buneman` | fresh run | `a8caa8f69` | 889ac06c | 2026-11-10T02:05:19+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/two_stream/buneman` | — |

## References

- O. Buneman, "Dissipation of currents in ionized media", Phys. Rev. 115, 503 (1959).
- C. K. Birdsall and A. B. Langdon, *Plasma Physics via Computer Simulation* (IOP, 1991).

---
*Numbers, charts and animations of this article: analysis commit `4c2c58602`, 2026-11-10.*
