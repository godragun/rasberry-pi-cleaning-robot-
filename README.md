
# 🤖 Raspberry Pi Cleaning Robot + Robotic Arm

[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi)](https://www.raspberrypi.org/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A Raspberry Pi–based robotic system that combines a **vacuum cleaning robot** with a **programmable robotic arm**, controlled remotely via SSH with live camera feedback.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Robot Gallery](#-robot-gallery)
- [Features](#-key-features)
- [Hardware Requirements](#-hardware-requirements)
- [System Setup](#-system-setup)
- [Camera Configuration](#-camera-configuration)
- [Software & Technologies](#-software--technologies)
- [Installation](#-installation)
- [Usage](#-usage)
- [GPIO Pinout](#-gpio-pinout)
- [Project Structure](#-project-structure)
- [Troubleshooting](#-troubleshooting)

---

## 📌 Overview

This project integrates a mobile cleaning platform with a multi-axis robotic arm, all controlled by a Raspberry Pi 4. The system is designed to be operated **headlessly** — no monitor or keyboard required on the Pi itself. All control is done remotely through an SSH connection from a laptop, with real-time video streaming from the Pi Camera Module for visual feedback and object detection.

---

## 🖼️ Robot Gallery

| Front 3/4 View | Side Profile View | Raspberry Pi 5 & Camera Hardware |
|:---:|:---:|:---:|
| ![Robot Front 3/4 View](images/robot-front-view.jpg) | ![Robot Side Profile View](images/robot-side-view.jpg) | ![Raspberry Pi 5, Active Cooler, Camera Modules & 3D-Printed Enclosure](images/raspberry-pi-components.jpg) |

*Tracked tank chassis with RPLiDAR, Raspberry Pi 5 (with active cooler & 3D-printed enclosure), ArduCam / Pi camera modules, 18650 power pack, and 6-DOF robotic arm with gripper.*

---

## 🚀 Key Features

- 🔐 **Remote Control via SSH** — Operate the robot from any computer on the same network
- 📷 **Live Camera Support** — Real-time video streaming for monitoring and object detection
- 🦾 **Robotic Arm Movement** — Servo-controlled arm for picking and placing objects
- 🧹 **Vacuum Cleaning Automation** — DC motor-driven cleaning mechanism
- ⚡ **GPIO-Based Control** — Direct hardware control using Raspberry Pi GPIO pins
- 🐍 **Python-Powered** — Easy to modify and extend

---

## 🔧 Hardware Requirements

| Component | Description |
|-----------|-------------|
| **Raspberry Pi 5** | Main controller board |
| **Raspberry Pi Camera Module** | For video streaming and object detection |
| **DC Motors** | Drive wheels and vacuum mechanism |
| **Servo Motors** | Robotic arm joints |
| **Motor Driver (L298N / DRV8833)** | Controls DC motors via GPIO |
| **Power Supply** | 5V/3A for Raspberry Pi + motor power source |
| **Chassis & Wheels** | Robot base platform |
| **WiFi / Ethernet** | Network connection for SSH |

---

## 🔌 System Setup

### 1. Raspberry Pi OS Installation
- Flash **Raspberry Pi OS (64-bit or 32-bit)** to your SD card using [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- Boot the Pi and complete initial setup

### 2. Enable SSH

Run the configuration tool:

```bash
sudo raspi-config
```

Navigate to:
> **Interface Options** → **SSH** → **Enable**

### 3. Find Your Raspberry Pi IP Address

On the Raspberry Pi terminal, run:

```bash
hostname -I
```

Note down the IP address (e.g., `192.168.1.45`).

### 4. Connect via SSH

From your Windows/Mac/Linux terminal:

```bash
ssh pi@<<raspberry-pi-ip-address>
```

**Example:**
```bash
ssh pi@192.168.1.45
```

> **Tip:** You can also set up [SSH key-based authentication](https://www.raspberrypi.com/documentation/computers/remote-access.html#passwordless-ssh-access) for passwordless login.

---

## 📷 Camera Configuration

### Enable the Camera Interface

```bash
sudo raspi-config
```

Navigate to:
> **Interface Options** → **Camera** → **Enable**

Reboot the Pi after enabling.

### Test the Camera

Preview live feed:
```bash
libcamera-hello
```

Capture a test image:
```bash
libcamera-jpeg -o test.jpg
```

### Camera Use Cases
- ✅ Real-time video streaming
- ✅ Object detection assistance
- ✅ Monitoring robot movement and surroundings

---

## ⚙️ Software & Technologies

| Technology | Purpose |
|------------|---------|
| **Raspberry Pi 4** | Main embedded controller |
| **Python 3** | Primary programming language |
| **GPIO Zero / RPi.GPIO** | GPIO pin control for motors and servos |
| **SSH** | Secure remote shell access |
| **Pi Camera Module** | Visual feedback and computer vision |
| **OpenCV** *(optional)* | Object detection and image processing |

---

## 🛠️ Installation

### 1. Clone the Repository (or transfer files)

```bash
# On your Raspberry Pi via SSH
git clone https://github.com/yourusername/pi-cleaning-robot.git
cd pi-cleaning-robot
```

### 2. Install Python Dependencies

```bash
sudo apt update
sudo apt install python3-pip python3-venv libcamera-dev -y

pip3 install gpiozero RPi.GPIO picamera2 opencv-python
```

---

## 🎮 Usage

### 1. Power On the Robot
- Connect the Raspberry Pi to power
- Ensure the Pi is connected to the same network as your laptop

### 2. SSH into the Raspberry Pi

```bash
ssh pi@<<raspberry-pi-ip-address>
```

### 3. Navigate to the Project Directory

```bash
cd ~/pi-cleaning-robot
```

### 4. Run the Main Control Script

```bash
python3 main.py
```

---

## 🔌 GPIO Pinout

| Pin | Component | Type |
|-----|-----------|------|
| GPIO 17 | DC Motor A (Forward) | Output |
| GPIO 18 | DC Motor A (Backward) | Output |
| GPIO 22 | DC Motor B (Forward) | Output |
| GPIO 23 | DC Motor B (Backward) | Output |
| GPIO 24 | Vacuum Motor | Output |
| GPIO 25 | Servo 1 (Base) | PWM |
| GPIO 26 | Servo 2 (Shoulder) | PWM |
| GPIO 27 | Servo 3 (Elbow) | PWM |
| GPIO 16 | Servo 4 (Gripper) | PWM |

> **Note:** Adjust pin numbers in `config.py` or `main.py` based on your actual wiring.

---

## 📁 Project Structure

```
pi-cleaning-robot/
├── main.py              # Main control loop
├── robot.py             # Robot movement & vacuum logic
├── arm.py               # Robotic arm servo control
├── camera.py            # Camera streaming & capture
├── config.py            # Pin configuration & settings
├── requirements.txt     # Python dependencies
├── README.md            # This file
└── docs/
    └── wiring-diagram.png
```

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **SSH connection refused** | Ensure SSH is enabled in `raspi-config` and Pi is on the same network |
| **Camera not detected** | Check ribbon cable connection. Run `libcamera-hello` to verify |
| **Permission denied on GPIO** | Run script with `sudo` or add user to `gpio` group: `sudo usermod -a -G gpio pi` |
| **Motors not responding** | Verify motor driver power supply is connected and sufficient current is available |
| **Servo jitter** | Use a separate 5V power supply for servos; do not power from Pi 5V pin |

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

