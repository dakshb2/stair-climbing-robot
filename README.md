# Stair-Climbing Robot

TerraTrek: a legged robot for automating agricultural work on terraced and stepped terrain, where wheeled and tracked machines cannot operate.

| Stairs (2x speed) | Ramp (2x speed) |
|---|---|
| ![Robot climbing stairs](phase2-motorised/media/video/stair_climb_preview.gif) | ![Robot climbing the ramp](phase2-motorised/media/video/ramp_climb_preview.gif) |

## Motivation

Terraced and mountain farming supports communities growing grains, potatoes, fruit and coffee, but it remains largely manual because tractors cannot handle steps and steep slopes. Legged robots can. This project develops a one-tenth-scale legged robot in two phases, for ME 370 (Mechanical Design I) at the University of Illinois Urbana-Champaign.

## Phases

| | [Phase 1: Hand-cranked mechanism](phase1-hand-cranked/) | [Phase 2: Motorised robot](phase2-motorised/) |
|---|---|---|
| Photo | <img src="phase1-hand-cranked/media/prototypes/prototype_final.png" width="330"> | <img src="phase2-motorised/media/photos/robot_front_left.jpg" width="380"> |
| What it does | Stationary; advances a spring-loaded stepped rack | Self-contained; climbs a ramp and stairs |
| Legs | 2 four-bar legs, 180° out of phase | 8 four-bar legs, two groups of 4, 180° out of phase |
| Power | Hand crank | Course-supplied battery and motor module, 16:1 worm drive |
| Secondary task | None | Drops one seed per stair |
| Status | Complete | Complete |

## Repository Structure

```
phase1-hand-cranked/
  README.md      goal, design, results and parts list
  cad/           Fusion 360 parts (frame, linkage, hardware)
  kinematics/    four-bar linkage definition
  media/         rack drawings, CAD renders, prototypes, test video
phase2-motorised/
  README.md      goal, design, development and results
  cad/           Fusion 360 parts (frame, linkage, drivetrain, dispenser) and full assembly
  kinematics/    redesigned four-bar linkage definition
  media/         robot photos, CAD renders, stair and ramp videos
```

## Team

Daksh Bhaskar, Kashvi Kunder, Kavish Mistry, Will Garber
