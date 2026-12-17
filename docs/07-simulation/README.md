# Simulation Environment

Virtual testing and development environment for the Dropbear humanoid robot.

Main simulation repo: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim)

Walking policies are trained in [dropbear-wbc](https://github.com/Hyperspawn/dropbear-wbc) (Isaac Lab, RSL-RL). That is the one training stack now. The models it uses come from [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf) and [dropbear_urdf](https://github.com/Hyperspawn/dropbear_urdf). [dropbear-locomotion](https://github.com/Hyperspawn/dropbear-locomotion) was the first walker and is kept for reference.

## Simulation Platforms

### Physics Engines
- **Gazebo**: Primary simulation environment
- **MuJoCo**: High-fidelity physics simulation
- **RViz**: Visual simulation
- **Isaac Sim**: Physics simulation
- **Isaac Lab**: Reinforcement learning simulation


### Robot Models
- Complete URDF/SDF models
- Accurate mass and inertia properties
- Realistic joint dynamics
- Sensor simulation models

## Development Workflow

### Virtual Testing
- Algorithm development and testing
- Control system validation
- Sensor fusion verification
- Behavior development

### Training Environments
- Reinforcement learning setups
- Motion planning validation
- Collision avoidance testing
- Performance benchmarking

## Simulation Features

### Physical Accuracy
- Realistic physics simulation
- Accurate sensor models
- Environmental interaction
- Material properties

### Visualization
- Real-time 3D rendering
- Sensor data visualization
- Performance monitoring
- Debug information display

### Integration
- ROS2 compatibility
- Hardware-in-the-loop testing
- Cloud simulation support
- Automated testing pipelines
