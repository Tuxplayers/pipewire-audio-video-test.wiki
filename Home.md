# Welcome to the pipewire-audio-video-test wiki!
# PipeWire Audio and Video Test

## Overview

This project provides a simple Python script to test audio and video functionality under PipeWire. The script plays a sine wave for audio testing and displays a test image for video testing.
Features

    Audio Test: Generates a sine wave (440 Hz) and plays it for 5 seconds.
    Video Test: Displays a gradient test image with a text overlay.
    Fully compatible with PipeWire.

## Prerequisites
## Required Software

    Python 3.6+
    PipeWire properly installed and configured.

Python Dependencies

Install the required Python libraries:

`pip install sounddevice numpy opencv-python`

## PipeWire Configuration

Ensure PipeWire is running with an appropriate sample rate. To check or adjust, modify the configuration file:

`nano ~/.config/pipewire/pipewire.conf`

## Set the following values:

`default.clock.rate = 48000`
`default.clock.allowed-rates = [ 44100 48000 ]`

## Restart PipeWire:

`systemctl --user restart pipewire pipewire-pulse`

Usage

    Clone the repository:

`git clone https://github.com/TUXPLAYER/pipewire-audio-video-test.git`
`cd pipewire-audio-video-test`

## Run the script:

    `python pipewire_audio_video_test.py`

## Troubleshooting
## Common Issues

    Invalid Sample Rate Error
        Ensure PipeWire's sample rate matches the script's sample rate (default: 48000 Hz).
        Verify the configuration with:

    `pactl info | grep "Default Sample Rate"`

## Audio Not Playing

    Check that the default audio sink is correctly configured:

   ` pactl list sinks`

## Video Not Displaying

    Ensure opencv-python is installed correctly:

        `pip install opencv-python`

## Contributing

Contributions are welcome! Here's how you can help:

    Fork the repository.
    Create a new branch:

`git checkout -b feature-name`

Commit your changes:

`git commit -m "Add feature-name"`

## Push to the branch:

    git push origin feature-name

    Submit a pull request.

## License

This project is licensed under the MIT License. Use at your own risk. The author assumes no liability for damages or issues caused by this script.