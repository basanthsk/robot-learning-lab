# Seven-Day Hardware-Free Sprint — 25–31 December 2026

**Deliverable:** a runnable, honest VLA Behavior & Reliability Lab proof of engineering value, not a five-step training success claim. SO-ARM101 hardware is unavailable during this sprint.

## Primary question

Under a fixed robot observation and checkpoint, how do changes in instructions, visual inputs and dataset contracts affect SmolVLA action predictions, and which effects survive sanity checks?

**Evidence caution:** Action difference is not the same as correct instruction grounding. Real task success cannot be established from offline action-vector analysis.

## Days and acceptance criteria

| Date | Focus | Tangible output | Acceptance |
|---|---|---|---|
| Fri Dec 25 | Recover baseline and audit resources | Inventory of real notebook, config, checkpoint, dataset, telemetry; dependency lock; experiment register | No fabricated data, version or performance numbers |
| Sat Dec 26 | Data-contract evaluator | Python schema validator for joint order, units, camera names/resolution, action shapes and normalization | Tests catch intentional key/order/unit/shape corruption |
| Sun Dec 27 | Evaluation dataset and protocol | Fixed same-scene paired prompts: paraphrase, target switch, irrelevant text, contradictory instruction, null instruction | Pairs have meaningful, externally specified task semantics; ambiguous pairs flagged |
| Mon Dec 28 | Offline policy probes | Executable inference pipeline with seeded repeated runs and raw action chunks | Checkpoint and preprocessing are logged; no GPU run claimed if unavailable |
| Tue Dec 29 | Original analysis | Normalized action distance, per-joint changes, cross-repeat variation, action smoothness; baselines and bootstrap intervals | Raw/aggregate results and limitations committed; no grounding claims from drift alone |
| Wed Dec 30 | Backend prototype | FastAPI endpoints for experiments, comparisons and artifact summaries | Engine remains usable without API; endpoint tests pass |
| Thu Dec 31 | Report and optional UI | Findings report, reproducible commands, small React report viewer if time permits | Clear findings/negative results, limitations, issues and next hardware steps |

## Baselines and experimental controls

1. Repeat the exact same prompt/observation/seed to estimate inference noise.
2. Paraphrase a valid instruction without changing its intended goal.
3. Change only the intended target in a scene where *both target options are visible*.
4. Include an irrelevant-language control.
5. Repeat across multiple frames/episodes, not a single attractive anecdote.
6. Compare pretrained and step-5 checkpoints **only if their model/data contracts are compatible**. A five-step checkpoint is not a trained-policy baseline.

Preserve paired observations and identical preprocessing across conditions. Use episode-level aggregation rather than treating correlated frames as independent observations.

## Proposed metrics

- **Schema contract failures:** count and type of detected incompatibilities.
- **Repeatability:** distribution of action differences under identical conditions and repeated seeds.
- **Sensitivity:** normalized action-chunk distance and per-joint differences, reported with scales and units.
- **Selectivity:** target-changing interventions versus equivalent paraphrases, relative to repeatability noise.
- **Temporal stability:** velocity/jerk proxies only if sampling rate and action semantics are verified.
- **Runtime:** warmed-up p50/p95 inference latency and peak GPU VRAM, with clear inclusion/exclusion of preprocessing.

Never convert these metrics into task success, correctness, or safe control without a validated outcome oracle.

## Compute plan

Days 1–3 and 6–7 can be CPU-first: schema validation, protocol, aggregation, tests and UI. GPU is only required for model inference/training, ideally one short controlled inference session plus an optional second checkpoint comparison. If GPU is unavailable, complete the engine and test it using saved real action outputs; synthetic fixtures are allowed **only in unit tests labeled synthetic**.

Do not spend GPU on a 200–500-step continuation until data-contract checks and evaluation protocol are fixed. Short training alone is a weak portfolio signal.

## Application scope

**Backend (this week):** FastAPI + local file/SQLite metadata for experiments, runs, metrics, artifacts. Avoid cloud provisioning, authentication and workflow orchestration for a one-user proof of concept.

**Frontend (optional at end of week):** read-only React viewer for run list, intervention comparisons, plots and original artifacts. Do not create an empty dashboard before data exists.

## Definition of done

- [ ] Real experiment input sources located and documented
- [ ] Deterministic data-contract evaluator + negative unit tests
- [ ] Preregistered intervention matrix and controlled inference script
- [ ] At least one evidence-backed report, including null or negative results
- [ ] Repeatability baseline and uncertainty reported when enough runs exist
- [ ] Commands and environment for rerunning completed analysis
- [ ] Backend available for reports and comparison
- [ ] README summarizes what was learned, not merely what was installed

## Portfolio narrative after completion

The defensible claim is: **designed and implemented a reproducible intervention-based VLA evaluation workflow, with input-contract validation, controlled policy sensitivity experiments, action-level diagnostics and evidence-backed reports.** Only append quantitative findings when the runs actually demonstrate them.

## Future hardware milestone

After the hardware is accessible again: camera/arm calibration, joint-order verification, guarded supervised rollouts and independent task-level success evaluation. The offline results guide which physical tests to prioritize; they do not replace those tests.
