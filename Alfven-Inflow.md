**English** · [日本語](Alfven-Inflow-ja) · source: [`examples/alfven_inflow`](https://github.com/ytworks/pypic/tree/main/examples/alfven_inflow)

# Alfvénic wave carried by a flow into a shock

A magnetised electron–ion plasma (m_i/m_e = 16) flows along −x across the
field B₀ = B₀ ŷ. The face x+ injects it, and the plasma carries in a circularly polarised wave that
propagates along B₀: the cold two-fluid R wave at k d_i = 0.785 with
|δB| = 0.2 B₀. In the open box (the gate) the wave crosses the box with its
k-mode within 2.2% (B_x) and 2.5% (B_z) of the incident wave
on average. With a reflecting wall at x− (the piston) the flow piles up into a perpendicular shock
(Alfvén Mach number 4.4 in its frame), which runs into the plasma
that carries the wave.

The example exercises three engine features: the turbulent inflow face (PIC-D26), the frozen-in initial
state (PIC-D24: vector potential, shaped velocities, E from a displacement of the electrons) and restart
checkpoints (PIC-D25; the piston configuration writes them).

## Physics

**Parallel waves of a cold plasma.** Electrons and ions at rest in B₀ = B₀ ŷ respond to a wave
E e^{i(ky − ωt)} with the cold velocities −iω v = (q/m)(E + v × B₀). The current closes Maxwell's
equations on a circular vector of the (z, x) plane. Its two roots below the cyclotron resonances are the
R wave (rotating with the electrons) and the L wave (with the ions). They are the textbook relations

```math
\frac{k^2 c^2}{\omega^2} = 1 - \sum_s \frac{\omega_{ps}^2}{\omega(\omega \pm \Omega_s)} ,
\qquad \frac{\omega}{k v_A} \simeq 1 \pm \frac{k d_i}{2} \quad (k d_i \ll 1) ,
```

with + for R. In the box frame the plasma moves at −V₀ x̂; the wave's phase k y − ωt is the same there
(k ⊥ the flow), and its field is E = E_rest − v_d × B, which adds the motional field −V₀ δB_z ŷ.

**The inflow face.** The table of the face holds the wave's B, E and the velocity of each species, as
cos and sin parts of k·r − ωt + φ. Each entering particle takes the velocity of the wave at its birth
point and step; the fields enter through a total-field / scattered-field surface on the face plane.

**Piston shock.** A wall at rest stops the flow; the shock moves out at V_sh and the downstream is at
rest. In the shock frame the upstream speed is U₁ = V₀ + V_sh, so r = n₂/n₁ = U₁/V_sh. r is the
compression of a perpendicular MHD shock at M_A = U₁/v_A (γ = 5/3):

```math
(2-\gamma) r^2 + \left[\gamma(\beta+1) + (\gamma-1) M_A^2\right] r - (\gamma+1) M_A^2 = 0 ,
\qquad V_{sh} = \frac{V_0}{r - 1} .
```

The downstream temperature T_e + T_i follows from the momentum flux. A field frozen into the plasma keeps
the normal δB_x and compresses the tangential δB_z by r.

| quantity | gate | piston |
|---|---|---|
| Alfvén speed v_A | 0.0243 c | 0.0243 c |
| flow speed V₀ | 0.0485 c | 0.0728 c |
| wave frequency ω / (k v_A) (R wave) | 1.385 | 1.385 |
| plasma β | 0.40 | 0.40 |
| jump conditions: r, V_sh, M_A | — | 3.16, 0.0336 c, 4.39 |

## Experimental conditions

Normalised units: c = ε₀ = 1, lengths in d_e = c/ω_pe, times in 1/ω_pe, the density of each species
n₀ = 1. Quasi-2-D: two cells along z.

- **Gate (`gate`)**: x− is an open face where the plasma leaves; the wave fills the box at t = 0 (B_x,
  B_z and E_x as profiles along y, E_z from a displacement of the electrons along z, the velocities as
  shaped perturbations). The x+ face is a `flux` face with the Marder zone.
- **Piston (`piston`)**: x− is a reflecting wall. The wave is loaded times an envelope h(x) that is zero
  within 4 d_e of the wall, rises to 1 at 12 d_e and falls to 0 over the last 9 d_e before the face:
  B from the vector potential A_z = h a_x(y), A_x = −h a_z(y) (∇·B = 0 exactly), E_x and E_z from
  displacements of the electrons. The face carries the wave in from t = 0. Restart checkpoints every
  4000 steps.
- **Null run (`piston_null`)**: the piston without the wave (a table of zero amplitude), for the shock's
  own k-mode.

| case | `gate` | `piston` | `piston_null` |
|---|---|---|---|
| **data** | fresh run | recorded production run | recorded production run |
| **solver** | explicit | explicit | explicit |
| **grid (cells)** | 256 × 128 × 2 | 384 × 128 × 2 | 384 × 128 × 2 |
| **box [c/ω_pe]** | 64 × 32 × 0.5 | 96 × 32 × 0.5 | 96 × 32 × 0.5 |
| **Δx [c/ω_pe]** | 0.25 | 0.25 | 0.25 |
| **Δt [1/ω_pe]** | 0.1 | 0.1 | 0.1 |
| **steps** | 3,000 | 13,000 | 13,000 |
| **t_end [1/ω_pe]** | 300 | 1300 | 1300 |
| **particles per cell** | 32 | 32 | 32 |
| **macro-particles** | 4,194,278 | 6,291,962 | 6,291,959 |
| **species** | e (q=-1, m=1): n=1, u=(-0.04856, 0, 0), θ=0.001, perturbation: ξ_z 0.000475 cos(y), u_x 0.00508 cos(y), u_z 0.00508 cos(y)<br>i (q=+1, m=16): n=1, u=(-0.04856, 0, 0), θ=6.25e-05, perturbation: u_x 0.00231 cos(y), u_z 0.00231 cos(y) | e (q=-1, m=1): n=1, u=(-0.07295, 0, 0), θ=0.001, perturbation: ξ_x 0.000475 cos(y) × table(x), ξ_z 0.000475 cos(y) × table(x), u_x 0.00508 cos(y) × table(x), u_z 0.00508 cos(y) × table(x)<br>i (q=+1, m=16): n=1, u=(-0.07295, 0, 0), θ=6.25e-05, perturbation: u_x 0.00231 cos(y) × table(x), u_z 0.00231 cos(y) × table(x) | e (q=-1, m=1): n=1, u=(-0.07295, 0, 0), θ=0.001<br>i (q=+1, m=16): n=1, u=(-0.07295, 0, 0), θ=6.25e-05 |
| **boundaries** | x: open/open + flux inflow, y: periodic, z: periodic | x: reflecting/open + flux inflow, y: periodic, z: periodic | x: reflecting/open + flux inflow, y: periodic, z: periodic |
| **external / initial fields** | B0=(0, 0.1, 0), E0=(0, 0, 0.004851), Bx profile cos, Bz profile cos, Ex profile cos, inflow fluctuation at x+: 1 mode(s) | B0=(0, 0.1, 0), E0=(0, 0, 0.007276), Az potential cos(y) × table(x), Ax potential cos(y) × table(x), inflow fluctuation at x+: 1 mode(s) | B0=(0, 0.1, 0), E0=(0, 0, 0.007276), inflow fluctuation at x+: 1 mode(s) |
| **current filter** | binomial, 4 passes | binomial, 4 passes | binomial, 4 passes |
| **GPUs** | 2 | 2 | 2 |
| **wall time** | 30 s | 131 s | 117 s |

<details><summary>Planner parameters</summary>

| planner parameter | `gate` | `piston` | `piston_null` |
|---|---|---|---|
| `mass_ratio` | 16 | 16 | 16 |
| `wpe_wce` | 10 | 10 | 10 |
| `theta_e` | 0.001 | 0.001 | 0.001 |
| `flow_mach` | 2 | 3 | 3 |
| `branch` | R | R | R |
| `amplitude` | 0.2 | 0.2 | 0.2 |
| `ly` | 32 | 32 | 32 |
| `lx` | 64 | 96 | 96 |
| `load` | uniform | envelope | envelope |
| `wall` | False | True | True |
| `ppc` | 32 | 32 | 32 |
| `t_end` | 300 | 1,300 | 1,300 |
| `wall_ramp` | — | 4 × 12 | 4 × 12 |
| `face_ramp` | — | 8 | 8 |
| `frames` | — | 65 | 65 |
| `profiles` | — | 130 | 130 |
| `spectra` | — | 26 | 26 |
| `wave` | — | — | False |

</details>

## Animation

Gate: the wave carried through the open box.

![gate](images/alfven_inflow/gate.gif)

Piston: the shock runs into the wave.

![piston](images/alfven_inflow/piston.gif)

- **Left, B_z / B₀ in the plane z = 0.**
- **Middle, ion density in the plane z = 0.**
- **Right, electron and ion density averaged over y and z.**

## Gate: the wave against the incident one

![gate](images/alfven_inflow/gate-alfven_inflow.png)

B_z at the end, the k-mode of every x row against the incident wave, and the densities.

| quantity | PIC | gate |
|---|---|---|
| B_x row error, largest (x > 10 d_e) | 9.8% | ≤ 12 % |
| B_x row error, mean (10 < x < 60 d_e) | 2.2% | ≤ 4 % |
| B_z row error, largest | 10.9% | ≤ 12 % |
| B_z row error, mean | 2.5% | ≤ 4 % |
| densities in bins of 2 d_e | within 1.0% | 10 % |
| Gauss's law, max\|∇·E − ρ\| | 4e-15 | ≤ 1e-10 |
| max\|∇·B\| | 1e-14 | ≤ 1e-12 |
| mean amplitude ratio B_x, B_z | 0.991, 0.979 | reported |

The criteria were fixed before the first run. The largest row errors sit next to the inflow face.

## Piston: the shock and the wave

![piston](images/alfven_inflow/piston-alfven_piston.png)

B_z at the end with the shock (dashed), the ion density in x and t with the shock position, the
k-mode of B_x and B_z ahead of, far ahead of and behind the shock, and the electron spectra. These
quantities are reported, not gated.

| quantity | with the wave | null run (no wave) | jump conditions |
|---|---|---|---|
| shock speed (fit over the second half) | 0.0320 c | 0.0367 c | 0.0336 c |
| downstream density n₂ / n₁ | 2.94 | 2.71 | 3.16 |
| downstream B_y / B₀ | 2.94 | 2.72 | 3.16 |
| downstream (T_e + T_i) / jump conditions | 1.02 | 0.99 | 1 |
| downstream T_e, T_i [m_e c²] | 4.62e-03, 2.38e-02 | 3.81e-03, 2.38e-02 | sum 2.80e-02 |
| B_x mode ahead / behind (units of the wave) | 0.97 / 2.40 | 0.014 / 0.62 | frozen-in: behind = ahead |
| B_z mode ahead / behind (units of the wave) | 1.13 / 4.25 | 0.028 / 0.64 | frozen-in: behind = r × ahead |
| Gauss's law, max\|∇·B\| | 1e-14, 7e-14 | 9e-15, 7e-14 | ≤ 1e-10, ≤ 1e-12 |

The mode levels are means over the outputs at which both windows hold rows: ahead from x_sh + 4 to
x_sh + 20 d_e (the foot of the reflected ions lies there), behind from 0.2 x_sh to x_sh − 4 d_e.

## Notes

- **Behind the shock the k-mode is larger than a frozen-in field gives**: B_x grows by
  2.5 and B_z by 3.7 across the shock
  (frozen-in: 1 and 3.16). The null run shows the shock's own
  fluctuations at that k: 0.62 (B_x) and
  0.64 (B_z) in units of the wave on average and
  1.23 and 2.14 at the end, against
  2.55 and 5.23 with the wave. One run each; this example does not
  separate the shock's own ripples from the processed wave.
- **The shock speed and the compression differ between the two runs** (with the wave
  0.951, without 1.090 of the jump
  conditions). Both are single runs measured at one time.
- **Why the envelope vanishes at the face too.** The engine refuses a vector potential tangential to a
  non-periodic face that is not zero there (a reflecting wall would zero the normal B). The face then
  starts without the wave over the last 9 d_e; that plasma is flushed in at V₀ and reaches the shock near
  t ≈ 850, after which the shock meets the wave of the face.
- **Why the null run keeps a table.** The engine allows the motional field E₀ tangential to the wall only
  when the open face of that axis carries a fluctuation table; the null run carries one of zero
  amplitude.
- The motional field of the wave along y (−V₀ δB_z), whose charge v₀ δv / c² the particles do not carry,
  is not loaded; the plasma sets it up.

## Reproduce

```bash
python -m pypic.launch -n 2 examples/alfven_inflow/run.py \
    --config examples/alfven_inflow/configs/gate.yaml --out output/wiki/alfven_inflow/gate
python -m pypic.launch -n 2 examples/alfven_inflow/run.py --config examples/alfven_inflow/configs/piston.yaml
python -m pypic.launch -n 2 examples/alfven_inflow/run.py --config examples/alfven_inflow/configs/piston.yaml \
    --set wave=false --out output/alfven_inflow/piston_null
python examples/alfven_inflow/analyze.py output/alfven_inflow/piston --movie
```

## Data provenance

| case | data | simulation commit | run id | started | GPU | output directory | recorded evidence |
|---|---|---|---|---|---|---|---|
| `gate` | fresh run | `fefc23afd` | 20059244 | 2026-11-14T03:57:14+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/wiki/alfven_inflow/gate` | — |
| `piston` | recorded production run | `ef4fc4f08` | d6f52e61 | 2026-11-14T03:50:59+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/alfven_inflow/piston` | `bench/results/2026-11-14-ef4fc4f08-example-alfven_inflow-piston-run-d6f52e61.json` |
| `piston_null` | recorded production run | `ef4fc4f08` | b4f6699d | 2026-11-14T03:51:00+09:00 | 2 × NVIDIA RTX PRO 6000 Blackwell Server Edition | `output/alfven_inflow/piston_null` | `bench/results/2026-11-14-ef4fc4f08-example-alfven_inflow-piston-run-b4f6699d.json` |

## References

- T. H. Stix, *Waves in Plasmas* (AIP, New York, 1992), chapter 2: the cold-plasma R and L waves.
- E. R. Priest, *Solar Magnetohydrodynamics* (Reidel, Dordrecht, 1982): jump conditions of a
  perpendicular MHD shock.

---
*Numbers, charts and animations of this article: analysis commit `fefc23afd`, 2026-11-14.*
