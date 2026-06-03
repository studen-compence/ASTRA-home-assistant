ASTRA — Autonomous Cognitive Home Assistant

A research-grade embodied AI assistant built on ROS2, Jetson Orin Nano, and local LLMs.

ASTRA is not a chatbot on wheels.

It is a complete cognitive robotics architecture inspired by the Global Workspace Theory (GWT), integrating perception, memory, reasoning, navigation, manipulation, and multi-agent coordination into a single embodied system.

Designed as a long-term research project, ASTRA aims to become a fully autonomous home assistant capable of understanding its environment, remembering past experiences, planning complex tasks, and physically interacting with the world.

🎯 Vision

Create an autonomous robot that can:

Navigate inside a home
Understand natural language
Remember people, places, and events
Manipulate objects using a robotic arm
Learn user preferences
Execute multi-step tasks
Operate fully offline using local AI models

Examples:

"ASTRA, bring me my water bottle."
"ASTRA, where did you last see my phone?"
"ASTRA, help me prepare for dinner."
"ASTRA, remind me to take my medicine at 8 PM."
🏗️ System Architecture
Sensors
   │
   ▼
Perception Layer
   │
   ▼
Memory Layer
   │
   ▼
Reasoning Layer (LLM Core)
   │
   ├── Navigation Agent
   ├── Manipulation Agent
   ├── Dialogue Agent
   ├── Memory Agent
   └── Safety Agent
   │
   ▼
Robot Actions

ASTRA follows a modular architecture where every subsystem can be developed, replaced, or upgraded independently.

🧠 Cognitive Layers
1. Perception Layer

Transforms raw sensor data into semantic understanding.

Vision
YOLOv8 Object Detection
ByteTrack Object Tracking
InsightFace Face Recognition
CLIP Scene Understanding
OWL-ViT Open Vocabulary Detection
AnyGrasp Grasp Detection
Audio
Porcupine Wake Word
Whisper.cpp Speech Recognition
Speaker Identification
Sound Event Detection
Sensor Fusion
RPLIDAR A3
Intel RealSense D435i
Intel RealSense D405
IMU + Encoder Fusion (EKF)
2. Memory Layer

ASTRA maintains four different memory systems.

Working Memory

Short-term context.

Episodic Memory

Stores experiences and events.

Example:

"On Monday I helped Ahmed carry groceries."
Semantic Memory

Stores facts and knowledge.

Example:

"Ahmed prefers tea over coffee."
Spatial Memory

Stores:

Maps
Rooms
Object locations
Navigation graphs
3. Reasoning Layer

The cognitive core of ASTRA.

Powered by local LLMs:

Llama 3.2 3B
Qwen 2.5 3B
Phi-3 Mini

Capabilities:

Intent Recognition
Goal Decomposition
Task Planning
Tool Usage
Multi-Step Reasoning
ReAct Agent Loops
4. Navigation Layer

Built using:

ROS2 Humble
Nav2
slam_toolbox
AMCL
EKF Localization

Features:

Autonomous Navigation
Room-to-Room Planning
Dynamic Obstacle Avoidance
Human-Aware Navigation
Topological Mapping
5. Manipulation Layer

Robotic arm subsystem.

Features:

MoveIt2 Motion Planning
Inverse Kinematics
AnyGrasp Integration
Visual Servoing
Pick-and-Place Tasks
Tactile Feedback Verification
🤖 Multi-Agent Architecture

ASTRA is composed of specialized agents.

Agent	Responsibility
Orchestrator Agent	Global planning and coordination
Perception Agent	Understanding the environment
Memory Agent	Knowledge and memory retrieval
Navigation Agent	Robot movement
Manipulation Agent	Object interaction
Dialogue Agent	Conversations
Safety Agent	Emergency handling
⚙️ Hardware
Main Computer
NVIDIA Jetson Orin Nano 8GB
Sensors
Intel RealSense D435i
Intel RealSense D405
RPLIDAR A3
Microphone Array
Controller
ESP32 running micro-ROS
Actuators
Differential Drive Base
5–6 DOF Robotic Arm
Gripper
🛠️ Technology Stack
Robotics
ROS2 Humble
Nav2
MoveIt2
slam_toolbox
micro-ROS
AI
Llama.cpp
TensorRT
PyTorch
OpenCV
Memory
ChromaDB
SQLite
NetworkX
Speech
Whisper.cpp
Piper TTS
Porcupine
📂 Planned Repository Structure
astra/
│
├── astra_bringup/
├── astra_perception/
├── astra_memory/
├── astra_reasoning/
├── astra_navigation/
├── astra_manipulation/
├── astra_agents/
├── astra_hardware/
├── astra_msgs/
├── astra_description/
│
├── docs/
├── simulations/
├── hardware/
└── README.md
🚀 Roadmap
Phase 1 — MVP
Hardware bring-up
ROS2 integration
Mapping and navigation
Speech recognition
Local LLM deployment
Goal
"ASTRA, go to the living room."

Robot successfully navigates and responds.

Phase 2 — Autonomous Assistant
Episodic memory
Knowledge graph
Object manipulation
Face recognition
Tool usage
Goal
"ASTRA, bring me my water bottle."

Robot locates, grasps, and delivers the object.

Phase 3 — Research Grade Embodied AI
Scene graphs
Online learning
HTN planning
Proactive assistance
Long-horizon task execution
Goal

ASTRA becomes a publishable embodied AI research platform.

🔬 Research Objectives

ASTRA explores:

Embodied AI
Cognitive Architectures
Memory-Augmented Agents
Human-Robot Interaction
Multi-Agent Robotics
Autonomous Task Planning
Long-Term Robot Memory

Potential publication venues:

ICRA
IROS
RSS
RO-MAN
📜 License

This project is currently under active development.

License will be selected before the first public release.

👨‍💻 Author

AYOUB AMOUHIY

Robotics • Artificial Intelligence • Embodied AI • Cognitive Architectures

"Building a robot that doesn't just respond, but understands, remembers, and acts."
