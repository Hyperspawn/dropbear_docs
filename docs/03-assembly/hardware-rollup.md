# Hardware Rollup

This document provides a complete summary of all hardware components across all assembly sections.

## Assembly Overview

| Assembly | Components | Actuators | Sensors | Est. Time |
|----------|------------|-----------|---------|-----------|
| Torso | 15 parts | 3 | 3 temp | 4-6 hours |
| Head | 12 parts | 2 | 8 various | 3-4 hours |
| Pelvis | 8 parts | 1 | 1 IMU | 2-3 hours |
| Arms (each) | 18 parts | 6 | 2 force | 5-7 hours |
| Hands (each) | 24 parts | 12 | 5 tactile | 6-8 hours |
| Legs (each) | 22 parts | 6 | 3 various | 6-8 hours |
| Feet (each) | 14 parts | 2 | 4 pressure | 3-4 hours |

## Total Hardware Summary

### 3D Printed Parts
- **Total Parts**: 246 unique parts
- **Total Print Time**: ~180 hours
- **Material Required**: ~8kg filament
- **Printer Requirements**: 220x220x250mm minimum

### Actuators
- **Total Count**: 38 servo motors
- **Types**: Dynamixel MX/XM series
- **Power Requirements**: 12V, 150A peak
- **Communication**: TTL/RS485 bus

### Sensors
- **Vision**: 6 cameras total
- **Audio**: 8 microphones, 4 speakers
- **Inertial**: 8 IMU units
- **Environmental**: 12 various sensors
- **Force/Tactile**: 24 sensors

### Electronics
- **Main Compute**: Jetson Orin NX
- **Motor Controllers**: 6 custom PCBs
- **Power Management**: Distributed system
- **Communication**: Multi-protocol support

## Assembly Sequence

1. **Feet** → **Legs** → **Pelvis** (lower body)
2. **Hands** → **Arms** → **Torso** (upper body)
3. **Head** → **Torso** (head attachment)
4. **Upper** + **Lower** body integration
5. **Electronics** integration and testing
6. **Software** installation and calibration

## Critical Dependencies

### Inter-Assembly Connections
- Torso ↔ Pelvis: Main structural joint
- Torso ↔ Arms: Shoulder mechanism
- Torso ↔ Head: Neck mechanism
- Pelvis ↔ Legs: Hip joints
- Arms ↔ Hands: Wrist joints
- Legs ↔ Feet: Ankle joints

### Shared Systems
- Power distribution from torso
- Communication bus throughout
- Cooling airflow management
- Cable routing coordination

## Quality Assurance

Each assembly must pass QA before integration:
- Mechanical function verification
- Electrical system testing
- Software interface validation
- Safety system checks

## Tools and Equipment

### Required Tools
- 3D printer (PLA, PETG, TPU capable)
- Complete metric tool set
- Torque wrenches (0.5-10 Nm range)
- Digital multimeter
- Oscilloscope (for debugging)
- ESD workstation setup

### Specialized Equipment
- Actuator programming interface
- Camera calibration setup
- Audio testing equipment
- Force/torque measurement tools

## Estimated Costs

| Category | Cost Range |
|----------|------------|
| 3D Printing Materials | $200-300 |
| Actuators | $3,000-4,000 |
| Electronics | $2,000-2,500 |
| Sensors | $1,500-2,000 |
| Hardware/Fasteners | $300-400 |
| **Total** | **$7,000-9,200** |

*Costs vary by supplier and quantity discounts*
