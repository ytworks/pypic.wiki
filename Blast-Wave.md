**English** · [日本語](Blast-Wave-ja) · source: [`examples/blast_wave`](https://github.com/ytworks/pypic/tree/main/examples/blast_wave)

# Blast wave around a magnetised body

A shell of dense electron–ion plasma (the debris) expands from the centre of an open 3-D box into a
magnetised plasma at rest (Alfvén Mach number 3, m_i/m_e =
16). It pushes the field and the ambient plasma outwards and leaves a
magnetic cavity behind. An absorbing sphere with a magnetic dipole sits at the centre, inside the shell.
In this run the front of the compressed field moves at 2.10 times the fast
magnetosonic speed, and the debris ions reach 39.5 d_e across the field,
1.21 times the scaling of Le et al. (2021).

## Physics

**Scales of the expansion** (Le et al. 2021). A debris cloud of mass M_d leaves the centre at the
speed V_d into a plasma of density n₀ in a uniform field B₀. The equal-mass radius R_m is where the
ambient mass inside equals the debris mass, and the magnetic stopping radius R_B is where the field
energy inside equals the kinetic energy of the debris:

```math
\frac{4\pi}{3} R_m^3\, n_0 m_i = M_d , \qquad
\frac{4\pi}{3} R_B^3\, \frac{B_0^2}{2} = \frac{1}{2} M_d V_d^2
\;\;\Rightarrow\;\; R_B = R_m M_A^{2/3} , \quad M_A = \frac{V_d}{v_A} .
```

The debris ions couple to the ambient plasma through the fields when their directed gyroradius
ρ_d = V_d/Ω_ci is smaller than R_m; for ρ_d > R_m they decouple from it (Le et al. 2021).

**Extent of the debris.** Le et al. (2021) measure the radius Δ98 across the field that holds 98 % of
the line-integrated debris density and fit its largest value by

```math
\frac{\Delta_{max}}{R_m} \sim \frac{1 + c_0 M_A}{\left(1 + c_1 / M_A^2\right)^{1/D}} ,
\qquad c_0 = 0.03 , \quad c_1 = 2 .
```

The coefficients are a fit to 2-D hybrid runs (D = 2) with a Gaussian cloud and a debris-to-ambient
ion mass ratio of 3. For D = 3 the paper gives the form and no fit; the comparison below is against
that extrapolation.

**Front.** The compression ahead of the debris moves across B₀ and is compared with the fast
magnetosonic speed and with the compression X of a perpendicular MHD shock:

```math
v_f^2 = v_A^2 + \frac{\gamma (T_e + T_i)}{m_i} , \qquad
(2-\gamma) X^2 + \left[\gamma(\beta+1) + (\gamma-1) M^2\right] X - (\gamma+1) M^2 = 0 , \qquad \gamma = 5/3 ,
```

with M the Alfvén Mach number of the front.

| quantity | value |
|---|---|
| debris speed V_d | 0.1875 c |
| Alfvén speed, fast magnetosonic speed | 0.0625 c, 0.0774 c |
| plasma β (electrons and ions) | 0.64 |
| R_m, R_B | 32.0 d_e, 66.6 d_e |
| directed gyroradius of the debris ions ρ_d | 12.0 d_e |
| Δ_max of the scaling with D = 3 | 32.6 d_e |

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in d_e = c/ω_pe, times in 1/ω_pe, the ambient density n₀ = 1.
B₀ and the dipole moment are along +z.

- **Four species.** The ambient electrons and ions fill the box at rest and enter through the six open
  faces. The debris electrons and ions are loaded as a shell, Gaussian in the radius (centre
  10.6 d_e, width 3.2 d_e, peak
  density 16.5 n₀), with the radial drift V_d and the ambient
  temperature. The debris ions have the mass of the ambient ions.
- **External fields**: B₀ and the dipole are external fields; the grid holds the difference to them and
  the outputs hold the total fields. The equatorial field of the dipole is opposite to B₀, and the total
  field vanishes at 6.4 d_e from the centre.
- **Sphere**: radius 4.27 d_e. It removes the particles that enter it
  and keeps their charge, as an insulating body at floating potential.
- **Run length**: 1.25 R_B/V_d, which is Ω_ci t = 6.9.

| case | `gate` | `rm12` |
|---|---|---|
| **data** | fresh run | recorded production run |
| **solver** | explicit | explicit |
| **grid (cells)** | 384 × 384 × 384 | 576 × 576 × 576 |
| **box [c/ω_pe]** | 192 × 192 × 192 | 288 × 288 × 288 |
| **Δx [c/ω_pe]** | 0.5 | 0.5 |
| **Δt [1/ω_pe]** | 0.25 | 0.25 |
| **steps** | 1,760 | 2,640 |
| **t_end [1/ω_pe]** | 440 | 660 |
| **particles per cell** | 8 | 8 |
| **macro-particles** | 943,088,238 | 3,182,921,842 |
| **species** | e (q=-1, m=1): n=1, θ=0.01<br>i (q=+1, m=16): n=1, θ=0.000625<br>de (q=-1, m=1): n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r<br>di (q=+1, m=16): n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r | e (q=-1, m=1): n=1, θ=0.01<br>i (q=+1, m=16): n=1, θ=0.000625<br>de (q=-1, m=1): n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r; n=4.12781, θ=0.01, gauss along r<br>di (q=+1, m=16): n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r; n=4.12781, θ=0.000625, gauss along r |
| **boundaries** | x: open + flux inflow, y: open + flux inflow, z: open + flux inflow, absorbing sphere: radius 4.267 at (96, 96, 96) | x: open + flux inflow, y: open + flux inflow, z: open + flux inflow, absorbing sphere: radius 6.4 at (144, 144, 144) |
| **external / initial fields** | external B=(0, 0, 0.25), external dipole m=(0, 0, 65.54) at (96, 96, 96) | external B=(0, 0, 0.25), external dipole m=(0, 0, 221.2) at (144, 144, 144) |
| **current filter** | binomial, 4 passes | binomial, 4 passes |
| **GPUs** | 8 | 8 |
| **wall time** | 164 s | 12.6 min |

<details><summary>Planner parameters</summary>

| planner parameter | `gate` | `rm12` |
|---|---|---|
| `mass_ratio` | 16 | 16 |
| `mach_alfven` | 3 | 3 |
| `wpe_wce` | 4 | 4 |
| `vte` | 0.1 | 0.1 |
| `rm` | 8 | 12 |
| `half_width` | 1.44 | 1.44 |
| `ppc` | 8 | 8 |
| `run` | 1.25 | 1.25 |

</details>

## Animation

![blast wave](images/blast_wave/gate.gif)

The sphere is blanked.

- **Left, B_z / B₀ in the plane z = centre** (the plane across B₀): the compressed field at the front
  and the cavity behind it.
- **Middle, ambient ion density in the plane z = centre.**
- **Right, debris ion density in the plane y = centre** (the plane that holds B₀), logarithmic colour
  scale.

## Comparison with the scalings

![front, debris and cavity](images/blast_wave/gate-blast_wave.png)

B_z in the plane across B₀ with the front on eight rays, the debris ions in a plane along B₀, and the
radii of the front, the debris and the cavity against time. The front is the outermost radius with
B_z > 1.25 B₀. The front criteria use the samples with the front between 0.3 and 0.7 R_B.

| quantity | PIC | reference | gate |
|---|---|---|---|
| front speed in the window | 0.1627 c | 0.0774 c (fast magnetosonic speed) | faster |
| largest ring mean of B_z / B₀ in the window | 2.69 | — | > 1.5 |
| front radii, axes against diagonals | 0.21% | — | within 5 % |
| largest Δ98 of the debris ions | 39.5 d_e | 32.6 d_e (Le et al. 2021, D = 3) | within 25 %, before the end |
| ambient n_e, n_i and \|B\| ahead of the front | within 0.05% of step 0 | — | 5 % |
| Gauss's law, max\|∇·E − ρ\| | 6e-15 | — | ≤ 1e-10 |
| max\|∇·B\| | 9e-15 | — | ≤ 1e-12 |
| compression of a perpendicular MHD shock at the measured front speed | — | 2.26 | reported |
| largest radius of the magnetic cavity (B_z < 0.5 B₀) | 33.25 d_e | — | reported |

The gate criteria were fixed before the first run.

## Notes

- **The debris extent lies above the scaling.** The scaling is a 2-D fit used with D = 3, the cloud
  here is a shell with the ambient ion mass, and R_m is 8 d_i. The run does not separate these.
- **The front leaves the debris.** At the end of the run the front is at 77.4 d_e,
  beyond R_B, while the debris ions stay inside their largest extent across the field. Along B₀ the
  debris spreads further: its rms distance from the centre is 36.8 d_e
  along B₀ and 14.8 d_e across.
- **The compressed field weakens as the front moves out**; the value in the table is the largest one in
  the window.
- **Energy.** At the end the debris ions keep 20% of their kinetic
  energy. The ambient ions have gained 41% of the kinetic energy
  that the debris (electrons and ions) had at step 0. The total budget is monitored only (explicit
  scheme); it changes by +10.9% of that debris energy.
- **The body** has absorbed 106,480 particles and holds the charge
  +22.5 (units of e n₀ d_e³) at the end. A static plasma test without debris
  did not show a level of the charge; the potential of the body is reported, not gated.
- **Particle number**: the particle arrays reach 67% of their capacity on the
  fullest rank.
- **A larger R_m / d_i** (`rm12`, a recorded run): R_m = 12 d_i against
  8 d_i in the run above, 3,182,921,842 particles. The debris ions reach
  56.4 d_e across the field, 1.15 times the
  scaling of Le et al. (2021), against 1.21 times in the run above. The
  front moves at 2.09 times the fast magnetosonic speed and the largest ring
  mean of B_z is 2.87 B₀. The run passes the gate criteria.

  <details><summary>Front, debris and cavity of `rm12`</summary>

  ![rm12](images/blast_wave/rm12-blast_wave.png)

  </details>
- **Run-to-run differences**: this run and three earlier FP64 runs of the configuration with the same
  seed give the same front speed, ring mean and symmetry in all digits and the same Δ98 in 12 digits;
  the other values differ by 4e-5 of their value or less. A run with `precision: mixed` passes the same
  criteria; it is in the gate records of the repository.

## Reproduce

```bash
python -m pypic.launch -n 8 examples/blast_wave/run.py \
    --config examples/blast_wave/configs/gate.yaml --out output/wiki/blast_wave/gate
python examples/blast_wave/analyze.py output/wiki/blast_wave/gate --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `gate` | fresh run | `3752d3211` | 4f8a4615 | 2026-11-11T17:46:48+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/blast_wave/gate` | — |
| `rm12` | recorded production run | `c58f533c5` | 031fb299 | 2026-11-11T20:48:46+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/blast_wave/rm12` | `bench/results/2026-11-11-c58f533c5-example-blast_wave-rm12-run-031fb299.json` |

## References

- A. Le, D. Winske, A. Stanier, W. Daughton, M. Cowee, B. Wetherton and F. Guo, "Astrophysical
  explosions revisited: collisionless coupling of debris to magnetized plasma", J. Geophys. Res. Space
  Physics 126, e2021JA029125 (2021).
- B. D. Keenan, A. Le, D. Winske, A. Stanier, B. Wetherton, M. Cowee and F. Guo, "Hybrid
  particle-in-cell simulations of electromagnetic coupling and waves from streaming burst debris",
  Phys. Plasmas 29, 012107 (2022).
- M. E. Dieckmann et al., "Expansion of a radially symmetric blast shell into a uniformly magnetized
  plasma", Phys. Plasmas 25, 052108 (2018).
- H. B. Nersisyan and D. A. Osipyan, "Collisionless plasma expansion in the presence of a dipole
  magnetic field", Contrib. Plasma Phys. 49, 351 (2009).

---
*Numbers, charts and animations of this article: analysis commit `a3b3c722e`, 2026-11-12.*
