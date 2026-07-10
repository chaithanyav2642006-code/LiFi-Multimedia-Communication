# Li-Fi Communication for Multimedia Transfer Under Non-Aligned and Ambient Light Conditions

> Major Project | Electronics and Communication Engineering | SJB Institute of Technology

## Project Overview

This project aims to develop a Li-Fi (Light Fidelity) communication system capable of transmitting multimedia data using **Visible Light Communication (VLC)**. The focus is to improve communication reliability under **non-aligned transmitter-receiver conditions** and **ambient light interference**, which are major limitations of conventional Li-Fi systems.

Currently, the Phase-I implementation demonstrates successful **wireless audio transmission** using laser optical communication. Future work will extend the system to support **text, image, and video transmission**.

## Problem Statement

Traditional Li-Fi systems require strict line-of-sight (LOS) alignment between the transmitter and receiver. Signal quality degrades due to transmitter-receiver misalignment and ambient light interference, making reliable multimedia communication difficult.

This project addresses these challenges by developing a more robust Li-Fi communication system.

## Objectives

- Design a Li-Fi based multimedia communication system.
- Improve communication under non-aligned conditions.
- Reduce ambient light interference using hardware techniques.
- Develop a reliable Visible Light Communication (VLC) system.


## Current Progress

- ✅ Literature Survey Completed
- ✅ System Design Completed
- ✅ Hardware Components Selected
- ✅ Transmitter Circuit Implemented
- ✅ Receiver Circuit Implemented
- ✅ Audio Transmission Successfully Demonstrated
- ✅ Ambient Light Filtering
-  🚧 Multimedia (Text/Image/Video) Transmission - In Progress
- 🚧 Non-Aligned Communication Optimization - In Progress

---

## Hardware Components

- Laser Diode 
- Solar Panel / Photodetector
- MAX4466 Microphone Module
- PAM8403 Audio Amplifier
- 7805 Voltage Regulator
- Speaker
- 9V Battery

---

## Working Principle

### Transmitter

Microphone → MAX4466 → PAM8403 Amplifier → Laser Diode / LED


### Receiver

Solar Panel / Photodetector → PAM8403 Amplifier → Speaker

The microphone signal is amplified and used to modulate the intensity of the laser/LED. The optical signal travels through free space and is detected by the photodetector. The received signal is amplified and reproduced through the speaker.

---

## Applications

- Secure Indoor Communication
- Smart Homes
- Smart Classrooms
- Hospitals
- Vehicle-to-Vehicle Communication
- Underwater Communication
- Defense Communication

---

## Future Enhancements

- Multimedia (Text) Transmission
- Multimedia (Image) Transmission
- Multimedia (Video) Transmission
- Optical Filtering for Ambient Light Reduction
- Longer Communication Distance
- BER and SNR Performance Analysis
- Improved Non-Line-of-Sight Communication

---

## Technologies Used

- Li-Fi
- Visible Light Communication (VLC)
- Embedded Electronics
- Optical Communication
- Analog Signal Processing

---

## Team Members

- Anjana V
- B G Dimple Gowda
- Bindu A
- Chaithanya V

Department of Electronics and Communication Engineering

SJB Institute of Technology

---

## Project Status

🚧 **Phase-I Completed**

Current implementation demonstrates successful wireless audio transmission using Li-Fi. Multimedia transmission and performance optimization are under development.

---

## Repository Structure

```
LiFi-Multimedia-Communication/
│
├── README.md
├── docs/
├── hardware/
├── software/
├── images/
└── references/
```

---

## References

- IEEE Xplore
- ScienceDirect
- ResearchGate
- Google Scholar

---

**Developed as a Major Project for the Bachelor of Engineering (ECE) at SJB Institute of Technology.**
