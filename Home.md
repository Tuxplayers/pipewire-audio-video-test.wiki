# PipeWire Audio and Video Test

## Introduction

This project provides a Python script to test audio and video functionalities under **PipeWire**. It plays a sine wave for audio testing and displays a test image for video testing.

---

## Table of Contents

- [Features](#features)  
- [Prerequisites](#prerequisites)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Troubleshooting](#troubleshooting)  
- [Contributing](#contributing)  
- [License](#license)

---

## Features

- **Audio Test**: Generates a 440 Hz sine wave (A4 note) and plays it for 5 seconds.
- **Video Test**: Displays a gradient test image with text overlay.
- Fully compatible with **PipeWire**.

---

## Prerequisites

### Required Software

- **Python 3.6+**
- **PipeWire** installed and running on your system.

### Python Dependencies

Install the required Python libraries:
```bash
pip install sounddevice numpy opencv-python
