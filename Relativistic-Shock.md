**English** · [日本語](Relativistic-Shock-ja) · source: [`examples/relativistic_shock`](https://github.com/ytworks/pypic/tree/main/examples/relativistic_shock)

# Relativistic pair shock

A cold electron–positron flow with Lorentz factor γ₀ = 15 hits a reflecting wall
(the piston method). The incoming and the reflected plasma stream through each other, the
filamentation (Weibel) instability builds a magnetic field, and a collisionless shock forms and moves
back into the flow. Across a shock the speed and the density jump follow from conservation of particles,
momentum and energy, whatever happens inside the shock. The PIC shocks reproduce the relativistic
jump conditions within the ±10 % gate in 2-D and in 3-D, and the long run starts to build the
non-thermal tail of Fermi acceleration.

## Physics

The wall frame is the downstream rest frame. With the downstream plasma a relativistic Maxwell–Jüttner
(Synge) gas of temperature θ₂ = T₂/(mc²), energy and particle conservation give

```math
\langle\gamma\rangle(\theta_2) = \gamma_0, \qquad
\beta_{sh} = \frac{\theta_2}{\gamma_0\beta_0}, \qquad
\frac{n_2}{n_1} = 1 + \frac{\beta_0}{\beta_{sh}} ,
```

where ⟨γ⟩(θ) is the mean Lorentz factor of the gas, which depends on the number of degrees of freedom
of the particle motion. A quasi-2-D run has two, a 3-D run three:

| gas | θ₂ | β_sh | n₂/n₁ |
|---|---|---|---|
| 2-D Synge gas | 7.44 | 0.497 | 3.007 |
| 3-D Synge gas | 4.97 | 0.332 | 4.006 |
| constant adiabatic index Γ = 3/2 | — | 0.468 | 3.133 |

**Known results that are not analytic**: particles that cross the shock many times gain energy (Fermi
acceleration) and form a power-law tail dN/dγ ∝ γ^−p, with p ≈ 2.4 in 2-D (Spitkovsky 2008; Sironi et
al. 2013) and p ≈ 2.2–2.3 from the theory of isotropic diffusion (Kirk et al. 2000; Achterberg et al.
2001); the maximum energy grows as γ_max ∝ t^{1/2}.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe; the relativistic skin depth is
√γ₀ c/ω_pe = 3.873. The flow enters from the right along −x and the wall is at
x = 0. A compensated binomial current filter suppresses the numerical Cherenkov instability of the
relativistic flow. The useful time is bounded by the vacuum gap that opens at the far wall:
t < L_x/(1 + β_sh).

| case | `pair_2d` | `pair_2d_long` | `pair_2d_long_run2` | `pair_3d` | `pair_2d_t4000` | `pair_2d_tail` |
|---|---|---|---|---|---|---|
| **data** | fresh run | recorded production run | recorded production run | recorded production run | recorded production run | recorded production run |
| **solver** | explicit | explicit | explicit | explicit | explicit | explicit |
| **grid (cells)** | 1,632 × 80 × 4 | 8,128 × 160 × 4 | 8,128 × 160 × 4 | 1,792 × 64 × 64 | 16,256 × 160 × 4 | 32,512 × 160 × 4 |
| **box [c/ω_pe]** | 632.1 × 30.98 × 1.549 | 3148 × 61.97 × 1.549 | 3148 × 61.97 × 1.549 | 867.5 × 30.98 × 30.98 | 6296 × 61.97 × 1.549 | 1.259e+04 × 61.97 × 1.549 |
| **Δx [c/ω_pe]** | 0.3873 | 0.3873 | 0.3873 | 0.4841 | 0.3873 | 0.3873 |
| **Δt [1/ω_pe]** | 0.1936 | 0.1936 | 0.1936 | 0.2421 | 0.1936 | 0.1936 |
| **steps** | 2,066 | 10,328 | 10,328 | 2,479 | 20,656 | 41,312 |
| **t_end [1/ω_pe]** | 400.1 | 2000 | 2000 | 600.1 | 4000 | 8000 |
| **particles per cell** | 4 | 8 | 8 | 4 | 8 | 8 |
| **macro-particles** | 4,177,920 | 83,230,720 | 83,230,720 | 58,720,256 | 166,461,440 | 332,922,880 |
| **species** | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 | electron (q=-1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001<br>positron (q=+1, m=1): n=1, u=(-14.97, 0, 0), θ=0.0001 |
| **boundaries** | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic |
| **external / initial fields** | none | none | none | none | none | none |
| **current filter** | binomial, 4 passes | binomial, 4 passes | binomial, 4 passes | binomial, 4 passes | binomial, 4 passes | binomial, 4 passes |
| **GPUs** | 4 | 8 | 8 | 8 | 8 | 8 |
| **wall time** | 29 s | 461 s | 463 s | 108 s | 10.5 min | 41.1 min |

<details><summary>Planner parameters</summary>

| planner parameter | `pair_2d` | `pair_2d_long` | `pair_2d_long_run2` | `pair_3d` | `pair_2d_t4000` | `pair_2d_tail` |
|---|---|---|---|---|---|---|
| `gamma0` | 15 | 15 | 15 | 15 | 15 | 15 |
| `t_end` | 400 | 2,000 | 2,000 | 600 | 4,000 | 8,000 |
| `cells_per_skin` | 10 | 10 | 10 | 8 | 10 | 10 |
| `Ly_skin` | 8 | 16 | 16 | 8 | 16 | 16 |
| `nz` | 4 | 4 | 4 | — | 4 | 4 |
| `ppc` | 4 | 8 | 8 | 4 | 8 | 8 |
| `filter_passes` | 4 | 4 | 4 | 4 | 4 | 4 |
| `nz_skin` | — | — | — | 8 | — | — |

</details>

## Animation

![relativistic shock](images/relativistic_shock/pair_2d.gif)

`pair_2d`, x–y plane (the wall is on the left).

- **Top left, B_z**: magnetic filaments form where the reflected particles meet the flow; behind the
  shock the field is turbulent.
- **Top right, electron density**: the compressed downstream region grows from the wall; its edge, the
  shock, moves to the right at β_sh ≈ 0.5.
- **Bottom left, electron phase space (x, u_x)**: the incoming beam at u_x = −15.0
  is thermalised at the shock; reflected particles run ahead of it at positive u_x.
- **Bottom right, n_e(x, t)** (x across, t up): the shock is the straight line from the origin. The
  distance it moves along x divided by the elapsed time is the shock speed β_sh (≈ 0.5), so the line's
  slope in this plot, Δt/Δx, is 1/β_sh.

## Comparison with the jump conditions

### Shock speed and compression of every run

![jump conditions of every run](images/relativistic_shock/jump_conditions.png)

Measured over theory for both quantities, with the gas of each run's dimensionality (2-D for the
quasi-2-D runs, 3-D for `pair_3d`). The shaded band is the ±10 % gate.

| run | gas | β_sh PIC / theory | error | n₂/n₁ PIC / theory | error | gate |
|---|---|---|---|---|---|---|
| `pair_2d` | 2-D | 0.475 / 0.497 | -4.5% | 3.07 / 3.01 | +2.1% | ±10 % |
| `pair_2d_long` | 2-D | 0.468 / 0.497 | -5.9% | 3.21 / 3.01 | +6.9% | reported |
| `pair_2d_long_run2` | 2-D | 0.459 / 0.497 | -7.6% | 3.25 / 3.01 | +8.1% | reported |
| `pair_2d_t4000` | 2-D | 0.460 / 0.497 | -7.5% | 3.16 / 3.01 | +5.1% | reported |
| `pair_2d_tail` | 2-D | 0.463 / 0.497 | -7.0% | 3.11 / 3.01 | +3.6% | reported |
| `pair_3d` | 3-D | 0.320 / 0.332 | -3.7% | 4.15 / 4.01 | +3.5% | reported |

The 3-D run jumps to the 3-D gas values (β_sh ≈ 1/3, n₂/n₁ ≈ 4) while the quasi-2-D runs follow the 2-D
gas (β_sh ≈ 1/2, n₂/n₁ ≈ 3): the shock knows how many directions its particles can move in.

### Shock structure and downstream spectrum

![pair_2d_long](images/relativistic_shock/pair_2d_long-shock.png)

`pair_2d_long` (t = 2000). **Left**: n_e(x, t) with the jump-condition shock trajectory (dashed).
**Middle**: the density profile at the measurement time and the n₂/n₁ level. **Right**: the downstream
spectrum, a relativistic Maxwellian with a non-thermal tail and the power-law fit.

![pair_3d](images/relativistic_shock/pair_3d-shock.png)

`pair_3d` (3-D, t = 600).

<details><summary>pair_2d (gate), the second long realization and the runs to t = 4000 and t = 8000</summary>

![pair_2d](images/relativistic_shock/pair_2d-shock.png)
![pair_2d_long_run2](images/relativistic_shock/pair_2d_long_run2-shock.png)
![pair_2d_t4000](images/relativistic_shock/pair_2d_t4000-shock.png)
![pair_2d_tail](images/relativistic_shock/pair_2d_tail-shock.png)

</details>

### Particle acceleration (reported)

| run | non-thermal fraction | tail index p (window fit) | γ_max ∝ t^α | ε_B at the end |
|---|---|---|---|---|
| `pair_2d_long` | 15.2% | 3.91 ± 0.03 | α = 0.36 | 0.0079 |
| `pair_2d_long_run2` | 15.7% | 3.85 ± 0.03 | α = 0.41 | 0.0067 |
| `pair_2d_t4000` (t = 4000) | 16.3% | 4.00 ± 0.06 | α = 0.21 | 0.0040 |
| `pair_2d_tail` (t = 8000) | 18.3% | 3.86 ± 0.10 | α = 0.10 | 0.0021 |
| literature (2-D, converged) | — | ≈ 2.4 | α = 0.5 | — |

**No extended tail up to t = 8000 ω_pe⁻¹.** `pair_2d_long` and its second realization stop at t = 2000
(≈ 520 relativistic plasma times √γ₀/ω_pe); `pair_2d_t4000` and `pair_2d_tail` take the same set-up to
t = 4000 and t = 8000 in a longer box (332,922,880 particles in the last one).

- **Index**: 3.91 and
  3.85 at t = 2000,
  4.00 ± 0.06 at
  t = 3919 and
  3.86 ± 0.10 at
  t = 7838, each on the window from 3 × the peak of γ dN/dγ to 0.7 × the
  cut-off (γ ≈ 43–136 in the
  last run). The index does not move towards the converged 2.4, which Spitkovsky (2008) measured at about
  8700 ω_pe⁻¹.
- **Largest energy**: the largest γ of the spectrum is 172 at the
  end of `pair_2d_t4000` and 195 at the end of `pair_2d_tail`: +13 %
  where γ_max ∝ t^1/2 gives +41 %. The fitted exponent falls from run to run (last column but one of the table).
- **Non-thermal fraction**: 15–18 % in all four runs.

Time alone does not bring the published tail in this set-up: 62 c/ω_pe across (16 relativistic skin
depths), 8 particles per cell, a 4-pass current filter. Which of these holds the tail back is not separated
here (roadmap item R11).

## Notes

- **Two realizations of the long run**: same configuration and seed, run at two commits that do not
  change this set-up. The GPU deposit adds currents atomically in a non-deterministic order, and the
  turbulent flow amplifies the round-off differences, so the runs are independent realizations. Their
  spread is a measure of the statistical uncertainty.
- **Shock-speed fit window**: 0.3–0.7 of the valid time; later, the reflected-particle precursor reaches
  the receding plasma edge.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/relativistic_shock/run.py \
    --config examples/relativistic_shock/configs/pair_2d.yaml --out output/wiki/relativistic_shock/pair_2d
python examples/relativistic_shock/analyze.py output/wiki/relativistic_shock/pair_2d --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `pair_2d` | fresh run | `a8caa8f69` | f65a178a | 2026-11-10T02:07:06+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/relativistic_shock/pair_2d` | — |
| `pair_2d_long` | recorded production run | `200af1306` | — | 2026-11-09T22:55:51+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_long` | `bench/results/2026-11-09-200af1306-example-relativistic_shock-pair_2d_long.json` |
| `pair_2d_long_run2` | recorded production run | `20b2e74c1` | 40c0ca85 | 2026-11-10T00:44:43+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_long_run2` | `bench/results/2026-11-10-20b2e74c1-example-relativistic_shock-pair_2d_long-run-40c0ca85.json` |
| `pair_3d` | recorded production run | `3bec889ef` | — | 2026-11-09T22:17:18+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_3d` | `bench/results/2026-11-09-3bec889ef-example-relativistic_shock-pair_3d.json` |
| `pair_2d_t4000` | recorded production run | `29451458d` | 014c11db | 2026-11-11T22:48:35+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_t4000` | `bench/results/2026-11-11-29451458d-example-relativistic_shock-pair_2d_t4000-run-014c11db.json` |
| `pair_2d_tail` | recorded production run | `29451458d` | b012ba98 | 2026-11-11T22:59:11+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/relativistic_shock/pair_2d_tail` | `bench/results/2026-11-11-29451458d-example-relativistic_shock-pair_2d_tail-run-b012ba98.json` |

## References

- A. Spitkovsky, "On the structure of relativistic collisionless shocks in electron-ion plasmas",
  ApJ 673, L39 (2008); "Particle acceleration in relativistic collisionless shocks: Fermi process at
  last?", ApJ 682, L5 (2008).
- L. Sironi, A. Spitkovsky and J. Arons, "The maximum energy of accelerated particles in relativistic
  collisionless shocks", ApJ 771, 54 (2013).
- J. G. Kirk, A. W. Guthmann, Y. A. Gallant and A. Achterberg, ApJ 542, 235 (2000).
- A. Achterberg, Y. A. Gallant, J. G. Kirk and A. W. Guthmann, MNRAS 328, 393 (2001).
- J. L. Synge, *The Relativistic Gas* (North-Holland, 1957).

---
*Numbers, charts and animations of this article: analysis commit `a3b3c722e`, 2026-11-12.*
