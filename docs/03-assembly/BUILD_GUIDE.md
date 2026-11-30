# Dropbear v2: the build guide

Generated from the final v2 CAD by dropbear_cad `tools/build_guide.py`. Every link of the robot is a step, in assembly order from the torso outward. Each step shows where the link sits on the robot, a numbered close-up of its parts and the joint that attaches it. Parts that v2 changed link to their print-ready STL in [dropbear_printables](https://github.com/Hyperspawn/dropbear_printables/tree/main/v2).

**This is the skeleton.** Fasteners, photos and tips go into each step's *To fill* lines as the robot is built.
Masses are estimates from each part's volume (PLA 1.24, aluminium 2.70, steel 7.85 g/cm³).

## Contents

- [Torso](#torso) (3 steps)
- [Head and neck](#head) (35 steps)
- [Pelvis and hips](#pelvis) (4 steps)
- [Left leg](#left-leg) (15 steps)
- [Right leg](#right-leg) (15 steps)
- [Left arm](#left-arm) (9 steps)
- [Right arm](#right-arm) (9 steps)

<a id="torso"></a>

## Torso

### Step 1: `world`

<img src="img/001_where.jpg" width="30%" alt="where world sits"> <img src="img/001_parts.jpg" width="44%" alt="the parts of world">

The root: the torso frame everything else hangs on.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `battery_frame_bottom_1` | printed | 720.1 | 893 |  |
| 2 | `battery__1___1__1` | printed | 2912.0 | 3611 |  |
| 3 | `ACT_X10-200_RH_yaw` | motor | 139.7 | - | new motor |
| 4 | `ACT_X10-200_LH_yaw` | motor | 139.7 | - | new motor |
| 5 | `battery_frame_top_1` | printed | 373.8 | 463 |  |
| 6 | `ACT_X8-120_PG_left_leg_pitch` | motor | 83.8 | - | new motor |
| 7 | `ACT_X8-120_PG_right_leg_pitch` | motor | 83.8 | - | new motor |
| 8 | `torso_2020_350mm_1` | aluminium | 68.7 | 185 |  |
| 9 | `right_shoulder_motor_adapter_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_R__right_shoulder_motor_adapter_1.stl) |
| 10 | `torso_2020_300mm_1` | aluminium | 58.9 | 159 |  |
| 11 | `battery_board_adapter_1` | printed | 114.8 | 142 |  |
| 12 | `neck_chest_interface2_1` | printed | 126.1 | 156 |  |
| 13 | `butt_center_rear_bracket_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__butt_center_rear_bracket_1.stl) |
| 14 | `rear_right_shoulder_MIR_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__rear_right_shoulder_MIR_1.stl) |
| 15 | `torso_2020_200mm__7__1` | aluminium | 39.3 | 106 |  |
| 16 | `torso_2020_200mm__1__1` | aluminium | 39.3 | 106 |  |
| 17 | `torso_2020_200mm__5__1` | aluminium | 39.3 | 106 |  |
| 18 | `torso_2020_200mm__2__1` | aluminium | 39.3 | 106 |  |
| 19 | `torso_2020_200mm__8__1` | aluminium | 39.3 | 106 |  |
| 20 | `torso_2020_200mm_1` | aluminium | 39.3 | 106 |  |
| 21 | `torso_2020_200mm__9__1` | aluminium | 39.3 | 106 |  |
| 22 | `pelvicgirdle_2020_200mm__1___1__1` | aluminium | 39.3 | 106 |  |
| 23 | `torso_2020_200mm__6__1` | aluminium | 39.3 | 106 |  |
| 24 | `torso_2020_200mm__3__1` | aluminium | 39.3 | 106 |  |
| 25 | `torso_2020_200mm__4__1` | aluminium | 39.3 | 106 |  |
| 26 | `battery_24ah_adapter_1` | printed | 108.6 | 135 |  |
| 27 | `power_module_large__2__1` | printed | 295.0 | 366 |  |
| 28 | `power_module_large__5__1` | printed | 295.0 | 366 |  |
| 29 | `power_module_large_1` | printed | 295.0 | 366 |  |
| 30 | `power_module_large__8__1` | printed | 295.0 | 366 |  |
| 31 | `power_module_large__1__1` | printed | 295.0 | 366 |  |
| 32 | `power_module_large__3__1` | printed | 295.0 | 366 |  |
| 33 | `power_module_large__9__1` | printed | 295.0 | 366 |  |
| 34 | `power_module_large__4__1` | printed | 295.0 | 366 |  |
| 35 | `power_module_large__6__1` | printed | 295.0 | 366 |  |
| 36 | `power_module_large__7__1` | printed | 295.0 | 366 |  |
| 37 | `neck_driver_mount_1` | printed | 64.0 | 79 |  |
| 38 | `handle__1__1` | printed | - | - |  |
| 39 | `torso_2020_150mm__2__1` | aluminium | 29.4 | 79 |  |
| 40 | `torso_2020_150mm__3__1` | aluminium | 29.4 | 79 |  |
| 41 | `torso_2020_150mm__5__1` | aluminium | 29.4 | 79 |  |
| 42 | `torso_2020_150mm_1` | aluminium | 29.4 | 79 |  |
| 43 | `torso_2020_150mm__4__1` | aluminium | 29.4 | 79 |  |
| 44 | `torso_2020_150mm__1__1` | aluminium | 29.4 | 79 |  |
| 45 | `neck_stack_secondary_1` | printed | 90.8 | 113 |  |
| 46 | `left_battery_mount_1` | printed | 111.6 | 138 |  |
| 47 | `right_battery_mount_1` | printed | 111.6 | 138 |  |
| 48 | `center_bracket_1` | printed | 87.7 | 109 |  |
| 49 | `lumbare_1` | printed | 117.3 | 145 |  |
| 50 | `right_shoulder_motor_adapter_MIR_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__right_shoulder_motor_adapter_MIR_1.stl) |
| 51 | `Power_Converter__1__1` | printed | 158.1 | 196 |  |
| 52 | `Power_Converter_1` | printed | 158.1 | 196 |  |
| 53 | `Power_Converter__2__1` | printed | 158.1 | 196 |  |
| 54 | `lumbar_strap_1` | printed | 68.1 | 84 |  |
| 55 | `torso_2020_100mm__5__1` | aluminium | 19.6 | 53 |  |
| 56 | `torso_2020_100mm__8__1` | aluminium | 19.6 | 53 |  |
| 57 | `torso_2020_100mm__1__1` | aluminium | 19.6 | 53 |  |
| 58 | `torso_2020_100mm__4__1` | aluminium | 19.6 | 53 |  |
| 59 | `torso_2020_100mm__6__1` | aluminium | 19.6 | 53 |  |
| 60 | `torso_2020_100mm__3__1` | aluminium | 19.6 | 53 |  |
| 61 | `torso_2020_100mm__7__1` | aluminium | 19.6 | 53 |  |
| 62 | `torso_2020_100mm__2__1` | aluminium | 19.6 | 53 |  |
| 63 | `naval__1__1` | printed | 60.0 | 74 |  |
| 64 | `naval_1` | printed | 60.0 | 74 |  |
| 65 | `hip_motor_bracket_v5_right_MIR_MIR2_1` | printed | 47.2 | 58 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__hip_motor_bracket_v5_right_MIR_MIR2_1.stl) |
| 66 | `voltage_meter_1` | printed | 85.5 | 106 |  |
| 67 | `naval_strap_1` | printed | 41.6 | 52 |  |
| 68 | `naval_strap__1__1` | printed | 41.6 | 52 |  |
| 69 | `rear_left_rib_1` | printed | 39.9 | 49 |  |
| 70 | `rear_right_rib_1` | printed | 39.9 | 49 |  |
| 71 | `base_stepper_mount__1__1` | printed | 38.2 | 47 |  |
| 72 | `base_stepper_mount_1` | printed | 38.2 | 47 |  |
| 73 | `base_stepper_mount__2__1` | printed | 38.2 | 47 |  |
| 74 | `rear_left_spine_support_MIR_1` | printed | 43.7 | 54 |  |
| 75 | `rear_left_spine_support_1` | printed | 43.7 | 54 |  |
| 76 | `stepper__2__1` | motor | 67.2 | - |  |
| 77 | `stepper__3__1` | motor | 67.2 | - |  |
| 78 | `stepper_1` | motor | 67.3 | - |  |
| 79 | `stepper__1__1` | motor | 67.3 | - |  |
| 80 | `stepper__4__1` | motor | 67.3 | - |  |
| 81 | `stepper__5__1` | motor | 67.3 | - |  |
| 82 | `torso_6band__1__1` | printed | 23.4 | 29 |  |
| 83 | `center_bracket2_1` | printed | 34.3 | 43 |  |
| 84 | `center_bracket2__2__1` | printed | 34.3 | 43 |  |
| 85 | `center_bracket2__1__1` | printed | 34.3 | 43 |  |
| 86 | `killswitch_spine_interface_1` | printed | 36.8 | 46 |  |
| 87 | `battery_monitor_holder_1` | printed | 15.4 | 19 |  |
| 88 | `front_left_shoulder_1` | printed | 31.7 | 39 |  |
| 89 | `front_right_shoulder_1` | printed | 31.7 | 39 |  |
| 90 | `rear_right_shoulder_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_R__rear_right_shoulder_1.stl) |
| 91 | `DRV8825_3D_Printer_Driver_Expansion__2__1` | printed | - | - |  |
| 92 | `DRV8825_3D_Printer_Driver_Expansion__4__1` | printed | - | - |  |
| 93 | `DRV8825_3D_Printer_Driver_Expansion__3__1` | printed | - | - |  |
| 94 | `DRV8825_3D_Printer_Driver_Expansion__5__1` | printed | - | - |  |
| 95 | `DRV8825_3D_Printer_Driver_Expansion__1__1` | printed | - | - |  |
| 96 | `pelvicgirdle_100m_1` | aluminium | 40.0 | 108 |  |
| 97 | `pelvicgirdle_100m__3__1` | aluminium | 40.0 | 108 |  |
| 98 | `pelvicgirdle_100m__1__1` | aluminium | 40.0 | 108 |  |
| 99 | `esp32_30pin_1` | printed | - | - |  |
| 100 | `front_bearing_strap__1__1` | steel | 21.9 | 172 |  |
| 101 | `front_bearing_strap__2__1` | steel | 21.9 | 172 |  |
| 102 | `front_bearing_strap_1` | steel | 21.9 | 172 |  |
| 103 | `back_middle_strap__1__1` | printed | 26.2 | 33 |  |
| 104 | `back_middle_strap_1` | printed | 26.2 | 33 |  |
| 105 | `bearing_rocker_rear_1` | steel | 24.2 | 190 |  |
| 106 | `bearing_rocker_rear__1__1` | steel | 24.2 | 190 |  |
| 107 | `DRV8825_3D_Printer_Driver_Expansion_1` | printed | - | - |  |
| 108 | `right_lower_rib_side_1` | printed | 23.6 | 29 |  |
| 109 | `left_lower_rib_side_1` | printed | 23.6 | 29 |  |
| 110 | `left_middle_rib_1` | printed | 23.1 | 29 |  |
| 111 | `right_middle_rib_1` | printed | 23.1 | 29 |  |
| 112 | `right_front_rib_lower_1` | printed | - | - |  |
| 113 | `left_front_rib_lower_1` | printed | - | - |  |
| 114 | `back_top_1` | printed | 22.2 | 28 |  |
| 115 | `back_top__1__1` | printed | 22.2 | 28 |  |
| 116 | `back_bottom_strap_spine_1` | printed | 20.6 | 26 |  |
| 117 | `back_bottom_strap_spine__1__1` | printed | 20.6 | 26 |  |
| 118 | `hips_front_mount_1` | printed | 19.2 | 24 |  |
| 119 | `right_rear_shoulder_MIR_1` | printed | 20.9 | 26 |  |
| 120 | `right_rear_shoulder_1` | printed | 20.9 | 26 |  |
| 121 | `torso_6band__2__1` | printed | 14.0 | 17 |  |
| 122 | `button_holder_1` | printed | 14.6 | 18 |  |
| 123 | `head_power_supply_bracket_1` | printed | 14.1 | 17 |  |
| 124 | `right_shoulder_top_1` | printed | 18.5 | 23 |  |
| 125 | `right_shoulder_top1_1` | printed | 18.5 | 23 |  |
| 126 | `inner_rear_rocker_bracket_1` | printed | 14.9 | 18 |  |
| 127 | `inner_rear_rocker_bracket_MIR_1` | printed | 14.9 | 18 |  |
| 128 | `center_bracket_waist_hips_1` | printed | 16.9 | 21 |  |
| 129 | `butt_mag_1` | printed | 8.6 | 11 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_R__butt_mag_1.stl) |
| 130 | `butt_mag__1__1` | printed | 8.4 | 10 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__butt_mag__1__1.stl) |
| 131 | `right_shoulder_under_1` | printed | 15.2 | 19 |  |
| 132 | `right_shoulder_under1_1` | printed | 15.2 | 19 |  |
| 133 | `battery_5v_module__1__1` | printed | 18.0 | 22 |  |
| 134 | `battery_5v_module_1` | printed | 18.0 | 22 |  |
| 135 | `butt_adapter_large_motor__1__1` | printed | 20.0 | 25 |  |
| 136 | `butt_adapter_large_motor_1` | printed | 20.0 | 25 |  |
| 137 | `groin_square__1__1` | printed | 14.4 | 18 |  |
| 138 | `groin_square_1` | printed | 14.4 | 18 |  |
| 139 | `bearing_torso_rocker_mount_rear_MIR_1` | printed | 13.2 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_R__bearing_torso_rocker_mount_rear_MIR_1.stl) |
| 140 | `bearing_torso_rocker_mount_rear_1` | printed | 13.2 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/torso/torso_L__bearing_torso_rocker_mount_rear_1.stl) |
| 141 | `esp1_1` | printed | 2.2 | 3 |  |
| 142 | `mcp1_1` | printed | 1.3 | 2 |  |
| 143 | `center_waist_aluminum_strap_1` | aluminium | 3.8 | 10 |  |
| 144 | `skateboard_bearing__5__1` | steel | 2.3 | 18 |  |
| 145 | `skateboard_bearing__6__1` | steel | 2.3 | 18 |  |
| 146 | `skateboard_bearing__3__1` | steel | 2.3 | 18 |  |
| 147 | `skateboard_bearing__4__1` | steel | 2.3 | 18 |  |
| 148 | `skateboard_bearing__2__1` | steel | 2.3 | 18 |  |
| 149 | `skateboard_bearing__1__1` | steel | 2.3 | 18 |  |
| 150 | `base_link` | printed | 1.4 | 2 |  |
| 151 | `mpu1__1__1` | printed | 0.6 | 1 |  |
| 152 | `base_link_0` | printed | 0.1 | 0 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 2: `torso_RMD_X10__1_Rotor_1`

<img src="img/002_where.jpg" width="30%" alt="where torso_RMD_X10__1_Rotor_1 sits"> <img src="img/002_parts.jpg" width="44%" alt="the parts of torso_RMD_X10__1_Rotor_1">

Attaches to `world` through joint `LH_yaw` (revolute, axis Z, -180..180 deg), driven by the **X10-200** (shoulder pitch).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X10-200_LH_yaw_flange` | motor | 32.2 | - | new motor |
| 2 | `ACT_X8-120_LH_pitch_flange` | motor | - | - | new motor |
| 3 | `leftarm_2020_100mm__9__1` | aluminium | 19.6 | 53 |  |
| 4 | `yaw_waist_adapter_motor_exal_MIR1_1` | printed | 37.4 | 46 |  |
| 5 | `shoulder_ex_al_interface__2__1` | aluminium | 27.4 | 74 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_L__shoulder_ex_al_interface__2__1.stl) |
| 6 | `front_bearing_adapter_shoulder_1` | printed | 23.7 | 29 |  |
| 7 | `yaw_cap_1` | printed | 14.8 | 18 |  |
| 8 | `shoulder_roll_al_mot_MIR1__1__1` | aluminium | 14.0 | 38 |  |
| 9 | `shoulder_roll_al_mot_MIR1__2__1` | aluminium | 14.0 | 38 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_L__shoulder_roll_al_mot_MIR1__2__1.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 3: `torso_RMD_X10Rotot_1`

<img src="img/003_where.jpg" width="30%" alt="where torso_RMD_X10Rotot_1 sits"> <img src="img/003_parts.jpg" width="44%" alt="the parts of torso_RMD_X10Rotot_1">

Attaches to `world` through joint `RH_yaw` (revolute, axis Z, -180..180 deg), driven by the **X10-200** (shoulder pitch).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X10-200_RH_yaw_flange` | motor | 32.2 | - | new motor |
| 2 | `ACT_X8-120_RH_pitch_flange` | motor | - | - | new motor |
| 3 | `rightarm_2020_100mm__9__1` | aluminium | 19.6 | 53 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_R__rightarm_2020_100mm__9__1.stl) |
| 4 | `yaw_waist_adapter_motor_exal_MIR1_1` | printed | 37.4 | 46 |  |
| 5 | `shoulder_ex_al_interface__2__1` | aluminium | 27.5 | 74 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_R__shoulder_ex_al_interface__2__1.stl) |
| 6 | `front_bearing_adapter_shoulder_1` | printed | 23.7 | 29 |  |
| 7 | `yaw_cap_1` | printed | 14.8 | 18 |  |
| 8 | `shoulder_roll_al_mot_MIR1__1__1` | aluminium | 13.9 | 38 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_R__shoulder_roll_al_mot_MIR1__1__1.stl) |
| 9 | `shoulder_roll_al_mot_MIR1__2__1` | aluminium | 13.9 | 38 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/torso/torso_R__shoulder_roll_al_mot_MIR1__2__1.stl) |

*To fill:* fasteners · order of the parts · photos · tips

<a id="head"></a>

## Head and neck

### Step 4: `head_5mm_ujoint_base__5__1`

<img src="img/004_where.jpg" width="30%" alt="where head_5mm_ujoint_base__5__1 sits"> <img src="img/004_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base__5__1">

Attaches to `world` through joint `head_Platform_Base_Joint1` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base__5__1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 5: `head_5mm_ujoint_base__2__1`

<img src="img/005_where.jpg" width="30%" alt="where head_5mm_ujoint_base__2__1 sits"> <img src="img/005_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base__2__1">

Attaches to `world` through joint `head_Platform_Base_Joint2` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base__2__1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 6: `head_5mm_ujoint_base__1__1`

<img src="img/006_where.jpg" width="30%" alt="where head_5mm_ujoint_base__1__1 sits"> <img src="img/006_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base__1__1">

Attaches to `world` through joint `head_Platform_Base_Joint3` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base__1__1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 7: `head_5mm_ujoint_base_1`

<img src="img/007_where.jpg" width="30%" alt="where head_5mm_ujoint_base_1 sits"> <img src="img/007_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base_1">

Attaches to `world` through joint `head_Platform_Base_Joint4` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base_1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 8: `head_5mm_ujoint_base__3__1`

<img src="img/008_where.jpg" width="30%" alt="where head_5mm_ujoint_base__3__1 sits"> <img src="img/008_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base__3__1">

Attaches to `world` through joint `head_Platform_Base_Joint5` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base__3__1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 9: `head_5mm_ujoint_base__4__1`

<img src="img/009_where.jpg" width="30%" alt="where head_5mm_ujoint_base__4__1 sits"> <img src="img/009_parts.jpg" width="44%" alt="the parts of head_5mm_ujoint_base__4__1">

Attaches to `world` through joint `head_Platform_Base_Joint6` (fixed), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_5mm_ujoint_base__4__1` | steel | 1.9 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 10: `head_u_joint_center__6__1`

<img src="img/010_where.jpg" width="30%" alt="where head_u_joint_center__6__1 sits"> <img src="img/010_parts.jpg" width="44%" alt="the parts of head_u_joint_center__6__1">

Attaches to `head_5mm_ujoint_base__5__1` through joint `head_Revolute_26` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__6__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 11: `head_u_joint_center__1__1`

<img src="img/011_where.jpg" width="30%" alt="where head_u_joint_center__1__1 sits"> <img src="img/011_parts.jpg" width="44%" alt="the parts of head_u_joint_center__1__1">

Attaches to `head_5mm_ujoint_base__2__1` through joint `head_Revolute_37` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__1__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 12: `head_u_joint_center__3__1`

<img src="img/012_where.jpg" width="30%" alt="where head_u_joint_center__3__1 sits"> <img src="img/012_parts.jpg" width="44%" alt="the parts of head_u_joint_center__3__1">

Attaches to `head_5mm_ujoint_base__1__1` through joint `head_Revolute_47` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__3__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 13: `head_u_joint_center__2__1`

<img src="img/013_where.jpg" width="30%" alt="where head_u_joint_center__2__1 sits"> <img src="img/013_parts.jpg" width="44%" alt="the parts of head_u_joint_center__2__1">

Attaches to `head_5mm_ujoint_base_1` through joint `head_Revolute_57` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__2__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 14: `head_u_joint_center__4__1`

<img src="img/014_where.jpg" width="30%" alt="where head_u_joint_center__4__1 sits"> <img src="img/014_parts.jpg" width="44%" alt="the parts of head_u_joint_center__4__1">

Attaches to `head_5mm_ujoint_base__3__1` through joint `head_Revolute_67` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__4__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 15: `head_u_joint_center__5__1`

<img src="img/015_where.jpg" width="30%" alt="where head_u_joint_center__5__1 sits"> <img src="img/015_parts.jpg" width="44%" alt="the parts of head_u_joint_center__5__1">

Attaches to `head_5mm_ujoint_base__4__1` through joint `head_Revolute_77` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__5__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 16: `head_8mm_ujoint_base__1__1`

<img src="img/016_where.jpg" width="30%" alt="where head_8mm_ujoint_base__1__1 sits"> <img src="img/016_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__1__1">

Attaches to `head_u_joint_center__6__1` through joint `head_Revolute_27` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew__4__1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__1__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 17: `head_8mm_ujoint_base__4__1`

<img src="img/017_where.jpg" width="30%" alt="where head_8mm_ujoint_base__4__1 sits"> <img src="img/017_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__4__1">

Attaches to `head_u_joint_center__1__1` through joint `head_Revolute_38` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew__5__1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__4__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 18: `head_8mm_ujoint_base__5__1`

<img src="img/018_where.jpg" width="30%" alt="where head_8mm_ujoint_base__5__1 sits"> <img src="img/018_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__5__1">

Attaches to `head_u_joint_center__3__1` through joint `head_Revolute_48` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew__1__1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__5__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 19: `head_8mm_ujoint_base__6__1`

<img src="img/019_where.jpg" width="30%" alt="where head_8mm_ujoint_base__6__1 sits"> <img src="img/019_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__6__1">

Attaches to `head_u_joint_center__2__1` through joint `head_Revolute_58` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew_1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__6__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 20: `head_8mm_ujoint_base__3__1`

<img src="img/020_where.jpg" width="30%" alt="where head_8mm_ujoint_base__3__1 sits"> <img src="img/020_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__3__1">

Attaches to `head_u_joint_center__4__1` through joint `head_Revolute_68` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew__3__1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__3__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 21: `head_8mm_ujoint_base__2__1`

<img src="img/021_where.jpg" width="30%" alt="where head_8mm_ujoint_base__2__1 sits"> <img src="img/021_parts.jpg" width="44%" alt="the parts of head_8mm_ujoint_base__2__1">

Attaches to `head_u_joint_center__5__1` through joint `head_Revolute_78` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leadscrew__2__1` | steel | 5.0 | 39 |  |
| 2 | `head_8mm_ujoint_base__2__1` | steel | 1.7 | 13 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 22: `head_screw_reciever_1`

<img src="img/022_where.jpg" width="30%" alt="where head_screw_reciever_1 sits"> <img src="img/022_parts.jpg" width="44%" alt="the parts of head_screw_reciever_1">

Attaches to `head_8mm_ujoint_base__1__1` through joint `head_LeadScrew1` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath__4__1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever_1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base__8__1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture_1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 23: `head_screw_reciever__4__1`

<img src="img/023_where.jpg" width="30%" alt="where head_screw_reciever__4__1 sits"> <img src="img/023_parts.jpg" width="44%" alt="the parts of head_screw_reciever__4__1">

Attaches to `head_8mm_ujoint_base__4__1` through joint `head_LeadScrew2` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath__1__1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever__4__1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base__7__1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture__1__1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 24: `head_screw_reciever__1__1`

<img src="img/024_where.jpg" width="30%" alt="where head_screw_reciever__1__1 sits"> <img src="img/024_parts.jpg" width="44%" alt="the parts of head_screw_reciever__1__1">

Attaches to `head_8mm_ujoint_base__5__1` through joint `head_LeadScrew3` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath__3__1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever__1__1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base__9__1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture__2__1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 25: `head_screw_reciever__2__1`

<img src="img/025_where.jpg" width="30%" alt="where head_screw_reciever__2__1 sits"> <img src="img/025_parts.jpg" width="44%" alt="the parts of head_screw_reciever__2__1">

Attaches to `head_8mm_ujoint_base__6__1` through joint `head_LeadScrew4` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath__5__1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever__2__1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base__10__1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture__5__1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 26: `head_screw_reciever__3__1`

<img src="img/026_where.jpg" width="30%" alt="where head_screw_reciever__3__1 sits"> <img src="img/026_parts.jpg" width="44%" alt="the parts of head_screw_reciever__3__1">

Attaches to `head_8mm_ujoint_base__3__1` through joint `head_LeadScrew5` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath_1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever__3__1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base_1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture__4__1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 27: `head_screw_reciever__5__1`

<img src="img/027_where.jpg" width="30%" alt="where head_screw_reciever__5__1 sits"> <img src="img/027_parts.jpg" width="44%" alt="the parts of head_screw_reciever__5__1">

Attaches to `head_8mm_ujoint_base__2__1` through joint `head_LeadScrew6` (prismatic, axis , -0..0 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `newsheath__2__1` | printed | 15.2 | 19 |  |
| 2 | `screw_reciever__5__1` | steel | 1.3 | 11 |  |
| 3 | `head_8mm_ujoint_base__11__1` | steel | 1.7 | 13 |  |
| 4 | `top_stewart_lead_screw_u_joint_fixture__3__1` | steel | 0.2 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 28: `head_u_joint_center__8__1`

<img src="img/028_where.jpg" width="30%" alt="where head_u_joint_center__8__1 sits"> <img src="img/028_parts.jpg" width="44%" alt="the parts of head_u_joint_center__8__1">

Attaches to `head_screw_reciever_1` through joint `head_Revolute_34` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint2` (to `head_10mm_ujoint_base__4__1`), `head_joint6` (to `head_10mm_ujoint_base__5__1`), `head_joint5` (to `head_10mm_ujoint_base_1`), `head_joint4` (to `head_10mm_ujoint_base__1__1`), `head_joint3` (to `head_10mm_ujoint_base__2__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_00_top_lvl_p3737_01142022_1` | printed | - | - |  |
| 2 | `head_245_82972_0000_000_asm_07192018_B_1` | printed | - | - |  |
| 3 | `cap_1` | printed | 201.3 | 250 |  |
| 4 | `temple2_1` | printed | 228.9 | 284 |  |
| 5 | `rear_base_1` | printed | 153.2 | 190 |  |
| 6 | `Intel_RealSense_D455_CAD_external_1` | printed | - | - |  |
| 7 | `neck_back_1` | printed | 122.8 | 152 |  |
| 8 | `mouth2_1` | printed | 66.9 | 83 |  |
| 9 | `base_cover_1` | printed | 114.2 | 142 |  |
| 10 | `radiosheath_1` | printed | 19.3 | 24 |  |
| 11 | `GPIO_Rail_AGX_1` | printed | 95.1 | 118 |  |
| 12 | `front_plate_1` | printed | - | - |  |
| 13 | `realsense_bracket_1` | printed | - | - |  |
| 14 | `new_neck_1` | printed | 63.5 | 79 |  |
| 15 | `realsense_2_1` | printed | 24.0 | 30 |  |
| 16 | `usbhybrid_2` | printed | 24.6 | 30 |  |
| 17 | `usbhybrid_1` | printed | 24.6 | 30 |  |
| 18 | `inner_antenna_holder_1` | printed | 10.4 | 13 |  |
| 19 | `rear_antenna_mount_1` | printed | 3.9 | 5 |  |
| 20 | `ultrasonic_2` | printed | 5.2 | 6 |  |
| 21 | `ultrasonic_1` | printed | 5.2 | 6 |  |
| 22 | `head_10mm_ujoint_base__3__1` | steel | 1.4 | 11 |  |
| 23 | `head_20mm_antenna_3` | printed | 1.2 | 1 |  |
| 24 | `head_20mm_antenna_2` | printed | 1.2 | 1 |  |
| 25 | `head_20mm_antenna_1` | printed | 1.2 | 1 |  |
| 26 | `head_20mm_antenna_4` | printed | 1.2 | 1 |  |
| 27 | `head_20mm_antenna_5` | printed | 1.2 | 1 |  |
| 28 | `head_20mm_antenna_6` | printed | 1.2 | 1 |  |
| 29 | `u_joint_center__8__1` | steel | 1.0 | 8 |  |
| 30 | `m4_bolt_head_10` | printed | 0.2 | 0 |  |
| 31 | `m4_bolt_head_13` | printed | 0.2 | 0 |  |
| 32 | `m4_bolt_head_15` | printed | 0.2 | 0 |  |
| 33 | `m4_bolt_head_12` | printed | 0.2 | 0 |  |
| 34 | `m4_bolt_head_6` | printed | 0.2 | 0 |  |
| 35 | `m4_bolt_head_7` | printed | 0.2 | 0 |  |
| 36 | `m4_bolt_head_18` | printed | 0.2 | 0 |  |
| 37 | `m4_bolt_head_20` | printed | 0.2 | 0 |  |
| 38 | `m4_bolt_head_3` | printed | 0.2 | 0 |  |
| 39 | `m4_bolt_head_16` | printed | 0.2 | 0 |  |
| 40 | `m4_bolt_head_19` | printed | 0.2 | 0 |  |
| 41 | `m4_bolt_head_22` | printed | 0.2 | 0 |  |
| 42 | `m4_bolt_head_21` | printed | 0.2 | 0 |  |
| 43 | `m4_bolt_head_1` | printed | 0.2 | 0 |  |
| 44 | `m4_bolt_head_11` | printed | 0.2 | 0 |  |
| 45 | `m4_bolt_head_17` | printed | 0.2 | 0 |  |
| 46 | `m4_bolt_head_23` | printed | 0.2 | 0 |  |
| 47 | `m4_bolt_head_9` | printed | 0.2 | 0 |  |
| 48 | `m4_bolt_head_8` | printed | 0.2 | 0 |  |
| 49 | `m4_bolt_head_2` | printed | 0.2 | 0 |  |
| 50 | `m4_bolt_head_4` | printed | 0.2 | 0 |  |
| 51 | `m4_bolt_head_14` | printed | 0.2 | 0 |  |
| 52 | `m4_bolt_head_5` | printed | 0.2 | 0 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 29: `head_u_joint_center__11__1`

<img src="img/029_where.jpg" width="30%" alt="where head_u_joint_center__11__1 sits"> <img src="img/029_parts.jpg" width="44%" alt="the parts of head_u_joint_center__11__1">

Attaches to `head_screw_reciever__4__1` through joint `head_Revolute_44` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__11__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 30: `head_u_joint_center__7__1`

<img src="img/030_where.jpg" width="30%" alt="where head_u_joint_center__7__1 sits"> <img src="img/030_parts.jpg" width="44%" alt="the parts of head_u_joint_center__7__1">

Attaches to `head_screw_reciever__1__1` through joint `head_Revolute_54` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__7__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 31: `head_u_joint_center__9__1`

<img src="img/031_where.jpg" width="30%" alt="where head_u_joint_center__9__1 sits"> <img src="img/031_parts.jpg" width="44%" alt="the parts of head_u_joint_center__9__1">

Attaches to `head_screw_reciever__2__1` through joint `head_Revolute_64` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__9__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 32: `head_u_joint_center_1`

<img src="img/032_where.jpg" width="30%" alt="where head_u_joint_center_1 sits"> <img src="img/032_parts.jpg" width="44%" alt="the parts of head_u_joint_center_1">

Attaches to `head_screw_reciever__3__1` through joint `head_Revolute_74` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center_1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 33: `head_u_joint_center__10__1`

<img src="img/033_where.jpg" width="30%" alt="where head_u_joint_center__10__1 sits"> <img src="img/033_parts.jpg" width="44%" alt="the parts of head_u_joint_center__10__1">

Attaches to `head_screw_reciever__5__1` through joint `head_Revolute_84` (revolute, axis X, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `u_joint_center__10__1` | steel | 1.0 | 8 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 34: `head_10mm_ujoint_base__4__1`

<img src="img/034_where.jpg" width="30%" alt="where head_10mm_ujoint_base__4__1 sits"> <img src="img/034_parts.jpg" width="44%" alt="the parts of head_10mm_ujoint_base__4__1">

Attaches to `head_u_joint_center__11__1` through joint `head_Revolute_45` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint2` (to `head_u_joint_center__8__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_10mm_ujoint_base__4__1` | steel | 1.4 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 35: `head_10mm_ujoint_base__2__1`

<img src="img/035_where.jpg" width="30%" alt="where head_10mm_ujoint_base__2__1 sits"> <img src="img/035_parts.jpg" width="44%" alt="the parts of head_10mm_ujoint_base__2__1">

Attaches to `head_u_joint_center__7__1` through joint `head_Revolute_55` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint3` (to `head_u_joint_center__8__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_10mm_ujoint_base__2__1` | steel | 1.4 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 36: `head_10mm_ujoint_base__1__1`

<img src="img/036_where.jpg" width="30%" alt="where head_10mm_ujoint_base__1__1 sits"> <img src="img/036_parts.jpg" width="44%" alt="the parts of head_10mm_ujoint_base__1__1">

Attaches to `head_u_joint_center__9__1` through joint `head_Revolute_65` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint4` (to `head_u_joint_center__8__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_10mm_ujoint_base__1__1` | steel | 1.4 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 37: `head_10mm_ujoint_base_1`

<img src="img/037_where.jpg" width="30%" alt="where head_10mm_ujoint_base_1 sits"> <img src="img/037_parts.jpg" width="44%" alt="the parts of head_10mm_ujoint_base_1">

Attaches to `head_u_joint_center_1` through joint `head_Revolute_75` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint5` (to `head_u_joint_center__8__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_10mm_ujoint_base_1` | steel | 1.4 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 38: `head_10mm_ujoint_base__5__1`

<img src="img/038_where.jpg" width="30%" alt="where head_10mm_ujoint_base__5__1 sits"> <img src="img/038_parts.jpg" width="44%" alt="the parts of head_10mm_ujoint_base__5__1">

Attaches to `head_u_joint_center__10__1` through joint `head_Revolute_85` (revolute, axis X, -180..180 deg), passive.
Closes the linkage loops `head_joint6` (to `head_u_joint_center__8__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `head_10mm_ujoint_base__5__1` | steel | 1.4 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

<a id="pelvis"></a>

## Pelvis and hips

### Step 39: `PG_RMD_X10_S2_MIR4__2_Rotor_1`

<img src="img/039_where.jpg" width="30%" alt="where PG_RMD_X10_S2_MIR4__2_Rotor_1 sits"> <img src="img/039_parts.jpg" width="44%" alt="the parts of PG_RMD_X10_S2_MIR4__2_Rotor_1">

Attaches to `world` through joint `PG_left_leg_pitch` (revolute, axis X, -15..30 deg), driven by the **X8-120** (hip roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_PG_left_leg_roll` | motor | 83.8 | - | new motor |
| 2 | `hip_roll_al_bracket_1` | aluminium | 81.2 | 219 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_bracket_1.stl) |
| 3 | `hip_roll_al_bracket_MIR__1__1` | aluminium | 84.2 | 227 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_bracket_MIR__1__1.stl) |
| 4 | `ACT_X8-120_PG_left_leg_pitch_flange` | motor | - | - | new motor |
| 5 | `pelvicgirdle_2020_100mm__2___1__1` | aluminium | 19.6 | 53 |  |
| 6 | `pelvicgirdle_2020_100mm__7___1__1` | aluminium | 19.6 | 53 |  |
| 7 | `pelvicgirdle_6band__4__1` | printed | 37.5 | 46 |  |
| 8 | `yaw_waist_adapter_motor_exal_MIR1__2__1` | printed | 40.8 | 51 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/pelvic_girdle/PG__yaw_waist_adapter_motor_exal_MIR1__2__1.stl) |
| 9 | `encoder_butt_1` | printed | 23.8 | 30 |  |
| 10 | `side_band_brick_double__3__1` | printed | 19.3 | 24 |  |
| 11 | `side_band_brick_double__2__1` | printed | 19.3 | 24 |  |
| 12 | `pelvicgirdle_100m__2__1` | aluminium | 40.0 | 108 |  |
| 13 | `front_motor_roll_nut_1` | printed | 19.6 | 24 |  |
| 14 | `motor_yaw_cap__2__1` | printed | 17.6 | 22 |  |
| 15 | `center_band_brick__5__1` | printed | 9.4 | 12 |  |
| 16 | `hip_roll_front_bracket_strap_motor__1__1` | printed | 13.7 | 17 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/pelvic_girdle/PG__hip_roll_front_bracket_strap_motor__1__1.stl) |
| 17 | `hip_roll_front_bracket_strap_motor__3__1` | printed | 14.7 | 18 |  |
| 18 | `hard_limit_MIR_1` | printed | 11.8 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 40: `PG_RMD_X10_S2_MIR4__1_Rotor_1`

<img src="img/040_where.jpg" width="30%" alt="where PG_RMD_X10_S2_MIR4__1_Rotor_1 sits"> <img src="img/040_parts.jpg" width="44%" alt="the parts of PG_RMD_X10_S2_MIR4__1_Rotor_1">

Attaches to `world` through joint `PG_right_leg_pitch` (revolute, axis X, -30..15 deg), driven by the **X8-120** (hip roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_PG_right_leg_roll` | motor | 83.8 | - | new motor |
| 2 | `hip_roll_al_bracket_MIR_1` | aluminium | 81.1 | 219 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_bracket_MIR_1.stl) |
| 3 | `hip_roll_al_bracket__1__1` | aluminium | 84.2 | 227 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_bracket__1__1.stl) |
| 4 | `ACT_X8-120_PG_right_leg_pitch_flange` | motor | - | - | new motor |
| 5 | `pelvicgirdle_2020_100mm__3___1__1` | aluminium | 19.6 | 53 |  |
| 6 | `pelvicgirdle_2020_100mm__5___1__1` | aluminium | 19.6 | 53 |  |
| 7 | `yaw_waist_adapter_motor_exal_MIR1__1___1__1` | printed | 40.5 | 50 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/pelvic_girdle/PG__yaw_waist_adapter_motor_exal_MIR1__1___1__1.stl) |
| 8 | `pelvicgirdle_6band__3__1` | printed | 24.0 | 30 |  |
| 9 | `encoder_butt__1__1` | printed | 23.8 | 30 |  |
| 10 | `side_band_brick_double__1__1` | printed | 19.3 | 24 |  |
| 11 | `side_band_brick_double_1` | printed | 19.3 | 24 |  |
| 12 | `pelvicgirdle_100m__4__1` | aluminium | 40.0 | 108 |  |
| 13 | `front_motor_roll_nut__1__1` | printed | 19.6 | 24 |  |
| 14 | `motor_yaw_cap__3__1` | printed | 17.6 | 22 |  |
| 15 | `center_band_brick__6__1` | printed | 9.4 | 12 |  |
| 16 | `hip_roll_front_bracket_strap_motor__2__1` | printed | 13.7 | 17 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/pelvic_girdle/PG__hip_roll_front_bracket_strap_motor__2__1.stl) |
| 17 | `hip_roll_front_bracket_strap_motor_1` | printed | 14.7 | 18 |  |
| 18 | `hard_limit_1` | printed | 11.8 | 15 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 41: `PG_RMD_X10_V3Rotor_1`

<img src="img/041_where.jpg" width="30%" alt="where PG_RMD_X10_V3Rotor_1 sits"> <img src="img/041_parts.jpg" width="44%" alt="the parts of PG_RMD_X10_V3Rotor_1">

Attaches to `PG_RMD_X10_S2_MIR4__2_Rotor_1` through joint `PG_left_leg_roll` (revolute, axis X, -30..30 deg), driven by the **X8-120** (hip yaw).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_LL_hip_joint_flange` | motor | - | - | new motor |
| 2 | `ACT_X8-120_PG_left_leg_roll_flange` | motor | 25.3 | - | new motor |
| 3 | `pelvicgirdle_2020_100mm__1___1__1` | aluminium | 19.6 | 53 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__pelvicgirdle_2020_100mm__1___1__1.stl) |
| 4 | `yaw_waist_adapter_motor_exal_MIR1__4__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/pelvic_girdle/PG__yaw_waist_adapter_motor_exal_MIR1__4__1.stl) |
| 5 | `hip_roll_al_mot_MIR2_1` | aluminium | 24.2 | 65 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_mot_MIR2_1.stl) |
| 6 | `hip_roll_al_mot_MIR2__3__1` | aluminium | 24.6 | 66 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_mot_MIR2__3__1.stl) |
| 7 | `motor_yaw_cap__4__1` | printed | 17.6 | 22 |  |
| 8 | `motor_yaw_cap__1__1` | printed | 1.4 | 2 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/pelvic_girdle/PG__motor_yaw_cap__1__1.stl) |
| 9 | `encoder_magnet_leg_1` | printed | 1.6 | 2 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 42: `PG_RMD_X10_V3__1_Rotor_1`

<img src="img/042_where.jpg" width="30%" alt="where PG_RMD_X10_V3__1_Rotor_1 sits"> <img src="img/042_parts.jpg" width="44%" alt="the parts of PG_RMD_X10_V3__1_Rotor_1">

Attaches to `PG_RMD_X10_S2_MIR4__1_Rotor_1` through joint `PG_right_leg_roll` (revolute, axis X, -30..30 deg), driven by the **X8-120** (hip yaw).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_RL_hip_joint_flange` | motor | - | - | new motor |
| 2 | `ACT_X8-120_PG_right_leg_roll_flange` | motor | 25.3 | - | new motor |
| 3 | `pelvicgirdle_2020_100mm__6___1__1` | aluminium | 19.6 | 53 |  |
| 4 | `yaw_waist_adapter_motor_exal_MIR1__3__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/pelvic_girdle/PG__yaw_waist_adapter_motor_exal_MIR1__3__1.stl) |
| 5 | `hip_roll_al_mot_MIR2__2__1` | aluminium | 24.2 | 65 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/pelvic_girdle/PG__hip_roll_al_mot_MIR2__2__1.stl) |
| 6 | `hip_roll_al_mot_MIR2__1__1` | aluminium | 24.7 | 67 |  |
| 7 | `motor_yaw_cap__5__1` | printed | 17.6 | 22 |  |
| 8 | `hip_yaw_chromatic_encoder_1` | printed | 7.1 | 9 |  |
| 9 | `motor_yaw_cap_1` | printed | 1.4 | 2 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/pelvic_girdle/PG__motor_yaw_cap_1.stl) |
| 10 | `encoder_magnet_leg__1__1` | printed | 1.6 | 2 |  |

*To fill:* fasteners · order of the parts · photos · tips

<a id="left-leg"></a>

## Left leg

### Step 43: `LL_RMD_X10_S2_MIR4__3_Stator_1`

<img src="img/043_where.jpg" width="30%" alt="where LL_RMD_X10_S2_MIR4__3_Stator_1 sits"> <img src="img/043_parts.jpg" width="44%" alt="the parts of LL_RMD_X10_S2_MIR4__3_Stator_1">

Attaches to `PG_RMD_X10_V3Rotor_1` through joint `LL_hip_joint` (revolute, axis Z, -50..30 deg), driven by the **X8-120** (hip pitch).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X10-200_LL_knee_actuator_joint` | motor | 139.7 | - | new motor |
| 2 | `ACT_X8-120_LL_hip_joint` | motor | - | - | new motor |
| 3 | `hip_motor_bracket_v5_right_MIR__1__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__hip_motor_bracket_v5_right_MIR__1__1.stl) |
| 4 | `hip_motor_bracket_v5_right_MIR_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__hip_motor_bracket_v5_right_MIR_1.stl) |
| 5 | `thigh_outer_encoder_mount__1__1` | printed | 25.1 | 31 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__thigh_outer_encoder_mount__1__1.stl) |
| 6 | `innner_thigh_magnet_encoder__1__1` | printed | 23.8 | 30 |  |
| 7 | `leg_pitch_elastic__2__1` | printed | 21.0 | 26 |  |
| 8 | `leg_pitch_elastic__1__1` | printed | 21.0 | 26 |  |
| 9 | `leg_pitch_elastic_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__leg_pitch_elastic_1.stl) |
| 10 | `leg_pitch_elastic__3__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__leg_pitch_elastic__3__1.stl) |
| 11 | `limit_bracket_knee_1` | printed | 8.7 | 11 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__limit_bracket_knee_1.stl) |
| 12 | `knee_bend_motor_bracket_hip_1` | printed | 9.2 | 11 |  |
| 13 | `knee_bend_motor_bracket_hip__1__1` | printed | 7.2 | 9 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__knee_bend_motor_bracket_hip__1__1.stl) |
| 14 | `skateboard_bearing__8__1` | steel | 2.3 | 18 |  |
| 15 | `skateboard_bearing__15__1` | steel | 2.3 | 18 |  |
| 16 | `NO_NC_Bump_Switch_1` | printed | 1.3 | 2 |  |
| 17 | `NO_NC_Bump_Switch__1__1` | printed | 1.3 | 2 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 44: `LL_bearingstrap_1`

