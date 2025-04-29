# Overview
This page provide's an overview of Fernando Guerra contribution to the AESD Final Project. This is a solo project. All contributions were done by
Fernando. This includes:

* Ultrasonic sensors
* Servo motor management
* IMU management
* TCP server/client relationship

# Video Outline
See [video](https://www.youtube.com/watch?v=-Ofv5QOG5PU)

The video demonstrates:
* Client server communication
* ultrasonic sensor distance finding
* IMU data collection
* Servo control based on IMU data

# Challenges
My most difficult challenge when implementing this project were:

* Noise Spikes from IMU:   
Single-sample accelerometer spikes were driving the servo in random directions.
Solution: Implemented a 3-sample debounce window and threshold logic (±4 m/s² for Az) before any motion is applied. That completely eliminated false triggers without adding noticeable latency.

* Build Time:   
Recompiling the whole image (toolchain + kernel + rootfs) took 40 minutes; even small code tweaks were painful.
Solution. Learned to use package-level targets (make servo_demo-dirclean && make). As well as used local repositories when build.

# Lessons Learned
The most important topics I learned from this project were:

* How to package and iterate quickly with Buildroot. Understanding *-dirclean, rootfs overlays, and external trees lets you treat Buildroot like a normal dev environment instead of a once-per-semester monolith.
* Hardware-driven debounce strategies: Filtering IMU and ultrasonic data in software (simple thresholds + consecutive-sample counting) is often easier and more robust than tweaking sensor settings.
* pigpio as a one-stop shop with a single userspace library. I could do micro-second accurate GPIO toggling, hardware PWM for servos, and I²C transactions, eliminating the need for kernel drivers for a quick prototype.