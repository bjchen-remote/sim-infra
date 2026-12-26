# Agent Physics

[English](README.md) · **简体中文**

用同一套工具模拟三体轨道、观察水滴落在弹簧牵引的薄片上，或追踪热量在电路板上的扩散。用 Python 或 JSON 构建场景，导出视频并查询运动记录。AI 智能体也可以通过结构化接口运行实验。

[仿真展示](#仿真展示) · [快速上手](#快速上手) · [算例索引](#算例索引) · [测量结果](#测量结果) · [接入智能体](#接入智能体) · [测试](#测试)

## 仿真展示

![三个物体沿八字轨道运行，双摆描出混沌轨迹，水冠破开后溅出小水珠。](docs/figures/trajectories.gif)

*轨道、混沌与自由液面。* [三个物体](examples/three_body.json) 沿同一条八字轨道依次运动，中图的[双摆](examples/chaotic_double_pendulum.py) 则描出复杂的轨迹。右侧飞溅以原速的 1/40 播放。[原生 Core Graphics 渲染器](physics_demo/io/video_render_core.m)（v4）根据 4,568 个模拟粒子的位置重建连续液面。

![陀螺绕支点进动，两个弹簧耦合的质点交替振动，布料落在球面上。](docs/figures/mechanics.gif)

*转动、振动与形变。* 左图中，[陀螺](examples/gyroscope_precession.json) 的转轴绕支点扫过。中间两条曲线分别跟踪[耦合振子](examples/coupled_springs.json) 中两个质点相对平衡位置的位移。[布料](examples/mesh_cloth_drape.json) 落在球面上的过程中，采样记录里的最大边应变达到 **1.69%**。

![水流绕过沙堡，水滴压弯弹簧牵引的薄片，两个发热元件使电路板逐渐升温。](docs/figures/interactions.gif)

*接触与传热。* 水流带动[沙堡](examples/sandcastle_wash.json) 底部的颗粒。在[薄片与刚体耦合实验](examples/water_sheet_spring_rigid.json)中，弹簧力达到 **6.97 N**。右图中两个元件的总发热功率为 3.3 W。[电路板模型](toolboxes/physics/pcb_thermal_demo.json) 从 25 °C 开始升温，120 秒后板面最高温度达到 **75.3 °C**。

各画面独立计时。热图色标固定在 25–80 °C。测量值均取自求解器输出。

## 快速上手

完整的视频流程需要 **macOS**、**Python 3.9 或更高版本**和 **Xcode 命令行工具**。力学示例使用 Python 标准库，首次运行自动编译原生内核，无需模型账号或 API 密钥。

```bash
git clone https://github.com/bjchen-remote/phy_engine_demo.git
cd phy_engine_demo
python3 -m physics_demo simulate examples/three_body_queries.json --out runs/orbit
python3 -m physics_demo query runs/orbit --id orbit-bounds
```

打开 `runs/orbit/simulation.mp4` 查看轨道。用 `python3 -m physics_demo inspect runs/orbit` 检查结果。运行目录中还保存了规范化后的场景、执行计划、诊断信息和测量结果。

## 算例索引

[示例目录](examples) 收录 45 个 JSON 场景和 1 个 Python 实验。要试跑其他 JSON 场景，替换快速上手命令中的输入路径，并换一个输出目录。需要查询的测量项请在运行前写入场景的 `queries` 列表。

| 类别 | 实验 |
| --- | --- |
| 引力与轨道 | [三体八字轨道](examples/three_body.json) · [间距与轨道范围](examples/three_body_queries.json) · [自引力液滴合并](examples/self_gravitating_liquid.json) |
| 摆与运动约束 | [刚杆摆](examples/rod_pendulum.json) · [混沌双摆](examples/chaotic_double_pendulum.py) · [松绳绷紧](examples/rope_catch.json) · [同轨滑块分离](examples/sliders_separate.json) |
| 弹簧与振动 | [自由振动](examples/spring_oscillator.json) · [阻尼振动](examples/damped_spring.json) · [耦合振子](examples/coupled_springs.json) · [弹簧链扰动传播](examples/spring_chain.json) · [弹簧摆](examples/spring_pendulum.json) |
| 刚体动力学 | [陀螺进动](examples/gyroscope_precession.json) · [无外力矩翻滚](examples/torque_free_tumble.json) · [弹簧悬挂刚体](examples/spring_rigid_pendulum.json) |
| 液滴撞击与铺展 | [平面撞击](examples/droplet_ground.json) · [铺展半径](examples/droplet_radius_query.json) · [撞击水池](examples/droplet_pool.json) · [撞击球面](examples/droplet_sphere.json) · [球面细采样](examples/high_detail_droplet_sphere.json) · [水池中的球面飞溅](examples/cosmetic_hero_splash.json) |
| 自由液面与材料预设 | [液体对比](examples/liquid_preset_showcase.json) · [运动水团](examples/water_blob.json) · [零重力碰撞](examples/zero_g_droplet_collision.json) · [微重力三滴合并](examples/microgravity_three_drops.json) · [注水入杯](examples/product_pour_tumbler.json) |
| 外场驱动与绕流 | [脉冲射流](examples/geyser.json) · [喷泉穿环](examples/fountain_hoop.json) · [旋涡](examples/whirlpool.json) · [障碍绕流](examples/water_obstacle_course.json) · [桥墩绕流](examples/flood_bridge_piers.json) · [水流冲击车体](examples/vehicle_wading_splash.json) |
| 颗粒介质 | [径向脉冲](examples/sand_blast.json) · [水流冲刷沙堡](examples/sandcastle_wash.json) · [波浪冲击双塔沙雕](examples/sand_sculpture_wave.json) |
| 布料与软体接触 | [布料垂落](examples/mesh_cloth_drape.json) · [软体落地](examples/mesh_soft_drop.json) · [软体碰撞](examples/mesh_soft_collision.json) · [锥塞撑开软环](examples/mesh_ring_insertion.json) |
| 几何建模与形变 | [图像轮廓拉伸](examples/mesh_image_extrusion.json) · [五瓣软体](examples/mesh_imagined_shape.json) |
| 流固耦合 | [无碰撞面的弹簧](examples/ghost_spring_water.json) · [弹性管](examples/solid_spring_water.json) · [弹簧球](examples/water_spring_reaction.json) · [柔性薄片](examples/water_soft_sheet.json) · [薄片与刚体弹簧连接](examples/water_sheet_spring_rigid.json) |
| 板级传热 | [双热源电路板](toolboxes/physics/pcb_thermal_demo.json) · [稳态与瞬态导热](docs/pcb-thermal-design.md) · [热求解器](toolboxes/physics/pcb_thermal.py) |

**自建实验**　[系统生成器](physics_demo/systems/__init__.py) 可以按参数生成[单摆、双摆](agent/physics-simulation/references/systems.md)和[有限体积液体喷射](agent/physics-simulation/references/ballistic-burst.md)场景。电路板模型使用独立的 [PCB 热分析流程](agent/physics-simulation/references/pcb-thermal.md)，需要指定元件功率和板面两侧的对流换热条件。

**求解器如何协作**　[后端指南](agent/physics-simulation/references/solver-routing.md) 介绍了 C11 内核、Python 参考实现和一维滑块解析模型。粒子求解器支持 [DFSPH 液体](docs/fast-cfd.md)、颗粒接触和可选的[粒子自引力](agent/physics-simulation/references/particle-gravity.md)。[弹簧与杆件网络](agent/physics-simulation/references/connections.md)和 [XPBD 三角网格](agent/physics-simulation/references/mesh-modeling.md)可独立运行。[耦合场景](agent/physics-simulation/references/coupling.md)在同一时钟下推进粒子、网格与旋转刚体。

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

### 测量弹簧力

最后一组动图的中间画面里，一根弹簧连接薄片的一角和一个运动的球体。运行这个场景，就能查询每个求解步记录的弹簧力。

```bash
python3 -m physics_demo simulate examples/water_sheet_spring_rigid.json --out runs/sheet
python3 -m physics_demo query runs/sheet --id tether-force
```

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
