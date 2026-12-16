# ALP-001 · From a digital target to a measured physical effect

**Version:** 0.1 · **Status:** Proposed protocol; no simulation, bench or replication results are claimed.  
**First benchmark:** Reach and hold the light level of an enclosed, low-power visible LED.  
**Research question:** Can an AI-assisted strategy improve repeatable physical control under a fixed action budget, compared with a competent deterministic controller?

A successful command is not evidence of a physical effect. The experiment counts a success only when measurements from a separate sensor show that the required state was reached and held. A tie or a classical-controller win is a useful result. This protocol tests feedback and repeatability on a bench; it does not claim control at the atomic scale.

## 1. What we borrow from prior work

| Source | What it contributes here | What it does not establish |
|---|---|---|
| [Kusne et al., CAMEO, Nature Communications (2020)](https://doi.org/10.1038/s41467-020-19597-w) | Observe the physical response and use it to choose the next experiment. Start with a small declared search space. | Its materials-discovery results do not validate this benchmark. |
| [Sui et al., SafeOpt, ICML (2015)](https://proceedings.mlr.press/v37/sui15.html) | Turn safety and uncertainty into explicit design constraints. | Its theoretical guarantees require assumptions; our runtime must enforce physical limits independently. SafeOpt is not needed for the first pilot. |
| [NIST/SEMATECH: measurement process characterization](https://www.nist.gov/publications/nistsematech-engineering-statistics-handbook-chapter-2-measurement-process) and [randomized block designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm) | Check the sensor and randomize method order within matched conditions. Publish measurement limits and uncertainty. | NIST does not prescribe the proposed timings, tolerance or trial counts below. |
| [Bluesky Event Model](https://blueskyproject.io/event-model/v1.21.0/user/explanations/data-model.html) | Separate run metadata, observations and the final outcome. | This protocol need not depend on the Bluesky stack. |
| [InSpatio-R2S2R](https://github.com/inspatio/InSpatio-R2S2R) and [National Academies, Reproducibility and Replicability in Science (2019)](https://www.ncbi.nlm.nih.gov/books/NBK547531/) | Separate simulation, replay on the same evidence, and independent collection of new bench data. | Matching a saved trace is not a new physical replication. |

## 2. Bench, measurement and operating envelope

- **Actuator:** One enclosed low-power visible LED, current-limited by hardware and operated within its rated range. Use a fixed overall enclosure and a physical stop/disable control. No laser, high-power optics, chemicals, biological material or human exposure experiments in ALP-001.
- **Measurement:** A separate light sensor measures emitted light independently of the actuator command. Fix and document sensor/LED geometry. Sensor counts are acceptable; claim lux only with appropriate calibration for the setup. Record the range, measurement settings, noise, dark level and any drift. If using a device such as [TI OPT3001](https://www.ti.com/lit/ds/symlink/opt3001.pdf), set timing from verified conversion/readiness behavior, not from how often software polls.
- **Two roles, one sensor stream:** The controller may see only fresh sensor samples that have already arrived. A separate scoring process reads sealed raw records after the run. It must never use the requested brightness or duty cycle as the measured value.
- **Normalize once per setup:** From a separate preflight, fix a dark reference and a stable illuminated reference at a declared approved command. Score `z = (reading − dark) / (lit_reference − dark)`; retain actual counts and references, flag clipping/saturation and do not renormalize by trial or disturbance. Check the references again after the session. Preflight must establish that candidate targets are reachable under all normal scored conditions and that uncertainty is meaningfully inside the target band. If not, stop and revise the protocol version before collecting scored data.
- **Isolate the model:** The model cannot write GPIO, access the shell, change limits, hide records or write results. Its proposed action is validated against a finite allowlist and a time budget. The local deterministic runtime owns output bounds, freshness checks, physical stop and inactive state. A policy timeout selects the predeclared fallback profile; a stale/invalid sensor or runtime fault de-energizes the LED and ends the run. Log these separately. Keep bench mode disabled until a second person reviews the fixture and witnesses verified stop behavior.

## 3. Three methods, same permitted hardware

| Arm | Method | Purpose |
|---|---|---|
| A | Open-loop: a fixed target-to-drive table estimated during preflight; no measurements fed back into the command. | Shows what a precomputed setting can do. |
| B | One well-tuned, deterministic PI controller with clamping and anti-windup; gains fixed before scored trials. | Main comparison. Tune and document it using separate development conditions, not scored runs. |
| C | Same local PI runtime. The AI selects from a small, locked set of pre-reviewed PI profiles including B, using only current and previous measurements within that trial. No new profiles or model updates during evaluation. | Tests whether bounded, context-dependent selection adds value. |

Use the same drive limits, sensor processing, reset protocol and deadline for all three arms. Freeze the selection interval, profile table, prompt/schema, model ID, fallback and any model randomness settings before evaluation. Count model timeouts and record whether B's profile was used as fallback. Treat use of the fallback as an outcome of C, not a reason to recategorize the run. Model status never changes the physical safety limits. Optionally add a deterministic profile selector (D) later to test whether any benefit needs an AI model rather than ordinary gain scheduling.

## 4. Scoring and run matrix

**Draft settings for approval before data collection.** Targets: 0.40 and 0.60 of the fixed reference span; band: ±0.03 of that span. Proposed sample interval: 0.5 s only if new conversions are verified within that interval. The first fresh in-band sample at or before 10 s starts a single 20 s hold window; there is no second attempt within that run. Require every scheduled observation through the end of that window to be fresh, valid and in band (endpoints inclusive). In disturbance trials, apply one predeclared reversible disturbance 10 s after entry, within one sample interval of the scheduled event, and log its actual time (for example an adjustment to a repeatable optical attenuator). A missed disturbance is a protocol deviation and non-success, not a quiet reclassification as a steady trial. Verify in preflight that the target remains reachable in both conditions; allow no grace period or clock reset during the hold. Lock the acceptable sample timing window, fixture reset tolerances, and disturbance magnitude before scored runs start.

**Pilot:** 2 targets × 2 conditions (steady, disturbed) × 5 matched blocks = 20 runs per arm, 60 total at one bench. Balance the starting levels across blocks and match the start and disturbance schedule within each block. Use a saved seed to assign a balanced-as-practical random order within blocks; reset to predeclared initial conditions between trials. Keep calibration/tuning, normal scored trials and fault-injection trials separate. This is a feasibility pilot, not a powered superiority study.

**Primary endpoint:** success fraction out of all started scored runs, including runtime safety stops and missing data as non-successes. Only failures discovered before a run starts under declared eligibility rules may be excluded; log them. Report reasons and counts per arm and by condition. Provide each arm’s numerator/denominator and [Wilson intervals](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm) as descriptive summaries; run-level independence may be imperfect, so treat intervals cautiously. For the main C vs B comparison, publish counts of matched blocks where only C succeeds or only B succeeds, and the paired success-rate difference. Secondary: time to first valid entry (summarize non-entry counts separately), fraction of hold in band, mean absolute error over the fixed observation window, overshoot, number of stops, and AI overhead. Report unavailable metrics explicitly. Do not claim superiority from this pilot alone or collapse all metrics into one score.

## 5. Fault checks and release evidence

Before bench data, require a seeded offline dry run and a scoring check against hand-derived expected outcomes. At minimum: normal pass, out-of-band sample just inside the hold, and missing sample within the hold. Exercise the runtime separately with an out-of-envelope command, duplicate/stale sensor readings, sensor disconnect, policy timeout and a supervised physical stop. Fault runs test the stop rules; they are not part of the 60 normal trials. Never inject faults on clinical, production or shared operational equipment.

| Gate | Publishable evidence |
|---|---|
| G0 · Offline | Versioned simulator/runner, fixed test inputs and outputs, replayable scoring and a separate fault table. |
| G1 · One bench | Calibration/readiness evidence, supervised run records, the complete randomized matrix and locked evaluator. Verify a change against A/B, but publish negative and inconclusive results equally. |
| G2 · Independent replication | A second team uses the frozen protocol on its own bench, calibrates locally and collects fresh raw data. Report per-bench outcomes, equipment differences, departures and contradictions; do not pool away disagreement. |

## 6. What a contribution looks like

Proposed first contribution: implement a no-hardware replay fixture and three hand-scored traces for G0; no AI API key is required for this task. Then add the bench adapter and have an independent group repeat the protocol. For every submitted run, include the protocol and controller versions, run and block IDs, randomized order, fixture/sensor/calibration IDs, locked target and budget, monotonic command and sample timestamps, sample IDs, requested/applied actions, faults and final score. A plain run-manifest JSON and time-series CSV are enough for v0.1.

**Success for the project is evidence someone else can challenge and reproduce, not an AI win on the first benchmark.** [Contribution guide](../CONTRIBUTING.md) · [Draft governance](../GOVERNANCE.md)
