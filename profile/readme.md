<p align="center"><img src="https://raw.githubusercontent.com/Hyperspawn/dropbear_carapace/main/versions/lineup_hero.jpg" width="100%" alt="Dropbear in four design languages"></p>

# Hyperspawn

### Humanoids you can build, understand, and make your own.

We are building **Dropbear**: an open, 3D-printed, full-size humanoid, from its CAD to its trained policies. Start
with a part on your workbench or a robot in simulation. Explore how it works, change something, and share what you
learn.

**[Meet Dropbear →](https://github.com/Hyperspawn/Dropbear)** · [Open the build platform](https://hyperspawn.org/platform) ·
[Try the simulator](https://hyperspawn.org/sim) · [Dropbear v2 release](https://github.com/Hyperspawn/Dropbear/releases/tag/v2)

| Build it | Simulate it | Train it | Control it | Watch it |
|---|---|---|---|---|
| [Hardware](https://github.com/Hyperspawn/dropbear_hardware) · [printables](https://github.com/Hyperspawn/dropbear_printables) · [BOM](https://github.com/Hyperspawn/dropbear_bom) · [build guide](https://github.com/Hyperspawn/dropbear_docs) | [All simulators](https://github.com/Hyperspawn/dropbear_sim) · [URDF](https://github.com/Hyperspawn/dropbear_urdf) · [MuJoCo](https://github.com/Hyperspawn/dropbear_mjcf) | [Whole-body control](https://github.com/Hyperspawn/dropbear-wbc) · [motions](https://github.com/Hyperspawn/dropbear_motions) · [locomotion](https://github.com/Hyperspawn/dropbear-locomotion) | [Motors](https://github.com/Hyperspawn/myactuator-can) · [firmware](https://github.com/Hyperspawn/dropbear_firmware) · [teleop](https://github.com/Hyperspawn/dropbear_teleop) | [Media](https://github.com/Hyperspawn/dropbear_media) · [body panels](https://github.com/Hyperspawn/dropbear_carapace) |

## Dropbear v2: the final actuators (November 2026)

Every leg joint and most arm joints get a MyActuator V4 motor (10 X8-120, 4 X10-200, 4 X6-60), sized from what 17
recorded motions ask of each joint, then fitted into the CAD with every bracket re-made and checked with finite
elements. [Why each motor](https://github.com/Hyperspawn/Dropbear/blob/main/versions/v2/README.md) ·
[the engineering](https://github.com/Hyperspawn/dropbear_cad) · [the parts to make](https://github.com/Hyperspawn/dropbear_printables/tree/main/v2).
Nothing in v2 has run on the robot yet: these are CAD and simulation results.

## The lab, in numbers

| | |
|---|---|
| CAD | 630 parts, 27 closed kinematic loops, 3 hardware versions ([v1, v1.1, v2](https://github.com/Hyperspawn/Dropbear/tree/main/versions)) |
| Engineering | every changed part checked with finite elements and through 17 recorded motions ([dropbear_cad](https://github.com/Hyperspawn/dropbear_cad)) |
| Body panels | 16 versions, 4 design languages, one tagged commit each ([dropbear_carapace](https://github.com/Hyperspawn/dropbear_carapace)) |
| Motions | 138 clips on Dropbear's own body ([dropbear_motions](https://github.com/Hyperspawn/dropbear_motions)) |
| Policies | trained walkers and motion trackers, with their recipes ([dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc)) |
| Build guide | 90 steps, every part, generated from the CAD ([dropbear_docs](https://github.com/Hyperspawn/dropbear_docs)) |

## Every repository

<details><summary>Open the map</summary>

**Dropbear**: The robot, its versions and where to start.

| Repo | What it is |
|---|---|
| [Dropbear](https://github.com/Hyperspawn/Dropbear) | An open, 3D-printed humanoid robot, from CAD to trained policies. |
| [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs) | The Dropbear build guide and lab notebook: every part, every step, every version. |

**Hardware**: CAD, printed parts, BOM, electronics and firmware.

| Repo | What it is |
|---|---|
| [dropbear_hardware](https://github.com/Hyperspawn/dropbear_hardware) | Dropbear's master CAD: the full assembly and every subassembly, v2 in front, v1 behind. |
| [dropbear_cad](https://github.com/Hyperspawn/dropbear_cad) | The engineering pipeline behind Dropbear v2: fit any actuator, re-make its brackets, check strength and motion. |
| [dropbear_carapace](https://github.com/Hyperspawn/dropbear_carapace) | Generative body panels for Dropbear: four design languages, sixteen versions. |
| [dropbear_printables](https://github.com/Hyperspawn/dropbear_printables) | Every 3D-printed part of Dropbear, as STL and print plates, with print settings. |
| [dropbear_bom](https://github.com/Hyperspawn/dropbear_bom) | Bill of materials for each Dropbear version, with cost and sourcing. |
| [dropbear_electronics](https://github.com/Hyperspawn/dropbear_electronics) | Dropbear's power and communication: 48 V supply, battery, distribution, CAN buses and IDs. |
| [dropbear_firmware](https://github.com/Hyperspawn/dropbear_firmware) | Firmware for Dropbear's motor control boards: ESP32 CAN bridge and motor utilities. |
| [Dropbear-Neck-Assembly](https://github.com/Hyperspawn/Dropbear-Neck-Assembly) | Dropbear's six-axis Stewart-platform neck and head. |
| [dropbear-feet](https://github.com/Hyperspawn/dropbear-feet) | Dropbear's feet, with pressure sensing. |

**Actuators**: The motors: drivers, selection, benches.

| Repo | What it is |
|---|---|
| [myactuator-can](https://github.com/Hyperspawn/myactuator-can) | Drop-in driver and diagnostics toolkit for the MyActuator motors in Dropbear. |
| [dropbear_actuators](https://github.com/Hyperspawn/dropbear_actuators) | Which motor goes in which joint of Dropbear, and why: datasheets, models, recorded demand. |
| [actuator-testbench](https://github.com/Hyperspawn/actuator-testbench) | Bench tests for Dropbear's actuators: endurance, load and torque curves. |

**Simulation**: Robot models for Isaac Lab, MuJoCo, Gazebo, RViz and ROS 2.

| Repo | What it is |
|---|---|
| [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim) | Every Dropbear simulation in one place: pick your simulator. |
| [dropbear_urdf](https://github.com/Hyperspawn/dropbear_urdf) | Dropbear robot descriptions (URDF) for every hardware version. |
| [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf) | Dropbear in MuJoCo: models with datasheet motors, scenes and demos. |
| [dropbear_rviz](https://github.com/Hyperspawn/dropbear_rviz) | Dropbear in RViz: the robot model with joint sliders. |
| [dropbear_gazebo](https://github.com/Hyperspawn/dropbear_gazebo) | Dropbear in Gazebo with ros2_control. |
| [dropbear_ros](https://github.com/Hyperspawn/dropbear_ros) | The ROS 2 workspace for Dropbear: messages, hardware interface, control, safety. |
| [hyperspawn_isaacstack](https://github.com/Hyperspawn/hyperspawn_isaacstack) | The 2025 Isaac Sim stack for Dropbear. |
| [dropbear_isaac](https://github.com/Hyperspawn/dropbear_isaac) | Dropbear v1 training in Isaac Sim and Isaac Lab (2025). |
| [dropbear_rl](https://github.com/Hyperspawn/dropbear_rl) | Dropbear v1 reinforcement-learning experiments (2025). |

**Learning and control**: Training, policies, teleop and the control stack.

| Repo | What it is |
|---|---|
| [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc) | Whole-body control for Dropbear: simulation, training and trained policies. |
| [dropbear_motions](https://github.com/Hyperspawn/dropbear_motions) | Dropbear's motion library and the tools that retarget human motion onto it. |
| [dropbear-locomotion](https://github.com/Hyperspawn/dropbear-locomotion) | COM-guided Dropbear locomotion in Isaac Lab. |
| [dropbear-research](https://github.com/Hyperspawn/dropbear-research) | Dropbear locomotion research: checkpoints, evaluation and reward design. |
| [dropbear_control](https://github.com/Hyperspawn/dropbear_control) | Dropbear's control stack: motor library, contracts, GR00T, Isaac Lab and Newton bridges. |
| [dropbear_teleop](https://github.com/Hyperspawn/dropbear_teleop) | Full-body teleoperation of Dropbear from a Meta Quest. |
| [dropbear_sim2real](https://github.com/Hyperspawn/dropbear_sim2real) | Dropbear's digital twin: motor models, calibration and every sim-to-real finding. |
| [dropbear_testing](https://github.com/Hyperspawn/dropbear_testing) | Benchmarks for Dropbear policies and builds: pushes, terrain, loads, motion fidelity. |
| [llm-control](https://github.com/Hyperspawn/llm-control) | Language to motion for Dropbear: type a sentence, the robot moves. |

**Media and lab**: 3D models, renders, films and lab equipment.

| Repo | What it is |
|---|---|
| [dropbear_crane](https://github.com/Hyperspawn/dropbear_crane) | A 200 kg rolling gantry that hangs Dropbear at chest height for testing. |
| [dropbear_media](https://github.com/Hyperspawn/dropbear_media) | The Dropbear press kit: renders, logos, films and review boards. |
| [dropbear_blender](https://github.com/Hyperspawn/dropbear_blender) | Dropbear's rigged 3D model, scenes and render scripts. |

</details>

Large files live on Hugging Face: [Hyperspawn](https://huggingface.co/Hyperspawn) (policies, motions, CAD, panels).

## Use and licence

Everything here is open for **noncommercial** use, sharing and remixing: code under PolyForm Noncommercial 1.0.0,
everything else under CC BY-NC-SA 4.0. Commercial use needs a license from Hyperspawn: see
[COMMERCIAL.md](https://github.com/Hyperspawn/.github/blob/main/COMMERCIAL.md). "Dropbear" and "Hyperspawn" are
trademarks.

Contributions are welcome: a build photo, a better part, a reproduced experiment. See
[CONTRIBUTING.md](https://github.com/Hyperspawn/.github/blob/main/CONTRIBUTING.md).
