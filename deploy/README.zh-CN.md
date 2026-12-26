# Go2 EDU SDK2 部署包

[English](README.md)

在现场 Ubuntu 电脑上通过网线直连 Go2 EDU。包内包含当前 Go2-RobustWalk 最佳权重、50 Hz NumPy 策略、约 500 Hz 的关节保护与 SDK2 命令循环、只读采集、离线回放和五项低速平地测试。首轮从有支撑的站立姿态开始，由现场人员确认和启动。

## 1. 安装与自检

使用 Ubuntu Linux 和 Python 3.10–3.12。已在 Linux x86_64 上验证安装。SDK2 提供 aarch64 CRC 库，Go2 EDU 扩展计算机如需直接运行，应先在对应系统上完整执行安装和自检。建议首轮使用现场 Ubuntu 电脑，方便现场操作和收集日志。

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake curl python3-dev python3-venv iproute2 unzip
unzip Go2-EDU-SDK2-v1.0.1.zip
cd go2edu-sdk2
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

`monitor` 只订阅 `rt/lowstate`。核对驱动连续更新的 `tick`、关节及 IMU 数值。顺序为 FR、FL、RR、RL，每条腿为 hip、thigh、calf。角度为 rad，角速度为 rad/s。机身坐标为前 (+x)、左 (+y)、上 (+z)。正立时 `up` 应接近 `[0,0,1]`。在安全支撑下核对每条腿的通道、方向以及小幅机身俯仰和横滚时的 IMU 方向。用原厂模式完成同场地对照和独立停止手段的验证。[宇树 Go2 低层示例](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/example/go2/low_level/go2_stand_example.py) · [Go2 EDU 接线参考](https://docs.westonrobot.com/robot/quadruped/go2/)

日志中的 `motor_lost` 是 12 个关节的原始值，`motor_lost_revision` 按收到的递进帧累计变化次数。初始值非零、或观测中出现变化时，只读采集会继续记录。宇树 SDK 将该字段定义为 `uint32`，公开定义未说明所有固件的累加和清零规则。常数非零要结合固件、状态更新和现场诊断判断，出现变化时先检查对应关节链路。[宇树 Go2 MotorState 定义](https://github.com/unitreerobotics/unitree_sdk2_python/blob/814556d15970dd2ecf1c9984e845ca02ab07e206/unitree_sdk2py/idl/unitree_go/msg/dds_/_MotorState_.py)

```bash
.venv/bin/python -m go2edu mode --interface "$NIC"
```

`mode` 只查询运动服务。进入低层前保存当前原厂模式的 `name`，用于测试后的恢复。

可以对采集文件做无网络回放。日志首帧需要接近站立姿态，回放只重算策略和关节命令。实机日志以约 50 Hz 采样，回放结果用于检查状态可用性和指令范围，不能逐帧还原 500 Hz 执行记录。

```bash
.venv/bin/python -m go2edu replay --plan plans/a01-stand.json --log logs/readonly-01.jsonl
```

## 3. 实机首轮测试

现场先过 [真机测试与放行表](TESTING.zh-CN.md)。由熟悉该台 Go2 EDU 的队员按宇树流程切换到可进行低层测试的状态，清除同网内的其他低层控制器，并实测该模式下独立于部署主机的急停或接管。急停、关节映射、IMU 或启动姿态有任何一项没通过，停在只读阶段。

第一次只跑 A01。按测试表将机身置于有支撑的近站姿，场边专人负责停止。程序要求运动服务查询成功且模式名为空，确认前后各检查至少 2 秒的有效站姿遥测和稳定的 `motor.lost`。默认基线是 12 个零。各次使用不同日志路径。

```bash
.venv/bin/python -m go2edu live --interface "$NIC" \
  --plan plans/a01-stand.json --log logs/a01-01.jsonl
```

如需检查具有稳定非零值的设备，先在拟使用的低层状态下只读采集，确认每项现场停止条件、状态持续更新且数值稳定。只有有支撑的 A01 零速方案可以用 `--motor-lost-baseline` 显式确认本次开机的 12 个原始值，按日志顺序用英文逗号分隔。重启或改变模式后重新采集。基线不匹配时禁止启动，发令后任一关节值上升、下降或回绕都会停止本次运行。CRC、状态超时、倾角及关节检查同时生效。

```bash
read -r -p '输入本次采集的 12 个 motor_lost 值，以英文逗号分隔: ' BASELINE
.venv/bin/python -m go2edu live --interface "$NIC" --plan plans/a01-stand.json \
  --motor-lost-baseline "$BASELINE" --log logs/a01-baseline-01.jsonl
```

通过 A01 后，按 A02 直行停走、A03 横移、A04 原地转向、A05 后退的顺序测试。初测指令范围为纵向 ±0.30 m/s、横向 ±0.15 m/s 和偏航 ±0.35 rad/s。每段开始前现场确认支撑、人员和网线的布置。运行流程为 2 秒站姿过渡、2 秒零速预热、脚本动作、2 秒零速收尾，随后短时发送阻尼。程序退出前后都应由现场人员托稳及按宇树流程恢复原厂控制。

按 Ctrl+C 或收到 SIGTERM 时程序结束运动指令，有过运动命令写入尝试时会短时发阻尼。状态超过 35 ms、机身倾角超过 30°、关节越限或执行周期超时也会退出。阻尼依赖有线链路，可能导致机身下沉。Go2 EDU 手册说明底层开发时遥控器命令失效；`L2+B` 属于原厂模式的软停止。低层测试前应按[测试表中的停止和恢复流程](TESTING.zh-CN.md#停止与恢复原厂控制)核实独立停止手段和断链行为。[宇树 Go2 EDU 用户手册](https://static1.squarespace.com/static/5e76e0c52a318c0c1a850442/t/6670b6185e6f531946071db4/1718662712134/GO2%2BEdu%2BUser%2BManual.pdf#page=41)

## 4. 文件和控制链路

| 文件 | 内容 |
| --- | --- |
| `weights/best.npz` | 当前最佳权重，安装和每次实机运行前检查 SHA-256 |
| `go2edu/policy.py` | 原有策略、目标限幅和关节制动包络 |
| `go2edu/runtime.py` | 启动和运行约束、状态老化检查、两级控制周期和执行器指令换算 |
| `go2edu/sdk.py` | 官方 Go2 SDK2 类型、主题及 CRC，监测状态计数 |
| `plans/` | 五组有持续时间和速度上限的平地测试动作 |
| `tests/` | 数值保护测试及 SDK2 回环测试 |
| `validation/mujoco-flat.json` | 本部署入口在 MuJoCo 上的五项平地验收数据 |

控制器使用机身上方向、局部陀螺、12 轴实测关节角和角速度生成关节目标。保护层用实测状态计算关节位置和速度制动、速度相关力矩限幅，再转成电机位置、局部 PD 与前馈命令。转换在采样状态上保持目标力矩，实际电机响应要通过实机验证。日志里的 `request` 是速度指令，`effort` 是计算力矩。应使用动捕、独立定位或同步带标尺视频测机身速度和漂移。[官方 SDK2 Python](https://github.com/unitreerobotics/unitree_sdk2_python/tree/814556d15970dd2ecf1c9984e845ca02ab07e206) · [宇树 MuJoCo 仿真与消息支持](https://github.com/unitreerobotics/unitree_mujoco/tree/1eb6642e3f3fdfb7fb13a9794fd6a2dd93ea0e7d)

平地验收覆盖 A01–A05，使用项目 Go2 模型，以 2 ms 为仿真步长运行。验收同时逐步比对了 128 组部署和项目策略的输出。软件验收通过后仍需按测试表核验该台 Go2 EDU 的固件、独立停止能力和实机运动表现。
