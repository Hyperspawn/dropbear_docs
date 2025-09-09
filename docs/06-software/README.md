# Software Architecture

Overview of the software systems that control the Dropbear humanoid robot.

## System Architecture

### Layered Architecture
```
┌─────────────────────────────────────┐
│         User Applications           │  ← High-level behaviors
├─────────────────────────────────────┤
│         Behavior Layer             │  ← Walking, manipulation
├─────────────────────────────────────┤
│         Control Layer              │  ← Joint control, balance
├─────────────────────────────────────┤
│         Hardware Abstraction       │  ← Sensor/actuator interface
├─────────────────────────────────────┤
│         Real-time System           │  ← RTOS, drivers
└─────────────────────────────────────┘
```

## Core Components

### Real-time Control System
- **Platform**: Custom RTOS on ARM Cortex
- **Update Rate**: 1kHz control loop
- **Latency**: <1ms sensor to actuator
- **Safety**: Hardware watchdog systems

### Perception System
- **Vision**: OpenCV + custom algorithms
- **Audio**: Real-time processing pipeline
- **Sensor Fusion**: Kalman filtering
- **SLAM**: Real-time mapping and localization

### Motion Planning
- **Inverse Kinematics**: Analytical + numerical
- **Trajectory Planning**: Quintic polynomial
- **Balance Control**: Model predictive control
- **Collision Avoidance**: Real-time path planning

### Communication
- **Internal**: ROS2 message passing
- **External**: REST API, WebSocket
- **Wireless**: WiFi, Bluetooth, optional 5G
- **Protocols**: Custom binary + JSON

## Software Stack

### Operating System
- **Main Compute**: Ubuntu 22.04 LTS
- **Real-time**: FreeRTOS on microcontrollers
- **Containers**: Docker for service isolation

### Frameworks & Libraries
- **ROS2**: Humble Hawksbill
- **Computer Vision**: OpenCV 4.8+
- **Machine Learning**: PyTorch, TensorFlow
- **Simulation**: Gazebo, MuJoCo

### Programming Languages
- **C++**: Real-time control, performance critical
- **Python**: High-level behaviors, AI/ML
- **JavaScript**: Web interface, telemetry
- **Rust**: Safety-critical components

## Development Environment

### Required Software
- ROS2 Humble installation
- Docker and Docker Compose
- Python 3.8+ with pip
- Node.js 16+ with npm
- Git with LFS support

### Development Tools
- **IDE**: VS Code with extensions
- **Debugging**: GDB, Valgrind
- **Profiling**: perf, htop, custom tools
- **Testing**: pytest, gtest, integration tests

### Build System
- **C++**: CMake with colcon
- **Python**: setuptools with pip
- **Documentation**: Sphinx, Doxygen
- **CI/CD**: GitHub Actions

## Installation Guide

### Quick Start
```bash
# Clone repository
git clone https://github.com/dropbear/dropbear_software.git
cd dropbear_software

# Install dependencies
./scripts/install_dependencies.sh

# Build software
colcon build --symlink-install

# Run simulation
ros2 launch dropbear_bringup simulation.launch.py
```

### Hardware Deployment
```bash
# Deploy to robot
./scripts/deploy_to_robot.sh robot_ip

# Start services
ssh robot_user@robot_ip
sudo systemctl start dropbear-control
```

## Configuration

### Robot Configuration
- Joint limits and calibration
- Sensor calibration parameters
- Network and communication settings
- Safety limits and emergency stops

### Behavior Parameters
- Walking gait parameters
- Balance control gains
- Vision processing settings
- Audio processing configuration

## Monitoring & Debugging

### System Monitoring
- Real-time performance metrics
- Resource usage tracking
- Error logging and analysis
- Remote diagnostics capability

### Debugging Tools
- Live parameter adjustment
- Sensor data visualization
- Joint position monitoring
- Network traffic analysis

## Safety Systems

### Hardware Safety
- Emergency stop systems
- Current limiting
- Temperature monitoring
- Mechanical limit switches

### Software Safety
- Watchdog timers
- Input validation
- Graceful degradation
- Safe mode operations

## API Documentation

### REST API
- Robot status and control
- Configuration management
- File upload/download
- System diagnostics

### WebSocket API
- Real-time telemetry
- Live video streams
- Interactive control
- Event notifications

## Performance Specifications

### Real-time Requirements
- Control loop: 1kHz ±0.1%
- Vision processing: 30fps minimum
- Audio latency: <50ms
- Network latency: <100ms

### Resource Usage
- CPU: <80% average load
- Memory: <4GB typical usage
- Storage: 32GB minimum
- Network: 100Mbps recommended
