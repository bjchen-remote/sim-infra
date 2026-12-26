# Agent Physics

**English** · [简体中文](README.zh-CN.md)

Simulate a three-body orbit, drop water onto a spring-mounted sheet or track heat spreading across a circuit board. Build scenes in Python or JSON, render a video and query the recorded motion. An AI agent can use the same experiments through a structured tool interface.

[Gallery](#simulation-gallery) · [Quick start](#quick-start) · [Scene index](#scene-index) · [Measurements](#measurements) · [Agent integration](#agent-integration) · [Testing](#testing)

## Simulation gallery

![Three bodies following a figure-eight orbit, a chaotic double pendulum and droplets breaking away from a splash.](docs/figures/trajectories.gif)

*Orbits, chaos and free surfaces.* Follow the [three bodies](examples/three_body.json) along one shared path and compare their motion with the [double pendulum](examples/chaotic_double_pendulum.py). The splash plays at 1/40 speed. The [native Core Graphics renderer](physics_demo/io/video_render_core.m) (v4) reconstructs the liquid surface from 4,568 simulated particles.

![A gyroscope precesses about its pivot, two spring-coupled masses exchange motion and cloth settles over a sphere.](docs/figures/mechanics.gif)

*Rotation, vibration and deformation.* Watch the axis of the [gyroscope](examples/gyroscope_precession.json) sweep around the pivot. The two traces show displacement from equilibrium for the [coupled masses](examples/coupled_springs.json). As the [cloth](examples/mesh_cloth_drape.json) settles over the sphere, the largest sampled edge strain reaches **1.69%**.

![Water flows around a sandcastle, a water drop bends a tethered sheet, and two components warm a printed circuit board.](docs/figures/interactions.gif)

*Contact and heat transfer.* Water moves grains at the foot of a [sandcastle](examples/sandcastle_wash.json). In the [tethered sheet](examples/water_sheet_spring_rigid.json) experiment, the spring force reaches **6.97 N**. On the right, two components dissipate 3.3 W in total. The [board model](toolboxes/physics/pcb_thermal_demo.json) starts at 25 °C and reaches a peak of **75.3 °C** after 120 s.

Each panel has its own clock. The temperature map uses a fixed 25–80 °C scale. Measurements come from the solver outputs.

## Quick start

The full video workflow runs on **macOS** with **Python 3.9+** and **Xcode Command Line Tools**. The mechanical examples use the Python standard library and compile the native kernels on first use. They require no model account or API key.

```bash
git clone https://github.com/bjchen-remote/phy_engine_demo.git
cd phy_engine_demo
python3 -m physics_demo simulate examples/three_body_queries.json --out runs/orbit
python3 -m physics_demo query runs/orbit --id orbit-bounds
```

Open `runs/orbit/simulation.mp4` to watch the orbit. Run `python3 -m physics_demo inspect runs/orbit` to inspect the saved result. The run directory also contains the normalized scene, execution plan, diagnostics and measurements.

## Scene index

The [examples directory](examples) contains 45 JSON scenes and one Python experiment. To try another JSON scene, replace the input path in the quick start and choose a fresh output directory. To query a quantity later, include it in the scene’s `queries` list before running.

| Area | Experiments |
| --- | --- |
| Gravity and orbits | [Figure-eight orbit](examples/three_body.json) · [Separation and orbital bounds](examples/three_body_queries.json) · [Self-gravitating drops](examples/self_gravitating_liquid.json) |
| Pendulums and constraints | [Rigid rod](examples/rod_pendulum.json) · [Chaotic double pendulum](examples/chaotic_double_pendulum.py) · [Slack rope catching a mass](examples/rope_catch.json) · [Sliders on a rail](examples/sliders_separate.json) |
| Springs and oscillations | [Free oscillation](examples/spring_oscillator.json) · [Damped oscillator](examples/damped_spring.json) · [Coupled oscillators](examples/coupled_springs.json) · [Traveling disturbance](examples/spring_chain.json) · [Spring pendulum](examples/spring_pendulum.json) |
| Rigid body dynamics | [Gyroscopic precession](examples/gyroscope_precession.json) · [Torque-free tumbling](examples/torque_free_tumble.json) · [Spring-suspended rigid body](examples/spring_rigid_pendulum.json) |
| Drop impact and spreading | [Flat surface](examples/droplet_ground.json) · [Spread radius](examples/droplet_radius_query.json) · [Pool impact](examples/droplet_pool.json) · [Sphere impact](examples/droplet_sphere.json) · [Finer sampling](examples/high_detail_droplet_sphere.json) · [Sphere above a pool](examples/cosmetic_hero_splash.json) |
| Free surfaces and material presets | [Liquid comparison](examples/liquid_preset_showcase.json) · [Moving water mass](examples/water_blob.json) · [Zero-gravity collision](examples/zero_g_droplet_collision.json) · [Three-drop coalescence](examples/microgravity_three_drops.json) · [Pouring into a glass](examples/product_pour_tumbler.json) |
| Driven flow and obstacles | [Timed jet](examples/geyser.json) · [Fountain through a hoop](examples/fountain_hoop.json) · [Vortex](examples/whirlpool.json) · [Obstacle course](examples/water_obstacle_course.json) · [Bridge piers](examples/flood_bridge_piers.json) · [Water striking a vehicle](examples/vehicle_wading_splash.json) |
| Granular media | [Radial pulse](examples/sand_blast.json) · [Sandcastle wash](examples/sandcastle_wash.json) · [Wave hitting twin towers](examples/sand_sculpture_wave.json) |
| Cloth and soft contact | [Draped cloth](examples/mesh_cloth_drape.json) · [Soft body drop](examples/mesh_soft_drop.json) · [Body collision](examples/mesh_soft_collision.json) · [Plug through a flexible ring](examples/mesh_ring_insertion.json) |
| Meshes from shapes | [Extruded image silhouette](examples/mesh_image_extrusion.json) · [Five-lobed soft body](examples/mesh_imagined_shape.json) |
| Fluid and solid coupling | [Spring without a collision surface](examples/ghost_spring_water.json) · [Elastic tube](examples/solid_spring_water.json) · [Spring-mounted ball](examples/water_spring_reaction.json) · [Flexible sheet](examples/water_soft_sheet.json) · [Sheet tethered to a rigid body](examples/water_sheet_spring_rigid.json) |
| Board heat transfer | [Two-component board](toolboxes/physics/pcb_thermal_demo.json) · [Steady and transient conduction](docs/pcb-thermal-design.md) · [Thermal solver](toolboxes/physics/pcb_thermal.py) |

**Build your own experiment.** The [system builders](physics_demo/systems/__init__.py) generate scenes for [single and double pendulums](agent/physics-simulation/references/systems.md) and [finite liquid bursts](agent/physics-simulation/references/ballistic-burst.md). The board model uses the separate [PCB workflow](agent/physics-simulation/references/pcb-thermal.md) with prescribed component powers and convection on both faces.

**How the solvers fit together.** The [backend guide](agent/physics-simulation/references/solver-routing.md) covers the C11 kernels, the Python reference implementation and the analytic slider model. The particle solver combines [DFSPH for liquids](docs/fast-cfd.md) with granular contact and optional [particle self-gravity](agent/physics-simulation/references/particle-gravity.md). [Spring and rod networks](agent/physics-simulation/references/connections.md) and [XPBD triangle meshes](agent/physics-simulation/references/mesh-modeling.md) can run independently. [Coupled scenes](agent/physics-simulation/references/coupling.md) advance particles, meshes and rotating bodies on a shared clock.

## Measurements

**How close do the bodies come to one another?** The [orbit example](examples/three_body_queries.json) checks the distance between every pair at each recorded solver step. In a local run, the closest pair came within **0.691 m** over 6.3259 seconds.

| Quantity | Observed over 1,267 samples | Requested bound |
| --- | ---: | ---: |
| Minimum pair distance | 0.6905 m | ≥ 0.2 m |
| Maximum distance from the center of mass | 1.0810 m | ≤ 1.5 m |
| Maximum relative energy drift | 1.88 × 10⁻⁶ | Conservation diagnostic |

The query returned `criteria_satisfied` for this window. The calculation leaves long-term orbital stability open. To examine the distance between bodies A and B over time, run `python3 -m physics_demo query runs/orbit --id pair-distance`.

### Try two more experiments

```bash
PYTHONPATH=. python3 examples/chaotic_double_pendulum.py --out runs/double-pendulum
python3 -m physics_demo simulate examples/droplet_ground.json --out runs/water-drop
```

- **Double pendulum.** The eight-second example reports energy drift and rod-length error. The [accuracy tests](tests/test_pendulum_accuracy.py) compare the Cartesian constraint solver with independent equations in angular coordinates and check convergence under time-step refinement.
- **Drop impact.** The [flat-ground example](examples/droplet_ground.json) starts with a 3 mm radius drop at rest, 15 mm above the floor. For the splash above, we used a [pool](examples/droplet_pool.json) with a 2.4 mm water layer and a 3.45 mm radius drop moving down at 0.53 m/s. Compared with the flat-ground example, we lowered the model’s `surface_tension` from `10` to `0.35` and `water_adhesion` from `220` to `18`, keeping `viscosity` at `0.03`.

### Measure a spring force

In the center panel of the last animation, a spring connects one corner of the sheet to a moving sphere. Run the scene and query the force recorded at each solver step.

```bash
python3 -m physics_demo simulate examples/water_sheet_spring_rigid.json --out runs/sheet
python3 -m physics_demo query runs/sheet --id tether-force
```

## Agent integration

An external agent translates a request into a scene. It can start with an example or assemble entities, constraints, materials, force fields and measurements directly. The simulator validates the scene, estimates cost and returns artifacts that the agent can inspect.

```bash
python3 -m physics_demo tool '{"tool":"physics_capabilities","arguments":{}}'
```

- **Direct integration.** Register the [tool definitions](agent/tools.json) and [simulation skill](agent/physics-simulation/SKILL.md). The [agent guide](docs/agent-guide.md) covers scene validation, parameter changes and result queries.
- **Standalone integration.** Supply a task directory and resource limits through the [physics toolbox](toolboxes/physics/README.md) and [task protocol](toolboxes/PROTOCOL.md). The prebuilt toolbox targets Apple Silicon. Running tasks retain their selected module versions.
- **PCB analysis.** The [thermal workflow](agent/physics-simulation/references/pcb-thermal.md) exposes `pcb_example`, `pcb_validate`, `pcb_prepare`, `pcb_inspect` and `pcb_query`. Thermal video export also requires `ffmpeg`.

### Optional image-to-3D workflow

On Apple Silicon, the [local modeling backend](toolboxes/modeling_flow/README.md) uses Hunyuan3D-2mini with MLX and optional U2Net foreground removal. Install the weights separately. A single image can produce a rotating H.264 preview, raw and display meshes in GLB and OBJ, and a record of the processing steps.

The [composed pipeline](toolboxes/pipeline/README.md) keeps the original geometry. Its default cleanup removes small detached components under conservative bounds. The optional `surface` mode also smooths eligible vertices. A turntable shows geometry only. Hidden surfaces are estimates, and a physical experiment needs explicit scale and material assumptions.

See [modeling research](docs/modeling-flow-research.md), [Mac validation](docs/modeling-flow-validation.md), [surface cleanup limits](docs/modeling-surface-cleanup-validation.md) and [host integration](toolboxes/pipeline/HOST-INTEGRATION.md).

## Current scope

The engine accepts computation budgets of 1–300 seconds. Runtime depends on the scene, resolution and hardware. Liquids and sand prioritize visual feedback. Material presets approximate behavior, and soft-body and coupling models use simplified physics.

Direct engine calls default to `strict` validation. The standalone toolbox defaults to `visual` for video requests. Check the numerical diagnostics before interpreting measurements. The [capability reference](agent/physics-simulation/references/capability-boundaries.md) lists the limits of each model.

## Testing

Run the four pendulum checks from the repository root.

```bash
python3 -m unittest discover -s tests -p 'test_pendulum_accuracy.py' -v
```

For the full suite, install the test dependencies in a virtual environment.

```bash
python3 -m pip install jsonschema PyYAML
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s toolboxes/tests -v
python3 toolboxes/build_physics.py --check
```

The [architecture guide](docs/architecture.md) describes the system. The [source map](ARCHITECTURE.md) connects the [native kernels](physics_demo/core/native/README.md), Python interfaces and generated release files. See [benchmarks](benchmarks) for timing and refinement experiments.

The [toolbox manifest](toolboxes/physics/toolbox.json) identifies the physics 1.5.0 source candidate. The [release notes](docs/release-1.5.0.md) describe pipeline 0.4.0 and the validation record. The [Python package](pyproject.toml) follows its own version history.

## License

[MIT](LICENSE). Please include a reproducible scene when [reporting an issue](https://github.com/bjchen-remote/phy_engine_demo/issues).