<img src="img/044_where.jpg" width="30%" alt="where LL_bearingstrap_1 sits"> <img src="img/044_parts.jpg" width="44%" alt="the parts of LL_bearingstrap_1">

Attaches to `LL_RMD_X10_S2_MIR4__3_Stator_1` through joint `LL_Revolute33` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Revolute46` (to `LL_skateboard_bearing__14__1`), `LL_Revolute48` (to `LL_skateboard_bearing__13__1`), `LL_Fixed_Thigh` (to `LL_bearingstrap_inner_thigh_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `flank_front__1__1` | printed | 110.5 | 137 |  |
| 2 | `leftleg_2020_300mm__2__1` | aluminium | 58.9 | 159 |  |
| 3 | `double_bracket_1` | printed | 92.7 | 115 |  |
| 4 | `bearingstrap_1` | steel | 32.0 | 252 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 45: `LL_bearingstrap_inner_thigh_1`

<img src="img/045_where.jpg" width="30%" alt="where LL_bearingstrap_inner_thigh_1 sits"> <img src="img/045_parts.jpg" width="44%" alt="the parts of LL_bearingstrap_inner_thigh_1">

Attaches to `LL_RMD_X10_S2_MIR4__3_Stator_1` through joint `LL_Revolute37` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Fixed_Thigh` (to `LL_bearingstrap_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `flank_front_1` | printed | 110.5 | 137 |  |
| 2 | `leftleg_2020_150mm__1___1__1` | aluminium | 29.4 | 79 |  |
| 3 | `leftleg_6band__5__1` | printed | - | - |  |
| 4 | `leftleg_2020_100mm__12__1` | aluminium | 19.6 | 53 |  |
| 5 | `bearingstrap_inner_thigh_1` | steel | 33.5 | 263 |  |
| 6 | `thigh_bracket_1` | printed | 32.6 | 40 |  |
| 7 | `leg_thigh_knee_support_bottom_1` | printed | 18.0 | 22 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 46: `LL_RMD_X10_S2_MIR4Rotor_1`

