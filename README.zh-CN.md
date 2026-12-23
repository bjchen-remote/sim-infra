# Agent Physics

[English](README.md) · **简体中文**

从场景文件启动物理实验，渲染 MP4 视频，再查询保存的运动轨迹。Python 负责构建场景和分析结果，C11 内核负责推进模拟。AI 智能体可以通过结构化工具接口完成同样的操作。

[快速上手](#快速上手) · [测量结果](#测量结果) · [示例](examples) · [接入智能体](#接入智能体) · [测试](#测试)

![三个独立计时的实验。三个等质量物体沿八字轨道运行，双摆描出轨迹，水滴撞上浅水面后溅起小水珠。](docs/figures/trajectories.gif)

*三组实验分别计时。* 左图是[八字轨道](examples/three_body.json)，中图是[双摆](examples/chaotic_double_pendulum.py)。右图中，水滴撞上浅水面，水冠边缘破开，小水珠飞起后落回水中。[原生 Core Graphics 渲染器](physics_demo/io/video_render_core.m)（v4）根据 4,568 个模拟粒子的位置重建连续液面。整段飞溅共 161 帧，以原速的 1/40 播放。

## 快速上手

完整的视频流程需要 **macOS**、**Python 3.9 或更高版本**和 **Xcode 命令行工具**。力学示例使用 Python 标准库，首次运行自动编译原生内核，无需模型账号或 API 密钥。

```bash
git clone https://github.com/bjchen-remote/phy_engine_demo.git
cd phy_engine_demo
python3 -m physics_demo simulate examples/three_body_queries.json --out runs/orbit
python3 -m physics_demo query runs/orbit --id orbit-bounds
```

打开 `runs/orbit/simulation.mp4` 查看轨道。用 `python3 -m physics_demo inspect runs/orbit` 检查结果。运行目录中还保存了规范化后的场景、执行计划、诊断信息和测量结果。

## 测量结果

**三个物体靠得最近时相距多远？** [轨道示例](examples/three_body_queries.json) 在每个记录步检查所有物体对的距离。本机运行的 6.3259 秒模拟中，最近的一对相距约 **0.691 米**。

| 测量项 | 1,267 个样本的结果 | 查询条件 |
| --- | ---: | ---: |
| 最小两体间距 | 0.6905 m | ≥ 0.2 m |
| 质心到原点的最大距离 | 1.0810 m | ≤ 1.5 m |
| 最大相对能量漂移 | 1.88 × 10⁻⁶ | 用于检查能量守恒 |

这段时间内查询返回 `criteria_satisfied`。长期轨道稳定性仍需另行检验。要查看 A、B 两物体之间的距离随时间怎样变化，可运行 `python3 -m physics_demo query runs/orbit --id pair-distance`。

### 再试两个实验

```bash
PYTHONPATH=. python3 examples/chaotic_double_pendulum.py --out runs/double-pendulum
python3 -m physics_demo simulate examples/droplet_ground.json --out runs/water-drop
```

- **双摆**　八秒算例会报告能量漂移和杆长误差。[精度测试](tests/test_pendulum_accuracy.py) 将笛卡尔坐标约束求解器与独立的角坐标方程对照，并在缩小时间步长时检查收敛性。
- **水滴撞击**　[平地算例](examples/droplet_ground.json) 让半径 3 mm 的水滴从中心离地 15 mm 处静止下落。上方的飞溅演示采用与[水池算例](examples/droplet_pool.json)类似的布置，水层厚 2.4 mm，水滴半径 3.45 mm，初始向下速度为 0.53 m/s。相对平地算例，模型参数 `surface_tension` 从 `10` 调至 `0.35`，`water_adhesion` 从 `220` 调至 `18`，`viscosity` 保持 `0.03`。

## 可模拟的系统

| 领域 | 示例 |
| --- | --- |
| 引力与轨道 | [八字轨道](examples/three_body.json)、带软化的多体引力、半径和间距约束 |
| 约束与刚体 | [陀螺进动](examples/gyroscope_precession.json)、[耦合弹簧](examples/coupled_springs.json)、绳、杆和滑块 |
| 流体与颗粒 | [液体预设](examples/liquid_preset_showcase.json)、[水滴撞球](examples/droplet_sphere.json)、[水流冲刷沙堡](examples/sandcastle_wash.json) |
| 网格与接触 | [布料垂落](examples/mesh_cloth_drape.json)、[圆环嵌入](examples/mesh_ring_insertion.json)、[软体碰撞](examples/mesh_soft_collision.json) |
| 耦合系统 | [弹簧与水的双向作用](examples/water_spring_reaction.json)、液体与受支撑的软体和刚体接触 |
| 热分析 | [电路板散热](docs/pcb-thermal-design.md)、给定元件功率、对流、稳态及瞬态温度场 |

## 接入智能体

外部智能体可以从示例开始构建场景，也可以直接组合实体、约束、材料、力场和测量项。模拟器检查场景、估算计算开销，并返回可供智能体检查的结果文件。

```bash
python3 -m physics_demo tool '{"tool":"physics_capabilities","arguments":{}}'
```

- **直接接入**　注册[工具定义](agent/tools.json)和[模拟技能](agent/physics-simulation/SKILL.md)。[智能体指南](docs/agent-guide.md) 介绍场景验证、参数修改和结果查询。
- **独立运行**　按[物理工具箱](toolboxes/physics/README.md)和[任务协议](toolboxes/PROTOCOL.md)指定任务目录和资源上限。预编译版本面向 Apple Silicon，运行中的任务沿用启动时选定的模块版本。
- **电路板分析**　[热分析流程](agent/physics-simulation/references/pcb-thermal.md) 提供 `pcb_example`、`pcb_validate`、`pcb_prepare`、`pcb_inspect` 和 `pcb_query`。导出热分析视频还需安装 `ffmpeg`。

### 可选的单图三维建模

在 Apple Silicon 上，[本地建模后端](toolboxes/modeling_flow/README.md) 通过 MLX 运行 Hunyuan3D-2mini，可选用 U2Net 去除背景。模型权重需单独安装。输入一张图片，可生成 H.264 旋转预览、GLB 和 OBJ 格式的原始与展示网格，以及处理记录。

[组合流程](toolboxes/pipeline/README.md) 保留原始几何数据。默认清理只在保守阈值内移除游离的小部件，可选的 `surface` 模式还会平滑满足条件的顶点。旋转预览只展示几何外形。看不见的表面由模型估计，物理实验还需要明确尺度和材料假设。

另见[建模研究](docs/modeling-flow-research.md)、[Mac 验证记录](docs/modeling-flow-validation.md)、[表面清理的限制](docs/modeling-surface-cleanup-validation.md)和[宿主接入说明](toolboxes/pipeline/HOST-INTEGRATION.md)。

## 适用范围

引擎接受 1 至 300 秒的计算时间预算。实际耗时取决于场景、分辨率和硬件。液体与沙粒模型优先提供直观的运动效果，材料预设近似描述其行为。软体和耦合模型也采用了简化的物理假设。

直接调用引擎时默认使用 `strict` 验证模式。独立工具箱对视频请求默认采用 `visual` 模式。解释测量结果前，请先查看数值诊断。[能力边界说明](agent/physics-simulation/references/capability-boundaries.md) 列出了各模型的限制。

## 测试

在仓库根目录运行四项双摆测试。

```bash
python3 -m unittest discover -s tests -p 'test_pendulum_accuracy.py' -v
```

要运行完整测试，请先在虚拟环境中安装测试依赖。

```bash
python3 -m pip install jsonschema PyYAML
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s toolboxes/tests -v
python3 toolboxes/build_physics.py --check
```

[架构指南](docs/architecture.md) 介绍系统设计。[源码索引](ARCHITECTURE.md) 列出了[原生内核](physics_demo/core/native/README.md)、Python 接口和生成的发布文件之间的关系。[基准测试](benchmarks) 收录运行耗时与分辨率细化实验。

[工具箱清单](toolboxes/physics/toolbox.json) 标明物理工具箱 1.5.0 候选源码的版本信息。[发布说明](docs/release-1.5.0.md) 介绍了 0.4.0 版流水线及其验证记录。[Python 软件包](pyproject.toml) 独立维护版本号。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。[报告问题](https://github.com/bjchen-remote/phy_engine_demo/issues)时请附上能复现问题的场景。
