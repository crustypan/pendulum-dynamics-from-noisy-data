# Learning Nonlinear Pendulum Dynamics from Noisy Data

Can a model fitted to noisy angle measurements predict the motion of a pendulum released from an unseen angle while respecting its energy law? I studied this with an ideal, undamped pendulum, where the correct force and energy are known. I began with clean-data baselines, then tested noisy equation fitting, proved the energy law in Lean 4, investigated failed predictions, and compared three fitting methods under a fixed training budget. A completed prediction can still have large physical-energy drift.

Phase 2 compares the first two methods below. Phase 5 adds a weak form of Sparse Identification of Nonlinear Dynamics (SINDy) and compares all three methods with four training trajectories per design.

- **Direct difference** estimates velocity and acceleration from differences between nearby angle samples.
- **Local polynomial (Savitzky–Golay)** fits a polynomial to a short window of angle samples and differentiates it to estimate velocity and acceleration.
- **Weak-form SINDy** integrates the equation over short time windows, moving derivatives onto known test functions so the fit can use the measured angles directly.

The observations are simulated. The candidate equation library already contains the sine term. The project tests whether a method selects that term and uses it well; it does not claim to discover the sine function without prior knowledge.

- [v1 release: Phases 1–4](https://github.com/crustypan/pendulum-dynamics-from-noisy-data/releases/tag/v1) · [Phase 5 results](phase5/RESULTS.md)
- [Six-page research report (v1)](report/pdf/research_report.pdf) · [One-page Research Highlight (v1)](report/pdf/research_highlight.pdf)
- [Data and proof guide](docs/artifact_index.md) · [Figure index](report/README.md#figure-and-evidence-index)

The example below uses four training releases at 5°, 15°, 30°, and 60°. It tests a new 95° release with 2° angle noise (seed 0). All three fitted trajectories complete, but the direct-difference fit has large physical-energy drift. The plot shows the first 3 seconds; the [10-second plot](phase5/results/main/figures/heldout_example.png) and [metrics](phase5/results/main/test_metrics.csv) are archived.

[![Predicted angle and physical-energy deviation for a held-out 95-degree release](figures/overview/heldout_95deg.png)](figures/overview/heldout_95deg.png)

*Figure 1. A completed prediction is not necessarily a physical prediction. Panel B shows the absolute change in physical energy as a fraction of its initial value on a logarithmic vertical axis. A value of 10⁻² means a 1% deviation. All four curves start at zero deviation, below the plotted range. [Plot source](figures/overview/make_overview.py).*

## Physical model

I use a point mass $m$ on a massless rigid rod of length $L=1\,\mathrm{m}$. The pendulum moves in one plane with no friction or external drive. Let $\theta$ be the angle from the downward vertical and $\omega=\dot\theta$. Gravity has tangential torque $\tau_g=-mgL\sin\theta$. Since the moment of inertia is $I=mL^2$,

$$
I\dot\omega=\tau_g,\qquad
\dot\theta=\omega,\qquad
\dot\omega=-k\sin\theta,\qquad k=\frac{g}{L}=9.81\,\mathrm{s}^{-2}.
$$

[![Ideal pendulum at a 95-degree release, with gravity and physical energy](figures/overview/pendulum_reference.png)](figures/overview/pendulum_reference.png)

*Figure 2. Sign convention and physical reference. The 95° release is a Phase 5 test angle, not a training angle.*

The sine comes from the direction of gravity relative to the rod. Replacing $\sin\theta$ with $\theta$ is a small-angle approximation, so I expected it to fail at large releases. The cubic Taylor approximation, $\sin\theta\approx\theta-\theta^3/6$, gives a second local alternative. These physical approximations determined the three model families in Phase 1; their coefficients were then fitted from angle data.

Kinetic energy is $mL^2\omega^2/2$ and potential energy above the hanging position is $mgL(1-\cos\theta)$. Dividing by $mL^2$ gives physical energy per unit moment of inertia:

$$
E_{\mathrm{phys}}(\theta,\omega)=\frac{\omega^2}{2}+k(1-\cos\theta).
$$

For a candidate acceleration $\dot\omega=f(\theta,\omega)$, the chain rule gives

$$
\frac{dE_{\mathrm{phys}}}{dt}=\omega\bigl[f(\theta,\omega)+k\sin\theta\bigr].
$$

This rate is zero for the ideal force $f=-k\sin\theta$. I use the same physical energy to check every fitted model, even when a model has a different energy of its own.

## Experiments and results

### Phase 1. How much does the force law matter with clean data?

> On clean data, the fitted sine law predicted all three unseen releases more accurately than either polynomial approximation, establishing a baseline for prediction without measurement noise.

#### Research question

How much accuracy is lost when a force law fitted at small release angles is used to predict a larger swing? The simulator follows the known ideal law, with angular acceleration −9.81 sin θ. Clean observations give a baseline for measuring the effect of the chosen force law before measurement noise enters the study.

#### Method

I estimated acceleration from clean angles with a five-point central difference and fitted each model’s coefficients by least squares. Training A used releases at 5°, 15°, and 30°. Training B added a 60° release. For each fitted equation, I compared its 10-second angle trajectory with the ideal reference at three unseen releases (45°, 75°, 90°).

| Model | Angular acceleration | Why include it? |
| --- | --- | --- |
| M1 · Linear | −aθ | The small-angle approximation gives the simplest baseline. |
| M2 · Sine | −a sin θ | The ideal pendulum follows a sine law, so this model tests how accurately the data recover its coefficient. |
| M3 · Cubic | −aθ − bθ³ | The cubic term is the next correction in the expansion of sine. It tests whether that correction improves predictions at larger angles. |

#### Results

M2 had the smallest angle error at all three test releases in both training sets. At 90° under Training A, the root mean square error (RMSE) was **1.73 rad for M1, 0.322 rad for M3, and 1.43 × 10⁻⁶ rad for M2**. [Test data](results/baseline/metrics.csv)

[![Angle prediction error at three test release angles under Training A and B, with the ideal pendulum at zero error](readme-assets/phase1-angle-rmse.png)](readme-assets/phase1-angle-rmse.png)

The horizontal axis gives the test release angle. Each point gives the angle RMSE over the full 10 seconds. Lower is better. The dashed line shows the reference compared with itself (zero error). The vertical scale is linear up to 10⁻⁶ rad and logarithmic above it.

#### Interpretation

The cubic correction improved the large-angle prediction, but a substantial error remained even with clean data. This gives a physical reason to track which terms the noisy fits select in Phase 2. Training B also changed two things at once by adding a fourth trajectory at a larger angle. Phase 5 kept the number of trajectories fixed to measure the effect of angular coverage.

### Phase 2. Can noisy angle measurements distinguish the sine law from its alternatives?

> Local polynomial smoothing helped recover the pendulum law from noisy angles, selecting only the sine term in 31 of 120 fits compared with 0 of 120 using direct differences.

#### Research question

Can noisy angle measurements identify both the sine term and its coefficient when the linear and cubic alternatives from Phase 1 are available? The equation describes angular acceleration. At the 0.02 s sampling interval, direct second differences amplify 2° angle noise to an estimated acceleration noise of about 214 rad/s², far above the ideal pendulum’s maximum angular acceleration of 9.81 rad/s².

#### Method

I used sparse regression (SINDy) to fit angular acceleration as **c₁θ + c₂θ³ + c₃ sin θ + c₄ω**, where θ is angle and ω is angular velocity. The first two terms allow the approximations tested in Phase 1. The velocity term allows a damping-like force, whose true coefficient is zero here. Recovering the ideal law requires retaining only sin θ and estimating c₃ close to −9.81.

I compared two ways to estimate derivatives from matched noisy observations. **P1** uses direct central differences and **P2** uses Savitzky–Golay local polynomial differentiation. I selected models on separate 10° and 20° releases and tested them at 45°, 75°, and 90°. Phase 5 adds weak-form SINDy as the third method.

#### Results

Across 120 noisy fits per method, P2 retained only the sine term in **31 fits**, and P1 in **zero**. At 5° noise under Training B, both methods completed all 20 repetitions. P2 reduced mean angle RMSE from 1.25 to 0.68 rad, yet only one of those 20 fits retained the sine term alone. [Full results](docs/phase2_results.md)

[![Four Phase 2 outcomes versus angle measurement noise for two training sets and two derivative estimators](figures/noise_sindy/noise_robustness.png)](figures/noise_sindy/noise_robustness.png)

All panels use angle noise standard deviation (degrees) on the horizontal axis. Each condition has one clean run and 20 repetitions per positive noise level. Blue circles denote Training A and orange squares Training B. Dashed lines show P1 and solid lines P2.

| Panel | What the vertical axis measures | How to read it |
| --- | --- | --- |
| Upper left | Mean test angle RMSE (rad), on a log scale | Lower is better. Only repetitions that completed all three 10-second tests (45°, 75°, 90°) contribute. |
| Upper right | Fraction of fits that retained only sin θ | Higher is better. The vertical bars give 95% confidence intervals for this fraction. |
| Lower left | Mean relative error in the sine coefficient, on a log scale | Lower is better. Among fits retaining sine, 1 means the coefficient error equals 100% of the true coefficient’s magnitude. |
| Lower right | Fraction of repetitions that completed all three tests | Higher means more fits ran to the end. Where this fraction is zero, the upper-left panel has no error value to plot. |

#### Interpretation

Smoothing the observations helped recover the sine law, but a smaller trajectory error could still accompany an incorrect equation. Phase 3 therefore evaluated the physical energy of predictions from all 244 selected equations, keeping their coefficients fixed. Phase 4 examined the 98 test trajectories that stopped early.

### Phase 3. Do the equations learned in Phase 2 conserve physical energy?

> Among completed predictions from noisy fits, sine-only equations conserved physical energy more closely, with a median peak deviation of 0.119% of initial energy compared with 242% for equations containing other terms.

#### Research question

Phase 2 showed that even an equation with extra terms could predict a complete swing. Did those predictions respect the constant total energy of an undamped pendulum? A common physical energy test lets us compare equations even when their force laws imply different potentials.

#### Method

I evaluated the 244 fixed Phase 2 equations at 45°, 75°, and 90°. From each predicted angle θ and angular velocity ω, I computed the ideal pendulum’s energy per unit moment of inertia, **E = ω²/2 + 9.81(1 − cos θ)**. For each completed test, D_E is the largest absolute change in energy at the saved times divided by its initial energy.

I checked the conservation condition for the four-term equation in Lean 4. As a separate comparison, I took the clean 90° trajectories from Phase 1 (Training A) and calculated their energy twice, using the ideal potential and then each model’s own potential.

#### Results

**Phase 2 equations.** Of 732 test trajectories, 634 completed. Of those, 12 came from clean fits and 622 from noisy fits. Among the 622 noisy-fit trajectories, median D_E was **0.119%** for sine-only equations (93 trajectories) and **242%** for fits containing other terms (529 trajectories). The 98 early stops were counted separately. [Energy results](docs/phase3_results.md)

[![Energy deviation and test completion for the 244 equations fitted in Phase 2](figures/energy_drift/physical_energy_drift.png)](figures/energy_drift/physical_energy_drift.png)

Against increasing noise, the upper panels show median energy deviation across complete repetitions (left) and the fraction completing all three angles (right). Each complete repetition contributes its mean D_E across the three angles. Below, the left panel plots D_E against angle RMSE for individual trajectories. The right compares D_E under the original and tighter solver settings.

**Phase 1 comparison.** For M1, the same 90° trajectory showed a maximum deviation of **20.0%** under the ideal pendulum’s energy formula and only **4.16 × 10⁻¹¹** of its initial energy under its own formula.

[![At 90 degrees the linear model has small variation in its own energy and large variation in physical energy](figures/energy_drift/baseline_conservation.png)](figures/energy_drift/baseline_conservation.png)

Both panels plot absolute fractional energy change against time on a logarithmic vertical scale. The left uses ideal pendulum energy for all trajectories. The right uses each model’s own energy. Within the four-term library, the Lean proof established that the physical energy rate vanishes at every state exactly when the coefficients are (0, 0, −9.81, 0). [Lean proof](lean/Pendulum/Energy.lean)

#### Interpretation

The linear model conserves energy for its quadratic potential, even when the same swing violates the pendulum’s gravitational energy law. The proof also explains why a sine-only fit can have a small physical energy error if its coefficient is slightly off. Phase 5 uses the common physical energy test alongside angle error and completion to judge each method’s predictions.

### Phase 4. Diagnosing failed SINDy predictions

> To trace the failed predictions, I reran all 98 with tighter solver tolerances and reproduced every speed-limit stop, linking the failures to large speeds predicted by the fitted equations.

#### Research question

Phase 2 produced 98 early stops, which the Phase 3 energy summaries counted separately. Were these stops sensitive to solver precision, or did the fitted equations predict physically implausible speeds at new release angles? Explaining these cases matters because an error summary over completed predictions alone omits them.

#### Method

I kept the fitted coefficients and initial conditions fixed and replayed all 98 stopped tests under the original and tighter solver tolerances. For each replay, I recorded the stopping time, the limit reached, and the predicted acceleration from rest. I grouped the stops by release angle and examined the model with the lowest validation error among those that stopped.

#### Results

Both solver settings reproduced the **100 rad/s angular-speed stop in all 98 cases**. One stop occurred at 45°, 42 at 75°, and 55 at 90°. Energy conservation bounds the ideal speed at **4.43 rad/s** for a pendulum released from rest at any of these angles.

[![Fitted and reference release accelerations and guard stops by held-out release angle](figures/failure_diagnostics/failure_mechanisms.png)](figures/failure_diagnostics/failure_mechanisms.png)

**Left panel.** The horizontal axis gives release angle and the vertical axis gives acceleration just after release. The shaded band marks the two validation angles, 10° and 20°. The illustrated fit had a validation RMSE of only 0.0407 rad. At +90° it predicted +4.08 rad/s² (outward), while gravity gives −9.81 rad/s² (inward). **Right panel.** Bar height counts stops at each release angle, grouped by the two Phase 2 derivative methods. Of all 98 stopped trajectories, eight began outward and 90 began inward. [Replay data and cases](docs/phase4_failure_analysis.md)

#### Interpretation

Reproducing the same speed threshold with tighter tolerances points to the learned dynamics as the source of the excessive speeds. In the illustrated model, large coefficients on θ and sin θ partly cancelled at the small validation angles. At 90° the cancellation broke down and the predicted force reversed. This explains how a fit could pass small-angle validation yet fail at a larger release.

Of the 98 stops, 97 occurred beyond both training ranges, at 75° or 90°. This concentration motivated the Phase 5 test of wider angular coverage with four training trajectories in each design. It also made early stops an outcome to report alongside the angle and energy errors of completed predictions.

### Phase 5. Training-angle coverage and weak-form SINDy

> With four training trajectories per design, wider release angles reduced stops for all three methods, and weak-form fitting predicted angles more accurately than local polynomial smoothing on tests both completed.

#### Research question

Phase 4 found that 97 of 98 early stops occurred beyond both training ranges. Would including a larger training swing reduce those failures? In Phase 1, extending the range also added a trajectory, so the two effects were inseparable. I kept the training budget fixed here and also tested whether avoiding pointwise acceleration estimates could improve on the two derivative methods used in Phase 2.

#### Method

Both designs used four 10-second trajectories sampled every 0.02 seconds. The narrow design used 5°, 15°, 25°, and 30°. The wide design replaced **25° with 60°**, keeping the other three releases and the total number of observations fixed.

I compared direct differences, Savitzky–Golay differentiation, and weak-form SINDy on the same noisy readings and four candidate terms. The weak form integrates the equation over short time windows. Integration by parts transfers derivatives from the noisy angles to a known smooth function, so the fit can use angle measurements directly.

Each method and training design had one clean trial and 20 trials at each noise level (0.5°, 2°, 5°). I selected equations using separate 10° and 20° releases, then tested the 366 selected equations at 50°, 80°, and 95°. The primary tests were **80° and 95°**, outside both training ranges. The 50° release falls inside the wide range and is reported separately. [Experimental protocol](phase5/PROTOCOL.md)

#### Results

The table pools the three positive noise levels. Each method produced **60 noisy fits per design**. Each fit predicted two primary releases, giving **120 trajectories** to check for early stops. A sine-only fit retained sin θ as its sole term.

| Method | State-limit stops, narrow | State-limit stops, wide | Sine-only models, narrow | Sine-only models, wide |
| --- | ---: | ---: | ---: | ---: |
| Direct differences | 88/120 | 0/120 | 0/60 | 0/60 |
| Savitzky–Golay | 11/120 | 2/120 | 19/60 | 15/60 |
| Weak form | 8/120 | 2/120 | 31/60 | 25/60 |

[![State-limit stops and sine-only recovery by noise level and training design](phase5/results/main/figures/benchmark_outcomes.png)](phase5/results/main/figures/benchmark_outcomes.png)

**Reading the figure.** The left column shows narrow training and the right shows wide training. The horizontal axis is the standard deviation of angle noise in degrees. The upper panels show the fraction of trajectories that stopped early (lower is better). The lower panels show the fraction of fits that selected only sine (higher is better). Orange circles show direct differences, blue squares Savitzky–Golay, and green triangles weak-form SINDy.

On matched tests that both methods completed, weak-form SINDy reduced mean angle RMSE relative to Savitzky–Golay by **0.325 rad** with narrow training and **0.170 rad** with wide training. In the paired comparison plot, each dot gives the first group’s value minus the second’s. Horizontal bars give 95% bootstrap intervals. For angle RMSE, values below zero favor the first group. [Paired comparison plot](phase5/results/main/figures/paired_effects.png) · [Paired data](phase5/results/main/paired_contrasts.csv)

#### Interpretation

**Training coverage.** Replacing 25° with 60° reduced early stops for all three methods. For direct differences, stops fell from 88 to zero across 120 tests per design. The paired angle-error intervals for wide versus narrow training all included zero, so the experiment leaves the effect of wider coverage on angle accuracy unresolved.

**Equation recovery.** The weak form recovered the sine term alone more often than either Phase 2 method in both designs. Noise still mattered. At 0.5° noise it recovered sine alone in 18 of 20 fits per design, falling to 2 of 20 narrow fits and 1 of 20 wide fits at 5° noise.

**Physical validity.** The Phase 3 energy check revealed the limitation of the wide direct-difference result. All 120 noisy primary trajectories completed, yet their median maximum physical-energy deviation was **39.24 times the initial energy**. The 95° example at the start of this README shows how a trajectory can finish with a badly distorted period. [Full results and solver checks](phase5/RESULTS.md) · [95° example](phase5/results/main/figures/heldout_example.png)

## Conclusions and limitations

**Conclusions.** Some equations fitted to noisy angles predicted unseen pendulum releases accurately and kept physical energy close to its initial value. With four training trajectories, replacing the 25° release with a 60° release reduced early stops for all three methods. On tests that both methods completed, weak-form SINDy gave lower mean angle errors than Savitzky–Golay differentiation under both training designs. The energy check exposed a failure that completion alone missed. With wider training, direct differences completed all 120 noisy tests at 80° and 95°, yet the median peak energy deviation was 39.24 times the initial energy.

**Limitations.** The experiments used a simulated undamped pendulum, known release conditions, and independent Gaussian noise added to the angle measurements. The candidate library already contained the sine term, so recovery measured how reliably a method selected that term and estimated its coefficient. The training comparison tested one specific angle replacement. How well these findings transfer to other training angles, damped motion, or real sensor data remains open.

## Repository map

| Path | Purpose |
| --- | --- |
| `phase5/` | Coverage and noise comparison, weak-form implementation, figures, results and verification |
| `configs/baseline.json`, `configs/noise.json`, `configs/energy.json` | Physical reference, data splits, random seeds, fit grid and integration settings |
| `src/pendulum_research/` | Reference simulation, preprocessing, sparse fitting, model evaluation, and energy analysis |
| `scripts/run_baseline.py`, `scripts/run_noise_experiments.py` | Generate Phases 1 and 2, including coefficients, predictions and figures |
| `scripts/run_energy_analysis.py`, `scripts/run_failure_diagnostics.py` | Replay frozen equations for physical energy and guard analysis |
| `scripts/verify_*.py`, `tests/` | Check archived artifacts, mathematical and numerical results, and report builds |
| `lean/Pendulum/Energy.lean`, `lean/Pendulum/FrozenModels.lean` | General energy proofs and their specialization to the frozen coefficient table |
| `lean/Audit.lean`, `lean/lean-toolchain`, `lean/lake-manifest.json` | Theorem dependency audit and exact Lean/Mathlib pins |
| `results/` | Coefficients, traces, metrics, checksums and verification records; see the [data guide](docs/artifact_index.md) |
| `figures/` | Full-size experiment figures and the two overview images; `figures/overview/make_overview.py` regenerates the latter |
| `report/` | Both PDFs, editable Markdown and the reproducible build receipt |
| `docs/` | [Study plan](docs/research_plan.md), [experiment log](docs/experiment_log.md), [research decisions](docs/research_decisions.md), and phase protocols |

## Reproduce the results

Use Python 3.10 with the pinned dependencies. The verified Linux setup uses Bubblewrap and a user systemd session. The runner limits jobs to 50% of one CPU core and 1 GiB of memory. It uses the project for writable files and runs offline, with network access explicitly enabled for dependency setup. The pinned Lean installer is for Linux x86-64. The PDF build uses the Linux Lato and DejaVu fonts.

Run these commands from the repository root. Keep the archived output directories unchanged.

```bash
python3 -B scripts/run_isolated.py -- python3 -I -B -m venv .venv
python3 -B scripts/run_isolated.py --network -- .venv/bin/python -m pip install -r requirements-lock.txt
python3 -B scripts/run_isolated.py --network -- .venv/bin/python -m pip install --no-deps --no-build-isolation -e .
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/check_isolation.py
python3 -B scripts/run_isolated.py -- .venv/bin/python -m pytest -q
```

### Phase 5 benchmark

Use the Python environment set up above. Run the four stages in order from the repository root. The archived results are in `phase5/results/main/`. Use a new run name under `phase5/results/` to reproduce the experiment.

```bash
run=phase5/results/reproduction
python3 -B phase5/run_isolated.py -- .venv/bin/python -B phase5/experiment.py fit --run-dir "$run"
python3 -B phase5/run_isolated.py -- .venv/bin/python -B phase5/experiment.py evaluate --run-dir "$run"
python3 -B phase5/run_isolated.py -- .venv/bin/python -B phase5/report.py --run-dir "$run"
python3 -B phase5/run_isolated.py -- .venv/bin/python -B phase5/verify.py --run-dir "$run" --replay-trial 21
```

The fit stage freezes the candidate and selected-model records. The evaluation stage verifies that freeze before generating the new test releases. The verification stage checks the saved trajectories and tables and refits one noisy trial. [Phase 5 protocol](phase5/PROTOCOL.md) · [Portable Python setup and artifact index](phase5/README.md)

### Numerical experiments

The examples below write new results under the ignored `.tmp/reproduce/` directory. Use a new output directory on subsequent runs. Phases 3 and 4 intentionally analyze the frozen artifacts included with this repository.

```bash
# Phase 1: noiseless simulation and baselines
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/run_baseline.py \
  --output .tmp/reproduce/baseline --figures .tmp/reproduce/fig_baseline
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/verify_saved_run.py \
  --results .tmp/reproduce/baseline

# Phase 2: noisy observations, validation selection and test rollouts
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/run_noise_experiments.py \
  --output .tmp/reproduce/noise --figures .tmp/reproduce/fig_noise
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/verify_noise_results.py \
  --results .tmp/reproduce/noise

# Phase 3: physical energy drift and tighter integration
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/run_energy_analysis.py \
  --output .tmp/reproduce/energy --figures .tmp/reproduce/fig_energy
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/verify_energy_analysis.py \
  --results .tmp/reproduce/energy

# Phase 4: terminal events from the archived SINDy equations
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/run_failure_diagnostics.py \
  --output .tmp/reproduce/failures --figures .tmp/reproduce/fig_failures
```

### Lean 4 and Mathlib

The installer verifies the official Lean 4.24.0 release archive and fetches the Mathlib revisions pinned in the Lake manifest. The exact rational coefficients in Lean are checked against the frozen Phase 2 CSV.

```bash
python3 -B scripts/run_lean.py --network -- /usr/bin/python3 -B scripts/install_lean.py
python3 -B scripts/verify_lean.py --output .tmp/reproduce/lean_verification
```

The [saved proof audit](results/lean_verification/verification.json) lists the compiler versions, source hashes, package revisions and theorem dependencies. The formal guarantees apply to exact trajectories satisfying the stated hypotheses. Sampled drift is a numerical diagnostic.

### Overview figures

After installing the pinned Python dependencies above, regenerate Figures 1 and 2 from the archived Phase 5 results:

```bash
python3 -B scripts/run_isolated.py -- .venv/bin/python -B figures/overview/make_overview.py
```

### PDFs and archive verification

```bash
python3 -B scripts/run_isolated.py --network -- .venv/bin/python -m pip install \
  --only-binary=:all: --no-deps --target .tools/report-packages -r requirements-report-lock.txt
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/build_phase4_reports.py \
  --output .tmp/reproduce/pdf
python3 -B scripts/run_isolated.py -- .venv/bin/python scripts/verify_phase4.py
```

See the [Phase 4 checks](results/phase4_checks) for test, Lean, archive and PDF verification. The dependency installations, compiled Lean cache, virtual environments, and temporary files are excluded from version control.
