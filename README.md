# Go2-RobustWalk

Go2-RobustWalk is a locomotion policy for the Unitree Go2. It follows forward, backward, lateral, and turning commands, with controlled starts and stops on level ground and on the uneven surfaces included in the simulation tests.

## Downloads

- [Policy weights](best.npz)
- [Evaluation results and trial data](results/README.md)

A compatible Go2 controller is required to use the weights.

## Results at a glance

| Simulation evaluation | Result |
| --- | ---: |
| Held-out locomotion trials | **1,198/1,200 passed** |
| Matched broad-walking benchmark | **479/480 passed** |
| Basic-movement subset | **219/220 passed** |
| Joint protection, paired test | **47/50 → 50/50 passed** |

RoboGauge v4.2 passed 459/480 broad-walking trials under the same simulation protocol. The [results report](results/README.md) includes the comparison by task and the limits observed on steeper slopes and continuous stairs. Hardware transfer remains to be validated.
