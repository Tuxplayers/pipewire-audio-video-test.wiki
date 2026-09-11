# PipeWire Audio and Video Test

## About

This repository is a small experimental project created while learning and testing GitHub, Linux, Python and PipeWire.

The original idea was to create a simple test program for basic audio and video functionality using PipeWire.

This project was never intended to be production-ready software.

## Project Status

**Status: Archived / Experimental**

This is an old test project and is no longer actively maintained.

The original Python test script is **not currently included in this repository**.

Therefore, the original script cannot be reproduced from this repository with certainty.

## Original Project Concept

The original project was intended to test basic PipeWire functionality.

### Planned Features

- Generate a 440 Hz sine wave for approximately 5 seconds
- Test basic audio output
- Display a simple video test image
- Use a gradient background with text
- Test audio and video functionality in a PipeWire environment

### Planned Python Dependencies

The original concept used Python packages such as:

- `sounddevice`
- `numpy`
- `opencv-python`

The exact original implementation is no longer available.

## Important Notice

This repository is primarily kept as a **learning and experimental project**.

It should not be considered a complete or maintained PipeWire testing tool.

Any code copied, modified or executed from this repository is used **at your own responsibility**.

The author is not responsible for damage, configuration problems, data loss or other consequences resulting from the use or modification of code from this repository.

## Example Maker Script

The following is an example of the style used for Linux scripts by the author.

**Important:** This is **NOT the missing original PipeWire Python script**.

```bash
#!/bin/bash
#
# Maker:        Heiko Schäfer (TUXPLAYER)
# Datum:        $(date '+%d.%m.%Y')
# Zeit:         $(date '+%H:%M:%S')
# Version:      1.0
# Beschreibung: Beispiel eines einfachen Linux-Testskripts
# Zweck:        System-Optimierung / Automatisierung
# --------------------------------------------------------------------------
# "I'm a Maker - All stupid people are bracker in my way"
#

echo "TUXPLAYER Linux Test Script"
echo "Datum: $(date '+%d.%m.%Y')"
echo "Zeit:   $(date '+%H:%M:%S')"
echo

echo "System:"
uname -a

echo
echo "PipeWire:"

if command -v pipewire >/dev/null 2>&1; then
    pipewire --version
else
    echo "PipeWire wurde nicht gefunden."
fi
Why This Repository Exists

This repository represents an earlier stage of experimenting with:

Linux
Python
PipeWire
Git
GitHub
Software documentation

It is kept as a small record of that learning process.

Contributing

This repository is currently archived and is not actively developed.

If you find an issue, feel free to open a GitHub issue for discussion.

License

See the LICENSE file included in this repository.

Author

Heiko Schäfer — TUXPLAYER

Linux enthusiast, musician, programmer and maker.