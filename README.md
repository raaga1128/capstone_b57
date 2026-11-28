# UNCAP: Autonomous Driving Perception and Planning Under Uncertainty

UNCAP is a capstone research project focused on improving the safety and reliability of autonomous-driving systems in dynamic and uncertain road environments. The project explores how perception, object tracking, and motion planning can work together to identify nearby obstacles, estimate their movement, and make safer driving decisions in simulation.

## Overview

Many modular autonomous-driving pipelines treat object detections in each camera frame as exact snapshots. This can make it difficult to respond consistently when detections are noisy, objects move, or the surrounding scene changes.

UNCAP investigates an uncertainty-aware approach that combines visual perception, object tracking, and path planning. The system uses information across frames to maintain object tracks and supports safer planning around detected obstacles.

## Project Objectives

- Detect vehicles, pedestrians, and other relevant road objects from camera frames.
- Track detected objects across consecutive frames.
- Estimate object motion using tracking and filtering techniques.
- Generate a drivable path while considering obstacles in the environment.
- Evaluate system behaviour in simulated driving scenarios.
- Compare the baseline pipeline with the proposed uncertainty-aware approach.

## System Workflow

```text
Camera / Simulation Input
          |
          v
   Image Processing
          |
          v
     YOLOv8 Detection
          |
          v
 DeepSORT Object Tracking
          |
          v
 Kalman-based State Estimation
          |
          v
   Path / Motion Planning
          |
          v
 Vehicle Control Commands
          |
          v
   Simulation Feedback
```

The perception and planning stages form a feedback-driven pipeline. Simulation observations are processed to understand the scene, and the planner uses the available object and road information to select a suitable driving action.

## Technologies and Methods

| Technology / Method | Purpose |
|---|---|
| CARLA Simulator | Simulated autonomous-driving environment |
| Python | Main development and experimentation language |
| ROS 2 | Communication between modular system components, where configured |
| YOLOv8 | Real-time object detection |
| OpenCV | Image and video processing |
| DeepSORT | Multi-object tracking across video frames |
| Kalman Filter | Motion/state estimation and track smoothing |
| A* Search | Path-planning baseline |
| Risk-aware planning | Planning with consideration for obstacle behaviour and uncertainty |

> The exact modules enabled in a particular experiment depend on the implementation and configuration used for that run.

## Key Modules

### 1. Perception
Processes camera images and detects relevant road users and obstacles using an object-detection model.

### 2. Object Tracking
Associates detections across frames so that the system can maintain object identities and observe how objects move over time.

### 3. State Estimation
Uses tracking information and filtering to estimate object states more consistently than relying on a single frame.

### 4. Path Planning
Plans a route or local path while considering the road environment and detected obstacles. A* is used as a planning baseline, with uncertainty-aware and risk-aware planning concepts explored by the project.

### 5. Simulation and Evaluation
Runs driving scenarios in simulation and records behaviour for analysis, including obstacle encounters and lane-change situations.

## Repository Contents

| File / Folder | Description |
|---|---|
| `autonomous-vehicle-simulation.txt` | Simulation / implementation reference file |
| `Capstone Poster.pptx` | Project poster |
| `Conf. Paper.pdf` | Conference paper |
| `UNCAP_Autonomous_Driving.pdf` | Project report / documentation |
| `lane_change1.png`, `lane_change_2.png` | Lane-change scenario screenshots |
| `obstacle_1.png`, `obstacle_2.png` | Obstacle scenario screenshots |

## Simulation Scenarios

The repository includes visual evidence from scenarios involving:

- Lane changes
- Obstacle detection and avoidance
- Dynamic road environments

These scenarios are used to inspect the behaviour of the perception and planning pipeline.

## Experimental Results

The project materials report a reduction in collision rate from **15.2% for the baseline** to **1.7% for the UNCAP approach** in the evaluated setup.

These values should be interpreted in the context of the scenarios, configurations, and evaluation procedure documented in the project report and conference paper. They are not a guarantee of real-world vehicle safety.

## Getting Started

### Prerequisites

The project is designed around a simulation-based autonomous-driving workflow. The expected environment includes:

- CARLA Simulator
- Python
- Required Python packages for the perception, tracking, and planning modules
- ROS 2, if using the ROS 2-integrated configuration

### Setup

1. Install and launch a compatible CARLA Simulator version.
2. Set up the Python environment required by the simulation and project modules.
3. Install the dependencies used by the selected implementation.
4. Configure the simulator connection and scenario settings.
5. Run the relevant simulation/implementation entry point.
6. Review the generated outputs and scenario screenshots.

**Note:** The repository currently includes a simulation reference file rather than a clearly documented dependency manifest and launch script. Confirm the exact entry-point command and package versions from the implementation before running the project on another machine.

## Project Documentation

For further details, refer to:

- **Conference paper:** [`Conf. Paper.pdf`](./Conf.%20Paper.pdf)
- **Project report:** [`UNCAP_Autonomous_Driving.pdf`](./UNCAP_Autonomous_Driving.pdf)
- **Project poster:** [`Capstone Poster.pptx`](./Capstone%20Poster.pptx)
- **Simulation reference:** [`autonomous-vehicle-simulation.txt`](./autonomous-vehicle-simulation.txt)

## Future Scope

- Improve camera-based perception under challenging lighting and weather.
- Explore camera–LiDAR sensor fusion.
- Extend testing to more diverse traffic scenarios.
- Improve prediction of surrounding road users' motion and intent.
- Conduct broader evaluations across repeated simulation runs.

## Disclaimer

UNCAP is an academic capstone and research project developed for simulation-based study. It is not a certified autonomous-driving product and must not be used to control a real vehicle.

## Contributors

Developed as part of the capstone project at **KL University**.

---

If you use or refer to this work, please cite the project report or conference paper available in this repository.
