
# Overview
TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

# Target Build System
Buildroot 2024.02 (LTS) with a small external tree that adds:

pigpio (already packaged in Buildroot)

custom package Ultrasonic_Ranging_Platform containing server/ and client/ code.

## Block Diagram

![](https://github.com/GGnando/UltrasonicRangingPlatform/blob/main/Documentation/Block_Diagram.PNG)

# Hardware Platform
Raspberry Pi 4 Model B (2 GB) – supported upstream (raspberrypi4_defconfig).
setup using https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support

# Open Source Projects Used
pigpio – precise PWM for servos and microsecond timing for HC-SR04

Buildroot – generates the entire root FS, kernel, and boot files

libc (glibc) / BusyBox – via Buildroot
No additional third-party stacks or libraries beyond standard packages.

# Previously Discussed Content
[aesdsocket](https://github.com/cu-ecen-aeld/assignments-3-and-later-ggnando) was used as a basis for server code.
[aesdsocket](https://github.com/cu-ecen-aeld/assignments-3-and-later-ggnando) was used as a basis for daemon code.

# New Content
I²C user-space access with pigpio (i2cOpen, i2cReadI2CBlockData) - Multi-sensor fusion in a minimal real-time telemetry loop
Hardware PWM channel overlay (dtoverlay=pwm-2chan) - 3-sample debounce logic for inertial triggers

# Shared Material
None

# Source Code Organization
Buildroot Repository will be hosted at [buildroot_repo](https://github.com/cu-ecen-aeld/final-project-GGnando)

ApplicationX code will be hosted in in a repository at [application_repo](https://github.com/GGnando/UltrasonicRangingPlatform/tree/main)

# Team project members:
Fernando Guerra - PM, Scrum Master, Grunt

# Schedule Page
Include link to shared schedule wiki page below [schedule](https://github.com/users/GGnando/projects/1/views/1?groupedBy%5BcolumnId%5D=188026056)