# PipeWire Audio and Video Test

## Introduction

This project was created as a small experimental project while learning and experimenting with GitHub, Linux, Python, and PipeWire.

The original idea was to create a simple Python test program for basic audio and video functionality under PipeWire.

This was a small test project and was never intended to be a finished, production-ready, or actively maintained software project.

---

## Project Status

**Status: Experimental / Archived**

This is an old test project and is no longer actively maintained.

The original Python script is not currently included in this repository.

The documentation below describes the original project concept and the environment used during the experiment.

---

## Original Project Concept

The original test program was intended to provide basic audio and video testing under PipeWire.

### Features

- **Audio Test:** Generate and play a 440 Hz sine wave (A4) for approximately 5 seconds.
- **Video Test:** Display a simple gradient test image with a text overlay.
- **PipeWire:** Use the Linux PipeWire audio infrastructure.
- **Python:** Use Python together with audio and video libraries.

The original Python project used or was intended to use:

- `sounddevice`
- `numpy`
- `opencv-python`

---

## Important Notice

This repository contains experimental material.

Any code, commands, configuration examples, or information found here is provided for educational and experimental purposes only.

If you copy, modify, execute, or otherwise use any code or command from this repository, you are responsible for your own actions and your own system.

Please read and understand the code before using it.

Test everything in your own environment and adapt it to your own Linux distribution, hardware, software versions, and configuration.

**Copying and pasting code does not transfer responsibility to the author.**

The author assumes no responsibility for damage, data loss, configuration problems, system instability, or other issues resulting from the use or modification of the material contained in this repository.

---

## Prerequisites

The original project was intended for a Linux system with:

- Python 3.6 or newer
- PipeWire installed and running
- A working audio device

The original Python test used or was intended to use the following Python packages:

```text
sounddevice
numpy
opencv-python
Python Virtual Environment

For Python experiments, a virtual environment is recommended.

Create a virtual environment:

python -m venv venv

Activate it on Linux/macOS:

source venv/bin/activate

Install the required packages:

pip install sounddevice numpy opencv-python
PipeWire Configuration

The original test environment used a sample rate of 48 kHz.

An example configuration was:

default.clock.rate = 48000
default.clock.allowed-rates = [ 44100 48000 ]

PipeWire can be restarted with:

systemctl --user restart pipewire pipewire-pulse

Important: PipeWire configuration depends on the Linux distribution and installed PipeWire version.

Do not blindly replace configuration files. Check your own system configuration first.

Original Script

The original README referred to a Python file named:

pipewire_audio_video_test.py

The original documentation used the following command:

python pipewire_audio_video_test.py

However, the original Python script is no longer included in this GitHub repository.

Therefore, the command above is preserved only as historical documentation of the original project.

It should not be assumed that the command will work with the current contents of this repository.

Troubleshooting

The following commands were originally useful when testing PipeWire.

Check the Current Sample Rate
pactl info | grep "Default Sample Rate"
List Available Audio Sinks
pactl list sinks
Check PipeWire
systemctl --user status pipewire
Check PipeWire PulseAudio Compatibility
systemctl --user status pipewire-pulse
Using the Examples

The examples and commands in this README are provided as a starting point for experimentation.

If you decide to use any of them:

Read the code or command.
Understand what it does.
Copy it into your own environment if required.
Adapt it to your system.
Test it yourself.
Take responsibility for the resulting code and its execution.

Linux systems can differ significantly in hardware, configuration, distribution, kernel, PipeWire version, and installed software.

Contributing

This repository is no longer actively developed.

It is preserved as a small example of an early GitHub learning and experimentation project.

Contributions are therefore not expected.

License

This project is licensed under the [MIT License](https://github.com/Tuxplayers/pipewire-audio-video-test/wiki/Home/LICENSE).

Use the material at your own risk.

The author assumes no liability for damages, data loss, configuration problems, system instability, or other issues resulting from the use of this project or any modified version of its contents.

About This Repository

This repository was one of my early experiments with GitHub.

The purpose was to learn how to create, document, and work with a GitHub repository while experimenting with Linux, Python, and PipeWire.

It was never intended to become a finished software project.

The repository should therefore be understood as a learning and experimental project, rather than a maintained software package.

Maker

Maker: Heiko Schäfer (TUXPLAYER)
Project: PipeWire Audio and Video Test
Purpose: Learning / Experimentation
Status: Archived / Experimental

Final Note

If you find something useful here, feel free to learn from it, copy it, modify it, and experiment with it.

However:

Read it. Understand it. Test it. Take responsibility for your own code.

That is part of learning Linux and programming.