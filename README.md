# Self-driving-car-AI
🚗 Self-driving car AI — Tesla-inspired | Python + YOLOv8 + NEAT | No hardware needed!

# 🚗 Self-Driving Car AI

### Tesla-Inspired Autonomous Driving Project Built with Python, YOLOv8 & NEAT

> 🤖 A student-built autonomous driving project that combines **AI simulation, evolutionary neural networks, and real-world computer vision** — built without a physical car or expensive hardware.

---

## 🌟 About The Project

I built this **Self-Driving Car AI** as a **2nd-year Mechanical Engineering student** to explore how artificial intelligence can be applied to autonomous vehicles.

The project is divided into **3 major phases**, starting with a virtual driving simulator and progressing toward real-world object detection using YOLOv8.

### The journey:

**Simulation → Neural Evolution → Real-World Computer Vision**

---

# 🔵 — AI Driving Simulator

The first phase is a complete **self-driving car simulation built in Python**.

The virtual car uses multiple sensors to understand its environment and make driving decisions.

### 🚘 Features

- 📡 **9 Virtual Radar Sensors**
- 🚗 Vehicle detection
- 🚚 Truck detection
- 🏍️ Bike / motorcycle detection
- 🚲 Cycle detection
- 🐕 Animal detection
- 🕳️ Road hazard detection
- 🚦 Traffic-light awareness
- 🔴 Red light → Stop
- 🟡 Yellow light → Slow down
- 🟢 Green light → Continue
- 🚨 Emergency braking
- 🌧️ Rain-driving simulation
- 🌙 Night-driving conditions
- 🛣️ Sharp-curve handling
- ↔️ Stable lane decisions
- 🚫 Reduced unnecessary zigzagging

### 🧠 Driving Pipeline

```text
Virtual Environment
        ↓
Radar Sensors
        ↓
Object / Road Detection
        ↓
Traffic Analysis
        ↓
Decision Making
        ↓
Steering + Speed Control
