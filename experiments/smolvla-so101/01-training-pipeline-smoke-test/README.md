# SmolVLA × SO-ARM101 — Training Readiness and Physical Bring-Up

> **Status: hardware-free checkpoint readiness baseline; physical robot validation pending.**

This documents practical VLA engineering, **not evidence of convergence, task success, or a research publication**.

## Objective

Establish a reproducible baseline from dataset schema and video decoding through a brief training smoke test, checkpoint serialization, prompt-sensitivity probes and future robot bring-up.

## Reported initial run

- Checkpoint: `000005/pretrained_model` from **five training steps** (weights not included).
- Training: `train_expert_only` (exact trainable parameter count must be confirmed in run logs).
- Compute: NVIDIA L4 (measured VRAM and latency values not attached).
- Software versions reportedly `lerobot 0.7.1` and `torch 2.14.1+cu130`; verify against the original manifest.
- Reported six-dimensional state/action and front/wrist image shape `[3, 480, 640]`; verify exact key names, ordering and units.
- No physical SO-ARM101 rollout results available here.

## Evidence status

| Check | Reported result | Evidence required |
|---|---|---|
| Dataset schema | Audited | `artifacts/schema_audit_report.json` |
| Video decoding | `torchcodec` worked | Run log and environment |
| Parameter selection | `train_expert_only` | Trainable and total parameter counts |
| Checkpoint writing | Step-5 output created | File listing, hash and model configuration |
| Prompt sensitivity | Probed | `artifacts/prompt_sensitivity.json` |
| Latency and memory | Profiled on L4 | Original latency summary |
| Convergence | **Not established** | Controlled training and held-out evaluation |
| Physical task success | **Not established** | Guarded rollout logs |

## Reproducibility

Archive original `env_manifest.txt`, `schema_audit_report.json`, latency summary and `prompt_sensitivity.json` in [artifacts](artifacts/). Add the run configuration, dataset source, command, LeRobot revision, random seeds and checkpoint hash when available.

Reproduction commands cannot yet be provided because the original training script and configuration are not attached. Do not substitute synthetic results.

See [FINDINGS.md](FINDINGS.md) for limitations and [BRING_UP_CHECKLIST.md](BRING_UP_CHECKLIST.md) for hardware safeguards.

## Next step

Optionally continue for 100–200 steps in a fresh output directory, comparing identical prompt probes under fixed preprocessing and seeds. Even this short extension is not proof of convergence. For hardware tests, use independent motor limits, a reachable emergency stop and a human supervisor.
