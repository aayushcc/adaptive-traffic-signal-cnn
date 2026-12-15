# Adaptive Traffic Signal Control Using CNN and Embedded Systems

A computer vision-based adaptive traffic signal control system that uses deep learning to estimate vehicle density and dynamically manage traffic signal phases. The project combines YOLO-based vehicle detection, rule-based traffic control, ESP32-based signal actuation, and SUMO traffic simulation to investigate alternatives to conventional fixed-time traffic signals.

**Project Title:** Real-Time Traffic Flow Optimization Using CNN and Embedded Systems

## Overview

Conventional traffic signals typically operate using predetermined timings, regardless of the actual traffic conditions at an intersection. This can result in unnecessary waiting times, inefficient utilization of green signals, and congestion, particularly when traffic distribution is uneven.

This project explores an adaptive approach in which traffic conditions are estimated using video feeds and a CNN-based object detection model. The detected vehicle counts are processed by a rule-based control algorithm, which determines when traffic signal phases should change.

The project consists of two main components:

1. **Real-time traffic control system:** Uses video input, vehicle detection, and an ESP32 microcontroller to demonstrate adaptive traffic signal operation.
2. **Traffic simulation and evaluation:** Uses SUMO and its TraCI interface to compare adaptive traffic control against conventional fixed-time control under different traffic conditions.

## System Architecture

The real-time system follows this general workflow:

```text
       Traffic Video Feeds
       (Four Approaches)
               |
               v
       Frame Acquisition
          (OpenCV)
               |
               v
       Vehicle Detection
         (YOLO/CNN)
               |
               v
       ROI-Based Vehicle
            Counting
               |
               v
       Traffic Density
          Estimation
               |
               v
       Adaptive Signal
        Control Logic
               |
               v
       ESP32 Communication
          (HTTP/Wi-Fi)
               |
               v
       Physical Traffic
        Signal Indicators
```

Each approach of the intersection is associated with a video source and a manually configured Region of Interest (ROI). Only vehicle detections within the corresponding ROI contribute to the vehicle count.

The resulting counts are used by the control algorithm to determine whether the current traffic signal phase should continue or transition to the next phase.

## Key Features

- **CNN-Based Vehicle Detection:** Uses a YOLO-based object detection model to identify vehicles from video frames.
- **ROI-Based Vehicle Counting:** Defines individual regions of interest for each approach to focus on relevant traffic.
- **Adaptive Signal Control:** Dynamically determines phase transitions based on observed vehicle density.
- **ESP32 Integration:** Communicates control commands wirelessly to an ESP32 microcontroller for physical signal actuation.
- **Traffic Signal Visualization:** Displays video feeds, detected traffic conditions, and signal states.
- **SUMO Simulation:** Models an intersection and evaluates adaptive signal control against fixed-time strategies.
- **Safe Termination:** Implements signal reset behavior to return traffic lights to red when the controller terminates.

## Adaptive Traffic Signal Algorithm

The real-time controller uses a rule-based approach rather than a learning-based traffic signal optimization model.

Vehicle counts are periodically collected for the monitored approaches. The current signal phase is evaluated against the observed traffic demand.

Two conditions can trigger a phase transition:

1. **Zero-Vehicle Condition:** The current approach has no detected vehicles after satisfying the minimum green time.
2. **Relative Traffic Demand:** Another approach has at least 30% more detected vehicles than the currently active approach.

The controller enforces the following timing constraints:

| Parameter | Value |
|---|---:|
| Minimum green time | 5 seconds |
| Yellow transition time | 2 seconds |
| Vehicle counting interval | 5 seconds |
| Relative demand threshold | 1.3 (30%) |

Instead of jumping directly to the approach with the highest vehicle count, the controller advances sequentially through the predefined signal cycle. This maintains fairness between approaches and helps prevent low-traffic approaches from being indefinitely ignored.

## Vehicle Detection and Model Training

The vehicle detection component uses a YOLO-based CNN architecture.

According to the project report:

- **Training dataset:** UA-DETRAC dataset (YOLO-formatted derivative obtained through Roboflow).
- **Additional dataset:** A Kaggle traffic image-sequence dataset used for system testing and demonstration.
- **Model architecture:** YOLO26s.
- **Training image size:** 640 × 640.
- **Batch size:** 32.
- **Training duration:** Approximately 80 epochs.
- **Optimizer:** AdamW.

The detection model was trained to recognize the vehicle categories bus, car, truck, and van. During traffic control, the detected vehicles are treated uniformly, with the aggregate vehicle count serving as the primary control input.

## SUMO Traffic Simulation

The simulation component uses **SUMO (Simulation of Urban Mobility)** integrated with Python through the TraCI interface.

A single signalized intersection with twelve incoming lanes is modeled. Traffic conditions are monitored using lane-level measurements, particularly the number of halted vehicles, to estimate queue lengths.

Two traffic signal strategies are evaluated:

- **Fixed-Time Control:** Uses predetermined signal timings and does not respond to traffic fluctuations during execution.
- **Adaptive Control:** Adjusts signal phases based on observed traffic demand while enforcing minimum green time constraints.

The simulation uses the same general rule-based decision structure as the real-time system, with halted vehicle counts replacing camera-based vehicle counts.

Performance is evaluated using:
- Total vehicle throughput.
- Maximum vehicle waiting time.
- Behavior under balanced and uneven traffic distributions.

## Results

### Vehicle Detection Performance

The trained YOLO26s model achieved the following results, as reported in the project's training evaluation:

| Metric | Result |
|---|---:|
| Precision | 0.96 |
| Recall | 0.94 |
| mAP50-95 | 0.89 |

### Traffic Simulation Performance

The adaptive controller consistently outperformed the fixed-time controller in the simulated scenarios.

