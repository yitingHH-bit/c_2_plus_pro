# Jetson Nano Vehicle Monitor System (ROS)

> **Commercial software.** This repository is shared for preview only; no license is granted for reuse.

An industry project from 2021, developed from scratch and deployed on an NVIDIA Jetson Nano. The system kept running in production after I left the company.

The project has two parts:

- **Hardware side (this repository):** a ROS 1 (catkin) workspace running on the Jetson Nano. It reads a CSI camera and radar/LiDAR sensors, detects vehicles and maps them to lanes, and sends the data to a desktop client over TCP.
- **Software side:** a Windows Qt application that receives and displays the LiDAR and video data. The Qt plugin I wrote for it is here: https://github.com/yitingHH-bit/qt_model

## Packages (`roswork_4_25/src`)

| Package | Purpose |
| --- | --- |
| `csicamera` | CSI camera capture and video streaming |
| `mmlidar` | Reads and unpacks the radar/LiDAR data and extracts vehicles |
| `lidar_camera` | Combines sensor data with the camera stream |
| `mapvel` | Maps detected vehicles to lanes |
| `ros2up`, `ros2tra` | TCP servers that send data and device state to the desktop client |
| `bdinfo` | Time management and board information |
| `all_msgs_srvs` | Shared ROS message and service definitions |

## Demo

The Windows application showing LiDAR and video data received from the Jetson Nano:

<img width="1305" height="780" alt="Windows client showing LiDAR and video data" src="https://github.com/user-attachments/assets/90d81e97-3b18-480d-bf5e-6b5bf6908aa9" />

Video: https://www.youtube.com/watch?v=B7Z8EBj9Y_Q
