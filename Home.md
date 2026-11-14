**English** · [日本語](Home-ja)

# pypic examples: simulations checked against exact and published results

[pypic](https://github.com/ytworks/pypic) is a GPU-accelerated, multi-GPU, 3-D special-relativistic
electromagnetic particle-in-cell (PIC) code. It has an explicit scheme (Buneman–Boris push, Esirkepov
charge-conserving deposition, Yee fields) and an implicit scheme that conserves the total energy exactly.
Gauss's law and ∇·B hold to round-off in every run.

Each example below is a plasma problem with an analytic solution or a well-known published result. Every
page shows the experimental conditions, an animation of the physics, and the key charts that compare the
simulation with the solution. All numbers, charts and animations are generated from the runs' own output
by [`scripts/build_wiki.py`](https://github.com/ytworks/pypic/blob/main/scripts/build_wiki.py); nothing is
copied by hand.

| example | physics | compared with | result |
|---|---|---|---|
| [Two-stream and Buneman instabilities](Two-Stream-Instability) | electrostatic beam instabilities (e-i, e-p, e-i-p, implicit scheme, Buneman) | warm-fluid linear dispersion relation | growth rate -4.7% … +3.5%; implicit energy error 2e-10 |
| [Thermal plasma waves](Plasma-Waves) | ω–k spectra of thermal noise: Langmuir, light, O/X, Bernstein, whistler, R/L, ion-acoustic waves | kinetic and cold magnetised dispersion relations | median error 0.05% (O mode) … 1.4% (Langmuir) |
| [Langmuir oscillations](Landau-Damping) | Landau damping, nonlinear trapping, Dawson oscillation, wave breaking, relativistic oscillation | kinetic root; exact cold-sheet solutions | damping rate +4.6%; wave-breaking time -1.2% |
| [Current filamentation](Filamentation-Instability) | Weibel instability of counter-streaming beams | cold relativistic dispersion relation | growth rates 2.2% (median over modes) |
| [Test-particle orbits](Particle-Orbits) | gyration, E×B, hyperbolic, E > B, plane-wave figure 8 | exact relativistic orbits | error ≤ 0.32%; second order (ratio 3.76–4.00) |
| [Plasma expansion into vacuum](Plasma-Expansion) | ion acceleration by the expansion sheath (TNSA) | Mora (2003) self-similar solution | velocity profile 8.3%; E_max 15% below (kinetic electrons) |
| [Relativistic pair shock](Relativistic-Shock) | γ₀ = 15 collisionless shock, Fermi acceleration | relativistic jump conditions (Synge gas, 2-D and 3-D) | β_sh -3.7%, n₂/n₁ +3.5% (3-D) |
| [Relativistic magnetic reconnection](Magnetic-Reconnection) | σ = 10 pair reconnection, plasmoids, power-law particles | Harris equilibrium; Werner et al. (2016) | p = 2.10 vs 2.12 |
| [Bow shock of a magnetised planet](Bow-Shock) | magnetopause and bow shock of a dipole in a magnetised wind (open 3-D box, absorbing sphere) | pressure balance; perpendicular MHD shock with the stand-off of Spreiter et al. (1966) | magnetopause 0.92 R_mp; shock 1.38 vs 1.37 R_mp |
| [Blast wave around a magnetised body](Blast-Wave) | debris shell expanding into a magnetised plasma around an absorbing sphere with a dipole (open 3-D box) | fast magnetosonic speed; debris extent scaling of Le et al. (2021) | front at 2.10 fast speeds; debris extent 1.21 × the scaling |
| [Plasma wakefield](Plasma-Wakefield) | wake of a laser pulse and of an electron bunch in a cold plasma (laser antenna, moving window); cavity of a strong pulse | linear theory of the wake (amplitude, wavenumber, radial structure); scalings of Lu et al. (2007) | amplitude 0.987 (pulse) and 1.005 (bunch) of the theory |
| [Alfvénic wave carried by a flow into a shock](Alfven-Inflow) | cold two-fluid R wave carried into an open box through a turbulent inflow face; the same wave meets a perpendicular piston shock (M_A ≈ 4.4) | cold two-fluid dispersion relation; perpendicular MHD jump conditions | k-mode within 2.5% of the incident wave (mean); shock speed 0.95 × the jump conditions |

## Gallery

| | | |
|---|---|---|
| <img src="images/two_stream/ei.gif" width="280"><br>two-stream: phase-space vortices | <img src="images/filamentation/pair.gif" width="280"><br>filamentation: current filaments | <img src="images/reconnection/pair_sigma10_large_run2.gif" width="280"><br>reconnection: plasmoids |
| <img src="images/landau_damping/wavebreaking.gif" width="280"><br>wave breaking: sheets cross | <img src="images/relativistic_shock/pair_2d.gif" width="280"><br>relativistic shock | <img src="images/particle_orbits/orbits.gif" width="280"><br>test-particle orbits |
| <img src="images/bow_shock/gate.gif" width="280"><br>bow shock: ion density | <img src="images/blast_wave/gate.gif" width="280"><br>blast wave: field, ambient and debris ions | <img src="images/wakefield/laser_bubble.gif" width="280"><br>wakefield: cavity of a strong laser pulse |
| <img src="images/alfven_inflow/piston.gif" width="280"><br>Alfvénic wave: a shock runs into it | | |

## How the pages are made

- The gate-sized configurations are run fresh on 8 × RTX PRO 6000 Blackwell GPUs from a clean commit;
  the long production runs (shock, reconnection, expansion) are the recorded runs of `bench/results/`.
  Each page lists the commit, run id and GPU of every run it uses.
- `python scripts/build_wiki.py run` runs the missing configurations, `collect` analyses every run
  (charts, GIFs, numbers into `docs/wiki/data.json`), and `render` fills the page templates of
  `docs/wiki/`.
- What each step needs: `render` only needs the checked-in `docs/wiki/data.json` and templates. `run`
  makes only the fresh gate-size runs. `collect` also reads the recorded production runs, whose output
  directories (listed in each page's provenance table) are not in git: copy them into `output/` from the
  machine that made them. `collect` checks every recorded directory against its evidence record (run id,
  or commit and wall time) and stops if one is missing or is another run.
- Normalised units throughout: c = ε₀ = 1, lengths in c/ω_pe, times in 1/ω_pe, momenta u = γv/c,
  temperatures θ = T/(mc²).
