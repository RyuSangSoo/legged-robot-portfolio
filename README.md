# legged-robot-portfolio

Videos from my legged-robot research at Myongji University (M.S., 2026).

**Watch all videos in the browser:** https://ryusangsoo.github.io/legged-robot-portfolio/
Click a preview below to open the full video.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/go1_overview.mp4"><img src="previews/go1_overview.gif" width="100%" alt="Go1 overview preview: RL backflip on hardware"></a>
<b>Go1 overview</b> · 1:41<br>
Unitree Go1 Air: Real-to-Sim actuator identification, model-based MPC-QP locomotion, RL walking and dynamic motions (handstand, jump, backflip). Simulation and hardware scenes are labeled.
</td>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/go1_documentary.mp4"><img src="previews/go1_documentary.gif" width="100%" alt="Go1 documentary preview: jump in the calibrated virtual Go1"></a>
<b>Go1 documentary</b> · 2:32<br>
Narrated walkthrough. 3D scenes from the calibrated virtual Go1 are paired with the matching hardware runs.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/go1_thesis_summary.mp4"><img src="previews/go1_thesis_summary.gif" width="100%" alt="Thesis summary preview: RL walking under three randomization conditions"></a>
<b>Go1 M.S. thesis summary</b> · 1:56<br>
Thesis figures with hardware clips: omnidirectional trot (6x), push recovery (3x), RL walking under three domain-randomization conditions, handstand, jump and backflip with simulation insets, pendulum impact test.
</td>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/go1_mpcqp_omnidirectional_trot.mp4"><img src="previews/go1_mpcqp_omnidirectional_trot.gif" width="100%" alt="Model-based omnidirectional trot preview"></a>
<b>Model-based omnidirectional trot</b> · 0:14<br>
SRBD-MPC + Centroidal QP trot on hardware (6x speed) with the estimated top-down path. On-screen labels in Korean.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/go1_push_recovery_reflex_step.mp4"><img src="previews/go1_push_recovery_reflex_step.gif" width="100%" alt="Push recovery preview"></a>
<b>Push recovery with reflex stepping</b> · 0:16<br>
Model-based controller recovering from pushes on hardware (3x speed) with estimated foot placement and capture point. On-screen labels in Korean.
</td>
<td width="50%" valign="top">
<a href="https://ryusangsoo.github.io/legged-robot-portfolio/videos/hexapod_ifac2026_simulation.mp4"><img src="previews/hexapod_ifac2026_simulation.gif" width="100%" alt="Hexapod simulation preview: walking over random step heights"></a>
<b>Hexapod locomotion (IFAC 2026)</b> · 0:49<br>
Simulation only: hexapod walking over random step heights (0.02-0.2 m) and single-leg stance on a 0.2 m step, with tip-position and joint-torque plots.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://youtu.be/NfxzAixp-Jw"><img src="https://i.ytimg.com/vi/NfxzAixp-Jw/hqdefault.jpg" width="100%" alt="Journal manuscript video on YouTube: hexapod in simulation and Go1 Air on hardware"></a>
<b>Contact-aware MPC-QP: hexapod and quadruped (journal manuscript)</b> · 1:29 · YouTube<br>
Hexapod in simulation with a continuous contact confidence (4x and real time), and the same hierarchy on the Go1 Air hardware (6x, 3x). Results include the unfavorable one: more missed touchdowns, mostly short recontacts.
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## Go1 Air (M.S. thesis)

Unitree Go1 Air has no official low-level SDK and no foot force sensor output. I identified interpretable actuator properties from hardware logs (command delay, rotor inertia and damping, joint friction, knee torque transmission efficiency, knee torque-speed limit, gear compliance and backlash) and put them into a calibrated MuJoCo simulator and measurement-based domain randomization.

- Knee position-step reproduction error: 30.10 % -> 1.12 %
- Jump take-off velocity ratio (hardware / simulation): 0.74 -> 0.955
- RL policies on hardware: backflip 9/9 under normal conditions, handstand 16/16, jump 7/7

## Hexapod (IFAC 2026)

S. Ryu, S. Hur, W. Kong, and D. Choi, "Contact-Aware Hierarchical MPC-QP Framework for Hexapod Locomotion," 23rd IFAC World Congress, Busan, Republic of Korea, 2026.

Journal manuscript in preparation (extends the IFAC paper): S. Ryu, J. Hur, W. Kong, and D. Choi, "Contact-Aware Hierarchical MPC-QP Control for Multi-Legged Robots: Hexapod Simulation Evaluation and Quadruped Hardware Implementation." Hexapod results are simulation-only; the quadruped shows hardware feasibility of the common hierarchy.
