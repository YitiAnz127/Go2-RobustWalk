# Go2 EDU hardware test checklist

[简体中文](TESTING.zh-CN.md) · [Installation guide](README.md)

Use one Go2 EDU on dry, level ground without a payload. Assign a separate operator to stop or take over. Number each log and video by test and trial.

## Before walking

| Stage | Pass condition |
| --- | --- |
| Installation | Record the robot model and firmware, Linux version and architecture, SDK2 self-test output, and weight SHA-256. |
| Read-only check | Verify all 12 joint feedback channels, signs, units, and IMU orientation in both vendor and intended low-level modes. Compare the raw capture with vendor diagnostics. Stay read-only if any joint feedback remains in doubt. |
| Independent stop | With suitable support, verify stop or takeover in the intended low-level mode, firmware behavior on host link loss, and the vendor recovery procedure. The logged damping write count reports DDS writes. |
| Software preflight | Run `preflight` for the intended plan to verify the policy, motion service, starting pose and telemetry baseline without publishing motor commands. |
| Supported test | Run the first A01 while the robot is supported under the on-site procedure. Check joint directions, motion range, and what happens when control ends. Stop and retain the log after any unexpected movement. |
| Weight-bearing stand | Pass A01 three times without body contact with the ground, rapid slip, sustained oscillation, abnormal joint motion, or operator intervention. |
| Flat-ground walking | Run A02–A05 in order, three times each, after passing A01 and observing all 12 `motor.lost` values at zero. The explicit nonzero baseline is limited to supported A01. Record an interruption or failure and review the previous stage before resuming. |

The nominal joint angles for FR, FL, RR, and RL are `[-0.06, 0.80, -1.52]`, `[0.06, 0.80, -1.52]`, `[-0.06, 0.83, -1.52]`, and `[0.06, 0.83, -1.52]` rad. The software checks that the initial angles are within 0.24 rad of the reference, each joint speed is at most 0.8 rad/s, and body tilt is at most 12°. Use suitable support to obtain this starting pose and keep hands clear of powered joints.

## Stop and restore vendor control

1. Before entering low-level mode, run `python -m go2edu mode --interface "$NIC"` with the deployment Python and record the vendor mode `name`. Mode names vary with firmware.
2. With the body supported and people clear of moving joints, verify the supplier-approved independent stop and firmware behavior on host failure or link loss. The Go2 EDU manual states that handheld remote commands are disabled during low-level development. `L2+B` is the vendor controller's soft stop. Stay in read-only operation until a stop independent of the deployment host has been verified in low-level mode. [Unitree Go2 EDU manual](https://static1.squarespace.com/static/5e76e0c52a318c0c1a850442/t/6670b6185e6f531946071db4/1718662712134/GO2%2BEdu%2BUser%2BManual.pdf#page=41) · [Unitree handheld remote manual](https://marketing.unitree.com/article/en/Go2/Handheld_Remote_Control.html)
3. While the host and link are responsive, press Ctrl+C or send SIGTERM and wait for `live` to exit. It stops publishing policy commands and attempts brief damping. DDS write counts cannot confirm that the actuators stopped. Keep support and the independent stop available.
4. With all custom `rt/lowcmd` publishers stopped and the body supported, restore the same vendor mode. If you used the vendor SDK's `ReleaseMode()`, use the official example's `SelectMode(name)` with the name from step 1. Check for a return code of 0 and use `mode` again to confirm the name. If the switch was made through the vendor app, undo it using the procedure for that firmware and verify the result. Keep the robot supported until vendor control is confirmed. [Official Unitree MotionSwitcher example](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/example/motionSwitcher/motion_switcher_example.py)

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
