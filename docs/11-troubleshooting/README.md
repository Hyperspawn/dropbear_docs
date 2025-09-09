# Troubleshooting Guide

Common issues, diagnostics, and solutions for the Dropbear humanoid robot.

## Quick Diagnostics

### System Status Check
```bash
# Check all systems
dropbear-status --all

# Check specific subsystem
dropbear-status --actuators
dropbear-status --sensors
dropbear-status --power
```

### Emergency Procedures
1. **Emergency Stop**: Press red button or send `emergency_stop` command
2. **Safe Shutdown**: `dropbear-shutdown --safe`
3. **Power Cycle**: Disconnect main power for 10 seconds

## Common Issues

### Power System

#### Robot Won't Power On
**Symptoms**: No LED indicators, no response to power button

**Possible Causes**:
- Battery depleted
- Main fuse blown
- Power connector loose
- Battery management system fault

**Solutions**:
1. Check battery voltage (should be >22V)
2. Inspect main power fuse (30A)
3. Verify all power connections secure
4. Reset battery management system

#### Intermittent Power Loss
**Symptoms**: Random shutdowns, system resets

**Possible Causes**:
- Loose connections
- Overheating protection
- Battery cell imbalance
- High current draw spikes

**Solutions**:
1. Check all power connections
2. Monitor system temperatures
3. Balance battery cells
4. Review actuator current limits

### Actuator Issues

#### Actuator Not Responding
**Symptoms**: Motor doesn't move, no position feedback

**Diagnostics**:
```bash
# Test individual actuator
dropbear-actuator test --id 10

# Check communication
dropbear-actuator scan
```

**Solutions**:
1. Verify power supply (12V nominal)
2. Check communication cable integrity
3. Confirm actuator ID settings
4. Test with known good actuator

#### Overheating Motors
**Symptoms**: High temperatures, reduced performance

**Solutions**:
1. Reduce operating speeds
2. Check for mechanical binding
3. Improve ventilation
4. Verify current limits

### Sensor Problems

#### Camera Issues
**Symptoms**: No video feed, poor image quality

**Diagnostics**:
```bash
# Test cameras
v4l2-ctl --list-devices
dropbear-camera test --all
```

**Solutions**:
1. Check USB connections
2. Verify camera permissions
3. Update camera drivers
4. Clean camera lenses

#### IMU Drift
**Symptoms**: Orientation errors, balance issues

**Solutions**:
1. Calibrate IMU sensors
2. Check for magnetic interference
3. Verify mounting orientation
4. Update sensor fusion parameters

### Software Issues

#### ROS Communication Errors
**Symptoms**: Nodes not communicating, missing topics

**Diagnostics**:
```bash
# Check ROS environment
ros2 node list
ros2 topic list
ros2 service list
```

**Solutions**:
1. Restart ROS nodes
2. Check network configuration
3. Verify topic names and types
4. Review log files

#### High CPU Usage
**Symptoms**: Slow response, missed deadlines

**Solutions**:
1. Identify resource-heavy processes
2. Optimize algorithm parameters
3. Reduce sensor data rates
4. Add more processing power

### Mechanical Problems

#### Joint Binding
**Symptoms**: Jerky motion, high current draw

**Solutions**:
1. Check for debris in joints
2. Verify proper lubrication
3. Inspect for worn bearings
4. Adjust mechanical tolerances

#### Structural Damage
**Symptoms**: Cracks, loose parts, unusual sounds

**Solutions**:
1. Inspect all 3D printed parts
2. Check fastener tightness
3. Look for stress fractures
4. Replace damaged components

## Diagnostic Tools

### Hardware Diagnostics
- Multimeter for electrical testing
- Thermal camera for heat analysis
- Oscilloscope for signal analysis
- Torque wrench for mechanical checks

### Software Diagnostics
- System monitoring tools
- Log file analysis
- Performance profiling
- Network packet capture

## Maintenance Schedule

### Daily Checks
- Visual inspection
- Battery level check
- Basic function test
- Log file review

### Weekly Maintenance
- Joint lubrication check
- Cable inspection
- Sensor calibration
- Software updates

### Monthly Service
- Deep cleaning
- Bearing replacement
- Actuator inspection
- Performance benchmarks

## Getting Help

### Documentation
- Check relevant section documentation
- Review assembly instructions
- Consult software API docs

### Community Support
- GitHub issues tracker
- Discord community server
- Reddit r/dropbear
- Local robotics groups

### Professional Support
- Certified repair centers
- Component manufacturer support
- Custom modification services

## Error Codes

### System Error Codes
- **E001**: Power system fault
- **E002**: Communication timeout
- **E003**: Sensor calibration error
- **E004**: Actuator overtemperature
- **E005**: Emergency stop activated

### Recovery Procedures
Each error code has specific recovery steps documented in the error code reference manual.
