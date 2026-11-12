**English** · [日本語](Magnetic-Reconnection-ja) · source: [`examples/reconnection`](https://github.com/ytworks/pypic/tree/main/examples/reconnection)

# Relativistic magnetic reconnection

Two thin current sheets separate regions of opposite magnetic field in a strongly magnetised
electron–positron plasma: magnetisation σ = B₀²/(n_b,tot mc²) = 10, so the
magnetic energy density B₀²/2 is σ/2 = 5 times the rest-mass energy
density of the background plasma. The
sheets tear into chains of magnetic islands (plasmoids), field lines break and reconnect, and the released
magnetic energy goes into particles, which end up in a power-law spectrum. In the large production box the
measured power-law index is p = 2.10 and
2.10 in two realizations, against
2.12 from the σ-scaling of Werner et al. (2016).

## Physics

**Analytic equilibrium.** A periodic double Harris sheet: with half-thickness δ, sheets at y₁ and y₂,

```math
B_x(y) = B_0\left[\tanh\frac{y-y_1}{\delta} - \tanh\frac{y-y_2}{\delta} - 1\right],
\qquad n(y) = n_{cs}\,\mathrm{sech}^2\frac{y-y_i}{\delta} + n_b .
```

The sheet particles drift at ±β_d along z to carry the current. Ampère's law gives n_cs β_d = B₀/(2δ), and
pressure balance gives B₀²/2 = 2(n_cs/Γ_d)θ_cs. With σ = B₀²/(n_b,tot mc²) = 10:
B₀ = 4.472, β_d = 0.447,
θ_cs = 1.118, and the Alfvén speed v_A = c√(σ/(1+σ)) =
0.953 c.

**Empirical comparisons (not analytic).** Relativistic pair reconnection proceeds at a rate of about
0.1 v_A, and the particle spectrum is a power law dN/dγ ∝ γ^−p whose index depends on σ:
p ≈ 1.9 + 0.7/√σ (Werner et al. 2016); Sironi & Spitkovsky (2014) report p ≈ 4, 3, 2, 1.5 for σ = 1, 3,
10, 50.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe (of the background), times in 1/ω_pe. Quasi-2-D (4 cells
along z), 4 cells per skin depth, periodic in every direction; each species has one background beam and
two sheet beams. A compensated binomial current filter is applied.

| case | `pair_sigma10` | `pair_sigma10_large` | `pair_sigma10_large_run2` | `pair_sigma10_xl` |
|---|---|---|---|---|
| **data** | fresh run | recorded production run | recorded production run | recorded production run |
| **solver** | explicit | explicit | explicit | explicit |
| **grid (cells)** | 400 × 400 × 4 | 1,600 × 800 × 4 | 1,600 × 800 × 4 | 3,200 × 1,600 × 4 |
| **box [c/ω_pe]** | 100 × 100 × 1 | 400 × 200 × 1 | 400 × 200 × 1 | 800 × 400 × 1 |
| **Δx [c/ω_pe]** | 0.25 | 0.25 | 0.25 | 0.25 |
| **Δt [1/ω_pe]** | 0.125 | 0.125 | 0.125 | 0.125 |
| **steps** | 3,200 | 16,000 | 16,000 | 32,000 |
| **t_end [1/ω_pe]** | 400 | 2000 | 2000 | 4000 |
| **particles per cell** | 4 | 8 | 8 | 8 |
| **macro-particles** | 7,619,732 | 101,918,138 | 101,918,138 | 367,676,842 |
| **species** | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y | electron (q=-1, m=1): n=1, θ=0.01; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y<br>positron (q=+1, m=1): n=1, θ=0.01; n=5, u=(0, 0, -0.5), θ=1.12, sech2 along y; n=5, u=(0, 0, 0.5), θ=1.12, sech2 along y |
| **boundaries** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | Bx profile double_tanh | Bx profile double_tanh | Bx profile double_tanh | Bx profile double_tanh |
| **current filter** | binomial, 2 passes | binomial, 2 passes | binomial, 2 passes | binomial, 2 passes |
| **GPUs** | 4 | 8 | 8 | 8 |
| **wall time** | 38 s | 10.6 min | 11.4 min | 21.9 min |

<details><summary>Planner parameters</summary>

| planner parameter | `pair_sigma10` | `pair_sigma10_large` | `pair_sigma10_large_run2` | `pair_sigma10_xl` |
|---|---|---|---|---|
| `sigma` | 10 | 10 | 10 | 10 |
| `n_cs_over_nb` | 5 | 5 | 5 | 5 |
| `delta` | 1 | 1 | 1 | 1 |
| `Lx` | 100 | 400 | 400 | 800 |
| `Ly` | 100 | 200 | 200 | 400 |
| `cells_per_skin` | 4 | 4 | 4 | 4 |
| `nz` | 4 | 4 | 4 | 4 |
| `ppc` | 4 | 8 | 8 | 8 |
| `t_end` | 400 | 2,000 | 2,000 | 4,000 |

</details>

## Animation

![reconnection](images/reconnection/pair_sigma10_large_run2.gif)

`pair_sigma10_large` (second realization, 400 × 200 c/ω_pe, to t = 2000).

The black lines are magnetic field lines: contours of the flux function A_z (B = ∇×(A_z ẑ)), drawn at
the same levels in every frame. × marks X points, where field lines break and reconnect; ○ marks O points,
the centres of the magnetic islands (plasmoids).

- **Top left, J_z with field lines**: the straight, antiparallel field lines on both sides of each sheet
  break at a row of X points and reconnect into closed loops around O points. The islands move along the
  sheet and merge; field lines keep reconnecting at the X points between them, until each sheet has
  become one or two big islands.
- **Top right, electron density with field lines**: the plasma is swept into the islands, which become
  dense blobs bounded by closed field lines.
- **Bottom left, reconnected flux Ψ(t)** of the lower sheet: |A(O) − A(X)| between the main O point and the deepest X point, which
  grows each time field lines are reconnected.
- **Bottom right, electron spectrum**: from the initial thermal distributions (grey) a hard power-law tail
  grows to γ ≈ 50 and beyond.

## Field lines and reconnection

![field lines at six times](images/reconnection/fieldlines.png)

`pair_sigma10_large` (second realization). J_z with the field lines (the same contour levels of A_z in
every panel) at t = 0 and at the times when the reconnected flux of the lower sheet reaches 15, 40, 65 and
90 % of its final value, and at the end; Ψ(t) below with those times marked. Ψ = |A(O) − A(X)| is measured
between the marked points themselves (the main O point and the deepest X point of the lower sheet), so the
curve starts when the tearing has made X and O points (before that there is nothing to measure).

- **t = 0**: the field lines are straight and antiparallel across each sheet: the Harris equilibrium.
- **Tearing**: the sheets break into a chain of X points (×) and small islands (○); the field lines
  that crossed at the X points are now closed loops around the islands.
- **Merging**: neighbouring islands coalesce; the field lines between them reconnect at a new X point, and
  Ψ rises in steps (bottom).
- **End**: each sheet is left with a few large islands and few X points; Ψ levels off as the free
  magnetic energy is used up.

## Comparison with published results

### Power-law index against σ

![power-law index against sigma](images/reconnection/power_law.png)

The measured index of each run at σ = 10 (dots with fit errors; small horizontal offsets only separate
the points), the Werner et al. (2016) fit (dashed) and the Sironi & Spitkovsky (2014) values (squares).
The large box lands on the Werner curve; the small gate box (100 × 100, t = 400) gives a steeper
spectrum, because the power law needs a larger system and a longer time to develop.

### Rate, spectrum and current structure

![large run](images/reconnection/pair_sigma10_large-reconnection.png)

`pair_sigma10_large` (first realization). **Left**: J_z at the time of the peak reconnection rate.
**Middle**: the reconnection rate as the example's analysis reports it, d(Ψ_y₁)/dt/(B₀v_A), against the
published ≈ 0.1. Ψ_y₁ = max_x A_z − min_x A_z is taken along the fixed line y = y₁ (the initial position of
the lower sheet). This is a different measure from the X/O-point flux of the field-line chart: when the sheet
bends, the fixed line also crosses the bulging field lines and Ψ_y₁ grows although no extra flux reconnects. **Right**: the final spectrum with the power-law fit over σ/2 ≤ γ − 1 ≤ 5σ.

<details><summary>The second realization, the gate run and the run in twice the box</summary>

![large run, second realization](images/reconnection/pair_sigma10_large_run2-reconnection.png)
![gate run](images/reconnection/pair_sigma10-reconnection.png)
![xl run](images/reconnection/pair_sigma10_xl-reconnection.png)

</details>

| run | box [c/ω_pe] | p (dN/dγ ∝ γ^−p) | Werner 2016 | rate on y = y₁, peak | rate on y = y₁, mean while active | magnetic energy converted | E∥ share, top 1 % | equilibrium deviation / B₀ |
|---|---|---|---|---|---|---|---|---|
| `pair_sigma10` (gate) | 100 × 100 | 2.43 ± 0.05 | 2.12 | 0.208 | 0.104 | 55% | +0.005 | 0.0114 |
| `pair_sigma10_large` | 400 × 200 | 2.10 ± 0.03 | 2.12 | 0.191 | 0.064 | 77% | +0.005 | 0.0068 |
| `pair_sigma10_large_run2` | 400 × 200 | 2.10 ± 0.03 | 2.12 | 0.193 | 0.074 | 76% | -0.005 | 0.0068 |
| `pair_sigma10_xl` | 800 × 400 | 2.04 ± 0.02 | 2.12 | 0.168 | 0.066 | 78% | -0.004 | 0.0000 |

- **Gate** (`pair_sigma10`): before the tearing onset (t ≤ 10) the B_x(y) profile stays within 5 % of B₀
  of the analytic equilibrium, and Gauss's law holds (2.6e-13). Everything
  else is reported.
- **Rates**: the peak comes from the initial tearing. The mean over the active phase is close to the
  published 0.1 v_A in the gate box and lower in the large box. There the rate shows the initial peak and
  then several later bursts (middle panel above), which the example README attributes to plasmoid mergers.
- **Twice the box and twice the time** (`pair_sigma10_xl`, 800 × 400 c/ω_pe, to t = 4000 ω_pe⁻¹,
  367,676,842 particles): the index is
  2.04 ± 0.02, against
  2.10 and 2.10
  in the half-size box and 2.12 from Werner et al. (2016). The
  index does not depend on the box within 0.06. The high-energy cut-off of the spectrum is 17–32 % higher
  than in the half-size box, not twice as high, and equal to it at equal time; the example README has the
  table.
- **Acceleration channel**: the 1 % most energetic tracked electrons gained essentially nothing from the
  field component along B (E∥ share ≈ 0); their energy came from E⊥, the motional field of the outflows
  and plasmoids. The tracks are sampled every 2.5 ω_pe⁻¹, so this split is indicative.

## Notes

- **Two realizations of the large run**: same configuration and seed, at two commits that do not change
  this set-up. The atomic GPU current deposit has a non-deterministic order, and turbulence amplifies the
  round-off differences, so the runs are independent realizations. The index agrees between them to
  within the fit error (2.101 and
  2.104); the mean rate is
  0.064 and
  0.074 v_A.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/reconnection/run.py --config examples/reconnection/configs/pair_sigma10.yaml \
    --out output/wiki/reconnection/pair_sigma10
python examples/reconnection/analyze.py output/wiki/reconnection/pair_sigma10 --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `pair_sigma10` | fresh run | `a8caa8f69` | c3f0cc43 | 2026-11-10T02:07:39+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/reconnection/pair_sigma10` | — |
| `pair_sigma10_large` | recorded production run | `200af1306` | — | 2026-11-09T23:06:33+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_large` | `bench/results/2026-11-09-200af1306-example-reconnection-pair_sigma10_large.json` |
| `pair_sigma10_large_run2` | recorded production run | `d9637cd9f` | e879cfd6 | 2026-11-10T00:33:10+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_large_run2` | `bench/results/2026-11-10-d9637cd9f-example-reconnection-pair_sigma10_large-run-e879cfd6.json` |
| `pair_sigma10_xl` | recorded production run | `29451458d` | 0e8c5abd | 2026-11-11T22:26:31+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/reconnection/pair_sigma10_xl` | `bench/results/2026-11-11-29451458d-example-reconnection-pair_sigma10_xl-run-0e8c5abd.json` |

## References

- G. R. Werner, D. A. Uzdensky, B. Cerutti, K. Nalewajko and M. C. Begelman, "The extent of power-law
  energy spectra in collisionless relativistic magnetic reconnection in pair plasmas", ApJL 816, L8 (2016).
- L. Sironi and A. Spitkovsky, "Relativistic reconnection: an efficient source of non-thermal particles",
  ApJL 783, L21 (2014).
- G. R. Werner, D. A. Uzdensky, M. C. Begelman, B. Cerutti and K. Nalewajko, "Non-thermal particle
  acceleration in collisionless relativistic electron–proton reconnection", MNRAS 473, 4840 (2018).
- E. G. Harris, "On a plasma sheath separating regions of oppositely directed magnetic field",
  Nuovo Cimento 23, 115 (1962).

---
*Numbers, charts and animations of this article: analysis commit `a3b3c722e`, 2026-11-12.*
