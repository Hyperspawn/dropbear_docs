<p align="center"><img src="docs/03-assembly/img/_banner.jpg" alt="Build guide steps: where each link sits, and its numbered parts" width="100%"></p>

# dropbear_docs

The Dropbear build guide and lab notebook: every part, every step, every version.

[Dropbear](https://github.com/Hyperspawn/Dropbear) › **dropbear_docs**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)
 ![Dropbear v2](https://img.shields.io/badge/Dropbear-v2-0d1117)

The Dropbear build guide and lab notebook: how to source, print, assemble, wire, flash, calibrate and run the robot.

## The build guide

**[docs/03-assembly/BUILD_GUIDE.md](docs/03-assembly/BUILD_GUIDE.md)** is generated from the v2 CAD and walks the
whole robot in 90 steps: every link, from the torso outward (torso, head and neck, pelvis, legs, arms). Each step has
four things:
- where the link sits on the robot;
- a numbered close-up of its parts;
- every part with its material, volume and estimated mass, and an STL link where v2 changed it;
- the joint that attaches the link, with its motor.

Fasteners, photos and tips are filled into each step as the robot is built.

## Sections

| Section | What |
|---|---|
| [00-introduction](docs/00-introduction) | the project and how to start |
| [01-sourcing](docs/01-sourcing) | parts and suppliers; the bill of materials per version is in [dropbear_bom](https://github.com/Hyperspawn/dropbear_bom) |
| [02-printing](docs/02-printing) | printing; the files are in [dropbear_printables](https://github.com/Hyperspawn/dropbear_printables) (v2 parts first) |
| [03-assembly](docs/03-assembly) | **the build guide**, plus per-subassembly overviews, parts lists and QA checklists |
| [04-electronics](docs/04-electronics) | power and wiring; 48 V, the power budget and the CAN map are in [dropbear_electronics](https://github.com/Hyperspawn/dropbear_electronics) |
| [05-firmware](docs/05-firmware) · [06-software](docs/06-software) | controllers and the control stack |
| [07-simulation](docs/07-simulation) | Isaac, MuJoCo, Gazebo: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim) |
| [08-calibration](docs/08-calibration) · [09-testing](docs/09-testing) · [10-operations](docs/10-operations) · [11-troubleshooting](docs/11-troubleshooting) | bring-up and running |
| [12-bom](docs/12-bom) · [13-appendix](docs/13-appendix) | costs and references |

## Lab notebook

Each hardware version, what changed and why, with the pictures:
[v1](https://github.com/Hyperspawn/Dropbear/blob/main/versions/v1/README.md) (the 2025 CAD) ·
[v1.1](https://github.com/Hyperspawn/Dropbear/blob/main/versions/v1.1/README.md) (the robot as built) ·
**[v2](https://github.com/Hyperspawn/Dropbear/blob/main/versions/v2/README.md)** (the final actuators). The
engineering record behind v2, with 44 review figures, is in [dropbear_cad](https://github.com/Hyperspawn/dropbear_cad).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful contribution to the guide is a build photo and the fasteners
of a step you have done.

## How it fits

Part of **Dropbear** (The robot, its versions and where to start). Hub: [Dropbear](https://github.com/Hyperspawn/Dropbear). Neighbours: [Dropbear](https://github.com/Hyperspawn/Dropbear), [.github](https://github.com/Hyperspawn/.github).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
