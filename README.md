# 🤖 Raspberry Pi Cleaning Robot + Robotic Arm

[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi)](https://www.raspberrypi.org/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A Raspberry Pi–based robotic system that combines a **vacuum cleaning robot** with a **programmable robotic arm**, controlled remotely via SSH with live camera feedback.

---

## 📋 Table of Contents

- [Overview](#-overview)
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
| **Raspberry Pi 4** | Main controller board |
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
