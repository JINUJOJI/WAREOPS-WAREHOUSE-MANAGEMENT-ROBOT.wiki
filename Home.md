# Smart Warehouse Sorting Robot

This project automates warehouse item sorting using an **Arduino** for navigation and lift control, and an **ESP32-CAM** for QR code scanning.  
It detects object size via QR code and places it in the correct rack location.

## Features
- Line-following navigation with IR sensors
- Intersection detection and decision-making
- Object size classification (Small / Medium / Large)
- Automatic lift control for picking and placing
- ESP32-CAM live video stream and QR decoding
- Communication between Arduino and ESP32-CAM via Serial

![System Diagram](https://i.postimg.cc/ry9SpkHP/image.png)

## Quick Links
- [Hardware Setup](Hardware-Setup)
- [Software Overview](Software-Overview)
- [System Workflow](System-Workflow)
- [Setup Instructions](Setup-Instructions)
- [Troubleshooting](Troubleshooting)
