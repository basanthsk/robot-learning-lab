# Findings — Initial SmolVLA Readiness Check

**Evidence status:** The following is based on the reported first run. Original telemetry and logs have not been independently inspected.

## Five-step smoke test

Reported checkpoint: `000005/pretrained_model`. The run reportedly exercised dataset loading, `torchcodec` decoding, `train_expert_only` parameter selection and safetensors serialization.

This supports **training-pipeline readiness only**. It does **not** prove convergence, fine-tuning effectiveness, generalization, robot task performance or physical deployment readiness.

## Prompt sensitivity

Reported output: `artifacts/prompt_sensitivity.json` (**not attached**).

Evaluate paraphrases separately from adversarial/conflicting instructions. Record exact prompts, fixed observation, action representation, drift metric, seeds and repeated trials. Action drift alone cannot establish semantic grounding.

| Probe | Result | Status |
|---|---|---|
| Paraphrase drift | Original JSON required | Unverified |
| Conflicting instructions | Original JSON required | Unverified |
| Repeatability | Not yet documented | Pending |

## L4 latency and VRAM

Actual measurements are not included. Record warmup, batch size, precision, input image shape, number of trials, p50/p95 latency, peak allocated and reserved VRAM, and whether preprocessing and action decoding are included. L4 results are not edge-host performance measurements.

## Further evaluation

A 100–200 step continuation can provide training trends but is not automatically evidence of convergence. Use a new output directory, save original checkpoint, and compare fixed prompts, inputs and seeds.

## Missing evidence

- [ ] `env_manifest.txt`
- [ ] `schema_audit_report.json`
- [ ] Original latency summary
- [ ] `prompt_sensitivity.json`
- [ ] Commands, training logs, configuration and source revision
- [ ] Checkpoint metadata and hash
- [ ] Guarded physical-rollout results
