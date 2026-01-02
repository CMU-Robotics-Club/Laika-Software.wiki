# Background
As pretty much all software written for this project uses [ROS2 Jazzy](https://docs.ros.org/en/jazzy/index.html) you will have to install it somehow in order to use or improve this project. ROS2 primarily runs on linux, in our case specifically *Ubuntu 24.04*. There are other options, like installing it [locally on windows](https://docs.ros.org/en/jazzy/Installation/Windows-Install-Binary.html) or [building from source on macOS](https://docs.ros.org/en/jazzy/Installation/Alternatives/macOS-Development-Setup.html), however both of these options are **NOT TESTED AND NOT RECOMMENDED FOR NOW**. This documentation page offers instructions to install linux in various ways, make sure to choose the correct way for your hardware and circumstances! After succesfully installing linux, follow the instructions on the [ROS2 Installation and Setup](ROS2-Installation-and-Setup) page.

**Currently Supported Options:**
- [Install locally on Ubuntu 24.04](#local-install-on-ubuntu-2404)
- [Use a Raspberry Pi Image](#raspberry-pi-image)
- Install in Ubuntu 24.04 VM running on Windows
- Install in Ubuntu 24.04 VM running on Mac
- Use a docker container on any operating system

# Local Install on Ubuntu 24.04
This is by far the most performent option. However you will have to either flash your device with linux or dual-boot, both of which will need some sacrifice in time, effort and disk space. If you don't want to do that, check out the other options below.

**Requirements:**
- at least 50-80gb of disk space
- x86 system (no funky mac books with M-typ chips)
- Your first born child as a sacrifice to the linux kernel
- maybe your sanity if this is your first time with linux

## Full Flash of Linux
Follow the instructions [here](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) to flash Ubuntu **24.04** on your device.

## Dual Booth
Follow the instructions [here](https://www.linuxtechi.com/dual-boot-windows-11-and-ubuntu-24-04/) to dual-boot Ubuntu with Windows.

# Raspberry Pi Image
