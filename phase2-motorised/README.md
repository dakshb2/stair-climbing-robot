# Phase 2: Motorised Stair-Climbing Robot

A self-contained, battery-powered, eight-legged robot that walks up a ramp and a flight of stairs, dispensing seeds as it climbs.

| Front | Top |
|---|---|
| ![Robot, front left](media/photos/robot_front_left.jpg) | ![Robot, top](media/photos/robot_top.jpg) |

## Requirements

1. Climb a ramp (slope 1:6 to 1:4), then stairs with a 3.7 ± 0.3 cm rise and 8 ± 0.5 cm run
2. Perform a secondary agricultural task once per step
3. Run only on the power module supplied by the course, with the module contained and protected
4. Stay within an 18 × 18 × 24 cm envelope at all times
5. At most 8 legs; no Jansen or Klann linkages, and no wheels or other simple machines operating in isolation

## Specifications

| | |
|---|---|
| Mass | 858 g (483 g robot, 375 g supplied power module) |
| Size (CAD) | 224.5 × 171 × 175 mm (L × W × H) |
| Legs | 8, in front and rear stations 110 mm apart |
| Gear reduction | 16:1, motor to cranks |
| Secondary task | Seed dispenser, one seed per stair, 16 seeds per load |
| Material | 3D-printed parts with metal barrel-fastener pivots |

## Design

<img src="media/cad/cad_full_assembly.png" alt="CAD model of the full assembly" width="600">

### Leg linkage

Crank-rocker four-bar (Grashof), with the foot on an extension of the coupler.

| | Phase 1 leg | Phase 2 leg |
|---|---|---|
| Ground O2–O4 | 50.7 mm | 54.8 mm |
| Crank O2–A | 18.7 mm | 20.96 mm |
| Coupler A–B | 48.5 mm | 51.2 mm |
| Rocker B–O4 | 39.6 mm | 32.47 mm |
| Foot point in coupler frame | (-63.9, -44.1) mm | (-58.73, -11.45) mm |
| Foot path, length × height | 88 × 48 mm | 90 × 46 mm |
| Calculated travel per half crank turn on flat ground | 57 mm | 88 mm |

The stairs repeat every √(80² + 37²) = 88.1 mm along the slope, so the new leg advances one step per half turn of the crank.

Linkage definition: [`kinematics/four_bar_leg_mechanism_generator.json`](kinematics/four_bar_leg_mechanism_generator.json), loadable in the Fusion 360 Mechanism Generator add-in.

### Gait

The legs work as two groups of four, 180° out of phase. Each group has a front and a rear foot on both sides, so one group supports the robot while the other swings forward.

### Power module

The motor and batteries came as a single power module, supplied by the ME 370 course. Every team had to use it as the robot's only power source, so it is not our design. We designed the compartment that holds and protects it, and everything the motor drives.

| | |
|---|---|
| Motor | 34:1 gearmotor, 173.5 rpm at no load |
| Batteries | 9.6 V pack, built into the module |
| Mass | 375 g |

### Drivetrain

1. A single-start worm on the vertical motor shaft drives a 16-tooth worm gear (16:1)
2. The worm gear's axle extends to both sides, carrying a 20-tooth gear on each
3. Each 20-tooth gear drives a 65-tooth idler
4. Each idler drives the front and rear 20-tooth crank gears, keeping both stations in phase

### Seed dispenser

| Assembled | Exploded |
|---|---|
| ![Seed dispenser](media/cad/cad_dispenser.png) | ![Seed dispenser, exploded](media/cad/cad_dispenser_exploded.png) |

1. A 45 mm disc carries 16 seed pockets, each 6 mm in diameter, around its rim
2. The disc turns on a fixed plate that closes the pockets from below
3. The plate has a single 7.5 mm hole, so seeds fall through as each pocket passes over it
4. One rear crankshaft extends inward and carries a single-start worm, which drives an 8-tooth gear locked to the underside of the disc

**One seed per stair:** each crank turn advances the gear one tooth out of eight, which moves the disc by two of its 16 pockets. The robot climbs two stairs per crank turn, one for each group of legs, so one seed drops per stair.

Because the crankshaft drives it, the dispenser stays in time with the legs and needs no motor or electronics of its own.

The assembly mounts inside the frame, between the front and rear legs.

## Development

The first full prototype reused the Phase 1 leg, with the stations 88.1 mm apart, and lost its balance on flat ground. The feet sweep back by nearly the same 88 mm, so no position of the centre of mass stayed supported through a whole step.

