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

PipeWire Configuration

Ensure PipeWire is properly configured with an appropriate sample rate. Modify or create the configuration file:

nano ~/.config/pipewire/pipewire.conf

Set the following values:

default.clock.rate = 48000
default.clock.allowed-rates = [ 44100 48000 ]

Restart PipeWire:

systemctl --user restart pipewire pipewire-pulse

Installation

Clone the repository and navigate into it:

git clone https://github.com/TUXPLAYER/pipewire-audio-video-test.git
cd pipewire-audio-video-test

Usage

Run the script to test audio and video functionalities:

python pipewire_audio_video_test.py

Troubleshooting
Common Issues
Invalid Sample Rate Error

    Ensure PipeWire's sample rate matches the script's sample rate (default: 48000 Hz).
    Check the current configuration with:

    pactl info | grep "Default Sample Rate"

Audio Not Playing

    Verify the default audio sink is correctly configured:

    pactl list sinks

Video Not Displaying

    Ensure opencv-python is installed correctly:

    pip install opencv-python

Contributing

Contributions are welcome! Follow these steps to contribute:

    Fork the repository.
    Create a new branch:

git checkout -b feature-name

Commit your changes:

git commit -m "Add feature-name"

Push to your branch:

    git push origin feature-name

    Open a pull request.

License

This project is licensed under the MIT License. Use at your own risk. The author assumes no liability for damages or issues caused by the use of this script.



