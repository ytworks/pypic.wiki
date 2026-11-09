**English** · [日本語](Filamentation-Instability-ja) · source: [`examples/filamentation`](https://github.com/ytworks/pypic/tree/main/examples/filamentation)

# Current filamentation (Weibel) instability

Two plasma beams streaming through each other along ±x are unstable to perturbations across the flow.
A small transverse ripple of the current makes a magnetic field that pinches like currents together and
pushes opposite currents apart. The ripple grows into current filaments, and the magnetic field they
carry is what later mediates collisionless shocks. Over the modes m = 2…10, the growth rates measured in
the pair plasma lie a median 2.2% from the cold relativistic
theory (gate 10 %).

## Physics

For cold beams of drift β (Lorentz factor γ) along x and a wave vector k across the flow, the
relativistic fluid theory gives the growth rate Γ of a purely growing mode (c = 1):

```math
\Gamma^4 + \Gamma^2\left(k^2 + \sum_s \frac{\omega_{ps}^2}{\gamma_s^3}\right) - k^2 \sum_s \frac{\omega_{ps}^2\beta_s^2}{\gamma_s} = 0 .
```

The response along the drift carries the longitudinal mass γ³m. Γ increases with k and tends to
βω_p/√γ for k ≫ ω_p/c. The planner evaluates Γ for every Fourier mode that fits in the box.

| config | beams | Γ of the fastest mode in the box | Γ for k → ∞ | trapping estimate of B_sat |
|---|---|---|---|---|
| `pair` | electrons and positrons, each in two beams at u = ±0.5 | 0.582 ω_pe | 0.598 ω_pe | 0.150 |
| `electron_ion` | electron beams at u = ±1 over ions at rest | 0.582 ω_pe | 0.595 ω_pe | 0.169 |

The magnetic field saturates roughly when the filaments' field traps the beam particles, i.e. when the
bounce frequency in the field reaches the growth rate: B_sat ≈ γ₀mΓ²/(qβ₀k) (Davidson et al. 1972).

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe. The box is only 4 cells long along the
flow, which excludes the two-stream modes (k ∥ v), and resolves k in the (y, z) plane with 10 cells per
skin depth c/ω_p.

| case | `pair` | `electron_ion` |
|---|---|---|
| **data** | fresh run | fresh run |
| **solver** | explicit | explicit |
| **grid (cells)** | 4 × 256 × 256 | 4 × 256 × 256 |
| **box [c/ω_pe]** | 0.2777 × 17.77 × 17.77 | 0.3926 × 25.13 × 25.13 |
| **Δx [c/ω_pe]** | 0.06942 | 0.09815 |
| **Δt [1/ω_pe]** | 0.03808 | 0.05383 |
| **steps** | 1,128 | 798 |
| **t_end [1/ω_pe]** | 42.95 | 42.96 |
| **particles per cell** | 16 | 16 |
| **macro-particles** | 16,777,216 | 12,582,912 |
| **species** | electron (q=-1, m=1): n=0.5, u=(0.5, 0, 0), θ=0.0001; n=0.5, u=(-0.5, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=0.5, u=(0.5, 0, 0), θ=0.0001; n=0.5, u=(-0.5, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=0.5, u=(1, 0, 0), θ=0.0001; n=0.5, u=(-1, 0, 0), θ=0.0001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-08 |
| **boundaries** | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | none | none |
| **current filter** | none | none |
| **GPUs** | 4 | 4 |
| **wall time** | 16 s | 12 s |

<details><summary>Planner parameters</summary>

| planner parameter | `pair` | `electron_ion` |
|---|---|---|
| `mixture` | e-p | e-i |
| `u0` | 0.5 | 1 |
| `theta` | 0.0001 | 0.0001 |
| `L_perp_wavelengths` | 4 | 4 |
| `cells_per_skin_depth` | 10 | 10 |
| `nx` | 4 | 4 |
| `ppc` | 16 | 16 |
| `growth_times` | 25 | 25 |

</details>

## Animation

![filamentation in the pair plasma](images/filamentation/pair.gif)

`pair`, in the (y, z) plane across the flow.

- **Top left, B_z** and **top right, J_x**: from noise, a pattern of current filaments of alternating
  sign appears, each wrapped in its own magnetic field. Small filaments then merge into fewer, larger
  ones (the coalescence that follows saturation).
- **Bottom left, phase space (y, u_x)**: the two beams at u_x = ±0.5 are deflected
  as the magnetic field grows; late in the run the particles oscillate across the filaments, trapped in
  their magnetic field.
- **Bottom right, energies**: the magnetic energy grows exponentially, at twice the growth rate, and
  saturates at about 19% of the initial kinetic energy.

## Comparison with linear theory

![growth rate against k, pair plasma](images/filamentation/pair-filamentation.png)

`pair`. **Left**: the growth rate of every mode, measured from |B(k_⊥)| over one common linear window
(dots), on the cold-theory curve Γ(k) (dashed). **Middle**: |B(k)| of three modes against time: the
faster modes saturate first. **Right**: B_z at the magnetic-energy peak.

![growth rate against k, electron-ion](images/filamentation/electron_ion-filamentation.png)

`electron_ion` (reported, not a gate configuration), the same analysis.

| config | median \|Γ_PIC − Γ_theory\|/Γ_theory, m = 2…10 | maximum | gate | linear window [1/ω_pe] | ε_B at peak | peak time [1/ω_pe] |
|---|---|---|---|---|---|---|
| `pair` | 2.2% | 15.9% | 10 % | 6.8 – 10.4 | 0.195 | 31.7 |
| `electron_ion` | 9.0% | 15.9% | reported | 9.7 – 11.0 | 0.195 | 40.4 |

ε_B is the magnetic energy divided by the initial kinetic energy. Gauss's law holds to
5.5e-13 (`pair`) and 8.0e-13 (`electron_ion`).

## Notes

- **One common fit window.** Many modes grow at once, and all of them leave the linear regime when the
  fastest ones saturate. The window is therefore taken from the total magnetic energy: from two e-folds
  (in amplitude) above its initial noise to two e-folds below its peak.
- **Mode m = 1** is excluded from the gate: it grows slowest and is still buried in noise when the fast
  modes saturate.
- **`electron_ion`** is reported, not gated. Its measured rates follow the theory curve at small k but
  lie systematically below it at large k (median deviation 9.0%);
  the cause has not been investigated.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/filamentation/run.py --config examples/filamentation/configs/pair.yaml \
    --out output/wiki/filamentation/pair
python examples/filamentation/analyze.py output/wiki/filamentation/pair --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `pair` | fresh run | `a8caa8f69` | 49024833 | 2026-11-10T02:06:31+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/filamentation/pair` | — |
| `electron_ion` | fresh run | `a8caa8f69` | 4115c55b | 2026-11-10T02:06:51+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/filamentation/electron_ion` | — |

## References

- E. S. Weibel, "Spontaneously growing transverse waves in a plasma due to an anisotropic velocity
  distribution", Phys. Rev. Lett. 2, 83 (1959).
- B. D. Fried, "Mechanism for instability of transverse plasma waves", Phys. Fluids 2, 337 (1959).
- R. C. Davidson, D. A. Hammer, I. Haber and C. E. Wagner, "Nonlinear development of electromagnetic
  instabilities in anisotropic plasmas", Phys. Fluids 15, 317 (1972).

---
*Numbers, charts and animations of this article: analysis commit `4c2c58602`, 2026-11-10.*
