# Go2 EDU SDK2 部署包

[English](README.md)

在现场 Ubuntu 电脑上通过网线直连 Go2 EDU。包内包含当前 Go2-RobustWalk 最佳权重、50 Hz NumPy 策略、约 500 Hz 的关节保护与 SDK2 命令循环、只读采集、离线回放和五项低速平地测试。首轮从有支撑的站立姿态开始，由现场人员确认和启动。

## 1. 安装与自检

使用 Ubuntu Linux 和 Python 3.10–3.12。已在 Linux x86_64 上验证安装。SDK2 提供 aarch64 CRC 库，Go2 EDU 扩展计算机如需直接运行，应先在对应系统上完整执行安装和自检。建议首轮使用现场 Ubuntu 电脑，方便现场操作和收集日志。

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

安装脚本固定 NumPy、CycloneDDS 和官方 Python SDK2 版本。它从 GitHub 和 Python 包索引下载依赖，把依赖装到本目录的 `.venv`。安装完成会检查权重 SHA-256 并运行自动测试。DDS 自检在 Linux 的 `lo` 网卡、独立 DDS 域及测试话题运行。需要使用其他 Python 时，运行 `GO2EDU_PYTHON=/path/to/python3 bash install.sh`。首次编译需要 C 编译器和 Python 开发头文件。若已安装兼容的 CycloneDDS 0.10.2，可通过 `CYCLONEDDS_HOME` 指定其前缀。

## 2. 接线和只读验收

保持原厂运动模式。在现场主机上用专用有线网卡直连一台 Go2 EDU，按该机的网络配置把主机设到同一子网。先核对现场实际地址并选择未占用的主机地址。低层测试使用指定网卡和 DDS 域 0。用 `ip -br address` 确认网卡名称及地址。

```bash
NIC=enp3s0  # 改成直连 Go2 EDU 的网卡名
mkdir -p logs
.venv/bin/python -m go2edu monitor --interface "$NIC" --seconds 16 --log logs/readonly-01.jsonl
```

`monitor` 只订阅 `rt/lowstate`，即使某个关节的数据缺失或越界也会保留帧和其他轴的数据。JSONL 包含每轴 `q`、`dq`、`motor_mode`、`motor_tau_est`、`motor_temperature` 和 `motor_lost`。非有限值以 `null` 保存。日志会记录 CRC 及 tick 状态，并在最后一行汇总各轴的样本数、变化次数、位置范围和异常。关节按 FR、FL、RR、RL 排列，每腿依次为 hip、thigh、calf。报告同时显示从 1 开始的关节号与从 0 开始的 SDK 槽位，例如 4 号是槽位 3 的 `FL_hip`，12 号是槽位 11 的 `RL_calf`。角度为 rad，角速度为 rad/s。[宇树 SDK 关节编号](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/example/go2/low_level/unitree_legged_const.py)

静止时关节读数可以保持不变。整机 tick 和 CRC 不能确认每轴反馈是否更新。结合原厂模式、可安全取得的对照记录和 Unitree Go App 告警核对通道及方向。机身坐标为前 (+x)、左 (+y)、上 (+z)，正立时日志中的 `up` 应接近 `[0,0,1]`。稳定非零的 `motor_lost` 继续如实采集，`motor_lost_revision` 记录跨递进有效帧的变化。SDK 公开定义未说明所有固件上的累加和清零规则。[宇树 Go2 MotorState 定义](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/unitree_sdk2py/idl/unitree_go/msg/dds_/_MotorState_.py)

```bash
.venv/bin/python -m go2edu mode --interface "$NIC"
```

`mode` 只查询运动服务。进入低层前保存当前原厂模式的 `name`，用于测试后的恢复。

可以对有效的采集文件做无网络回放。日志首帧需要接近站立姿态，回放会拒绝损坏的帧及无效关节数据。只读日志保留收到的帧，`live` 日志仍以约 50 Hz 采样。已有 v1.0.0 和 v1.0.1 日志可继续回放。

```bash
.venv/bin/python -m go2edu replay --plan plans/a01-stand.json --log logs/readonly-01.jsonl
```

## 3. 实机首轮测试

现场先过 [真机测试与放行表](TESTING.zh-CN.md)。由熟悉该台 Go2 EDU 的队员按宇树流程切换到可进行低层测试的状态，清除同网内的其他低层控制器，并实测该模式下独立于部署主机的急停或接管。急停、关节映射、IMU 或启动姿态有任何一项没通过，停在只读阶段。

第一次只跑 A01。先按测试表在支撑下准备近站姿，再用 `preflight` 验证权重、运动服务、站姿、遥测及基线。`preflight` 不发布 `LowCmd`。查询须返回空模式名，遥测和 `motor.lost` 基线须稳定至少 2 秒。默认基线是 12 个零。软件预检通过后，仍需现场确认全部关节反馈和独立停止手段。A01 的起点是近站姿，趴卧起身和模式切换由现场按宇树流程处理。