| Change | Why |
|---|---|
| Station spacing 88.1 → 110 mm | Makes the support base longer than the foot sweep |
| New four-bar leg | Advances a full step per half turn, without the back-travel of the old leg |
| Reduction 3.47:1 → 16:1 | Slows the gait, so each foot handover is less abrupt |
| Power module on edge, batteries at the front | Sets the balance point and narrows the body |

Candidate designs were compared in MuJoCo simulations of the ramp and stairs before the rebuild.

## Result

The finished robot climbs both the ramp and the stairs under its own power.

| Stairs (2x speed) | Ramp (2x speed) |
|---|---|
| ![Stair climb](media/video/stair_climb_preview.gif) | ![Ramp climb](media/video/ramp_climb_preview.gif) |
| [Full-speed video](media/video/stair_climb.mp4) | [Full-speed video](media/video/ramp_climb.mp4) |

## Parts

Each part is a Fusion 360 (.f3d) file in [`cad/`](cad/). [`cad/full_assembly.step`](cad/full_assembly.step) is the complete assembly and opens in any CAD program. The power module is not included because it was supplied by the course and is not our design; the assembly shows its empty compartment. The barrel fasteners are not included either.

**Frame**

| Part | File | Qty |
|---|---|---|
| Frame plate | `frame/frame_plate.f3d` | 4 |
| Retainer plate (supports the outer ends of the legs) | `frame/retainer_plate.f3d` | 2 |
| Power module compartment | `frame/power_module_compartment.f3d` | 1 |
| Spacer between frame plates, 10 mm | `frame/spacer_frame_10mm.f3d` | 4 |
| Spacer between frame and retainer plate, 42 mm | `frame/spacer_retainer_42mm.f3d` | 2 |
| Rear spacer, 52 mm | `frame/spacer_rear_52mm.f3d` | 1 |

**Leg linkage**

| Part | File | Qty |
|---|---|---|
| Inside leg, left side (coupler) | `linkage/leg_inside_left.f3d` | 2 |
| Inside leg, right side (coupler) | `linkage/leg_inside_right.f3d` | 2 |
| Outside leg, left side (coupler) | `linkage/leg_outside_left.f3d` | 2 |
| Outside leg, right side (coupler) | `linkage/leg_outside_right.f3d` | 2 |
| Rocker (B to O4) | `linkage/rocker.f3d` | 8 |
| Crank link, frame side (O2 to A) | `linkage/crank_link.f3d` | 4 |
| Crank link, retainer plate side (O2 to A) | `linkage/crank_link_wall_side.f3d` | 4 |
| Crank connector (joins the two cranks of a leg pair, 180° apart) | `linkage/crank_connector.f3d` | 4 |
| Leg shaft (pivot at A) | `linkage/leg_shaft.f3d` | 8 |
| Rocker pin (pivot at O4) | `linkage/rocker_pin.f3d` | 4 |
| Rocker spacer, 2.8 mm | `linkage/spacer_rocker_2p8mm.f3d` | 8 |

**Drivetrain**

| Part | File | Qty |
|---|---|---|
| Motor worm, single start | `drivetrain/motor_worm.f3d` | 1 |
| Worm gear, 16 teeth | `drivetrain/worm_gear_16t.f3d` | 1 |
| Axle | `drivetrain/axle.f3d` | 1 |
| Axle gear, 20 teeth | `drivetrain/axle_gear_20t.f3d` | 2 |
| Idler gear, 65 teeth | `drivetrain/idler_65t.f3d` | 2 |
| Crank gear, 20 teeth | `drivetrain/crank_gear_20t.f3d` | 4 |
| Crankshaft | `drivetrain/crankshaft.f3d` | 3 |
| Crankshaft, extended to drive the dispenser | `drivetrain/crankshaft_dispenser.f3d` | 1 |

**Seed dispenser**

| Part | File | Qty |
|---|---|---|
| Seed disc, 16 pockets | `dispenser/seed_disc.f3d` | 1 |
| Drop plate | `dispenser/drop_plate.f3d` | 1 |
| Dispenser gear, 8 teeth | `dispenser/dispenser_gear_8t.f3d` | 1 |
| Dispenser worm, single start | `dispenser/dispenser_worm.f3d` | 1 |
| Dispenser base | `dispenser/dispenser_base.f3d` | 1 |

[Back to project overview](../README.md)
