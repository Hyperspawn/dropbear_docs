# Arm Actuators

## Actuator Configuration


**Distributed control architecture**:

```
┌─────────────────┐    ┌─────────────────┐
│   Left Arm      │    │   Right Arm     │
│   ESP32         │    │   ESP32         │
│  4x RMD X8 Pro  │    │  4x RMD X8 Pro  │
│  1x RMD X10 S2  │    │  1x RMD X10 S2  │
└─────────────────┘    └─────────────────┘
         │                       │        
         └───────────────────────┼                                   
```

### My rough motor limits and assigned IDs:

```
// Right Arm (IDs 21-25)
21: Right Hand Wrist Roll    (0° to 50°)
22: Right Hand Elbow Pitch    (-31° to 31°)
23: Right Hand Rotate   (5° to 40°)
24: Right Shoulder Out  (-31° to 90°)
25: Right Shoulder Rot  (15° to 45°)

// Left Arm (IDs 31-35)
31: Left Hand Wrist     (0° to 50°)
32: Left Hand Elbow     (-40° to 31°)
33: Left Hand Rotate    (-140° to 140°)
34: Left Shoulder Out   (-90° to 0°)
35: Left Shoulder Rot   (0° to 90°)
```

## Installation Notes

1. Install shoulder actuators first (most constrained)
2. Route cables through internal cover channels
3. Test range of motion before final assembly
4. Calibrate zero positions after installation
5. Verify force sensor integration
