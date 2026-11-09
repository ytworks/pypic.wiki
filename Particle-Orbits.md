**English** · [日本語](Particle-Orbits-ja) · source: [`examples/particle_orbits`](https://github.com/ytworks/pypic/tree/main/examples/particle_orbits)

# Test-particle orbits in prescribed fields

The particle pusher is the heart of a PIC code. Here test electrons move in fields with known
closed-form relativistic orbits: they feel the fields but deposit no current, so the fields stay exactly
as prescribed. Every orbit is tracked at every step and compared with the exact solution. The largest
position error of any case is 0.32% of the orbit size (gyration), and
halving Δt divides the error by 3.76 (plane wave) to
4.00: the scheme is second order.

## Physics

| config | fields | exact solution |
|---|---|---|
| `gyration` | uniform B_z, u⊥ = 0.1 … 10 | rotation at qB/(γm), radius u⊥m/(qB) |
| `exb` | E_y and B_z, E/B = 0.5 | gyration around a guiding centre that drifts at E×B/B², solved exactly in the drifting frame |
| `hyperbolic` | uniform E_x, starting at rest | u = qEt/m, x = (m/qE)(√(1 + (qEt/m)²) − 1) |
| `e_gt_b` | E_y > B_z (E/B > 1) | hyperbolic motion in the frame moving at B/E, boosted back to the lab |
| `plane_wave` | vacuum plane wave, a₀ = 2, the exact Yee eigenmode | light-front invariant γ − u_x = 1: figure-8 orbit, drift a₀²/(4 + a₀²) = 0.5 c |

The solutions are in `examples/particle_orbits/theory.py` and are themselves checked against an ODE
integration to 1e-11. The relativistic Boris push rotates the momentum in B exactly, so |u| is conserved
to round-off in a pure magnetic field.

## Experimental conditions

Normalised units: c = 1, lengths in c/ω, times in 1/ω, where ω is the characteristic frequency of each
case (cyclotron or wave frequency). Eight test electrons per case, one GPU; every case is run at Δt and
again at Δt/2 (the plane wave also halves Δx).

| case | `gyration` | `exb` | `hyperbolic` | `e_gt_b` | `plane_wave` |
|---|---|---|---|---|---|
| **data** | fresh run | fresh run | fresh run | fresh run | fresh run |
| **solver** | explicit | explicit | explicit | explicit | explicit |
| **grid (cells)** | 8 × 8 × 8 | 8 × 8 × 8 | 8 × 8 × 8 | 8 × 8 × 8 | 128 × 4 × 4 |
| **box [c/ω_pe]** | 16 × 16 × 16 | 16 × 16 × 16 | 16 × 16 × 16 | 16 × 16 × 16 | 6.283 × 6.283 × 6.283 |
| **Δx [c/ω_pe]** | 2 | 2 | 2 | 2 | 0.04909 × 1.571 × 1.571 |
| **Δt [1/ω_pe]** | 0.05 | 0.05 | 0.07958 | 0.03183 | 0.02454 |
| **steps** | 629 | 1,257 | 1,257 | 1,257 | 1,536 |
| **t_end [1/ω_pe]** | 31.45 | 62.85 | 100 | 40.01 | 37.7 |
| **particles per cell** | 1 | 1 | 1 | 1 | 1 |
| **macro-particles** | 8 | 8 | 8 | 8 | 8 |
| **species** | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles | electron (q=-1, m=1): 8 test particles |
| **boundaries** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | B0=(0, 0, 1) | B0=(0, 0, 1), E0=(0, 0.5, 0) | E0=(0.2, 0, 0) | B0=(0, 0, 0.3), E0=(0, 0.5, 0) | plane_wave |
| **current filter** | none | none | none | none | none |
| **GPUs** | 1 | 1 | 1 | 1 | 1 |
| **wall time** | 2 s | 4 s | 4 s | 4 s | 5 s |

<details><summary>Planner parameters</summary>

| planner parameter | `gyration` | `exb` | `hyperbolic` | `e_gt_b` | `plane_wave` |
|---|---|---|---|---|---|
| `case` | gyration | exb | hyperbolic | e_gt_b | plane_wave |
| `B` | 1 | 1 | — | 0.3 | — |
| `periods` | 5 | 10 | 10 | 10 | 3 |
| `E` | — | 0.5 | 0.2 | 0.5 | — |
| `a0` | — | — | — | — | 2 |
| `n_particles` | — | — | — | — | 8 |
| `cells_per_wavelength` | — | — | — | — | 128 |

</details>

## Animation

![test-particle orbits](images/particle_orbits/orbits.gif)

Each panel draws the PIC orbits (solid, coloured) as they are traced, on top of the exact orbits
(dashed black). The dashed curves are hidden under the PIC ones because the two agree to a fraction of a
percent.

- **Gyration**: three electrons with u⊥ = 2.7, 5.2 and 10; the larger momentum gives a larger radius.
- **E×B drift**: cycloids drifting along x.
- **Hyperbolic**: x(t) under a constant E_x, with the speed approaching c.
- **E > B**: the electric field wins and the electron runs away.
- **Plane wave**: in the frame that moves with the mean drift, the orbit is the classic figure 8.

## Comparison with the exact solutions

### Second-order convergence

![error against the time step](images/particle_orbits/convergence.png)

The maximum position error (relative to the orbit size) at Δt and at Δt/2 for every case. The dashed
guides have slope 2: a second-order scheme reduces the error 4-fold when Δt is halved.

| config | Δt | max error at Δt | max error at Δt/2 | ratio | gate |
|---|---|---|---|---|---|
| `gyration` | 0.05 | 3.23e-03 | 8.08e-04 | 4.000 | error ≤ 2 %, ratio 3–5 |
| `exb` | 0.05 | 2.03e-04 | 5.08e-05 | 4.000 | error ≤ 2 %, ratio 3–5 |
| `hyperbolic` | 0.07958 | 5.55e-07 | 1.39e-07 | 4.000 | error ≤ 2 %, ratio 3–5 |
| `e_gt_b` | 0.03183 | 4.05e-07 | 1.02e-07 | 3.992 | error ≤ 2 %, ratio 3–5 |
| `plane_wave` | 0.02454 | 4.45e-04 | 1.18e-04 | 3.762 | error ≤ 2 %, ratio 3–5 |

Plane-wave drift velocity: measured 0.4998 c, theory
0.5000 c.

### Orbits and errors of every case

Left: x–y orbits, PIC (colour) over exact (dashed). Right: |x_PIC − x_exact| against time.

![gyration](images/particle_orbits/gyration-orbits.png)
![E×B](images/particle_orbits/exb-orbits.png)
![hyperbolic](images/particle_orbits/hyperbolic-orbits.png)
![E > B](images/particle_orbits/e_gt_b-orbits.png)
![plane wave](images/particle_orbits/plane_wave-orbits.png)

## Notes

- **Why the ratio is 4, not 2**: the explicit scheme starts with a backward half kick of the momentum,
  so positions and momenta are staggered by Δt/2 from the start, as the leapfrog scheme assumes. The
  global error is then second order.
- **Plane wave**: the wave is an eigenmode of the Yee grid, so this run refines Δx together with Δt. Its
  ratio (3.76) measures the combined space–time convergence and is a
  little below 4.

## Reproduce

```bash
python -m pypic.launch -n 1 examples/particle_orbits/run.py --config examples/particle_orbits/configs/plane_wave.yaml \
    --out output/wiki/particle_orbits/plane_wave
python -m pypic.launch -n 1 examples/particle_orbits/run.py --config examples/particle_orbits/configs/plane_wave.yaml \
    --set dt_scale=0.5 --out output/wiki/particle_orbits/plane_wave_half
python examples/particle_orbits/analyze.py output/wiki/particle_orbits/plane_wave \
    --refined output/wiki/particle_orbits/plane_wave_half
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `gyration` | fresh run | `a8caa8f69` | bb905789 | 2026-11-10T02:05:24+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/gyration` | — |
| `gyration` (refined run (Δt/2)) | fresh run | `a8caa8f69` | 7eb1f5b3 | 2026-11-10T02:05:27+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/gyration_half` | — |
| `exb` | fresh run | `a8caa8f69` | 332fc359 | 2026-11-10T02:05:32+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/exb` | — |
| `exb` (refined run (Δt/2)) | fresh run | `a8caa8f69` | a746a62a | 2026-11-10T02:05:37+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/exb_half` | — |
| `hyperbolic` | fresh run | `a8caa8f69` | 823a0810 | 2026-11-10T02:05:46+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/hyperbolic` | — |
| `hyperbolic` (refined run (Δt/2)) | fresh run | `a8caa8f69` | 23578918 | 2026-11-10T02:05:51+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/hyperbolic_half` | — |
| `e_gt_b` | fresh run | `a8caa8f69` | 78b16080 | 2026-11-10T02:06:01+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/e_gt_b` | — |
| `e_gt_b` (refined run (Δt/2)) | fresh run | `a8caa8f69` | f26527e9 | 2026-11-10T02:06:06+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/e_gt_b_half` | — |
| `plane_wave` | fresh run | `a8caa8f69` | eacd3577 | 2026-11-10T02:06:15+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/plane_wave` | — |
| `plane_wave` (refined run (Δt/2)) | fresh run | `a8caa8f69` | e09fa084 | 2026-11-10T02:06:21+09:00 | 1 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/particle_orbits/plane_wave_half` | — |

## References

- J. P. Boris, "Relativistic plasma simulation — optimization of a hybrid code", Proc. 4th Conf. Num.
  Sim. Plasmas, 3 (1970).
- L. D. Landau and E. M. Lifshitz, *The Classical Theory of Fields* (motion of a charge in constant
  uniform fields and in a plane wave).

---
*Numbers, charts and animations of this article: analysis commit `4c2c58602`, 2026-11-10.*
