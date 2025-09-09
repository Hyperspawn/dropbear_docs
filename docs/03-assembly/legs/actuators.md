# Leg Actuators

## Actuator Configuration

### Hip Complex (3 DOF)
- **CEM-60 (Pitch)**: ID 40 (left), ID 50 (right)


### Knee Joint (1 DOF)
- **CEM-60 (Pitch)**: ID 43 (left), ID 53 (right)


## Performance Specifications

| Joint | Range | Max Speed | Max Torque | Load Rating |
|-------|-------|-----------|------------|-------------|
Right 
- Hip Pitch | ±30° | 60 RPM | 60 Nm | 300N |
- Knee Pitch | 0-120° | 60 RPM | 60 Nm | 400N |
Left leg:
- Hip Pitch | ±30° | 60 RPM | 60 Nm | 300N |
- Knee Pitch | 0-120° | 60 RPM | 60 Nm | 400N |

## Installation Requirements

### Hip Actuators
- Mount in sequence: Yaw → Roll → Pitch
- Use thread locker on all mounting bolts
- Verify clearance for full range of motion
- Install thrust bearings to handle axial loads

### Knee Actuator
- Single high-torque actuator for leg extension
- Position to minimize interference with thigh
- Install shock absorption mechanism
- Verify mechanical limits prevent hyperextension


## Calibration Requirements

1. **Zero Position**: All joints at anatomical neutral
2. **Range Limits**: Software and mechanical stops
3. **Force Limits**: Current-based torque limiting
4. **Speed Profiles**: Walking gait optimization
