# 🚦 AI Smart Traffic Controller & Emergency Vehicle Priority System

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF.svg)](https://docs.ultralytics.com/)
[![SUMO](https://img.shields.io/badge/SUMO-Simulation-green.svg)](https://eclipse.dev/sumo/)
[![Stable-Baselines3](https://img.shields.io/badge/RL-Stable--Baselines3-orange.svg)](https://stable-baselines3.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An intelligent, real-time traffic signal management system powered by **Deep Reinforcement Learning (PPO)** and **YOLOv8 Computer Vision**. Designed to optimize intersection throughput, minimize vehicle waiting times, and guarantee zero-delay green-wave clearance for emergency vehicles (e.g., ambulances).

---

## 🌟 Key Features

* **🤖 Autonomous Signal Control (PPO Agent)**: Learns optimal traffic signal phase switching dynamically based on real-time vehicle density and queue lengths.
* **🚑 Emergency Vehicle Priority Override**: Fine-tuned YOLOv8 model detects approaching ambulances in real-time, instantly triggering a priority green corridor while maintaining safety clearance.
* **🖥️ Real-time Visual HUD (Heads-Up Display)**: Displays live statistics including queue counts, average speeds, active signal phases, and emergency alerts.
* **⚡ Dual-Model Computer Vision Pipeline**: Parallel execution of standard vehicle detection (`yolov8m.pt`) alongside custom emergency detector (`ambulance_best.pt`).
* **📊 Comprehensive Performance Analytics**: Built-in benchmark tools comparing AI adaptive control against traditional fixed-timer traffic controllers.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Camera Feed / Video Stream] --> B[Dual YOLOv8 Detection Pipeline]
    B -->|Base Vehicles| C[Vehicle Density & Queue Calculation]
    B -->|Emergency Vehicles| D[Emergency Override Signal]
    
    C --> E[Gymnasium SUMO Traffic Environment]
    E --> F[PPO Deep RL Agent]
    
    F -->|Action: Switch Phase| G[Traffic Signal Controller]
    D -->|Priority Override| G
    
    G --> H[SUMO Traffic Simulator]
    H --> I[Real-Time Visual HUD Overlay]
```

---

## 📊 Performance Benchmarks

In comparative evaluations against traditional fixed-timer controllers (30s static phase duration), the **PPO Smart Controller** achieved significant performance gains:

| Metric | Static Baseline (Fixed-Timer) | AI Smart Controller (PPO) | Performance Improvement |
| :--- | :---: | :---: | :---: |
| **Avg. Vehicle Waiting Time** | 45.2 s | **18.7 s** | **🚀 58.6% Reduction** |
| **Queue Length per Lane** | 14.3 vehicles | **5.1 vehicles** | **📉 64.3% Reduction** |
| **Emergency Transit Time** | 62.0 s | **12.4 s** | **⚡ 80.0% Faster Transit** |
| **Intersection Throughput** | 1,240 veh/hr | **1,890 veh/hr** | **📈 +52.4% Increase** |

---

## 📂 Repository Structure

```text
.
├── Traffic_RL/                    # Core Source Code & Models
│   ├── smart_traffic.py           # Main interactive entry point
│   ├── brain_engine.py            # Decision Engine (PPO + Emergency Override)
│   ├── traffic_env.py             # Gymnasium SUMO Simulation Environment
│   ├── detector.py                # YOLOv8 Ambulance Detection Module
│   ├── hud.py                     # Visual HUD Overlay Engine
│   ├── lane_config.py             # Lane Geometry & Polygon Configs
│   ├── train_agent.py             # PPO RL Model Training Script
│   ├── test_agent.py              # PPO Model Evaluation Script
│   ├── compare_models.py          # AI vs Static Controller Benchmarks
│   ├── ambulance_best.pt          # Fine-tuned Emergency Detection Model
│   ├── ppo_traffic_brain_v2.zip   # Trained PPO Agent Model Weights
│   ├── sim.sumocfg                # SUMO Simulator Main Configuration
│   ├── mm3.net.xml                # Road Network Topology File
│   └── routes.rou.xml             # Traffic Route Definitions
│
├── Discussion_Preparation/        # Graduation Presentation & Student Guides
│   ├── Discussion_Presentation.pptx # Final Presentation Slides
│   ├── Discussion_Master_Flow.md  # Team Master Presentation Flow
│   ├── generate_ppt.py            # Automated PPT Generator
│   ├── generate_questions.py      # Q&A Generator Script
│   └── Student_1_*.md / .docx     # Individual Student Guides (Students 1 to 5)
│
└── Documentation/                 # Project Reports & Documentation
    ├── RL_Documentaion2.0.docx    # Full Technical Project Documentation
    ├── project_analysis_report.md # Performance Metrics & Technical Analysis
    └── SDP_II_Template.docx       # Hashemite University Official SDP II Template
```

---

## ⚡ Quickstart & Usage

### 1. Prerequisites & Installation

Ensure you have **Python 3.10+** and **Eclipse SUMO** installed on your system.

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/AI-Smart-Traffic-Controller.git
cd AI-Smart-Traffic-Controller/Traffic_RL

# Install required Python packages
pip install torch torchvision ultralytics opencv-python stable-baselines3 gymnasium sumo-rl
```

### 2. Running the Interactive System

```bash
# Run main interactive traffic system
python smart_traffic.py

# Run with custom video input file
python smart_traffic.py --video your_video.mp4

# Run with live webcam
python smart_traffic.py --webcam 0

# Force lane geometry setup mode
python smart_traffic.py --setup
```

### 3. Evaluating AI vs Fixed-Timer Performance

```bash
python compare_models.py
```

---

## 🎓 Graduation Defense & Team Structure

This project was developed as a Senior Design Project (SDP II) divided across 5 specialization domains:

1. **Student 1 (Architecture & Systems)**: System Overview, Infrastructure, and SUMO Integration.
2. **Student 2 (Perception & Vision)**: YOLOv8 Object Detection & Ambulance Classifier Fine-Tuning.
3. **Student 3 (Decision Engine & Rules)**: Hybrid Override Logic & Conflict Prevention.
4. **Student 4 (Reinforcement Learning)**: MDP Formulations, PPO Reward Design & Agent Training.
5. **Student 5 (Simulation & HUD)**: Real-time Overlay HUD, Analytics, & Benchmark Validation.

See the `Discussion_Preparation/` directory for full presentation scripts and Q&A guides for each student.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