| Traffic Load | Fixed-Time Maximum Waiting Time | Adaptive Maximum Waiting Time |
|---|---:|---:|
| Moderate (16,000 vehicles/hour) | 138–150 seconds | 13–15 seconds |
| High (32,000 vehicles/hour) | 146–184 seconds | 13–15 seconds |

**Key observations:**
- Vehicle throughput improved by approximately 10–28% compared with fixed-time control.
- Maximum waiting time was substantially reduced across the tested traffic distributions.
- Performance improvements were particularly significant under uneven traffic demand.
- The adaptive controller responded to changing traffic conditions without requiring historical traffic data or reinforcement learning.

These traffic efficiency figures come from SUMO simulation experiments, not measurements from a live deployed road intersection.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main application and control logic |
| OpenCV | Video processing, ROI configuration, and visualization |
| PyTorch | Deep learning inference backend |
| YOLO / Ultralytics | Vehicle detection |
| NumPy | Image and geometric operations |
| ESP32 | Embedded traffic signal actuation |
| HTTP / Wi-Fi | Communication between controller and ESP32 |
| SUMO | Microscopic traffic simulation |
| TraCI | Python interface for SUMO control |

## Repository Structure

```text
adaptive-traffic-signal-cnn/
│
├── SUMO/
│   └── Simulation files and scripts
│
├── Scripts for preprocessing/
│   └── Preprocessing scripts/
│
├── System/
│   ├── main.py
│   ├── detector.py
│   └── utils.py
│
├── Database.ods
├── yolo11s.pt
└── .gitignore
```

### Main Components

- `System/main.py`: Main traffic control application. Handles video processing, vehicle counting, phase transitions, visualization, and ESP32 communication.
- `System/detector.py`: Implements the YOLO-based vehicle detection wrapper.
- `System/utils.py`: Contains ROI-based vehicle counting and supporting utility functions.
- `SUMO/`: Contains the traffic simulation component.
- `Scripts for preprocessing/`: Contains dataset preprocessing scripts.
- `Database.ods`: Project database workbook.
- `yolo11s.pt`: YOLO model weights included in the repository.

## Getting Started

### Prerequisites

The real-time system requires:

- Python
- OpenCV
- NumPy
- PyTorch
- Ultralytics
- Requests
- PySerial
- Four traffic video sources or compatible camera feeds.
- An ESP32 configured to receive traffic signal commands.

For the simulation component, SUMO and its TraCI Python interface are also required.

### Installation

Clone the repository:

```bash
git clone https://github.com/aayushcc/adaptive-traffic-signal-cnn.git

cd adaptive-traffic-signal-cnn
```

Create and activate a Python virtual environment:

```bash
python -m venv .venv

source .venv/bin/activate
```

Install the Python dependencies:

```bash
pip install opencv-python numpy requests pyserial ultralytics torch
```

### Configuration

Before running the real-time controller, configure the following parameters in `System/main.py`:

**1. Model path**

The controller currently specifies `best.pt` as its model path. The repository root contains `yolo11s.pt`, so update `MODEL_PATH` to point to the intended compatible model checkpoint.

**2. Video sources**

Update the video paths for the four approaches:

- EAST
- WEST
- NORTH
- SOUTH

The existing source contains machine-specific video paths.

**3. ESP32 IP address**

Configure `ESP32_IP` to match the network address of your ESP32. The current code uses `192.168.4.1`.

**4. Regions of Interest**

The ROI polygons are manually defined in the controller. Their coordinates should be adjusted to match the resolution and camera perspective of the supplied video sources.

**5. Vehicle classes**

Ensure that the configured vehicle class names match those supported by the selected model weights.

### Running the Real-Time System

After configuring the model, video sources, ROIs, and ESP32 connection, run:

```bash
python System/main.py
```

The application opens separate monitoring windows for the four approaches and continuously updates vehicle counts and signal states.

Press `q` to terminate the controller.

### Running the SUMO Simulation

The SUMO component is separate from the camera-based real-time controller.

Install SUMO and configure its TraCI Python environment before executing the simulation scripts and intersection scenarios provided in the `SUMO/` directory.

The simulation evaluates fixed-time and adaptive traffic control under different traffic demand distributions.

## Limitations and Future Enhancements

Although the system demonstrates the feasibility of adaptive traffic signal control, several areas can be improved:

- **Live Camera Integration:** The real-time demonstration uses prerecorded multi-lane video inputs. Integration with live CCTV feeds would provide more extensive real-world validation.
- **Local Dataset:** Fine-tuning the detection model using Nepal-specific traffic data could improve detection of local vehicle categories such as tempos, auto-rickshaws, and microbuses.
- **Multiple Intersections:** Extending the system beyond a single four-way intersection could improve its applicability to larger traffic networks.
- **Emergency Vehicle Prioritization:** Emergency vehicle detection and priority-based signal control could be incorporated.
- **Advanced Control Algorithms:** Adaptive thresholds or learning-based approaches, such as reinforcement learning, could be explored.
- **Improved Signal Phasing:** Supporting multiple non-conflicting lanes simultaneously could improve intersection capacity.
- **System Reliability:** Additional fault detection, redundancy, and synchronization mechanisms could strengthen the hardware-software integration.

## Project Team

Developed as a major project at the Department of Electronics and Computer Engineering, Purwanchal Campus, Institute of Engineering, Tribhuvan University.

**Team Members:**
- Aayush Ghale
- Dipesh Pyakurel
- Suman Khatri

**Project Supervisor:** Asst. Prof. Rajnish Rajbahak

**Project Date:** March 2026

---

*This project was submitted in partial fulfillment of the requirements for the Bachelor's Degree in Electronics Engineering.*
