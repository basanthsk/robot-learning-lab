# Robot Learning Lab — Research Roadmap (Living Plan)

**Updated:** 2026-12-25  
**Status:** Provisional; revise when experiments provide new evidence.

## North-star goal

Understand and improve how robot-learning systems execute tasks, respond to changes in their physical environment, and retain useful experience. Use measured baselines and controlled experiments before choosing a new algorithm, world model, or agent harness.

This is not a claim that a new VLA model, autonomous-learning system, or publishable breakthrough has already been produced.

## Research principles

1. **Problem before solution.** Identify the actual performance bottleneck; do not assume it requires an agent harness, world model, or explicit physical dynamics.
2. **Evidence before claims.** Keep measured results separate from expectations; publish negative findings.
3. **Independent evaluation.** The training/policy code must not certify its own success without an independent measurement procedure.
4. **Fair controls.** Compare interventions with fixed observations, reproducible seeds, sensible baselines and the same compute budget when relevant.
5. **Safety by design.** Physical execution requires independent motion limits, operator supervision and a verified observation/action schema.
6. **The roadmap is adjustable.** Revise hypotheses and sequencing as new evidence arrives.

## Current sequence

| Phase | Purpose | Exit criterion |
|---|---|---|
| 1. Reproducible baseline | Archive actual SmolVLA/LeRobot training code, dataset contracts, environment and checkpoint provenance | A second engineer can reproduce the reported smoke test |
| 2. Offline evaluation | Build original intervention protocols and data-quality/action-sensitivity analysis | Repeatable reports with baselines, uncertainty and documented limitations |
| 3. Physical validation | Safely deploy on SO-ARM101 and measure closed-loop success, failure and latency | Guarded trial logs with independent success criteria |
| 4. Failure investigation | Decompose limits from perception, data, policy and control | Reproducible, discriminating experiments |
| 5. Improvement research | Test a selected intervention (adaptation, skills, world model, or agent) | Improvement versus strong baselines with measured costs and generalization |

## Immediate focus: Dec 25–31, 2026

See [seven-day hardware-free sprint](weekly-plan-2026-12-25.md). Develop a reusable evaluation engine for dataset compatibility, prompt interventions and action-output diagnostics. No hardware and no claims about physical task success.

## Application direction

- **Python experiment engine** with command-line entry point and reproducible output schema.
- **FastAPI service** for experiment registration, runs, artifact metadata and comparisons. Thin adapter, not a second evaluation implementation.
- **React interface** for selecting evidence-backed reports, reviewing paired comparisons and tracking experiments.
- **Robot adapters later** (simulation and physical SO-ARM101). They must not be simulated by fake production endpoints.

Do not build a full agent system or elaborate UI before the offline evaluation engine produces interpretable results.

## Decision gates

- If prompts change action vectors but not the task-relevant behavior, report sensitivity without claiming grounding.
- If the same-scene data cannot distinguish intended targets, acquire a dataset/benchmark that can before making grounding claims.
- If the offline checkpoint is incompatible with observation/action contracts, fix the data interface rather than optimize prompts.
- If a baseline is more effective than an added learned component, retain the simpler baseline.
- Update the plan and README only when a measured milestone is reached.

## Evidence policy

Every experiment should include data provenance, license, checkpoint revision, complete runtime config, seed list, intervention definitions, raw metrics, aggregation script and limitations. Distinguish open-loop prediction diagnostics from closed-loop task success.