<img src="img/046_where.jpg" width="30%" alt="where LL_RMD_X10_S2_MIR4Rotor_1 sits"> <img src="img/046_parts.jpg" width="44%" alt="the parts of LL_RMD_X10_S2_MIR4Rotor_1">

Attaches to `LL_RMD_X10_S2_MIR4__3_Stator_1` through joint `LL_knee_actuator_joint` (revolute, axis Z, 0..30 deg), driven by the **X10-200** (knee).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leftleg_2020_300mm__1__1` | aluminium | 58.9 | 159 |  |
| 2 | `flank_front_flipped_1` | printed | 68.4 | 85 |  |
| 3 | `flank__1__1` | printed | 65.7 | 81 |  |
| 4 | `flank_1` | printed | 65.7 | 81 |  |
| 5 | `hip_ex_al_base_MIR_1` | aluminium | 117.2 | 316 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/left_leg/LL__hip_ex_al_base_MIR_1.stl) |
| 6 | `ACT_X10-200_LL_knee_actuator_joint_flange` | motor | 32.2 | - | new motor |
| 7 | `motorcap_KNEE_MIR_1` | printed | 93.0 | 115 |  |
| 8 | `multiplex_stack_1` | printed | 26.7 | 33 |  |
| 9 | `bearingstrap__1__1` | steel | 32.0 | 251 |  |
| 10 | `knee_lock_2_b_1` | printed | 21.3 | 26 |  |
| 11 | `knee_lock_2_b_2` | printed | 21.3 | 26 |  |
| 12 | `thigh_nub_1` | printed | 4.0 | 5 |  |
| 13 | `magmount__1__1` | printed | 2.2 | 3 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 47: `LL_skateboard_bearing__20__1`

<img src="img/047_where.jpg" width="30%" alt="where LL_skateboard_bearing__20__1 sits"> <img src="img/047_parts.jpg" width="44%" alt="the parts of LL_skateboard_bearing__20__1">

Attaches to `LL_bearingstrap_1` through joint `LL_Revolute47` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Revolute57` (to `LL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `knee_strap_second_test__1__1` | printed | 31.9 | 40 |  |
| 2 | `skateboard_bearing__19__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__20__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 48: `LL_skateboard_bearing__16__1`

<img src="img/048_where.jpg" width="30%" alt="where LL_skateboard_bearing__16__1 sits"> <img src="img/048_parts.jpg" width="44%" alt="the parts of LL_skateboard_bearing__16__1">

Attaches to `LL_bearingstrap_1` through joint `LL_Revolute49` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Revolute58` (to `LL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `knee_strap_second_test_1` | printed | 31.9 | 40 |  |
| 2 | `skateboard_bearing__18__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__16__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 49: `LL_skateboard_bearing__13__1`

<img src="img/049_where.jpg" width="30%" alt="where LL_skateboard_bearing__13__1 sits"> <img src="img/049_parts.jpg" width="44%" alt="the parts of LL_skateboard_bearing__13__1">

Attaches to `LL_RMD_X10_S2_MIR4Rotor_1` through joint `LL_Revolute28` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Revolute48` (to `LL_bearingstrap_1`), `LL_Revolute121` (to `LL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `conjstraint_knee_test_oute_1` | printed | 86.1 | 107 |  |
| 2 | `skateboard_bearing__13__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__12__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 50: `LL_skateboard_bearing__14__1`

<img src="img/050_where.jpg" width="30%" alt="where LL_skateboard_bearing__14__1 sits"> <img src="img/050_parts.jpg" width="44%" alt="the parts of LL_skateboard_bearing__14__1">

Attaches to `LL_RMD_X10_S2_MIR4Rotor_1` through joint `LL_Revolute29` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LL_Revolute46` (to `LL_bearingstrap_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `conjstraint_knee_test_oute_MIR_1` | printed | 86.5 | 107 |  |
| 2 | `skateboard_bearing__14__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__17__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 51: `LL_double_bracket_10deg_MIR_MIR_MIR_1`

<img src="img/051_where.jpg" width="30%" alt="where LL_double_bracket_10deg_MIR_MIR_MIR_1 sits"> <img src="img/051_parts.jpg" width="44%" alt="the parts of LL_double_bracket_10deg_MIR_MIR_MIR_1">

Attaches to `LL_skateboard_bearing__14__1` through joint `LL_Revolute119` (revolute), passive.
Closes the linkage loops `LL_Revolute57` (to `LL_skateboard_bearing__20__1`), `LL_Revolute58` (to `LL_skateboard_bearing__16__1`), `LL_Revolute121` (to `LL_skateboard_bearing__13__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leftleg_2020_400mm_1` | aluminium | 78.5 | 212 |  |
| 2 | `ACT_X6-60_LL_Revolute81` | motor | - | - | new motor |
| 3 | `ACT_X6-60_LL_Revolute67` | motor | - | - | new motor |
| 4 | `leftleg_400mmexal_MIR2_MIR3_1` | printed | 160.0 | 198 |  |
| 5 | `calf_cover_1` | printed | 52.9 | 66 |  |
| 6 | `calf_cover_2` | printed | 52.9 | 66 |  |
| 7 | `double_bracket_10deg_MIR_MIR_MIR_1` | printed | 97.5 | 121 |  |
| 8 | `motor_calf_exal_mount_2` | printed | 48.5 | 60 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__motor_calf_exal_mount_2.stl) |
| 9 | `ankle_thick_1` | printed | 75.9 | 94 |  |
| 10 | `calf_skin_1` | printed | 60.1 | 75 |  |
| 11 | `calf_skin_flip_1` | printed | 60.1 | 75 |  |
| 12 | `motor_calf_exal_mount_4` | printed | 40.1 | 50 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__motor_calf_exal_mount_4.stl) |
| 13 | `calf_lower_bracket_left_1` | printed | 33.4 | 41 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__calf_lower_bracket_left_1.stl) |
| 14 | `calf_lower_bracket_1` | printed | - | - |  |
| 15 | `ankle_side_bracket_1` | printed | 21.5 | 27 |  |
| 16 | `ankle_side_bracket_2` | printed | 21.5 | 27 |  |
| 17 | `bearing_sensor_adapter_arm_1` | printed | 8.2 | 10 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__bearing_sensor_adapter_arm_1.stl) |
| 18 | `bearing_sensor_adapter_arm_2` | printed | 8.2 | 10 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__bearing_sensor_adapter_arm_2.stl) |
| 19 | `motor_calf_exal_mount_1` | printed | 12.6 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__motor_calf_exal_mount_1.stl) |
| 20 | `motor_calf_exal_mount_3` | printed | 12.5 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__motor_calf_exal_mount_3.stl) |
| 21 | `bearing_sensor_adapter_1` | printed | 3.1 | 4 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__bearing_sensor_adapter_1.stl) |
| 22 | `bearing_sensor_adapter_2` | printed | 3.1 | 4 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_leg/LL__bearing_sensor_adapter_2.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 52: `LL_calf_motor_driver_ext_1`

<img src="img/052_where.jpg" width="30%" alt="where LL_calf_motor_driver_ext_1 sits"> <img src="img/052_parts.jpg" width="44%" alt="the parts of LL_calf_motor_driver_ext_1">

Attaches to `LL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `LL_Revolute67` (revolute, axis Z, -50..60 deg), driven by the **X6-60** (ankle A).
Closes the linkage loops `LL_Revolute112` (to `LL_290mm_tie_rod_v1_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X6-60_LL_Revolute67_flange` | motor | - | - | new motor |
| 2 | `calf_motor_driver_ext_1` | printed | 37.4 | 46 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/left_leg/LL__calf_motor_driver_ext_1.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 53: `LL_290mm_tie_rod_v1_1`

<img src="img/053_where.jpg" width="30%" alt="where LL_290mm_tie_rod_v1_1 sits"> <img src="img/053_parts.jpg" width="44%" alt="the parts of LL_290mm_tie_rod_v1_1">

Held by loop joints only (a linkage member: tie rod or its bearing).
Closes the linkage loops `LL_Revolute112` (to `LL_calf_motor_driver_ext_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leftleg_290mm_tie_rod_v1_1` | steel | 40.1 | 315 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 54: `LL_calf_motor_driver_ext_2`

<img src="img/054_where.jpg" width="30%" alt="where LL_calf_motor_driver_ext_2 sits"> <img src="img/054_parts.jpg" width="44%" alt="the parts of LL_calf_motor_driver_ext_2">

Attaches to `LL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `LL_Revolute81` (revolute, axis Z, -50..60 deg), driven by the **X6-60** (ankle B).
Closes the linkage loops `LL_Revolute111` (to `LL_210mm_tie_rod_v1_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X6-60_LL_Revolute81_flange` | motor | - | - | new motor |
| 2 | `calf_motor_driver_ext_2` | printed | 37.5 | 47 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/left_leg/LL__calf_motor_driver_ext_2.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 55: `LL_210mm_tie_rod_v1_1`

<img src="img/055_where.jpg" width="30%" alt="where LL_210mm_tie_rod_v1_1 sits"> <img src="img/055_parts.jpg" width="44%" alt="the parts of LL_210mm_tie_rod_v1_1">

Held by loop joints only (a linkage member: tie rod or its bearing).
Closes the linkage loops `LL_Revolute111` (to `LL_calf_motor_driver_ext_2`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leftleg_210mm_tie_rod_v1_1` | steel | 30.9 | 242 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 56: `LL_basis_left_1`

<img src="img/056_where.jpg" width="30%" alt="where LL_basis_left_1 sits"> <img src="img/056_parts.jpg" width="44%" alt="the parts of LL_basis_left_1">

Attaches to `LL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `LL_Revolute87` (revolute, axis Z, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `basis_left_1` | printed | 89.1 | 110 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 57: `LL_skateboard_bearing_left_2`

<img src="img/057_where.jpg" width="30%" alt="where LL_skateboard_bearing_left_2 sits"> <img src="img/057_parts.jpg" width="44%" alt="the parts of LL_skateboard_bearing_left_2">

Attaches to `LL_290mm_tie_rod_v1_1` through joint `LL_Revolute117` (spherical), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `leftleg_2020_150mm__6__2` | aluminium | 29.4 | 79 |  |
| 2 | `leftleg_2020_150mm__6__1` | aluminium | 29.4 | 79 |  |
| 3 | `toes_1` | printed | 88.4 | 110 |  |
| 4 | `toes_rotor_1` | motor | 71.8 | - |  |
| 5 | `tie_rod_ankle_brackket_left1_1` | steel | 61.1 | 479 |  |
| 6 | `tie_rod_ankle_brackket_left_1` | steel | 61.2 | 481 |  |
| 7 | `heel_bracket_left_1` | printed | 74.8 | 93 |  |
| 8 | `heel_bracketleft_1` | printed | 71.1 | 88 |  |
| 9 | `foot_top_1` | printed | 40.5 | 50 |  |
| 10 | `heel_topleft_1` | printed | 29.6 | 37 |  |
| 11 | `heel_top_MIRleft_1` | printed | 29.6 | 37 |  |
| 12 | `new_heel_1` | printed | 30.3 | 38 |  |
| 13 | `new_heel_opposing_1` | printed | 30.3 | 38 |  |
| 14 | `ankle_motor_driver_bracket_left_1` | printed | 19.4 | 24 |  |
| 15 | `ankle_motor_driver_bracketleft_1` | printed | 19.4 | 24 |  |
| 16 | `heel_connector_1` | printed | 14.0 | 17 |  |
| 17 | `heel_roller_1` | printed | 3.3 | 4 |  |
| 18 | `foot_imu_strap_1` | printed | 1.9 | 2 |  |
| 19 | `skateboard_bearing_left_2` | steel | 2.3 | 18 |  |
| 20 | `wire_clip_1` | printed | 0.8 | 1 |  |
| 21 | `mpu1_1` | printed | 0.6 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

<a id="right-leg"></a>

## Right leg

### Step 58: `RL_RMD_X10_S2_MIR4__3_Stator_1`

<img src="img/058_where.jpg" width="30%" alt="where RL_RMD_X10_S2_MIR4__3_Stator_1 sits"> <img src="img/058_parts.jpg" width="44%" alt="the parts of RL_RMD_X10_S2_MIR4__3_Stator_1">

Attaches to `PG_RMD_X10_V3__1_Rotor_1` through joint `RL_hip_joint` (revolute, axis Z, -50..30 deg), driven by the **X8-120** (hip pitch).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X10-200_RL_knee_actuator_joint` | motor | 139.7 | - | new motor |
| 2 | `ACT_X8-120_RL_hip_joint` | motor | - | - | new motor |
| 3 | `hip_motor_bracket_v5_right_MIR__1__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__hip_motor_bracket_v5_right_MIR__1__1.stl) |
| 4 | `hip_motor_bracket_v5_right_MIR_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__hip_motor_bracket_v5_right_MIR_1.stl) |
| 5 | `thigh_outer_encoder_mount__1__1` | printed | 25.1 | 31 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__thigh_outer_encoder_mount__1__1.stl) |
| 6 | `innner_thigh_magnet_encoder__1__1` | printed | 23.8 | 30 |  |
| 7 | `leg_pitch_elastic__2__1` | printed | 21.0 | 26 |  |
| 8 | `leg_pitch_elastic__1__1` | printed | 21.0 | 26 |  |
| 9 | `leg_pitch_elastic_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__leg_pitch_elastic_1.stl) |
| 10 | `leg_pitch_elastic__3__1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__leg_pitch_elastic__3__1.stl) |
| 11 | `limit_bracket_knee_1` | printed | 8.8 | 11 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__limit_bracket_knee_1.stl) |
| 12 | `knee_bend_motor_bracket_hip_1` | printed | 9.2 | 11 |  |
| 13 | `knee_bend_motor_bracket_hip__1__1` | printed | 7.2 | 9 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__knee_bend_motor_bracket_hip__1__1.stl) |
| 14 | `skateboard_bearing__8__1` | steel | 2.3 | 18 |  |
| 15 | `skateboard_bearing__15__1` | steel | 2.3 | 18 |  |
| 16 | `NO_NC_Bump_Switch_1` | printed | 1.3 | 2 |  |
| 17 | `NO_NC_Bump_Switch__1__1` | printed | 1.3 | 2 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 59: `RL_bearingstrap_1`

