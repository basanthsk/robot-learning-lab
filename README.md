# Robot Learning Lab

**Independent robotics engineering and evaluation experiments.**

This is an evolving engineering notebook—not a claim of a new robotics model, VLA publication, or demonstrated robot task performance.

## Current experiments

| Experiment | Scope | Status |
|---|---|---|
| [SmolVLA / SO-ARM101 training pipeline smoke test](experiments/smolvla-so101/01-training-pipeline-smoke-test/) | Schema audit, decoding, five training steps, checkpoint serialization, prompt sensitivity, NVIDIA L4 profiling | Initial run reported; original artifacts pending |

## Purpose

- Reproducible dataset and model interfaces, configurations, and version manifests.
- Meaningful VLA evaluation including failure modes and negative results.
- Preparation for safe SO-ARM101 hardware experiments.
- Future exploration of robot learning, physical adaptation and world models.

## Evidence boundary

A five-step run reportedly produced `000005/pretrained_model` using `train_expert_only` on an NVIDIA L4. Reported software versions are `lerobot 0.7.1` and `torch 2.14.1+cu130`, **pending confirmation** with the original environment manifest.

**Five steps do not establish convergence or task success.** The original `env_manifest.txt`, `schema_audit_report.json`, latency summary and `prompt_sensitivity.json` are not archived yet. No physical SO-ARM101 rollout is claimed.

## Next milestone

Archive original telemetry and the reproduction commands, then perform a longer controlled experiment or a supervised guarded hardware rollout after calibration and joint-order checks.

## References

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot)
- [SmolVLA](https://huggingface.co/lerobot/smolvla_base)

Every result should be linked to its configuration, data, checkpoint and evaluation.