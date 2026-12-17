> **The part-by-part guide generated from the v2 CAD is [BUILD_GUIDE.md](../BUILD_GUIDE.md)**: every link of the robot, every part, with pictures. This page is an early outline and is being replaced by it.

# Torso Build Guide

This guide provides step-by-step instructions for assembling the Dropbear torso.

## Pre-Assembly Checklist

- [ ] All 3D printed parts completed and cleaned
- [ ] All hardware and electronics available
- [ ] Tools prepared and workspace organized
- [ ] Safety equipment ready (ESD strap, safety glasses)

## Assembly Steps

### Step 1: Prepare the Main Chassis

1. Inspect the main chassis for print defects
2. Clean all mounting holes with appropriate drill bits
3. Test fit all major components before permanent assembly
4. Apply thread locker to critical fasteners as specified

### Step 2: Install Power Distribution System

1. Mount the power distribution board to the chassis
   - Use M3 x 8mm screws with washers
   - Torque to 1.2 Nm
   - Ensure board is level and secure

2. Install main power connectors
   - Route cables through designated paths
   - Secure with cable management clips
   - Leave service loops for maintenance access

### Step 3: Install Processing Unit

1. Mount CPU bracket to chassis
   - Use M4 x 12mm screws
   - Torque to 3.0 Nm
   - Verify bracket alignment

2. Install processing unit
   - Apply thermal paste to CPU
   - Mount with appropriate standoffs
   - Connect power and data cables

### Step 4: Install Cooling System

1. Mount cooling fans
   - Position for optimal airflow
   - Use vibration dampening washers
   - Connect to power distribution board

2. Install temperature sensors
   - Place at critical monitoring points
   - Secure cables to prevent interference
   - Test sensor readings before closing

### Step 5: Install Actuators

The final build has no waist joint. The torso frame is the root link and carries four motors (see Step 1 in [BUILD_GUIDE.md](../BUILD_GUIDE.md#torso)):

1. **Shoulder pitch, left and right**: X10-200, joints `LH_yaw` and `RH_yaw`
2. **Hip roll, left and right**: X8-120, joints `PG_left_leg_pitch` and `PG_right_leg_pitch`

The joint names come from the CAD export and don't match the roles. Go by the role.

### Step 6: Cable Management

1. Route all cables through designated paths
2. Secure with TPU cable clips
3. Ensure no interference with moving parts
4. Leave appropriate service loops
5. Label all connections for maintenance

### Step 7: Panel Installation

1. Install front panel
   - Align carefully with chassis
   - Use M4 x 20mm screws
   - Verify display visibility if equipped

2. Install back panel
   - Ensure access panel operates smoothly
   - Check all cable clearances
   - Secure with appropriate fasteners

### Step 8: System Testing

1. **Power On Test**
   - Connect main power
   - Verify all systems initialize
   - Check for any error indicators

2. **Actuator Test**
   - Test each actuator individually
   - Verify range of motion
   - Check for binding or interference

3. **Sensor Test**
   - Verify all temperature sensors
   - Test cooling system operation
   - Monitor system temperatures

## Troubleshooting

### Common Issues

**Actuator not responding:**
- Check power connections
- Verify communication bus wiring
- Confirm actuator ID settings

**Overheating:**
- Check cooling fan operation
- Verify thermal paste application
- Ensure adequate ventilation

**Mechanical binding:**
- Check for print defects
- Verify proper fastener torque
- Look for cable interference

## Quality Check

Before proceeding to the next assembly phase:
- [ ] All fasteners properly torqued
- [ ] No loose cables or components
- [ ] All systems tested and functional
- [ ] Documentation updated with any modifications