<img src="img/059_where.jpg" width="30%" alt="where RL_bearingstrap_1 sits"> <img src="img/059_parts.jpg" width="44%" alt="the parts of RL_bearingstrap_1">

Attaches to `RL_RMD_X10_S2_MIR4__3_Stator_1` through joint `RL_Revolute33` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Revolute46` (to `RL_skateboard_bearing__14__1`), `RL_Revolute48` (to `RL_skateboard_bearing__13__1`), `RL_Fixed_Thigh` (to `RL_bearingstrap_inner_thigh_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `flank_front__1__1` | printed | 110.5 | 137 |  |
| 2 | `rightleg_2020_300mm__2__1` | aluminium | 58.9 | 159 |  |
| 3 | `double_bracket_1` | printed | 92.7 | 115 |  |
| 4 | `bearingstrap_1` | steel | 32.0 | 252 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 60: `RL_bearingstrap_inner_thigh_1`

<img src="img/060_where.jpg" width="30%" alt="where RL_bearingstrap_inner_thigh_1 sits"> <img src="img/060_parts.jpg" width="44%" alt="the parts of RL_bearingstrap_inner_thigh_1">

Attaches to `RL_RMD_X10_S2_MIR4__3_Stator_1` through joint `RL_Revolute37` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Fixed_Thigh` (to `RL_bearingstrap_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `flank_front_1` | printed | 110.5 | 137 |  |
| 2 | `rightleg_2020_150mm__1___1__1` | aluminium | 29.4 | 79 |  |
| 3 | `rightleg_6band__5__1` | printed | - | - |  |
| 4 | `rightleg_2020_100mm__12__1` | aluminium | 19.6 | 53 |  |
| 5 | `bearingstrap_inner_thigh_1` | steel | 33.5 | 263 |  |
| 6 | `thigh_bracket_1` | printed | 32.6 | 40 |  |
| 7 | `leg_thigh_knee_support_bottom_1` | printed | 18.0 | 22 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 61: `RL_RMD_X10_S2_MIR4Rotor_1`

