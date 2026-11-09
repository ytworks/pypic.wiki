**English** · [日本語](Plasma-Waves-ja) · source: [`examples/plasma_waves`](https://github.com/ytworks/pypic/tree/main/examples/plasma_waves)

# Thermal plasma waves: dispersion relations from noise

A uniform Maxwellian plasma at rest is never quiet. Its thermal fluctuations excite every normal mode
of the plasma, and a space–time Fourier transform of the fields, |F(k, ω)|², shows the dispersion
branches ω(k) directly. No perturbation is imposed: the simulation is left alone, and the measured
spectrum is laid over linear theory. The gated branches agree to between
0.05% (O mode) and
1.4% (Langmuir waves), median over k.

## Physics

| config | magnetic field | branches compared (theory in `pypic.theory.waves`) |
|---|---|---|
| `unmagnetized` | none | E_x: Langmuir waves, the kinetic root of the Maxwellian dielectric function (Bohm–Gross ω² = ω_pe² + 3k²v_t² for kλ_D ≪ 1). E_y, E_z: light waves ω² = ω_pe² + c²k², with the dispersion of the Yee grid and leapfrog time step |
| `perpendicular` | B₀ ∥ z, k ⊥ B₀, ω_ce = 0.5 ω_pe | E_z: ordinary (O) mode. E_y: extraordinary (X) mode, upper and lower branches. E_x: electron Bernstein waves between the cyclotron harmonics |
| `parallel` | B₀ ∥ x, k ∥ B₀, ω_ce = 1.5 ω_pe | E_y, E_z: whistler, R and L waves. E_x: Langmuir waves |
| `ion_acoustic` | none, m_i/m_e = 25, T_e/T_i = 50 | E_x: ion-acoustic waves, the kinetic root with electron and ion Landau damping |

The cold magnetised branches follow from the Stix dielectric tensor; for example the X mode solves

```math
n^2 = \frac{c^2k^2}{\omega^2} = \frac{(\omega^2-\omega_{pe}^2)^2 - \omega^2\omega_{ce}^2}
{\omega^2(\omega^2 - \omega_{uh}^2)}, \qquad \omega_{uh}^2 = \omega_{pe}^2 + \omega_{ce}^2 ,
```

and the electron Bernstein waves are the roots of the hot perpendicular (electrostatic) dielectric
function, with ρ_e = v_te/ω_ce the thermal Larmor radius:

```math
1 = \frac{2\omega_{pe}^2}{\omega_{ce}^2}\sum_{n=1}^{\infty}
\frac{n^2\, e^{-\lambda} I_n(\lambda)/\lambda}{\omega^2/\omega_{ce}^2 - n^2},
\qquad \lambda = k^2\rho_e^2 .
```

As λ → 0 the first band ends at the upper-hybrid frequency ω_uh, the others at the harmonics nω_ce.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, θ = T/(m c²). The box is quasi-1-D
along k ∥ x with Δx = λ_De; the lineouts are averaged over the 8 × 8 transverse cells. The frequency
resolution is Δω = 2π/t_end = 0.0209 ω_pe (for t_end = 300).

| case | `unmagnetized` | `perpendicular` | `parallel` | `ion_acoustic` |
|---|---|---|---|---|
| **data** | fresh run | fresh run | fresh run | fresh run |
| **solver** | explicit | explicit | explicit | explicit |
| **grid (cells)** | 512 × 8 × 8 | 512 × 8 × 8 | 512 × 8 × 8 | 512 × 8 × 8 |
| **box [c/ω_pe]** | 51.2 × 0.8 × 0.8 | 16.19 × 0.253 × 0.253 | 16.19 × 0.253 × 0.253 | 51.2 × 0.8 × 0.8 |
| **Δx [c/ω_pe]** | 0.1 | 0.03162 | 0.03162 | 0.1 |
| **Δt [1/ω_pe]** | 0.05485 | 0.01734 | 0.01734 | 0.05485 |
| **steps** | 5,470 | 17,297 | 17,297 | 27,349 |
| **t_end [1/ω_pe]** | 300 | 300 | 300 | 1500 |
| **particles per cell** | 64 | 64 | 64 | 64 |
| **macro-particles** | 4,194,304 | 4,194,304 | 4,194,304 | 4,194,304 |
| **species** | electron (q=-1, m=1): n=1, θ=0.01<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-08 | electron (q=-1, m=1): n=1, θ=0.001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=1, θ=0.001<br>ion (q=+1, m=1836.15): n=1, θ=5.45e-09 | electron (q=-1, m=1): n=1, θ=0.01<br>ion (q=+1, m=25): n=1, θ=8e-06 |
| **boundaries** | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic | x, y, z: periodic |
| **external / initial fields** | none | B0=(0, 0, 0.5) | B0=(1.5, 0, 0) | none |
| **current filter** | none | none | none | none |
| **GPUs** | 4 | 4 | 4 | 4 |
| **wall time** | 35 s | 96 s | 99 s | 167 s |

<details><summary>Planner parameters</summary>

| planner parameter | `unmagnetized` | `perpendicular` | `parallel` | `ion_acoustic` |
|---|---|---|---|---|
| `geometry` | unmagnetized | perpendicular | parallel | ion_acoustic |
| `theta_e` | 0.01 | 0.001 | 0.001 | 0.01 |
| `mass_ratio` | 1836 | 1836 | 1836 | 25 |
| `nx` | 512 | 512 | 512 | 512 |
| `n_transverse` | 8 | 8 | 8 | 8 |
| `ppc` | 64 | 64 | 64 | 64 |
| `t_end` | 300 | 300 | 300 | 1,500 |
| `k_window` | 3 | 8 | 3 | 10 |
| `wce` | — | 0.5 | 1.5 | — |
| `k_bernstein_max` | — | 40 | — | — |
| `Ti_over_Te` | — | — | — | 0.02 |

</details>

## Animation

![plasma waves from thermal noise](images/plasma_waves/unmagnetized.gif)

`unmagnetized`. **Top row**: E_x(x, t) and E_y(x, t), drawn as time advances. The longitudinal field
E_x is a jumble of slow Langmuir wave packets. The transverse field E_y shows light waves crossing the
box in both directions at almost c (faint streaks at ±45° in the x–t plane). **Bottom left**: the
instantaneous lineouts. **Bottom right**: the energies. The kinetic energy stays constant. The fields
start from zero, rise within a few plasma periods to the level of the thermal fluctuations and then creep
up slowly; they stay more than two orders of magnitude below the kinetic energy.

## Comparison with linear theory

### ω–k spectra with the theory curves

The colour is log₁₀ of the spectral power; the dashed and dotted lines are linear theory. Every ridge
of power sits on a theory curve.

![unmagnetized](images/plasma_waves/unmagnetized-omega_k.png)

`unmagnetized`: Langmuir waves in E_x, light waves in E_y and E_z.

![perpendicular](images/plasma_waves/perpendicular-omega_k.png)

`perpendicular`: O mode (E_z), upper and lower X branches (E_y), and the Bernstein bands between the
harmonics nω_ce (E_x, out to kρ_e ≈ 3).

![parallel](images/plasma_waves/parallel-omega_k.png)

`parallel`: whistler, R and L waves (E_y, E_z), Langmuir waves (E_x).

![ion acoustic](images/plasma_waves/ion_acoustic-omega_k.png)

`ion_acoustic`: the ion-acoustic branch at low frequency.

### Error of every branch

![median error of every branch](images/plasma_waves/branch_errors.png)

At every k the peak of the spectrum is searched within ±15 % of the theoretical frequency. A branch
passes when it is found at half of the k points or more, and at least 90 % of the points found lie
within max(3 %, 2Δω/ω) of theory. Filled markers are gated branches, hollow ones are reported only.

| config | branch | found / k points | median error | max error | within tolerance | gated |
|---|---|---|---|---|---|---|
| `unmagnetized` | E_x: Langmuir (kinetic) | 24 / 24 | 1.39% | 2.20% | 100% | yes |
| `unmagnetized` | E_y: EM (Yee) | 24 / 24 | 0.34% | 1.20% | 100% | yes |
| `unmagnetized` | E_z: EM (Yee) | 24 / 24 | 0.32% | 1.18% | 100% | yes |
| `perpendicular` | E_z: O mode | 20 / 20 | 0.05% | 0.18% | 100% | yes |
| `perpendicular` | E_y: X upper | 20 / 20 | 0.07% | 0.18% | 100% | yes |
| `perpendicular` | E_y: X lower | 20 / 20 | 4.65% | 8.88% | 45% | reported |
| `perpendicular` | E_x: Bernstein 1 | 83 / 91 | 0.46% | 1.94% | 100% | yes |
| `perpendicular` | E_x: Bernstein 2 | 91 / 91 | 0.70% | 1.96% | 100% | yes |
| `perpendicular` | E_x: Bernstein 3 | 73 / 91 | 0.74% | 1.17% | 100% | yes |
| `perpendicular` | E_x: Bernstein 4 | 37 / 91 | 0.71% | 3.34% | 97% | reported |
| `parallel` | E_y: whistler | 6 / 6 | 0.36% | 1.42% | 100% | — |
| `parallel` | E_y: R | 5 / 5 | 0.10% | 0.18% | 100% | — |
| `parallel` | E_y: L | 5 / 5 | 0.01% | 0.07% | 100% | — |
| `parallel` | E_x: Langmuir (kinetic) | 7 / 7 | 0.17% | 0.19% | 100% | — |
| `ion_acoustic` | E_x: ion acoustic (kinetic) | 59 / 68 | 3.45% | 9.28% | 90% | — |

"Gated" refers to the GPU gate runs: only `unmagnetized` and `perpendicular` are gate configurations
(`scripts/gpu_gates.py`); `parallel` and `ion_acoustic` are reported. The E_z rows of `parallel` repeat
E_y and are in the chart above.

Gauss's law holds to 1.9e-12 (`unmagnetized`) and
1.7e-12 (`perpendicular`); ∇·B to 9.1e-13.

## Notes

- **Lower X branch** (reported): it approaches the upper-hybrid resonance, where the thermal correction
  to the cold theory is no longer small, so it is shown but not gated.
- **Bernstein band 4** (reported): thermal noise excites it only weakly at these k, so the peak is found
  at fewer than half of the points.
- **Ion-acoustic waves** (reported): the branch is strongly Landau damped, so its spectral peak is broad
  compared with the frequency resolution (Δω = 0.0042 ω_pe).
  The median error is 3.4%, and only
  90% of the points are within
  the 3 % tolerance (90 % needed), so this configuration does not meet the analysis criterion.
- **Why θ_e = 10⁻³ in the magnetised cases**: at θ_e = 10⁻² the relativistic mass increase
  (⟨γ⟩ − 1 ≈ 1.5 θ_e) shifts the cyclotron harmonics, and the Bernstein bands come out 1.5–4 % below the
  non-relativistic theory.
- **Output cadence**: lineouts are written at the Nyquist rate of the highest frequency in the analysis
  window and time-averaged over each interval, which is an anti-aliasing filter for the high-k
  electromagnetic noise.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/plasma_waves/run.py --config examples/plasma_waves/configs/unmagnetized.yaml \
    --out output/wiki/plasma_waves/unmagnetized
python examples/plasma_waves/analyze.py output/wiki/plasma_waves/unmagnetized --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `unmagnetized` | fresh run | `a8caa8f69` | 22186fc9 | 2026-11-10T02:00:01+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/unmagnetized` | — |
| `perpendicular` | fresh run | `a8caa8f69` | 3f66198a | 2026-11-10T02:00:39+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/perpendicular` | — |
| `parallel` | fresh run | `a8caa8f69` | 18f46532 | 2026-11-10T02:08:10+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/parallel` | — |
| `ion_acoustic` | fresh run | `a8caa8f69` | ac4405de | 2026-11-10T02:05:19+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_waves/ion_acoustic` | — |

## References

- B. D. Fried and S. D. Conte, *The Plasma Dispersion Function* (Academic Press, 1961).
- T. H. Stix, *Waves in Plasmas* (AIP, 1992).
- I. B. Bernstein, "Waves in a plasma in a magnetic field", Phys. Rev. 109, 10 (1958).

---
*Numbers, charts and animations of this article: analysis commit `a80002056`, 2026-11-10.*
