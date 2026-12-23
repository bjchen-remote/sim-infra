# Agent Physics

**English** · [简体中文](README.zh-CN.md)

Run a physics experiment from a scene file, render it as an MP4 and query the saved trajectory. Python handles scene construction and analysis. C11 kernels advance the simulation. An AI agent can use the same operations through a structured tool interface.

[Quick start](#quick-start) · [Measurements](#measurements) · [Examples](examples) · [Agent integration](#agent-integration) · [Testing](#testing)

![A figure-eight orbit of three equal masses, a double pendulum tracing its path, and a drop striking a shallow pool and sending beads of water into the air. Each panel has its own clock.](docs/figures/trajectories.gif)

*Three experiments, each with its own clock.* The first two panels trace a [figure-eight orbit](examples/three_body.json) and a [double pendulum](examples/chaotic_double_pendulum.py). In the third, a drop hits a shallow pool. Watch small drops break away from the rim and fall back into the pool. The [native Core Graphics renderer](physics_demo/io/video_render_core.m) (v4) reconstructs the surface from 4,568 simulated particles across 161 frames. The splash plays at 1/40 speed.

## Quick start

The full video workflow runs on **macOS** with **Python 3.9+** and **Xcode Command Line Tools**. The mechanical examples use the Python standard library and compile the native kernels on first use. They require no model account or API key.

```bash
git clone https://github.com/bjchen-remote/phy_engine_demo.git
cd phy_engine_demo
python3 -m physics_demo simulate examples/three_body_queries.json --out runs/orbit
python3 -m physics_demo query runs/orbit --id orbit-bounds
```

Open `runs/orbit/simulation.mp4` to watch the orbit. Run `python3 -m physics_demo inspect runs/orbit` to inspect the saved result. The run directory also contains the normalized scene, execution plan, diagnostics and measurements.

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

## What it can simulate

| Area | Examples |
| --- | --- |
| Gravity and orbits | [Figure-eight motion](examples/three_body.json), softened N-body gravity, radius and separation bounds |
| Constraints and rigid bodies | [Gyroscope precession](examples/gyroscope_precession.json), [coupled springs](examples/coupled_springs.json), ropes, rods and sliders |
| Fluids and granular media | [Liquid presets](examples/liquid_preset_showcase.json), [droplet on a sphere](examples/droplet_sphere.json), [sandcastle erosion](examples/sandcastle_wash.json) |
| Meshes and contact | [Cloth draping](examples/mesh_cloth_drape.json), [ring insertion](examples/mesh_ring_insertion.json) and [soft-body collisions](examples/mesh_soft_collision.json) |
| Coupled systems | [Two-way spring and water interaction](examples/water_spring_reaction.json), liquid contact with supported soft and rigid objects |
| Thermal analysis | [PCB heat spreading](docs/pcb-thermal-design.md), prescribed component powers, convection, steady and transient temperature maps |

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