<img src="img/061_where.jpg" width="30%" alt="where RL_RMD_X10_S2_MIR4Rotor_1 sits"> <img src="img/061_parts.jpg" width="44%" alt="the parts of RL_RMD_X10_S2_MIR4Rotor_1">

Attaches to `RL_RMD_X10_S2_MIR4__3_Stator_1` through joint `RL_knee_actuator_joint` (revolute, axis Z, 0..30 deg), driven by the **X10-200** (knee).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `rightleg_2020_300mm__1__1` | aluminium | 58.9 | 159 |  |
| 2 | `flank_front_flipped_1` | printed | 68.4 | 85 |  |
| 3 | `flank__1__1` | printed | 65.7 | 81 |  |
| 4 | `flank_1` | printed | 65.7 | 81 |  |
| 5 | `hip_ex_al_base_MIR_1` | aluminium | 117.4 | 317 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/remachine_aluminium/right_leg/RL__hip_ex_al_base_MIR_1.stl) |
| 6 | `ACT_X10-200_RL_knee_actuator_joint_flange` | motor | 32.2 | - | new motor |
| 7 | `motorcap_KNEE_MIR_1` | printed | 93.0 | 115 |  |
| 8 | `multiplex_stack_1` | printed | 26.7 | 33 |  |
| 9 | `bearingstrap__1__1` | steel | 32.0 | 251 |  |
| 10 | `knee_lock_2_b_1` | printed | 21.3 | 26 |  |
| 11 | `knee_lock_2_b_2` | printed | 21.3 | 26 |  |
| 12 | `thigh_nub_1` | printed | 4.0 | 5 |  |
| 13 | `magmount__1__1` | printed | 2.2 | 3 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 62: `RL_skateboard_bearing__20__1`

