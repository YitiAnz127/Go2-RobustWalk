# Go2-RobustWalk

[简体中文](README.zh-CN.md)

## Introduction

Go2-RobustWalk is a locomotion policy for the Unitree Go2. It follows forward, backward, lateral, and turning commands, with an emphasis on accurate velocity tracking and controlled starts and stops. The policy was evaluated in MuJoCo on level and uneven terrain. This repository provides the policy weights, simulation results, and a wired SDK2 deployment package for Go2 EDU. Hardware validation is pending.

## Downloads

- [Go2 EDU SDK2 deployment package v1.0.2](deploy/Go2-EDU-SDK2-v1.0.2.zip?raw=true)
- [Package SHA-256](deploy/Go2-EDU-SDK2-v1.0.2.zip.sha256)
- [Best policy weights](best.npz)
- [Evaluation results and trial data](results/README.md)

## Install and test on Go2 EDU

1. Follow the [installation guide](deploy/README.md) on an Ubuntu computer with a direct Ethernet connection to the Go2 EDU. The ZIP includes the policy, joint protection, installation script, read-only telemetry, offline replay, and five low-speed test plans.
2. Complete the [hardware test checklist](deploy/TESTING.md). Confirm all 12 joint channels using read-only telemetry, verify independent stopping and behavior on link loss, and run read-only `preflight` before supported A01. A02–A05 require a zero `motor.lost` baseline on all 12 joints.

SDK2 loopback tests and five MuJoCo flat-ground plans passed. Running the package on a physical Go2 EDU still requires the on-site checks above.

Version 1.0.2 preserves abnormal joint feedback in read-only logs, labels both joint numbers and SDK slots, and checks the latest usable state again before each active command.

## Results at a glance

| Simulation evaluation | Result |
| --- | ---: |
| Held-out locomotion trials | **1,198/1,200 passed** |
| Matched broad-walking benchmark | **479/480 passed** |
| Basic-movement subset | **219/220 passed** |
| Joint protection, paired test | **47/50 → 50/50 passed** |

RoboGauge v4.2 passed 459/480 broad-walking trials under the same simulation protocol. The [results report](results/README.md) includes the comparison by task and the limits observed on steeper slopes and continuous stairs.
