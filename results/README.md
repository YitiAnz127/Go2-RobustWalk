# Simulation results

[简体中文](README.zh-CN.md)

## Held-out evaluation

The released policy passed **1,198 of 1,200** short simulation trials across 24 scenario types. The two failures were joint-position limit excursions during diagonal walking and lateral disturbance recovery. No falls or non-foot collisions were recorded in this held-out set. Mean planar velocity error was **0.0197 m/s**.

This full set was evaluated before the controller-side joint protection update. A separate paired test below measures the effect of that update with the weights held fixed.

## Comparison with published Go2 policies

Policies were tested on the same MuJoCo scenarios and velocity commands. Each retained its own observation layout and controller parameters. The numbers below are from this comparison. They describe the specified simulation tasks. LoComposition received geometric terrain heights from the simulator, without sensor-estimation error.

### Broad walking

| Policy | Trials passed | Mean planar velocity error (m/s) | Mean settled drift (mm) |
| --- | ---: | ---: | ---: |
| Go2-RobustWalk | 479/480 | 0.0198 | 2.30 |
| RoboGauge 137k | 414/480 | 0.0844 | 3.47 |
| RoboGauge RobotLab v4.2 | 459/480 | 0.0560 | 4.88 |
| LoComposition | 369/480 | 0.0997 | 7.89 |

### Basic movement only

This subset uses straight and backward walking, slow and brisk walking, side stepping, diagonal and curved walking, turning, mixed commands, and start-stop transitions. It excludes standing alone and terrain or disturbance scenarios.

| Policy | Trials passed | Mean planar velocity error (m/s) | Mean settled drift (mm) |
| --- | ---: | ---: | ---: |
| Go2-RobustWalk | 219/220 | 0.0189 | 2.27 |
| RoboGauge 137k | 182/220 | 0.0813 | 3.62 |
| RoboGauge RobotLab v4.2 | 218/220 | 0.0604 | 5.98 |
| LoComposition | 116/220 | 0.1146 | 6.55 |

On the **217** basic-movement trials both Go2-RobustWalk and RoboGauge v4.2 passed, their mean planar velocity errors were **0.0189 m/s** and **0.0603 m/s** respectively, a **69%** reduction for Go2-RobustWalk under this protocol.

### Terrain stress tests

These separately designed tests use uphill starts and short continuous stair sequences.

| Policy | 20° uphill start | 30° uphill start | 10 cm stair risers | 15.5 cm stair risers |
| --- | ---: | ---: | ---: | ---: |
| Go2-RobustWalk | 12/12 | 0/12 | 0/12 | 0/12 |
| RoboGauge 137k | 11/12 | 0/12 | 0/12 | 0/12 |
| RoboGauge RobotLab v4.2 | 8/12 | 0/12 | 0/12 | 0/12 |
| LoComposition | 0/12 | 0/12 | 3/12 | 0/12 |

## Joint protection comparison

Each policy was tested with protection disabled and enabled on the same 50 targeted cases. The comparison checks measured joint angle and speed, and leaves the original pass thresholds in place. Model weights remain fixed.

| Policy | Passed, disabled | Passed, enabled | Joint-limit failures |
| --- | ---: | ---: | ---: |
| Go2-RobustWalk | 47/50 | 50/50 | 3 → 0 |
| RoboGauge 137k | 37/50 | 45/50 | 9 → 0 |
| RoboGauge RobotLab v4.2 | 50/50 | 49/50 | 0 → 0 |
| LoComposition | 34/50 | 35/50 | 1 → 0 |

The joint protection layer is part of the controller. The weights file alone does not provide it. On the 10 cm stair check, the joint-protected LoComposition variant passed **9/12**, up from **3/12**. Go2-RobustWalk remained at **0/12**. In a separate LoComposition terrain-input check, **12/12** runs crossed the last stair with a geometric height map, compared with **0/12** with fixed heights. This is an input ablation in simulation.

## Trial records

| File | Contents |
| --- | --- |
| [holdout.csv](holdout.csv) | Individual held-out trials for Go2-RobustWalk |
| [benchmark.csv](benchmark.csv) | Paired public-policy comparison, including the basic-movement subset and stress tests |
| [joint_protection.csv](joint_protection.csv) | Paired joint protection tests for the four policies |
| [terrain_checks.csv](terrain_checks.csv) | Additional matched slope, stair, and terrain-input checks |

Case IDs match across policies or variants within each comparison. Each velocity error is the mean tracking error in the scored portion of the trial. Settled drift is horizontal displacement over the final second. A negative joint-position margin indicates a position limit excursion. A joint-speed limit ratio above one indicates a speed limit excursion. More than one failure reason can apply to a trial.

Published policy references: [RoboGauge](https://roboticsproceedings.org/rss22/p156.html), [RoboGauge checkpoints](https://huggingface.co/wty-yy/go2_rl_gym_data), and [LoComposition](https://arxiv.org/html/2606.15896v1).
