**English** · [日本語](Bow-Shock-ja) · source: [`examples/bow_shock`](https://github.com/ytworks/pypic/tree/main/examples/bow_shock)

# Bow shock of a magnetised planet

A magnetised electron–ion wind (Alfvén Mach number 4, m_i/m_e =
16) flows through an open 3-D box and meets an absorbing sphere with a
magnetic dipole at its centre. The dipole field stops the wind at the magnetopause. The wind is faster
than the fast magnetosonic speed, so a bow shock stands upstream of the magnetopause, with the sheath of
compressed plasma in between. In this run the magnetopause lies at 0.92 of the
pressure-balance distance and the shock at 1.38 of it, against
1.37 from the gas-dynamic stand-off of Spreiter et al. (1966).

## Physics

**Magnetopause.** The wind stops where its ram pressure equals the magnetic pressure of the compressed
dipole field (Chapman–Ferraro; Spreiter et al. 1966). The field in front of a plane current sheet is
twice the dipole field B_d = M/R³, so

```math
\frac{(2 B_d)^2}{2} = n\, m_i v_{sw}^2 , \qquad B_d = \frac{M}{R_{mp}^3} .
```

The planner takes the distance R_mp and sets the moment M.

**Bow shock.** On the line from the planet towards the wind (the subsolar line) the interplanetary
field (IMF) is perpendicular to the flow. The Rankine–Hugoniot conditions of a perpendicular MHD shock
give the density compression X = n₂/n₁ as the positive root of

```math
(2-\gamma) X^2 + \left[\gamma(\beta+1) + (\gamma-1) M_A^2\right] X - (\gamma+1) M_A^2 = 0 , \qquad \gamma = 5/3 ,
```

and gas-dynamic models tie the thickness of the sheath to it (Spreiter et al. 1966):

```math
\frac{R_{bs} - R_{mp}}{R_{mp}} = \frac{1.1}{X} .
```

| quantity | value |
|---|---|
| plasma β (electrons and ions) | 0.64 |
| fast magnetosonic Mach number | 3.23 |
| compression X of the MHD shock | 2.97 |
| sheath thickness 1.1 / X | 0.37 R_mp |

**Known results that are not analytic**: a shock needs a magnetosphere larger than the ion scales,
Dp = R_mp/d_i ≳ 1, and is Earth-like from Dp ≈ 20 (Omidi et al. 2004). The PIC model of Mercury of
Lavorenti et al. (2022) runs at Dp ≈ 8; this run uses Dp = 5.

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in d_e = c/ω_pe, times in 1/ω_pe, the wind density n₀ = 1.
The wind moves along +x at v_sw = 0.250 c. The IMF is along +z and the dipole
moment along −z, so the two fields are parallel on the day side. R_mp = 20 d_e;
the sphere has the radius 13.3 d_e.

- **External fields**: the IMF, the motional field E = −v × B and the dipole are external fields. The
  grid holds the difference to them, so the absorbing layers of the open faces relax the fields to the
  wind values. The outputs hold the total fields.
- **Open faces**: all six faces are open. The wind enters through the upstream face (electrons and ions
  in pairs at the same place) and through the four side faces; the downstream face only removes
  particles.
- **Sphere**: it removes the particles that enter it and keeps their charge, as an insulating body at
  floating potential. The box starts filled with the wind outside the sphere, and the dipole is there
  from t = 0.
- **Run length**: 3 crossing times L_x/v_sw, which is
  Ω_ci t = 22.5 with the ion gyrofrequency of the IMF.

| case | `gate` | `dp10` |
|---|---|---|
| **data** | fresh run | recorded production run |
| **solver** | explicit | explicit |
| **grid (cells)** | 240 × 320 × 320 | 480 × 640 × 640 |
| **box [c/ω_pe]** | 120 × 160 × 160 | 240 × 320 × 320 |
| **Δx [c/ω_pe]** | 0.5 | 0.5 |
| **Δt [1/ω_pe]** | 0.25 | 0.25 |
| **steps** | 5,760 | 11,520 |
| **t_end [1/ω_pe]** | 1440 | 2880 |
| **particles per cell** | 8 | 8 |
| **macro-particles** | 391,940,798 | 3,135,541,246 |
| **species** | e (q=-1, m=1): n=1, u=(0.2582, 0, 0), θ=0.01<br>i (q=+1, m=16): n=1, u=(0.2582, 0, 0), θ=0.000625 | e (q=-1, m=1): n=1, u=(0.2582, 0, 0), θ=0.01<br>i (q=+1, m=16): n=1, u=(0.2582, 0, 0), θ=0.000625 |
| **boundaries** | x: open + paired inflow/open, y: open + flux inflow, z: open + flux inflow, absorbing sphere: radius 13.33 at (50, 80, 80) | x: open + paired inflow/open, y: open + flux inflow, z: open + flux inflow, absorbing sphere: radius 26.67 at (100, 160, 160) |
| **external / initial fields** | external E=(0, 0.0625, -0), external B=(0, 0, 0.25), external dipole m=(0, 0, -5657) at (50, 80, 80) | external E=(0, 0.0625, -0), external B=(0, 0, 0.25), external dipole m=(0, 0, -4.525e+04) at (100, 160, 160) |
| **current filter** | binomial, 4 passes | binomial, 4 passes |
| **GPUs** | 8 | 8 |
| **wall time** | 263 s | 60.1 min |

<details><summary>Planner parameters</summary>

| planner parameter | `gate` | `dp10` |
|---|---|---|
| `mass_ratio` | 16 | 16 |
| `mach_alfven` | 4 | 4 |
| `wpe_wce` | 4 | 4 |
| `vte` | 0.1 | 0.1 |
| `dp` | 5 | 10 |
| `box` | 6 × 8 × 8 | 6 × 8 × 8 |
| `ppc` | 8 | 8 |
| `crossings` | 3 | 3 |

</details>

## Animation

![bow shock](images/bow_shock/gate.gif)

The wind enters from the left; the sphere is blanked.

- **Left, ion density in the plane z = centre** (the plane perpendicular to the IMF and the dipole).
- **Middle, ion density in the plane y = centre** (the plane that holds the IMF and the dipole axis).
- **Right, B_z / B_imf in the plane z = centre**, logarithmic colour scale.

## Comparison with the pressure balance and the MHD shock

![subsolar line](images/bow_shock/gate-bow_shock.png)

Ion density in the two planes, averaged over the last half crossing time, and its profile on the
subsolar line with the magnetic pressure. The magnetopause is where the density falls back to the
wind density behind its maximum; the shock is where it first reaches twice the wind density.

![stand-off distances](images/bow_shock/standoff.png)

| quantity | PIC | reference | gate |
|---|---|---|---|
| magnetopause distance / R_mp | 0.922 | 1 (pressure balance) | within 25 % |
| shock distance / R_mp | 1.379 | 1.371 (Spreiter et al. 1966) | upstream of the magnetopause |
| largest density on the subsolar line / n₀ | 3.84 | 2.97 (perpendicular MHD shock) | ≥ 2 |
| sheath thickness / magnetopause distance | 0.50 | 0.37 (Spreiter et al. 1966) | reported |
| magnetopause by magnetic pressure / R_mp | 0.946 | 1 | reported |
| upstream density and u_x, last crossing | within 0.11% of the wind | — | 5 % |
| Gauss's law, max\|∇·E − ρ\| | 4e-14 | — | ≤ 1e-10 |

The gate criteria were fixed before the first run.

## Notes

- **The density maximum is not the mean sheath density.** It lies above the MHD compression.
  Supercritical perpendicular shocks are known to overshoot behind the ramp (Leroy et al. 1982), and the
  sheath here is about 2 d_i thick, too thin for a plateau behind an overshoot; this run does not
  separate the two.
- **The sheath is thicker than the gas-dynamic value** because the magnetopause lies inside R_mp while
  the shock is near the predicted distance.
- **The body charges positively**: the absorbed charge is +749 at the end, in
  units of e n₀ d_e³. The rate of absorption falls from 1476 particles
  per step in the first crossing time to 418 in the third; it has not
  become constant by the end of the run.
- **Particle number**: the particle arrays, which hold twice the particles of the start, reach
  57% of their capacity on the fullest rank.
- **Run-to-run differences**: the GPU deposit adds currents atomically in an order that differs from
  run to run. Runs of this configuration with the same seed differ in the third digit of the
  distances above and by 2 % in the charge of the body (+730 to +749 in four runs).
- **A larger magnetosphere** (`dp10`, a recorded run): R_mp = 10 d_i against
  5 d_i in the run above, 3,135,541,246 particles at the start. The
  magnetopause lies at 0.940 R_mp and the shock at 1.439 R_mp
  (1.371 from Spreiter et al. 1966); the largest density on the subsolar line
  is 3.77 n₀ and the sheath is 0.53 of the magnetopause
  distance thick. The run passes the gate criteria; it is the second point of the chart of the stand-off
  distances.

  <details><summary>Subsolar line of `dp10`</summary>

  ![dp10](images/bow_shock/dp10-bow_shock.png)

  </details>
- **Energy** is monitored only (explicit scheme).

## Reproduce

```bash
python -m pypic.launch -n 8 examples/bow_shock/run.py \
    --config examples/bow_shock/configs/gate.yaml --out output/wiki/bow_shock/gate
python examples/bow_shock/analyze.py output/wiki/bow_shock/gate --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `gate` | fresh run | `39acb7fca` | 465c39b0 | 2026-11-11T05:51:09+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/bow_shock/gate` | — |
| `dp10` | recorded production run | `4d55109b5` | 4b073ac2 | 2026-11-11T21:07:55+09:00 | 8 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/bow_shock/dp10` | `bench/results/2026-11-11-4d55109b5-example-bow_shock-dp10-run-4b073ac2.json` |

## References

- J. R. Spreiter, A. L. Summers and A. Y. Alksne, "Hydromagnetic flow around the magnetosphere",
  Planet. Space Sci. 14, 223 (1966).
- N. Omidi, X. Blanco-Cano, C. T. Russell and H. Karimabadi, "Dipolar magnetospheres and their
  characterization as a function of magnetic moment", Adv. Space Res. 33, 1996 (2004).
- F. Lavorenti et al., "Electron dynamics in small magnetospheres: insights from global, fully kinetic
  plasma simulations of the planet Mercury", A&A 664, A133 (2022).
- M. M. Leroy, D. Winske, C. C. Goodrich, C. S. Wu and K. Papadopoulos, "The structure of perpendicular
  bow shocks", J. Geophys. Res. 87, 5081 (1982).
- E. R. Priest, *Solar Magnetohydrodynamics* (Reidel, 1982).

---
*Numbers, charts and animations of this article: analysis commit `a3b3c722e`, 2026-11-12.*
