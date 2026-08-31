# EDITH_Proj
A voice-interactive quadruped robot with custom embedded electronics and PCB design.
# EDITH

## Voice-Interactive Quadruped Robot

EDITH is a personal electrical engineering project focused on developing a custom embedded electronics system for a quadruped robot.

The project uses an existing quadruped chassis as the mechanical platform. My work focuses on the electronics and embedded system, including the custom PCB and integration of the robot's major electronic subsystems.

🚧 **Status: In Development**

The initial system architecture and hardware schematic have been completed. PCB design, firmware development, and hardware integration are ongoing.

## System Overview

EDITH uses an ESP32-S3 as the main embedded controller.

The system is designed to integrate:

* ESP32-S3 microcontroller
* 8 servo motors for locomotion
* I2S microphones for audio input
* Audio amplifier and speaker for audio output
* OLED display for visual feedback
* 2S LiPo battery
* Power regulation and distribution

## Hardware

The custom electronics system is currently being designed in KiCad.

The initial schematic integrates the major subsystems required for robot control and interaction, including:

* Microcontroller connections
* Servo control interfaces
* Audio input
* Audio output
* Display interface
* Battery input
* Power regulation

## Project Progress

### Completed

* [x] Defined overall system architecture
* [x] Selected major electronic components
* [x] Created initial hardware schematic

### In Progress

* [ ] Review and refine schematic
* [ ] Complete PCB layout
* [ ] Verify power distribution
* [ ] Develop embedded firmware

### Planned

* [ ] Manufacture and assemble PCB
* [ ] Test hardware
* [ ] Implement servo control
* [ ] Implement audio input and output
* [ ] Develop voice interaction
* [ ] Integrate electronics with the quadruped chassis

## Repository Structure

```text
EDITH/
├── hardware/       # PCB and KiCad design files
├── firmware/       # Embedded firmware
└── docs/           # Design documentation
```

## Current Focus

The current focus of the project is refining the hardware design and completing the custom PCB layout before beginning firmware development and hardware testing.
<img width="1100" height="783" alt="Final_Schematic" src="https://github.com/user-attachments/assets/9f818f69-e0ce-488d-a0de-35542de4de32" />

