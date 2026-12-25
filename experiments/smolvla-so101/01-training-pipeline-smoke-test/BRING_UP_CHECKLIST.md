# SO-ARM101 Physical Bring-Up Checklist

**Not yet executed.** Use hardware documentation and human supervision. Do not authorize autonomous movement before all relevant safeguards pass.

## Safety

- [ ] Verify mechanical assembly, power, cable routing and clear workspace.
- [ ] Confirm reachable stop/power cutoff and operator presence.
- [ ] Enforce conservative joint limits, velocity bounds and workspace constraints independently from the model.
- [ ] Stop on stale observations, communications faults or controller-watchdog timeouts.

## Calibration and schema

- [ ] Record serial ports, motor IDs, firmware and zero-offset calibration.
- [ ] Check joint order against `schema_audit_report.json`.
- [ ] Verify joint units, signs, gripper semantics, action ranges and normalization.
- [ ] Run an observation/action contract check with motors disabled.
- [ ] Validate single-joint direction at low speed with immediate manual stop.

## Cameras

- [ ] Verify front/wrist devices, mounting, orientation and resolution.
- [ ] Record FPS, preprocessing, observation keys and timestamps.
- [ ] Detect missing or stale frames.

## Policy and checkpoint

- [ ] Record checkpoint hash, training configuration and LeRobot version.
- [ ] Confirm model load, action shape, range and continuity offline.
- [ ] Measure latency, action-chunk size and control-loop rate.
- [ ] Keep robot-side clipping and watchdog independent of VLA outputs.

## Five guarded episodes

Record each task, setup, prompt, observable success criterion, video/telemetry, interventions, outcomes and stop reason.

| Episode | Outcome | Intervention | Evidence |
|---|---|---|---|
| 1 | Pending | Pending | Pending |
| 2 | Pending | Pending | Pending |
| 3 | Pending | Pending | Pending |
| 4 | Pending | Pending | Pending |
| 5 | Pending | Pending | Pending |

**Success rate not yet measured.** Report successes / attempts, including aborted trials with documented exclusion rules.

## Post-run

- [ ] Inspect failures and safety stops.
- [ ] Verify actual control schema parity.
- [ ] Report success rate and latency.
- [ ] Decide whether additional demonstrations, training or interface corrections are justified.
