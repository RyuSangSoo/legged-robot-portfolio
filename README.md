# legged-robot-portfolio

Videos from my legged-robot research at Myongji University (M.S., 2026).

**Watch in the browser:** https://ryusangsoo.github.io/legged-robot-portfolio/

| Video | Length | What it shows |
|---|---|---|
| [Go1 overview](videos/go1_overview.mp4) | 1:41 | Unitree Go1 Air: Real-to-Sim actuator identification, model-based MPC-QP locomotion, RL walking and dynamic motions (handstand, jump, backflip). Simulation and hardware scenes are labeled. |
| [Go1 documentary](videos/go1_documentary.mp4) | 2:32 | Narrated walkthrough. 3D scenes from the calibrated virtual Go1 are paired with the matching hardware runs. |
| [Go1 M.S. thesis summary](videos/go1_thesis_summary.mp4) | 1:56 | Thesis figures with hardware clips: omnidirectional trot (6x), push recovery (3x), RL walking under three domain-randomization conditions, handstand, jump and backflip with simulation insets, pendulum impact test. |
| [Model-based omnidirectional trot](videos/go1_mpcqp_omnidirectional_trot.mp4) | 0:14 | SRBD-MPC + Centroidal QP trot on hardware (6x speed) with the estimated top-down path. On-screen labels in Korean. |
| [Push recovery with reflex stepping](videos/go1_push_recovery_reflex_step.mp4) | 0:16 | Model-based controller recovering from pushes on hardware (3x speed) with estimated foot placement and capture point. On-screen labels in Korean. |
| [Hexapod locomotion (IFAC 2026)](videos/hexapod_ifac2026_simulation.mp4) | 0:49 | Simulation only: hexapod walking over random step heights (0.02-0.2 m) and single-leg stance on a 0.2 m step, with tip-position and joint-torque plots. |

## Go1 Air (M.S. thesis)

Unitree Go1 Air has no official low-level SDK and no foot force sensor output. I identified interpretable actuator properties from hardware logs (command delay, rotor inertia and damping, joint friction, knee torque transmission efficiency, knee torque-speed limit, gear compliance and backlash) and put them into a calibrated MuJoCo simulator and measurement-based domain randomization.

- Knee position-step reproduction error: 30.10 % -> 1.12 %
- Jump take-off velocity ratio (hardware / simulation): 0.74 -> 0.955
- RL policies on hardware: backflip 9/9 under normal conditions, handstand 16/16, jump 7/7

## Hexapod (IFAC 2026)

S. Ryu, S. Hur, W. Kong, and D. Choi, "Contact-Aware Hierarchical MPC-QP Framework for Hexapod Locomotion," 23rd IFAC World Congress, Busan, Republic of Korea, 2026.
