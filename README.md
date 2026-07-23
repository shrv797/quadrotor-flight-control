# Quadrotor Flight Control

🚧 **Project Status: Active Development (Work in Progress)**

This project implements autonomous flight control algorithms for quadrotors using Python, ROS2, and MAVROS. It includes autonomous takeoff, landing, waypoint navigation, and geometric trajectory generation for UAV research and development.

## Features

- Autonomous Takeoff
- Autonomous Landing
- Geometric Trajectory Generation
  - Line
  - Square
  - Triangle
- Waypoint Navigation
- ROS2-based Architecture
- Python Implementation

## Technologies

- Python
- ROS2
- MAVROS

## Project Structure

```text
.
├── README.md
├── Land/    - Autonomous landing algorithms
│   ├── land_action_client.py
│   └── land_action_server.py
│
├── Takeoff/    - Autonomous takeoff implementation
│   ├── package.xml
│   ├── setup.py
│   ├── setup.cfg
│   ├── takeoff_action_client.py
│   ├── takeoff_action_server.py
│   ├── resource/
│   ├── takeoff_controller/
│   └── test/
│
└── Trajectory/    - Geometric trajectory generation (Line, Square, Triangle)

    ├── package.xml
    ├── setup.py
    ├── setup.cfg
    ├── line.py
    ├── square.py
    └── triangle.py
```

## Roadmap

- [x] Takeoff
- [x] Landing
- [x] Basic Shape Drawing
- [ ] Circle Trajectory
- [ ] Formation Flight
- [ ] Obstacle Avoidance
- [ ] Mission Planning
- [ ] Multi-UAV Coordination
- [ ] PID Tuning
- [ ] Documentation Improvements

## Contributors

- Sahar Ravakhah

## Installation

```bash
git clone https://github.com/shrv797/quadrotor-flight-control.git
cd Quadrotor-Flight-Control-and-Trajectory-Planning
```

Install the required dependencies and build the ROS2 workspace.

## Current Status

The repository is updated regularly as new algorithms and functionalities are implemented.

## License

This project is intended for educational and research purposes only. It is not intended for commercial use or flight-critical applications.