<img src="img/062_where.jpg" width="30%" alt="where RL_skateboard_bearing__20__1 sits"> <img src="img/062_parts.jpg" width="44%" alt="the parts of RL_skateboard_bearing__20__1">

Attaches to `RL_bearingstrap_1` through joint `RL_Revolute47` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Revolute57` (to `RL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `knee_strap_second_test__1__1` | printed | 31.9 | 40 |  |
| 2 | `skateboard_bearing__19__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__20__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 63: `RL_skateboard_bearing__16__1`

<img src="img/063_where.jpg" width="30%" alt="where RL_skateboard_bearing__16__1 sits"> <img src="img/063_parts.jpg" width="44%" alt="the parts of RL_skateboard_bearing__16__1">

Attaches to `RL_bearingstrap_1` through joint `RL_Revolute49` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Revolute58` (to `RL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `knee_strap_second_test_1` | printed | 31.9 | 40 |  |
| 2 | `skateboard_bearing__18__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__16__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 64: `RL_skateboard_bearing__13__1`

<img src="img/064_where.jpg" width="30%" alt="where RL_skateboard_bearing__13__1 sits"> <img src="img/064_parts.jpg" width="44%" alt="the parts of RL_skateboard_bearing__13__1">

Attaches to `RL_RMD_X10_S2_MIR4Rotor_1` through joint `RL_Revolute28` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Revolute48` (to `RL_bearingstrap_1`), `RL_Revolute121` (to `RL_double_bracket_10deg_MIR_MIR_MIR_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `conjstraint_knee_test_oute_1` | printed | 86.1 | 107 |  |
| 2 | `skateboard_bearing__13__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__12__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 65: `RL_skateboard_bearing__14__1`

<img src="img/065_where.jpg" width="30%" alt="where RL_skateboard_bearing__14__1 sits"> <img src="img/065_parts.jpg" width="44%" alt="the parts of RL_skateboard_bearing__14__1">

Attaches to `RL_RMD_X10_S2_MIR4Rotor_1` through joint `RL_Revolute29` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RL_Revolute46` (to `RL_bearingstrap_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `conjstraint_knee_test_oute_MIR_1` | printed | 86.5 | 107 |  |
| 2 | `skateboard_bearing__14__1` | steel | 2.3 | 18 |  |
| 3 | `skateboard_bearing__17__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 66: `RL_double_bracket_10deg_MIR_MIR_MIR_1`

<img src="img/066_where.jpg" width="30%" alt="where RL_double_bracket_10deg_MIR_MIR_MIR_1 sits"> <img src="img/066_parts.jpg" width="44%" alt="the parts of RL_double_bracket_10deg_MIR_MIR_MIR_1">

Attaches to `RL_skateboard_bearing__14__1` through joint `RL_Revolute119` (revolute), passive.
Closes the linkage loops `RL_Revolute57` (to `RL_skateboard_bearing__20__1`), `RL_Revolute58` (to `RL_skateboard_bearing__16__1`), `RL_Revolute121` (to `RL_skateboard_bearing__13__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `rightleg_2020_400mm_1` | aluminium | 78.5 | 212 |  |
| 2 | `ACT_X6-60_RL_Revolute67` | motor | - | - | new motor |
| 3 | `ACT_X6-60_RL_Revolute81` | motor | - | - | new motor |
| 4 | `rightleg_400mmexal_MIR2_MIR3_1` | printed | 160.0 | 198 |  |
| 5 | `calf_cover_1` | printed | 52.9 | 66 |  |
| 6 | `calf_cover_2` | printed | 52.9 | 66 |  |
| 7 | `double_bracket_10deg_MIR_MIR_MIR_1` | printed | 97.5 | 121 |  |
| 8 | `motor_calf_exal_mount_2` | printed | 48.5 | 60 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__motor_calf_exal_mount_2.stl) |
| 9 | `ankle_thick_1` | printed | 75.9 | 94 |  |
| 10 | `calf_skin_1` | printed | 60.1 | 75 |  |
| 11 | `calf_skin_flip_1` | printed | 60.1 | 75 |  |
| 12 | `motor_calf_exal_mount_4` | printed | 40.2 | 50 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__motor_calf_exal_mount_4.stl) |
| 13 | `calf_lower_bracket_left_1` | printed | 33.4 | 41 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__calf_lower_bracket_left_1.stl) |
| 14 | `calf_lower_bracket_1` | printed | - | - |  |
| 15 | `ankle_side_bracket_1` | printed | 21.5 | 27 |  |
| 16 | `ankle_side_bracket_2` | printed | 21.5 | 27 |  |
| 17 | `bearing_sensor_adapter_arm_1` | printed | 8.2 | 10 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__bearing_sensor_adapter_arm_1.stl) |
| 18 | `bearing_sensor_adapter_arm_2` | printed | 8.2 | 10 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__bearing_sensor_adapter_arm_2.stl) |
| 19 | `motor_calf_exal_mount_1` | printed | 12.6 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__motor_calf_exal_mount_1.stl) |
| 20 | `motor_calf_exal_mount_3` | printed | 12.5 | 16 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__motor_calf_exal_mount_3.stl) |
| 21 | `bearing_sensor_adapter_1` | printed | 3.1 | 4 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__bearing_sensor_adapter_1.stl) |
| 22 | `bearing_sensor_adapter_2` | printed | 3.1 | 4 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_leg/RL__bearing_sensor_adapter_2.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 67: `RL_calf_motor_driver_ext_1`

<img src="img/067_where.jpg" width="30%" alt="where RL_calf_motor_driver_ext_1 sits"> <img src="img/067_parts.jpg" width="44%" alt="the parts of RL_calf_motor_driver_ext_1">

Attaches to `RL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `RL_Revolute67` (revolute, axis Z, -50..60 deg), driven by the **X6-60** (ankle A).
Closes the linkage loops `RL_Revolute112` (to `RL_290mm_tie_rod_v1_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X6-60_RL_Revolute67_flange` | motor | - | - | new motor |
| 2 | `calf_motor_driver_ext_1` | printed | 37.5 | 46 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/right_leg/RL__calf_motor_driver_ext_1.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 68: `RL_290mm_tie_rod_v1_1`

<img src="img/068_where.jpg" width="30%" alt="where RL_290mm_tie_rod_v1_1 sits"> <img src="img/068_parts.jpg" width="44%" alt="the parts of RL_290mm_tie_rod_v1_1">

Held by loop joints only (a linkage member: tie rod or its bearing).
Closes the linkage loops `RL_Revolute112` (to `RL_calf_motor_driver_ext_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `rightleg_290mm_tie_rod_v1_1` | steel | 40.1 | 315 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 69: `RL_calf_motor_driver_ext_2`

<img src="img/069_where.jpg" width="30%" alt="where RL_calf_motor_driver_ext_2 sits"> <img src="img/069_parts.jpg" width="44%" alt="the parts of RL_calf_motor_driver_ext_2">

Attaches to `RL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `RL_Revolute81` (revolute, axis Z, -60..50 deg), driven by the **X6-60** (ankle B).
Closes the linkage loops `RL_Revolute111` (to `RL_210mm_tie_rod_v1_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X6-60_RL_Revolute81_flange` | motor | - | - | new motor |
| 2 | `calf_motor_driver_ext_2` | printed | 37.5 | 47 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/machined_7075/right_leg/RL__calf_motor_driver_ext_2.stl) |

*To fill:* fasteners · order of the parts · photos · tips

### Step 70: `RL_210mm_tie_rod_v1_1`

<img src="img/070_where.jpg" width="30%" alt="where RL_210mm_tie_rod_v1_1 sits"> <img src="img/070_parts.jpg" width="44%" alt="the parts of RL_210mm_tie_rod_v1_1">

Held by loop joints only (a linkage member: tie rod or its bearing).
Closes the linkage loops `RL_Revolute111` (to `RL_calf_motor_driver_ext_2`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `rightleg_210mm_tie_rod_v1_1` | steel | 30.9 | 242 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 71: `RL_basis_left_1`

<img src="img/071_where.jpg" width="30%" alt="where RL_basis_left_1 sits"> <img src="img/071_parts.jpg" width="44%" alt="the parts of RL_basis_left_1">

Attaches to `RL_double_bracket_10deg_MIR_MIR_MIR_1` through joint `RL_Revolute87` (revolute, axis Z, -180..180 deg), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `basis_left_1` | printed | 89.1 | 110 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 72: `RL_skateboard_bearing_left_2`

<img src="img/072_where.jpg" width="30%" alt="where RL_skateboard_bearing_left_2 sits"> <img src="img/072_parts.jpg" width="44%" alt="the parts of RL_skateboard_bearing_left_2">

Attaches to `RL_210mm_tie_rod_v1_1` through joint `RL_Revolute115` (spherical), passive.

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `rightleg_2020_150mm__6__2` | aluminium | 29.4 | 79 |  |
| 2 | `rightleg_2020_150mm__6__1` | aluminium | 29.4 | 79 |  |
| 3 | `toes_1` | printed | 88.4 | 110 |  |
| 4 | `toes_rotor_1` | motor | 71.8 | - |  |
| 5 | `tie_rod_ankle_brackket_left1_1` | steel | 61.1 | 479 |  |
| 6 | `tie_rod_ankle_brackket_left_1` | steel | 61.2 | 481 |  |
| 7 | `heel_bracket_left_1` | printed | 74.8 | 93 |  |
| 8 | `heel_bracketleft_1` | printed | 71.1 | 88 |  |
| 9 | `foot_top_1` | printed | 40.5 | 50 |  |
| 10 | `heel_topleft_1` | printed | 29.6 | 37 |  |
| 11 | `heel_top_MIRleft_1` | printed | 29.6 | 37 |  |
| 12 | `new_heel_1` | printed | 30.3 | 38 |  |
| 13 | `new_heel_opposing_1` | printed | 30.3 | 38 |  |
| 14 | `ankle_motor_driver_bracket_left_1` | printed | 19.4 | 24 |  |
| 15 | `ankle_motor_driver_bracketleft_1` | printed | 19.4 | 24 |  |
| 16 | `heel_connector_1` | printed | 14.0 | 17 |  |
| 17 | `heel_roller_1` | printed | 3.3 | 4 |  |
| 18 | `foot_imu_strap_1` | printed | 1.9 | 2 |  |
| 19 | `skateboard_bearing_left_2` | steel | 2.3 | 18 |  |
| 20 | `wire_clip_1` | printed | 0.8 | 1 |  |
| 21 | `mpu1_1` | printed | 0.6 | 1 |  |

*To fill:* fasteners · order of the parts · photos · tips

<a id="left-arm"></a>

## Left arm

### Step 73: `LH_RMD_X8_Pro_MIR8_MIR1__1__1`

<img src="img/073_where.jpg" width="30%" alt="where LH_RMD_X8_Pro_MIR8_MIR1__1__1 sits"> <img src="img/073_parts.jpg" width="44%" alt="the parts of LH_RMD_X8_Pro_MIR8_MIR1__1__1">

Attaches to `torso_RMD_X10__1_Rotor_1` through joint `LH_pitch` (revolute, axis X, -180..10 deg), driven by the **X8-120** (shoulder roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_LH_pitch` | motor | 83.8 | - | new motor |
| 2 | `shoulder_motor_bicep_rotor_bracket_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_arm/LH__shoulder_motor_bicep_rotor_bracket_1.stl) |
| 3 | `leftarm_2020_100mm__8___1__1` | aluminium | 19.6 | 53 |  |
| 4 | `shoulder_cap_1` | printed | 46.2 | 57 |  |
| 5 | `shoulder_front_bearing_adapter_1` | printed | 51.8 | 64 |  |
| 6 | `multiplex_stack_flat_1` | printed | 19.7 | 24 |  |
| 7 | `yaw_waist_adapter_motor_exal_MIR1__5__1` | printed | 37.4 | 46 |  |
| 8 | `shoulder_front_1` | printed | 28.6 | 35 |  |
| 9 | `shoulder_ex_al_interface__1__1` | aluminium | 27.9 | 75 |  |
| 10 | `bicep_rear_motor_adapter_1` | printed | 28.2 | 35 |  |
| 11 | `bicep_shoulder_bracket_exal__3__1` | printed | 11.9 | 15 |  |
| 12 | `bicep_shoulder_bracket_exal__1__1` | printed | 11.9 | 15 |  |
| 13 | `bicep_shoulder_bracket_exal_1` | printed | 11.9 | 15 |  |
| 14 | `bicep_shoulder_bracket_exal__2__1` | printed | 11.9 | 15 |  |
| 15 | `skateboard_bearing__7__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 74: `LH_RMD_X8_Pro_MIR8_MIR1__3__1`

<img src="img/074_where.jpg" width="30%" alt="where LH_RMD_X8_Pro_MIR8_MIR1__3__1 sits"> <img src="img/074_parts.jpg" width="44%" alt="the parts of LH_RMD_X8_Pro_MIR8_MIR1__3__1">

Attaches to `LH_RMD_X8_Pro_MIR8_MIR1__1__1` through joint `LH_roll` (revolute, axis Y, -180..180 deg), driven by the **X8 Pro** (upper-arm twist).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_LH_elbow_joint` | motor | 83.8 | - | new motor |
| 2 | `RMD_X8_Pro_MIR8_MIR1__3__1` | motor | - | - |  |
| 3 | `elbow_hangar1_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_arm/LH__elbow_hangar1_1.stl) |
| 4 | `bicep_rotational_cuff_second_motor_bracket_1` | printed | - | - |  |
| 5 | `arm_cuff_bicep_bracket_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_arm/LH__arm_cuff_bicep_bracket_1.stl) |
| 6 | `elbow_hangar_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_arm/LH__elbow_hangar_1.stl) |
| 7 | `fan_mount_1` | printed | 6.4 | 8 |  |
| 8 | `power_mount_arm_1` | printed | 9.1 | 11 |  |
| 9 | `elbow_bridge_rear__1__1` | printed | 2.9 | 4 |  |
| 10 | `leftarm_6mm_bearing__1__1` | steel | 0.7 | 6 |  |
| 11 | `leftarm_6mm_bearing__2__1` | steel | 0.7 | 6 |  |
| 12 | `leftarm_6mm_bearing__6__1` | steel | 0.7 | 6 |  |
| 13 | `leftarm_6mm_bearing__5__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 75: `LH_elbow_rear_hanger__1__1`

<img src="img/075_where.jpg" width="30%" alt="where LH_elbow_rear_hanger__1__1 sits"> <img src="img/075_parts.jpg" width="44%" alt="the parts of LH_elbow_rear_hanger__1__1">

Attaches to `LH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `LH_Revolute41` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LH_Revolute125` (to `LH_6mm_bearing__4__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `elbow_rear_hanger__1__1` | printed | 8.8 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 76: `LH_elbow_rear_hanger_1`

<img src="img/076_where.jpg" width="30%" alt="where LH_elbow_rear_hanger_1 sits"> <img src="img/076_parts.jpg" width="44%" alt="the parts of LH_elbow_rear_hanger_1">

Attaches to `LH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `LH_Revolute42` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LH_Revolute127` (to `LH_6mm_bearing__4__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `elbow_rear_hanger_1` | printed | 8.8 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 77: `LH_bicep_motor_mate_1`

<img src="img/077_where.jpg" width="30%" alt="where LH_bicep_motor_mate_1 sits"> <img src="img/077_parts.jpg" width="44%" alt="the parts of LH_bicep_motor_mate_1">

Attaches to `LH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `LH_elbow_joint` (revolute, axis Z, 0..30 deg), driven by the **X8-120** (elbow).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_LH_elbow_joint_flange` | motor | - | - | new motor |
| 2 | `bicep_motor_mate_1` | printed | 29.8 | 37 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/left_arm/LH__bicep_motor_mate_1.stl) |
| 3 | `leftarm_6mm_bearing_1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 78: `LH_6mm_bearing__9__1`

<img src="img/078_where.jpg" width="30%" alt="where LH_6mm_bearing__9__1 sits"> <img src="img/078_parts.jpg" width="44%" alt="the parts of LH_6mm_bearing__9__1">

Attaches to `LH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `LH_Revolute123` (revolute), passive.
Closes the linkage loops `LH_Revolute33` (to `LH_bicep_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `straight_tendon_1` | printed | - | - |  |
| 2 | `leftarm_6mm_bearing__9__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 79: `LH_bicep_1`

<img src="img/079_where.jpg" width="30%" alt="where LH_bicep_1 sits"> <img src="img/079_parts.jpg" width="44%" alt="the parts of LH_bicep_1">

Attaches to `LH_bicep_motor_mate_1` through joint `LH_Revolute32` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LH_Revolute33` (to `LH_6mm_bearing__9__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `bicep_1` | printed | 4.5 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 80: `LH_6mm_bearing__4__1`

<img src="img/080_where.jpg" width="30%" alt="where LH_6mm_bearing__4__1 sits"> <img src="img/080_parts.jpg" width="44%" alt="the parts of LH_6mm_bearing__4__1">

Attaches to `LH_6mm_bearing__9__1` through joint `LH_Revolute44` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `LH_Revolute125` (to `LH_elbow_rear_hanger__1__1`), `LH_Revolute127` (to `LH_elbow_rear_hanger_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `RMD_X8_Pro_MIR8_MIR1__4__1` | motor | - | - |  |
| 2 | `fore_arm_bicep_motor_attatch_1` | printed | 21.0 | 26 |  |
| 3 | `forearm_elbow_motor_bracket_inner2_1` | printed | 19.2 | 24 |  |
| 4 | `forearm_elbow_motor_bracket_inner_1` | printed | 19.5 | 24 |  |
| 5 | `second_forearm_motor_strap_1` | printed | - | - |  |
| 6 | `elbow_bridge_rear_1` | printed | 2.9 | 4 |  |
| 7 | `leftarm_6mm_bearing__4__1` | steel | 0.7 | 6 |  |
| 8 | `leftarm_6mm_bearing__8__1` | steel | 0.7 | 6 |  |
| 9 | `leftarm_6mm_bearing__3__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 81: `LH_shoulder_ex_al_interface_1`

<img src="img/081_where.jpg" width="30%" alt="where LH_shoulder_ex_al_interface_1 sits"> <img src="img/081_parts.jpg" width="44%" alt="the parts of LH_shoulder_ex_al_interface_1">

Attaches to `LH_6mm_bearing__4__1` through joint `LH_wrist_roll` (revolute, axis Y, -180..180 deg), driven by the **X8 Pro** (wrist roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `aero_palm_light` | hand | - | - |  |
| 2 | `aero_palm_steel` | hand | - | - |  |
| 3 | `aero_palm_dark` | hand | - | - |  |
| 4 | `aero_finger_steel` | hand | - | - |  |
| 5 | `aero_palm_accent` | hand | - | - |  |
| 6 | `aero_finger_light` | hand | - | - |  |
| 7 | `aero_finger_navy` | hand | - | - |  |
| 8 | `aero_finger_accent` | hand | 8.1 | - |  |
| 9 | `aero_palm_mid` | hand | - | - |  |

*To fill:* fasteners · order of the parts · photos · tips

<a id="right-arm"></a>

## Right arm

### Step 82: `RH_RMD_X8_Pro_MIR8_MIR1__1__1`

<img src="img/082_where.jpg" width="30%" alt="where RH_RMD_X8_Pro_MIR8_MIR1__1__1 sits"> <img src="img/082_parts.jpg" width="44%" alt="the parts of RH_RMD_X8_Pro_MIR8_MIR1__1__1">

Attaches to `torso_RMD_X10Rotot_1` through joint `RH_pitch` (revolute, axis X, -180..10 deg), driven by the **X8-120** (shoulder roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_RH_pitch` | motor | 83.8 | - | new motor |
| 2 | `shoulder_motor_bicep_rotor_bracket_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_arm/RH__shoulder_motor_bicep_rotor_bracket_1.stl) |
| 3 | `rightarm_2020_100mm__8___1__1` | aluminium | 19.6 | 53 |  |
| 4 | `shoulder_cap_1` | printed | 46.2 | 57 |  |
| 5 | `shoulder_front_bearing_adapter_1` | printed | 51.8 | 64 |  |
| 6 | `multiplex_stack_flat_1` | printed | 19.7 | 24 |  |
| 7 | `yaw_waist_adapter_motor_exal_MIR1__5__1` | printed | 37.4 | 46 |  |
| 8 | `shoulder_front_1` | printed | 28.6 | 35 |  |
| 9 | `shoulder_ex_al_interface__1__1` | aluminium | 27.9 | 75 |  |
| 10 | `bicep_rear_motor_adapter_1` | printed | 28.2 | 35 |  |
| 11 | `bicep_shoulder_bracket_exal__3__1` | printed | 11.9 | 15 |  |
| 12 | `bicep_shoulder_bracket_exal__1__1` | printed | 11.9 | 15 |  |
| 13 | `bicep_shoulder_bracket_exal_1` | printed | 11.9 | 15 |  |
| 14 | `bicep_shoulder_bracket_exal__2__1` | printed | 11.9 | 15 |  |
| 15 | `skateboard_bearing__7__1` | steel | 2.3 | 18 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 83: `RH_RMD_X8_Pro_MIR8_MIR1__3__1`

<img src="img/083_where.jpg" width="30%" alt="where RH_RMD_X8_Pro_MIR8_MIR1__3__1 sits"> <img src="img/083_parts.jpg" width="44%" alt="the parts of RH_RMD_X8_Pro_MIR8_MIR1__3__1">

Attaches to `RH_RMD_X8_Pro_MIR8_MIR1__1__1` through joint `RH_roll` (revolute, axis Y, -180..180 deg), driven by the **X8 Pro** (upper-arm twist).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_RH_elbow_joint` | motor | 83.8 | - | new motor |
| 2 | `RMD_X8_Pro_MIR8_MIR1__3__1` | motor | - | - |  |
| 3 | `elbow_hangar1_1` | printed | 30.3 | 38 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_arm/RH__elbow_hangar1_1.stl) |
| 4 | `bicep_rotational_cuff_second_motor_bracket_1` | printed | - | - |  |
| 5 | `arm_cuff_bicep_bracket_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_arm/RH__arm_cuff_bicep_bracket_1.stl) |
| 6 | `elbow_hangar_1` | printed | - | - | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_arm/RH__elbow_hangar_1.stl) |
| 7 | `fan_mount_1` | printed | 6.4 | 8 |  |
| 8 | `power_mount_arm_1` | printed | 9.1 | 11 |  |
| 9 | `elbow_bridge_rear__1__1` | printed | 2.9 | 4 |  |
| 10 | `rightarm_6mm_bearing__1__1` | steel | 0.7 | 6 |  |
| 11 | `rightarm_6mm_bearing__2__1` | steel | 0.7 | 6 |  |
| 12 | `rightarm_6mm_bearing__6__1` | steel | 0.7 | 6 |  |
| 13 | `rightarm_6mm_bearing__5__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 84: `RH_elbow_rear_hanger__1__1`

<img src="img/084_where.jpg" width="30%" alt="where RH_elbow_rear_hanger__1__1 sits"> <img src="img/084_parts.jpg" width="44%" alt="the parts of RH_elbow_rear_hanger__1__1">

Attaches to `RH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `RH_Revolute41` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RH_Revolute125` (to `RH_6mm_bearing__4__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `elbow_rear_hanger__1__1` | printed | 8.8 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 85: `RH_elbow_rear_hanger_1`

<img src="img/085_where.jpg" width="30%" alt="where RH_elbow_rear_hanger_1 sits"> <img src="img/085_parts.jpg" width="44%" alt="the parts of RH_elbow_rear_hanger_1">

Attaches to `RH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `RH_Revolute42` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RH_Revolute127` (to `RH_6mm_bearing__4__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `elbow_rear_hanger_1` | printed | 8.8 | 11 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 86: `RH_bicep_motor_mate_1`

<img src="img/086_where.jpg" width="30%" alt="where RH_bicep_motor_mate_1 sits"> <img src="img/086_parts.jpg" width="44%" alt="the parts of RH_bicep_motor_mate_1">

Attaches to `RH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `RH_elbow_joint` (revolute, axis Z, 0..30 deg), driven by the **X8-120** (elbow).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `ACT_X8-120_RH_elbow_joint_flange` | motor | - | - | new motor |
| 2 | `bicep_motor_mate_1` | printed | 29.9 | 37 | changed: [STL](https://github.com/Hyperspawn/dropbear_printables/blob/main/v2/printed/right_arm/RH__bicep_motor_mate_1.stl) |
| 3 | `rightarm_6mm_bearing_1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 87: `RH_6mm_bearing__9__1`

<img src="img/087_where.jpg" width="30%" alt="where RH_6mm_bearing__9__1 sits"> <img src="img/087_parts.jpg" width="44%" alt="the parts of RH_6mm_bearing__9__1">

Attaches to `RH_RMD_X8_Pro_MIR8_MIR1__3__1` through joint `RH_Revolute123` (revolute), passive.
Closes the linkage loops `RH_Revolute33` (to `RH_bicep_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `straight_tendon_1` | printed | - | - |  |
| 2 | `rightarm_6mm_bearing__9__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 88: `RH_bicep_1`

<img src="img/088_where.jpg" width="30%" alt="where RH_bicep_1 sits"> <img src="img/088_parts.jpg" width="44%" alt="the parts of RH_bicep_1">

Attaches to `RH_bicep_motor_mate_1` through joint `RH_Revolute32` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RH_Revolute33` (to `RH_6mm_bearing__9__1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `bicep_1` | printed | 4.5 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 89: `RH_6mm_bearing__4__1`

<img src="img/089_where.jpg" width="30%" alt="where RH_6mm_bearing__4__1 sits"> <img src="img/089_parts.jpg" width="44%" alt="the parts of RH_6mm_bearing__4__1">

Attaches to `RH_6mm_bearing__9__1` through joint `RH_Revolute44` (revolute, axis Z, -180..180 deg), passive.
Closes the linkage loops `RH_Revolute125` (to `RH_elbow_rear_hanger__1__1`), `RH_Revolute127` (to `RH_elbow_rear_hanger_1`).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `RMD_X8_Pro_MIR8_MIR1__4__1` | motor | - | - |  |
| 2 | `fore_arm_bicep_motor_attatch_1` | printed | 21.0 | 26 |  |
| 3 | `forearm_elbow_motor_bracket_inner2_1` | printed | 19.2 | 24 |  |
| 4 | `forearm_elbow_motor_bracket_inner_1` | printed | 19.5 | 24 |  |
| 5 | `second_forearm_motor_strap_1` | printed | - | - |  |
| 6 | `elbow_bridge_rear_1` | printed | 2.9 | 4 |  |
| 7 | `rightarm_6mm_bearing__4__1` | steel | 0.7 | 6 |  |
| 8 | `rightarm_6mm_bearing__8__1` | steel | 0.7 | 6 |  |
| 9 | `rightarm_6mm_bearing__3__1` | steel | 0.7 | 6 |  |

*To fill:* fasteners · order of the parts · photos · tips

### Step 90: `RH_shoulder_ex_al_interface_1`

<img src="img/090_where.jpg" width="30%" alt="where RH_shoulder_ex_al_interface_1 sits"> <img src="img/090_parts.jpg" width="44%" alt="the parts of RH_shoulder_ex_al_interface_1">

Attaches to `RH_6mm_bearing__4__1` through joint `RH_wrist_roll` (revolute, axis Y, -180..180 deg), driven by the **X8 Pro** (wrist roll).

| # | Part | Kind | Volume [cm³] | Mass [g] | v2 |
|---|---|---|---|---|---|
| 1 | `aero_palm_light` | hand | - | - |  |
| 2 | `aero_palm_dark` | hand | - | - |  |
| 3 | `aero_palm_steel` | hand | - | - |  |
| 4 | `aero_finger_steel` | hand | - | - |  |
| 5 | `aero_palm_accent` | hand | - | - |  |
| 6 | `aero_finger_light` | hand | - | - |  |
| 7 | `aero_finger_navy` | hand | - | - |  |
| 8 | `aero_finger_accent` | hand | - | - |  |
| 9 | `aero_palm_mid` | hand | - | - |  |

*To fill:* fasteners · order of the parts · photos · tips
