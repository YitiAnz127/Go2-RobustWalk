# Go2 EDU hardware test checklist

[简体中文](TESTING.zh-CN.md) · [Installation guide](README.md)

Use one Go2 EDU on dry, level ground without a payload. Assign a separate operator to stop or take over. Number each log and video by test and trial.

## Before walking

| Stage | Pass condition |
| --- | --- |
| Installation | Record the robot model and firmware, Linux version and architecture, SDK2 self-test output, and weight SHA-256. |
| Read-only check | The state tick advances in both vendor and intended low-level modes. Verify all 12 joint channels, signs, units, and IMU orientation. |
| Independent stop | With suitable support, verify stop or takeover in the intended low-level mode, firmware behavior on host link loss, and the vendor recovery procedure. The logged damping write count reports DDS writes. |
| Supported test | Run the first A01 while the robot is supported under the on-site procedure. Check joint directions, motion range, and what happens when control ends. Stop and retain the log after any unexpected movement. |
| Weight-bearing stand | Pass A01 three times without body contact with the ground, rapid slip, sustained oscillation, abnormal joint motion, or operator intervention. |
| Flat-ground walking | Run A02–A05 in order, three times each. Record an interruption or failure and review the previous stage before resuming. |

The nominal joint angles for FR, FL, RR, and RL are `[-0.06, 0.80, -1.52]`, `[0.06, 0.80, -1.52]`, `[-0.06, 0.83, -1.52]`, and `[0.06, 0.83, -1.52]` rad. The software checks that the initial angles are within 0.24 rad of the reference, each joint speed is at most 0.8 rad/s, and body tilt is at most 12°. Use suitable support to obtain this starting pose and keep hands clear of powered joints.

## Flat-ground plans

| Plan | Command | What to record |
| --- | --- | --- |
| A01 `a01-stand.json` | Stand for 8 seconds | Body height, tilt, drift, leg asymmetry, and joint oscillation |
| A02 `a02-forward.json` | Forward at 0.15 m/s for 4 s, stop for 2 s, then 0.30 m/s for 4 s | Measured speed, lateral drift, stopping distance, and slip |
| A03 `a03-lateral.json` | Lateral at +0.10 and −0.10 m/s for 3 s each, with a 2 s stop | Direction, yaw drift, foot slip, and rear-left knee motion |
| A04 `a04-turn.json` | Yaw at +0.25 and −0.25 rad/s for 3 s each, with a 2 s stop | Measured yaw rate, heading change, turn radius, and foot interference |
| A05 `a05-backward.json` | Backward at −0.15 m/s for 4 s, then stop for 2 s | Direction, speed, stopping drift, and rear clearance |

Each plan has a brief posture transition and zero-speed periods before and after the listed motion. The controller log records requested velocity. Measure actual velocity and drift using independent positioning, motion capture, or synchronized video with a visible scale. For a vendor baseline, use the same robot, surface, payload, and measured speed range.

For each run, record the test and trial number, firmware and package version, ground and payload, completed or aborted status, first observed issue and its time, whether takeover was needed, speed or stopping measurements, and the JSONL and video filenames. If the run aborts, retain `end.reason` from the telemetry log and record what the operator observed during takeover.