```bash
.venv/bin/python -m go2edu preflight --interface "$NIC" --plan plans/a01-stand.json
.venv/bin/python -m go2edu live --interface "$NIC" \
  --plan plans/a01-stand.json --log logs/a01-01.jsonl
```

如需检查具有稳定非零值的设备，先在拟使用的低层状态下只读采集，确认每项现场停止条件、状态持续更新且数值稳定。只有有支撑的 A01 零速方案可以用 `--motor-lost-baseline` 显式确认本次开机的 12 个原始值，按日志顺序用英文逗号分隔。重启或改变模式后重新采集。基线不匹配时禁止启动，发令后任一关节值上升、下降或回绕都会停止本次运行。CRC、状态超时、倾角及关节检查同时生效。

```bash
read -r -p '输入本次采集的 12 个 motor_lost 值，以英文逗号分隔: ' BASELINE
.venv/bin/python -m go2edu preflight --interface "$NIC" --plan plans/a01-stand.json \
  --motor-lost-baseline "$BASELINE"
.venv/bin/python -m go2edu live --interface "$NIC" --plan plans/a01-stand.json \
  --motor-lost-baseline "$BASELINE" --log logs/a01-baseline-01.jsonl
```

**A02–A05 要求 12 个 `motor.lost` 值均为零，并通过全部现场放行项。** 非零基线下通过 A01，只完成了这项有支撑的站立测试。若 12 轴中任何一路反馈存疑，保持只读。满足行走放行条件后，按 A02 直行停走、A03 横移、A04 原地转向、A05 后退顺序运行。每次使用不同日志路径。运行流程为 2 秒站姿过渡、2 秒零速预热、脚本动作、2 秒零速收尾，随后短时发送阻尼。

按 Ctrl+C 或收到 SIGTERM 时程序结束运动指令，有过运动命令写入尝试时会短时发阻尼。状态超过 35 ms、机身倾角超过 30°、关节越限或执行周期超时也会退出。阻尼依赖有线链路，可能导致机身下沉。Go2 EDU 手册说明底层开发时遥控器命令失效；`L2+B` 属于原厂模式的软停止。低层测试前应按[测试表中的停止和恢复流程](TESTING.zh-CN.md#停止与恢复原厂控制)核实独立停止手段和断链行为。[宇树 Go2 EDU 用户手册](https://static1.squarespace.com/static/5e76e0c52a318c0c1a850442/t/6670b6185e6f531946071db4/1718662712134/GO2%2BEdu%2BUser%2BManual.pdf#page=41)

## 4. 文件和控制链路

| 文件 | 内容 |
| --- | --- |
| `weights/best.npz` | 当前最佳权重，安装和每次实机运行前检查 SHA-256 |
| `go2edu/policy.py` | 原有策略、目标限幅和关节制动包络 |
| `go2edu/runtime.py` | 启动和运行约束、状态老化检查、两级控制周期和执行器指令换算 |
| `go2edu/sdk.py` | 官方 Go2 SDK2 类型、主题及 CRC，监测状态计数 |
| `go2edu/diagnostics.py` | 原始遥测、逐轴异常及链路统计 |
| `plans/` | 五组有持续时间和速度上限的平地测试动作 |
| `tests/` | 逐轴诊断、数值保护及 SDK2 回环测试 |
| `validation/mujoco-flat.json` | 本部署入口在 MuJoCo 上的五项平地验收数据 |

控制器使用机身上方向、局部陀螺、12 轴实测关节角和角速度生成关节目标。保护层用实测状态计算关节位置和速度制动、速度相关力矩限幅，再转成电机位置、局部 PD 与前馈命令。转换在采样状态上保持目标力矩，实际电机响应要通过实机验证。日志里的 `request` 是速度指令，`effort` 是计算力矩。应使用动捕、独立定位或同步带标尺视频测机身速度和漂移。[官方 SDK2 Python](https://github.com/unitreerobotics/unitree_sdk2_python/tree/814556d15970dd2ecf1c9984e845ca02ab07e206) · [宇树 MuJoCo 仿真与消息支持](https://github.com/unitreerobotics/unitree_mujoco/tree/1eb6642e3f3fdfb7fb13a9794fd6a2dd93ea0e7d)

平地验收覆盖 A01–A05，使用项目 Go2 模型，以 2 ms 为仿真步长运行。验收同时逐步比对了 128 组部署和项目策略的输出。软件验收通过后仍需按测试表核验该台 Go2 EDU 的固件、独立停止能力和实机运动表现。
