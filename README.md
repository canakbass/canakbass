<div align="center">

<img src="assets/header.svg" width="100%" alt="Can Akbaş: Mechatronics &amp; Software Engineering · Embedded AI · Computer Vision"/>

<a href="https://github.com/canakbass">
  <img src="assets/typing.svg" alt="Running ML on microcontrollers and Jetson-class hardware"/>
</a>

<br/>

<a href="https://www.linkedin.com/in/canakbas/"><img src="https://img.shields.io/badge/in-LinkedIn-0A66C2?style=flat-square" alt="LinkedIn"/></a>
<a href="mailto:hcanakbas0@gmail.com"><img src="https://img.shields.io/badge/Email-hcanakbas0%40gmail.com-C0392B?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Istanbul-Turkey-1e2a4a?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
<img src="https://img.shields.io/badge/Open%20to-Spring%202027%20internship-2ea44f?style=flat-square" alt="Open to internship"/>

</div>

---

### 👋 About me

I'm a double-major **Mechatronics** (GPA 3.94) and **Software Engineering** (GPA 3.89) student at Manisa Celal Bayar University. I work where machine learning meets real hardware: taking a model that works on a GPU and making it run, in real time, on an **ESP32, STM32 or Jetson Nano**.

- 🔧 **Focus:** Edge AI / TinyML, computer vision for robotics, model compression (INT8 quantization, pruning)
- 🔬 **How I work:** leak-free evaluation, pre-registered decision rules, and papers whose numbers are regenerated from raw result files by a script, including the experiments that *didn't* work
- 📡 **Now:** senior design project on WiFi CSI activity recognition with a low-cost 2× ESP32 sensing rig
- 🎯 **Looking for:** a 14-week mandatory internship (İME) in **Spring 2027** in embedded AI / computer vision, open to relocation anywhere in Turkey

---

### ⚡ Featured: Edge & Embedded AI

<table>
<tr>
<td width="50%" valign="top">

#### 🚀 [Safe Real-Time Trajectory Planner](https://github.com/canakbass/Safe-Real-Time-Trajectory-Generation)
<a href="https://github.com/canakbass/Safe-Real-Time-Trajectory-Generation"><img src="https://github.com/canakbass/Safe-Real-Time-Trajectory-Generation/raw/main/results/demo_v5_dynamic_4view.gif" width="100%" alt="Trajectory planner demo"/></a>

Spacecraft motion planner in simulation: an egocentric **PointNet** proposes the path, and a repair step based on **artificial potential fields** pushes it out of obstacles.

**~2.7 ms** median per plan on a Raspberry Pi 5 (APF alone: ~12.5 ms), ~1 ms on a laptop CPU · collision-free in **99.5 %** of 200 test scenes · **~1 MB** model

<sub>PyTorch · PointNet · APF</sub>

</td>
<td width="50%" valign="top">

#### 🌀 [PMSM Virtual Sensor](https://github.com/canakbass/pmsm-virtual-sensor)
<a href="https://github.com/canakbass/pmsm-virtual-sensor"><img src="https://github.com/canakbass/pmsm-virtual-sensor/raw/main/results/tracking.png" width="100%" alt="Virtual sensor tracking"/></a>

Estimates motor **speed and torque** from d/q-axis currents and voltages, with no encoder and no torque transducer. Six model families benchmarked on accuracy *and* on-device cost; the Optuna-tuned winner ships as dependency-free C.

**48 KB** of dependency-free C source (≈10 KB compiled for an **ESP32**) · torque MAE 0.14 Nm on a random row split of bench data; the README explains why unseen sessions will be harder

