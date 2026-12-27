# Go2 EDU SDK2 installation

[简体中文](README.zh-CN.md)

Run the controller on an Ubuntu computer with a dedicated Ethernet connection to one Go2 EDU. The ZIP includes the best published weights, 50 Hz policy inference, joint protection, a guarded low-level SDK2 loop, read-only telemetry, offline replay, and five low-speed flat-ground test plans.

## Install and verify

Use Ubuntu with Python 3.10–3.12. Installation was verified on Linux x86_64. Run all installation and preflight checks on the target system if using a different architecture.

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake curl python3-dev python3-venv iproute2 unzip
unzip Go2-EDU-SDK2-v1.0.2.zip -d go2-sdk2-v1.0.2
cd go2-sdk2-v1.0.2/go2edu-sdk2
sha256sum -c MANIFEST.sha256
bash install.sh
source .venv/go2edu-env.sh
.venv/bin/python -m go2edu --version
.venv/bin/python -m go2edu verify
```

The installer fetches the pinned Unitree Python SDK2 and CycloneDDS versions and sets up a local virtual environment. It checks the policy SHA-256 and runs software tests, including a DDS round trip over the Linux loopback interface. Set `GO2EDU_PYTHON` to the path of a supported Python interpreter if needed.

## Read telemetry

Keep the robot in its vendor motion mode for the first read-only check. Configure the computer's dedicated Ethernet interface on the same subnet as the Go2 EDU, using the network settings for that unit. Check the interface name with `ip -br address`.

```bash
NIC=enp3s0  # Replace with the Ethernet interface connected to the Go2 EDU.
mkdir -p logs
.venv/bin/python -m go2edu monitor --interface "$NIC" --seconds 16 --log logs/readonly-01.jsonl
.venv/bin/python -m go2edu replay --plan plans/a01-stand.json --log logs/readonly-01.jsonl
```

`monitor` subscribes to `rt/lowstate` and keeps the received frames when joint values are missing or outside the controller limits. The log contains the position, velocity, mode, estimated torque, temperature, and `motor_lost` for each axis. Unavailable values appear as `null`. The ending record summarizes CRC and tick status, position ranges, changes, and per-joint issues. The joint order is FR, FL, RR, RL, with hip, thigh, and calf within each leg. Joint #4 is SDK slot 3 (`FL_hip`) and joint #12 is SDK slot 11 (`RL_calf`). [Unitree SDK joint numbering](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/example/go2/low_level/unitree_legged_const.py)

An unchanged joint reading may be normal at rest. Verify every channel against vendor diagnostics and known, safely obtained telemetry. A progressing whole-body tick and a valid CRC alone do not establish per-joint freshness. The upright `up` vector should be close to `[0,0,1]`. The SDK declares `lost` as an unsigned 32-bit value. Firmware-specific counting and reset behavior are unspecified in the public definition. Offline replay accepts valid captures and earlier deployment logs, starting near the standing pose. [Unitree Go2 MotorState definition](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/unitree_sdk2py/idl/unitree_go/msg/dds_/_MotorState_.py)

```bash
.venv/bin/python -m go2edu mode --interface "$NIC"
```

`mode` queries the motion service. Record the original `name` before switching to low-level control so you can verify restoration later.

## First hardware test

Complete the [hardware test checklist](TESTING.md) before sending any motor commands. Verify the independent stop and link-loss behaviour. With the motion service inactive and the robot already supported near its standing pose, run `preflight`. It checks the plan, packaged weight, motion service, initial pose, and telemetry baseline without publishing motor commands. The on-site operator must verify all 12 feedback channels and the independent stop separately. A01 starts near standing and leaves recovery from lying down to the vendor procedure.

```bash
.venv/bin/python -m go2edu preflight --interface "$NIC" --plan plans/a01-stand.json
.venv/bin/python -m go2edu live --interface "$NIC" \
  --plan plans/a01-stand.json --log logs/a01-01.jsonl
```

Use a fresh log path for each run. **A02–A05 require a zero `motor.lost` baseline on all 12 joints and all on-site checks to pass.** Passing A01 with a nonzero baseline covers the supported standing test only. Operator interrupt, stale state, joint and tilt limits, and timing errors end the active run and trigger a brief attempt to send damping. Damping needs a working link and may let the body sink. Keep the independent stop and physical support ready until vendor control is restored.

The default `motor.lost` baseline is 12 zeros. For supported A01 only, after verifying the on-site stop procedure and confirming stable read-only observations in low-level mode, pass the current boot's 12 comma-separated raw values with `--motor-lost-baseline`. Before and after operator confirmation, the package requires two seconds of valid standing telemetry and a constant matching baseline. A change in either direction, including wraparound, aborts active control. Check the baseline again after restarting or switching modes. CRC, telemetry freshness, joint limits, and tilt checks still apply.

```bash
read -r -p 'Enter this boot’s 12 observed motor_lost values, comma-separated: ' BASELINE
.venv/bin/python -m go2edu preflight --interface "$NIC" --plan plans/a01-stand.json \
  --motor-lost-baseline "$BASELINE"
.venv/bin/python -m go2edu live --interface "$NIC" --plan plans/a01-stand.json \
  --motor-lost-baseline "$BASELINE" --log logs/a01-baseline-01.jsonl
```

The deployment passed SDK2 loopback tests and five MuJoCo flat-ground plans. The package includes the simulated velocity and posture measurements in `validation/mujoco-flat.json`. Hardware readiness depends on the checks for the actual robot and firmware.

[Official Unitree SDK2 Python](https://github.com/unitreerobotics/unitree_sdk2_python/tree/814556d15970dd2ecf1c9984e845ca02ab07e206) · [Unitree Go2 low-level example](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/example/go2/low_level/go2_stand_example.py)
