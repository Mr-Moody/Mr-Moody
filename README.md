<h1 align="center">Thomas Moody</h1>

<p align="center">
  <b>MEng Robotics &amp; AI @ UCL</b> · London<br>
</p>

<p align="center">
  <a href="https://linkedin.com/in/thomas-moody1"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://thomas-moody.com"><img src="https://img.shields.io/badge/Portfolio-0B5A63?style=for-the-badge" alt="Portfolio"></a>
  <a href="mailto:thomasmoody16@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

# Currently Working On

**🎵 [CodaJam](https://codajam.com)** — the shared screen for live music. Synced charts for the band, lyrics for everyone else.

Bar-accurate notation and a shared clock across every device in the room, designed for less than 10 ms of drift with NTP-style server timestamps rather than relative beat counts. Three surfaces off one monorepo: Expo/React Native for performers, Next.js for the audience display, and a persistent Node WebSocket server doing the sync. Tiered content resolution falls back gracefully from full Guitar Pro tab → chord sheet → timestamped lyrics, so a session never dead-ends on a missing chart.

`Next.js` `Expo` `TypeScript` `Supabase` `Railway` `Upstash` `alphaTab` `Cloudflare`

**🐈 Biorobotics Research @ UCL REBL** — EPSRC-funded work on whisker-based airflow sensing, asking what cheetah whisker density buys you over a domestic cat's. Nine whiskers on magnetic roots, nine MLX90393 magnetometers muxed through a PCA9548, and Ridge regression and 1D-CNN models trained on desk-fan data. Carbon fibre whiskers and wind tunnel tests come next.

---

# Projects

## **[Fine Tuning SmolVLA for MSD Plug Insertion on Franka Panda](https://github.com/Mr-Moody/SmolVLA-Testing)**

<p align="left">
  <img src="assets/gifs/smolvla_franka.gif" alt="SmolVLA deployed on Franka Panda for MSD plug insertion" width="400"/>
</p>

Unified pipeline for collecting, labelling, converting and training robot demonstration data across SmolVLA, Pi0, Pi0.5 and ACT. Extended with Qwen3-VL offline phase annotation. Industrial project with Extend Robotics.<br>

`Python` `PyTorch` `VLA`


## **[NeMo-Ray - EE 4G Coverage & Resilience Digital Twin](https://github.com/Harrishayy/NeMo-Ray)** 🏆

<p align="left">
  <img src="assets/gifs/NeMo-Ray_overview.gif" alt="NeMo-Ray rendering ray traced 4G network services" width="400"/>
</p>
Winner, NVIDIA Hack for Impact. RF propagation modelling for the UK Emergency Services Network using Sionna RT and Nemotron.
<br>

<sub>`Sionna RT` `Nemotron` `Python`</sub>


## **MarshGazers - Autonomous Rover** 🏆

<p align="left">
  <img src="assets/gifs/MarshGazers_Rover.gif" alt="MarshGazers Rover Deployed at Airbus Mars Yard for UKSEDS Olympus Rover Trials" width="400"/>
</p>
Best Critical Design Review, UKSEDS Olympus Rover Trials (Advanced Stream). Autonomy Engineer in 2025/26, Team Lead for 2026/27. I built most of the navigation and autonomy, in ROS 2 on a Jetson Orin Nano, with micro-ROS on the team's custom STM32 control PCB.

<p></p>

- **Full-mission autonomy:** 15-step py_trees_ros behaviour tree that finds a flag, collects a sample, climbs a ramp, aligns on an AprilTag to deposit, and returns home, with per-step retries, safe halting and live step-jumping.
- **Perception:** depth plane fitting + IMU incline sensing for ramp detection, and AprilTag-corrected localisation using a teammate's tag detector.
- **Navigation & estimation:** LiDAR-ICP SLAM (RTAB-Map), SmacPlanner2D + MPPI, depth-camera obstacle segmentation tuned to catch rocks and 30° slopes without flagging sand dunes; EKF fusing wheel odometry with two IMUs.
- **Hardware integration:** micro-ROS over UART to STM32, a Jetson device-tree fix for a UART DMA bug, Fast DDS/Zenoh distributed setup; full Gazebo twin of the Airbus Mars Yard modelled in Blender.

<sub>`ROS2 Humble` `Nav2` `py_trees` `RTAB-Map` `micro-ROS` `STM32` `Gazebo` `AprilTag`</sub>


## [Inverted Pendulum Balancing Robot](https://github.com/kishan-grewal/inverted-pendulum-cart)

<p align="left">
  <img src="assets/gifs/inverted_pendulum_disturbance.gif" alt="Inverted Pendulum Disturbance Demo" width="400"/>
</p>

Custom-built cart to stabilise an inverted pendulum.

<sub>`LQR` `Kalman Filter` `C++` `Arduino Giga R1`</sub>

<br>

<!-- <details>
<summary><b>Control systems &amp; hardware →</b></summary>

<br>

**Inverse Pendulum Balancing Robot** — Stabilised a free-flowing inverted pendulum on a four-motor cart. Kalman filter state estimation from pendulum and motor encoders, LQR and pole placement control with cascaded velocity-tracking PIDs. Designed a custom PCB in Fusion Electronics to convert 5V differential encoder signals to 3.3V single-ended so the Arduino Giga R1 could read them safely.

**Extend Robotics** — Built a VLA policy training pipeline end to end (teleoperation → cleaning → annotation → training → deployment) onto a Franka Emika Panda 7, fine-tuning SmolVLA, ACT and Pi0 for high-precision electrical plug insertion. Integrated safety tooling including a deadman's switch and bounded operating envelope.

**MathWorks Minidrone Competition** — State-flow control for a simulated Parrot Minidrone: image masking and Hough transform for line detection, take-off/follow/land state transitions.

**Smart Green Island Makeathon** — With MathWorks and Krones, automated a 6DoF igus arm across vacuum forming, drying and waxing stations for plant-fibre cup manufacturing.

</details> -->

---

### Toolkit

**Languages**  Python · C · C++ · C# · TypeScript · JavaScript · MATLAB

**Robotics**  ROS2 Humble · micro-ROS · Nav2 · Gazebo · Isaac Sim/Lab · Webots · Simulink · PID · LQR · MPC · MPPI · Kalman filtering

**ML**  PyTorch · SmolVLA · ACT · Pi0 · OpenCV · scikit-learn · NumPy · Pandas

**Software**  Next.js · React · Expo · Supabase · Railway · Vercel · Upstash · Docker · Git

**Hardware**  KiCad · Fusion 360 · PCB design · STM32 · Arduino · Jetson · 3D printing · soldering

---

<p align="center">
  <sub>MEng Robotics and AI, UCL · Predicted First · Open to 2027 internships and research collaboration</sub>
</p>