<sub>TinyML · scikit-learn · PyTorch · Optuna · m2cgen · Embedded C</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚜 [Zero-LiDAR Autonomous UGV (TEKNOFEST 2026)](https://github.com/canakbass/UGV-Without-Lidar-Sensor)
<a href="https://github.com/canakbass/UGV-Without-Lidar-Sensor"><img src="https://github.com/canakbass/UGV-Without-Lidar-Sensor/raw/main/docs/assets/system_hud_preview.png" width="100%" alt="UGV telemetry HUD"/></a>

Autonomy stack for an unmanned ground vehicle that navigates **without LiDAR**, developed and tested in simulation: camera-based perception, a 10-stage mission state machine and a **Unity digital twin** of the competition course, plus draft ESP32 motor firmware. I led software for the 3-person team.

<sub>ROS 2 · OpenCV · Unity 3D · ESP32 / PlatformIO · React telemetry</sub>

</td>
<td width="50%" valign="top">

#### 🎮 [Unity MCP Bridge](https://github.com/canakbass/unity-mcp)
<a href="https://github.com/canakbass/unity-mcp"><img src="https://github.com/canakbass/unity-mcp/raw/main/docs/build-demo.gif" width="100%" alt="Unity MCP demo"/></a>

Drive the Unity Editor from any MCP client: build scenes, wire components, write scripts and fix their compile errors, and check the result through screenshots. Designed for low token cost.

**52 tools** in selectable groups (core set: ~3.1k vs ~8.8k tokens) · one C# file + Node

<sub>C# · Node.js · Model Context Protocol · Unity Editor</sub>

</td>
</tr>
</table>

---

### 🔬 Research: code and data behind the papers

| Project | Question | What it shows |
|---|---|---|
| [**koopman-intergrid-collapse**](https://github.com/canakbass/koopman-intergrid-collapse) | Do linear Koopman autoencoders really learn the dynamics between their training time steps? | They can match an oracle on the training grid while being **90–958× worse off-grid**, with nothing on-grid to detect it. Diagnostics plus a fix: multi-rate spectral lifting. |
| [**dissipative-shift**](https://github.com/canakbass/dissipative-shift) | Under blur- and fog-like corruptions, how much of the accuracy drop is fixable and how much is information that is gone? | Separates avoidable from unavoidable error. Pre-registered decision rules, CIFAR-10-C and ImageNet experiments, and a script that checks every number in the paper against the result files. |
| [**phycsi-meta**](https://github.com/canakbass/phycsi-meta) | Does WiFi CSI activity recognition transfer to new rooms? *(senior design)* | Leak-free leave-one-environment-out evaluation, record-level leakage found in a public benchmark's official split, and a 2× ESP32 CSI capture rig. |
| [**biohub-cell-tracking**](https://github.com/canakbass/biohub-cell-tracking) | Detect and track dividing cells in 3D+time embryo microscopy (Kaggle). | 3D ConvNeXt U-Net + physics-aware linking, **LB 0.863** on unseen embryos, plus an honest log of which local gains did *not* generalize. |

---

### 💼 Experience

| Role | Where | When |
|---|---|---|
| **AI Engineering Intern**: TinyML model compression (INT8, pruning); rebuilt an n8n automation as a custom server, **3.7 s → 1.2 s** end-to-end | Marithen, Manisa | 06/2026 – 08/2026 |
| **Scholar & Technical Mentor**: weekly robotics & coding workshops for 50+ students; TEKNOFEST team advising; competition judge | T3 Foundation, Manisa | 01/2026 – present |
| **Software Intern**: JavaScript module optimization, Git-based team workflow | LTA Technologies, Izmir | 08/2025 – 09/2025 |

---

### 🛠️ Tech stack

**Embedded & Edge**<br/>
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson%20Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white)
![TinyML](https://img.shields.io/badge/TinyML%20%C2%B7%20INT8%20%C2%B7%20Pruning-555555?style=flat-square)
![UART/SPI/I2C](https://img.shields.io/badge/UART%20%C2%B7%20SPI%20%C2%B7%20I2C-555555?style=flat-square)

**Machine Learning & Vision**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)
![Optuna](https://img.shields.io/badge/Optuna-2C5BB4?style=flat-square)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

**Robotics & Simulation**<br/>
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![SolidWorks](https://img.shields.io/badge/SolidWorks-DA291C?style=flat-square&logo=dassaultsystemes&logoColor=white)
![Ansys](https://img.shields.io/badge/Ansys-FFB71B?style=flat-square&logo=ansys&logoColor=black)
![TIA Portal](https://img.shields.io/badge/TIA%20Portal-009999?style=flat-square&logo=siemens&logoColor=white)

**Languages & Tools**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<details>
<summary><b>📂 More projects</b></summary>
<br/>

- [**madeni-para-tanima**](https://github.com/canakbass/madeni-para-tanima): Turkish coin recognition from phone photos (k-NN, decision tree) on a self-collected 220-image dataset; 100 % test accuracy fell to 10 % in a field test under new lighting, and the repo shows why and how it was brought back to 89 %
- [**statoris-mcsa**](https://github.com/canakbass/statoris-mcsa): induction motor fault diagnosis from panel current and voltage, with a simulator, a C99 feature engine and a local demo
- [**ARRoboticSim**](https://github.com/canakbass/ARRoboticSim): Unity app that places a Stäubli TX90 robot arm in augmented reality and moves it with forward/inverse kinematics and task sequences
- [**sese-donen-kafa**](https://github.com/canakbass/sese-donen-kafa): an Arduino Uno with two microphones that finds where a sound comes from, tells a clap from a whistle and turns a servo head towards it, with the machine learning models running on the board
- [**TriMind-DRQN**](https://github.com/canakbass/TriMind-DRQN): three DRQN agents with different temperaments vote on obstacle avoidance using only two ultrasonic sensors and an IMU (simulation)
- [**genetik-algoritma-minimizasyon-ve-pid**](https://github.com/canakbass/genetik-algoritma-minimizasyon-ve-pid): a genetic algorithm written from scratch, used for function minimization and PID tuning
- [**Fast-Test-Case-With-RL**](https://github.com/canakbass/Fast-Test-Case-With-RL): reinforcement learning agent that generates Python test cases using boundary value analysis and coverage maximization
- [**AI-powered energy price prediction**](https://github.com/canakbass/energy-price-prediction): electricity price forecasting built on service-oriented architecture
- [**Manga-Webtoon-Translator**](https://github.com/canakbass/Manga-Webtoon-Translator) · [**Fast-Clip-Maker**](https://github.com/canakbass/Fast-Clip-Maker): automatic comic translation and a local, open-source short-clip generator
- [**Line-Follower-Robot**](https://github.com/canakbass/Line-Follower-Robot) · [**Sumo robot**](https://github.com/canakbass/an-sumo-robot-without-line-follower-sensor) · [**Arduino alarm bot**](https://github.com/canakbass/An-Alarmbot-with-Arduino): where it all started

</details>

<div align="center">

<sub>🇹🇷 Türkçe de konuşabiliriz. Staj, proje ya da araştırma için yazmaktan çekinmeyin.</sub>

<img src="assets/footer.svg" width="100%" alt=""/>

</div>
