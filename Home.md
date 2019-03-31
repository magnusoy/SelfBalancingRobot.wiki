# Setup Raspberry Pi

## Installation

Download image from the [Raspberry Homepage](https://www.raspberrypi.org/downloads/raspbian/).

Extract the Image from the zip and flash it on a SD-Card with use of [Etcher](https://www.balena.io/etcher/).

At last, create an empty file named ssh with no extension. This will be used to SSH into your headless raspberry for later configurations.

## Setup

There are several applications that has to be downloaded to get everything to work.

Follow the steps carefully.

1. `sudo apt-get update`

   `sudo apt-get upgrade`

2. `sudo apt install libsdl1.2-dev`

3. `pip3 install --upgrade setuptools`

4. `sudo pip3 install -r path/to/requirements.txt`
