**English** · [日本語](Plasma-Expansion-ja) · source: [`examples/plasma_expansion`](https://github.com/ytworks/pypic/tree/main/examples/plasma_expansion)

# Plasma expansion into vacuum (Mora 2003)

A slab of hot electrons and cold ions is left free to expand into vacuum. The electrons run ahead and
set up a charge-separation sheath at the ion front, and its field accelerates the ions. This is the
mechanism of target-normal sheath acceleration (TNSA) of ions by intense lasers. Mora (2003) solved
the expansion exactly for isothermal electrons. With the proton mass the PIC ions follow the predicted
self-similar velocity profile to 8.3%, and
their maximum energy lies 15% below the isothermal
law: the kinetic electrons of the PIC are cooler than the model's ideal ones.

## Physics

With τ = ω_pi t/√(2e), ion charge Z, electron temperature T_e and initial Debye length λ_D0, the
isothermal self-similar solution gives:

```math
E_{max} = 2 Z T_e \left[\ln\left(\tau + \sqrt{\tau^2 + 1}\right)\right]^2 ,
\qquad
x_f = 2\sqrt{2e}\,\lambda_{D0}\left[\tau \ln\left(\tau + \sqrt{\tau^2+1}\right) - \sqrt{\tau^2+1} + 1\right],
```

```math
\frac{dN}{dE} = \frac{n_{i0}\, c_s t}{\sqrt{2 E Z T_e}} \exp\left(-\sqrt{\frac{2E}{Z T_e}}\right),
\qquad v = c_s + \frac{x}{t}\ \ \text{(quasi-neutral rarefaction)} ,
```

where c_s = √(ZT_e/m_i) is the ion sound speed. The front field decays as E_f = 2E₀/√(2e + ω_pi²t²).

| config | m_i/m_e | slab | run to | use |
|---|---|---|---|---|
| `isothermal_hydrogen` | 1836 | 200 λ_D | τ = 10 | gate configuration |
| `isothermal` | 100 | 200 λ_D | τ = 10 | fast; here the front speed approaches the electron thermal speed |
| `thin_foil` | 100 | 10 λ_D | τ = 20 | the electrons cool as the foil expands: the isothermal law is an upper bound |
| `isothermal_hydrogen_long` | 1836 | 400 λ_D | τ = 30 | recorded production run |

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, energies in m_e c². T_e =
0.01 m_e c² (5.11 keV), so λ_D0 = 0.10 c/ω_pe. The
grid is quasi-1-D (4 × 4 transverse cells) with Δx = λ_D0; electrons and ions share one step density
profile, so the plasma is exactly neutral at the start. Both x walls reflect particles.

| case | `isothermal_hydrogen` | `isothermal` | `thin_foil` | `isothermal_hydrogen_long` |
|---|---|---|---|---|
| **data** | fresh run | fresh run | fresh run | recorded production run |
| **solver** | explicit | explicit | explicit | explicit |
| **grid (cells)** | 384 × 4 × 4 | 384 × 4 × 4 | 448 × 4 × 4 | 1,152 × 4 × 4 |
| **box [c/ω_pe]** | 38.4 × 0.4 × 0.4 | 38.4 × 0.4 × 0.4 | 44.8 × 0.4 × 0.4 | 115.2 × 0.4 × 0.4 |
| **Δx [c/ω_pe]** | 0.1 | 0.1 | 0.1 | 0.1 |
| **Δt [1/ω_pe]** | 0.05485 | 0.05485 | 0.05485 | 0.05485 |
| **steps** | 18,217 | 4,252 | 8,503 | 54,649 |
| **t_end [1/ω_pe]** | 999.2 | 233.2 | 466.4 | 2997 |
| **particles per cell** | 256 | 256 | 512 | 256 |
| **macro-particles** | 1,638,400 | 1,638,400 | 163,840 | 3,276,800 |
| **species** | electron (q=-1, m=1): n=1, θ=0.01, step along x<br>ion (q=+1, m=1836.15): n=1, θ=0, step along x | electron (q=-1, m=1): n=1, θ=0.01, step along x<br>ion (q=+1, m=100): n=1, θ=0, step along x | electron (q=-1, m=1): n=1, θ=0.01, step along x<br>ion (q=+1, m=100): n=1, θ=0, step along x | electron (q=-1, m=1): n=1, θ=0.01, step along x<br>ion (q=+1, m=1836.15): n=1, θ=0, step along x |
| **boundaries** | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic | x: reflecting, y: periodic, z: periodic |
| **external / initial fields** | none | none | none | none |
| **current filter** | none | none | none | none |
| **GPUs** | 4 | 4 | 4 | 8 |
| **wall time** | 99 s | 25 s | 31 s | 298 s |

<details><summary>Planner parameters</summary>

| planner parameter | `isothermal_hydrogen` | `isothermal` | `thin_foil` | `isothermal_hydrogen_long` |
|---|---|---|---|---|
| `Te` | 0.01 | 0.01 | 0.01 | 0.01 |
| `mass_ratio` | 1836 | 100 | 100 | 1836 |
| `tau_end` | 10 | 10 | 20 | 30 |
| `slab_lambda_D` | 200 | 200 | 10 | 400 |
| `ppc` | 256 | 256 | 512 | 256 |

</details>

## Animation

![plasma expansion](images/plasma_expansion/isothermal_hydrogen_long.gif)

`isothermal_hydrogen_long`, the recorded production run to τ = 30.

- **Top left, ion phase space (x, u_x)**: a rarefaction wave eats into the slab from its edge, and the
  ions beyond the edge are accelerated into a straight ramp, the self-similar velocity profile v = c_s + x/t.
- **Top right, ion and electron densities**: the density falls off smoothly into the vacuum; electrons
  and ions overlap closely (quasi-neutral) except at the very front.
- **Bottom left, E_x**: the sheath field peaks at the ion front and decays as the front moves out.
- **Bottom right, maximum ion energy**: E_max(τ) measured in the PIC (dots), drawn as time advances, over
  Mora's isothermal law (dashed).

## Comparison with Mora's solution

![expansion, proton mass](images/plasma_expansion/isothermal_hydrogen-expansion.png)

`isothermal_hydrogen` (gate). **Left**: E_max(τ). **Middle**: ion-front position. **Right**: ion energy
spectrum at the end, against Mora's dN/dE.

![expansion, long run](images/plasma_expansion/isothermal_hydrogen_long-expansion.png)

`isothermal_hydrogen_long`, to τ = 30. The spectrum follows the self-similar dN/dE over three decades
of energy.

| config | E_max at τ_end, PIC / Mora [m_e c²] | E_max median error | front median error | velocity profile median error | T_e end / start | gate |
|---|---|---|---|---|---|---|
| `isothermal_hydrogen` | 0.1525 / 0.1797 | 14.9% | 7.6% | 8.3% | 1.03 | velocity ≤ 10 %, E_max ≤ 20 % |
| `isothermal` | 0.1363 / 0.1795 | 19.9% | 10.4% | 7.7% | 0.98 | reported |
| `isothermal_hydrogen_long` | 0.2775 / 0.3352 | 11.7% | 6.1% | 9.5% | 0.95 | reported |
| `thin_foil` | 0.1049 / 0.2722 | 57.9% | 32.0% | 32.1% | 0.45 | E_max ≤ 1.05 × isothermal law |

The errors are medians of |PIC − Mora|/Mora over 2 ≤ τ ≤ τ_end. In every thick-slab run the PIC values
lie below the isothermal model. Gauss's law holds to 2.6e-12
(`isothermal_hydrogen`).

![thin foil](images/plasma_expansion/thin_foil-expansion.png)

`thin_foil`: with a slab of only 10 λ_D the electrons lose a large part
of their energy to the ions (T_e falls to 45% of its
initial value), and E_max stays well below the isothermal law, as expected for an adiabatic expansion
(Mora 2005).

<details><summary>m_i/m_e = 100</summary>

![expansion, m_i/m_e = 100](images/plasma_expansion/isothermal-expansion.png)

</details>

## Why the PIC lies below the isothermal model

- The model assumes isothermal (Boltzmann) electrons backed by an infinite heat bath. Collisionless
  PIC electrons have no such bath: the expanding region is cooler than the slab.
- All the deviations (E_max, front position, velocity profile) are consistent with an effective T_e
  about 15 % lower in the expanding region.
- The offset does not change with Δx = λ_D/2, twice the particles or a 2.5× longer vacuum (sensitivity
  runs described in the [example README](https://github.com/ytworks/pypic/tree/main/examples/plasma_expansion)),
  so it is not numerical. It stays at the same level from τ = 10 to τ = 30, and it grows at m_i/m_e = 100, where the
  front speed approaches the electron thermal speed and the model's assumption v_ion ≪ v_te fails.

## Reproduce

```bash
python -m pypic.launch -n 4 examples/plasma_expansion/run.py \
    --config examples/plasma_expansion/configs/isothermal_hydrogen.yaml --out output/wiki/plasma_expansion/isothermal_hydrogen
python examples/plasma_expansion/analyze.py output/wiki/plasma_expansion/isothermal_hydrogen --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `isothermal_hydrogen` | fresh run | `a8caa8f69` | 6f434b70 | 2026-11-10T02:14:55+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_expansion/isothermal_hydrogen` | — |
| `isothermal` | fresh run | `a8caa8f69` | fb481248 | 2026-11-10T02:16:39+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_expansion/isothermal` | — |
| `thin_foil` | fresh run | `a8caa8f69` | d2f92e4a | 2026-11-10T02:08:25+09:00 | 4 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/plasma_expansion/thin_foil` | — |
| `isothermal_hydrogen_long` | recorded production run | `200af1306` | — | 2026-11-09T22:48:03+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/plasma_expansion/isothermal_hydrogen_long` | `bench/results/2026-11-09-200af1306-example-plasma_expansion-isothermal_hydrogen_long.json` |

## References

- P. Mora, "Plasma expansion into a vacuum", Phys. Rev. Lett. 90, 185002 (2003).
- P. Mora, "Thin-foil expansion into a vacuum", Phys. Rev. E 72, 056401 (2005).

---
*Numbers, charts and animations of this article: analysis commit `4c2c58602`, 2026-11-10.*
