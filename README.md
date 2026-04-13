# Hi, I’m Manav Sikka

Mechatronics Engineer based in Melbourne, building autonomous robotic systems with ROS2, computer vision, and edge AI.

My background spans both sides of mechatronics — I’ve designed and simulated mechanisms in SolidWorks and Simulink, implemented PID and fuzzy logic controllers in MATLAB, and built full autonomous navigation stacks in ROS2 with real-time perception running on embedded hardware.

---

## What I build

- **Autonomous mobile robots** — SLAM-based mapping, Nav2 path planning, frontier exploration, reactive behaviours
- **Safety-critical systems** — keepout zone enforcement, YOLOv8 person detection, emergency stop logic on edge hardware
- **Computer vision pipelines** — real-time object tracking, depth-fused 3D position estimation, gesture recognition
- **Control systems** — PID tuning, fuzzy logic and ANFIS controllers, vibration analysis, digital discretisation
- **Mechanism design** — planetary gearsets, tuned mass dampers, 6-DOF manipulator kinematics (D-H analysis)

---

## Tech stack

| Domain | Tools |
|---|---|
| Robotics middleware | ROS2 Jazzy · Nav2 · SLAM Toolbox · TF2 |
| Simulation | Gazebo Harmonic · Ignition · RViz2 |
| Perception | YOLOv8 · OpenCV · cv_bridge |
| Languages | Python · C++ · MATLAB |
| Edge compute | NVIDIA Jetson Orin Nano · CUDA 12.6 · PyTorch |
| Mechanical | SolidWorks · Fusion 360 · Simulink |
| Infrastructure | Docker · Dev Containers · colcon · Git |

---

## Featured projects

**[AMR Safety Guard](https://github.com/manavsikkas/amr-safety-guard)** — Industrial AMR that autonomously patrols a facility, enforces Nav2 keepout zones, and triggers emergency stops when YOLOv8 detects people in restricted areas. Perception runs on a Jetson Orin Nano over ROS2 topics.

**[ROS2 SLAM Explorer](https://github.com/manavsikkas/ros2_slam_explorer)** — Frontier-based autonomous exploration for unknown environments. Robot incrementally builds a map with SLAM Toolbox and selects frontier goals via Nav2 until full coverage, then returns to start.

**[ROS2 OpenCV Tracker](https://github.com/manavsikkas/ros2_opencv_tracker)** — Multi-colour object tracking and autonomous pillar counting. Fuses depth data with odometry to estimate 3D world positions and suppress duplicate detections. Integrates with SLAM explorer for combined autonomous search.

**[Engineering Projects (MATLAB)](https://github.com/manavsikkas/Projects)** — Fuzzy logic and ANFIS controllers for robot navigation, 6-DOF manipulator kinematics, PID vibration control, tuned mass damper optimisation.

---

Open to Robotics Engineer, Automation Engineer, and Embedded Systems roles in Melbourne.
[LinkedIn](https://www.linkedin.com/in/manav-sikka)
