# Background
As pretty much all software written for this project uses [ROS2 Jazzy](https://docs.ros.org/en/jazzy/index.html) you will have to install it somehow in order to use or improve this project. ROS2 primarily runs on Linux, in our case specifically *Ubuntu 24.04*. There are other options, like installing it [locally on Windows](https://docs.ros.org/en/jazzy/Installation/Windows-Install-Binary.html) or [building from source on macOS](https://docs.ros.org/en/jazzy/Installation/Alternatives/macOS-Development-Setup.html), however both of these options are **NOT TESTED AND NOT RECOMMENDED FOR NOW**. This documentation page offers instructions to install Linux in various ways; make sure to choose the correct way for your hardware and circumstances! After successfully installing Linux, follow the instructions on the [ROS2 Installation and Setup](ROS2-Installation-and-Setup) page.

**Currently Supported Options:**
- [Install Ubuntu 24.04 locally](#install-ubuntu-2404-locally)
- [Use a Raspberry Pi Image](#raspberry-pi-image)
- [Use a Docker container on any operating system](#docker-container)
- Install in Ubuntu 24.04 VM running on Windows
- [Install in Ubuntu 24.04 VM running on Mac](#install-in-ubuntu-2404-vm-running-on-an-m-chip-mac-wip)


# Install Ubuntu 24.04 locally
This is by far the most performant option. However, you will have to either flash your device with Linux or dual-boot, both of which will need some sacrifice in time, effort, and disk space. If you don't want to do that, check out the other options below.

**Requirements:**
- at least 50-80 GB of disk space
- x86 system (no funky MacBooks with M-type chips)
- Your firstborn child as a sacrifice to the Linux kernel
- Maybe your sanity if this is your first time with linux

Note, other Ubuntu flavors such as [Kubuntu](https://kubuntu.org/) have been able to run ROS as well. Use at your own discretion. 

## Full Flash of Linux
Follow the instructions [here](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) to flash Ubuntu **24.04** on your device.

## Dual Boot
Follow the instructions [here](https://www.linuxtechi.com/dual-boot-windows-11-and-ubuntu-24-04/) to dual-boot Ubuntu with Windows.

# Install in Ubuntu 24.04 VM running on an M-chip Mac [WIP]

1. Install [UTM](https://mac.getutm.app/)
2. Download [Ubuntu 24.04](https://ubuntu.com/download/server/thank-you?version=24.04.3&architecture=amd64&lts=true)
3. Open UTM select ’Create a New Virtual Machine’
4. In Start menu, click "Virtualize"
5. On the Operating System window, select ’Other’
6. Select ’Browse’ and select the image you downloaded in the previous section. Keep the CD/DVD option checked. Click Continue.
7. Allocate at least 4096MB (4GB) of memory - 8192MB (8GB) should be the upper bound of what you will need. Allocate 4 CPU cores.
8. Allocate at least 64GB of storage. You don’t need to immediately have 64GB accessible on your system, though you will save yourself delicate and time consuming resizing later on if you do.
9. Once on the Shared Directory page, click Continue without interacting with the page. Do not launch the VM yet.
10. In the top right of the main UTM window, click on the settings icon and navigate to the networking settings.
11. Change the network settings to "Bridge (Advanced)" for Network mode, "en0" for Bridged Interface, and "virtio-net-pci"
 for Emulated Network Card.
12. Launch the VM and complete the setup steps. After the installation is complete, click the power button on the top left of the VM window to shut it off.
13. IMPORTANT: Navigate the the VM settings and select "USB Drive" from the menu. Next to the image ’Path’ option, remove the image by selecting ’Clear’. Otherwise, it will keep prompting you to go through the Linux installation process each time you launch the VM.
14. Launch the VM again and login.
15. To get the full GUI, run the following commands:
```
sudo apt update
sudo apt upgrade
sudo apt install tasksel −y
sudo apt install ubuntu−desktop
sudo reboot
```

# Raspberry Pi Image
Sometimes you don't want to use ROS2 on your own device; maybe you don't want to go through the hassle of installing Linux, or you want to share the development environment with other people. In that case, using a Raspberry Pi might be the best solution. 

In our case, we are using a [ROS2 real-time capable image for Raspberry Pi,](https://github.com/ros-realtime/ros-realtime-rpi4-image) as it has ROS2 pre-installed and correctly configured for real-time capabilities (great for tighter timing tolerances when running fast control loops). For more information, follow the link above!


**Requirements:**
- a Raspberry Pi 4 or 5
- a micro SD card (at least 32 GB)
- Knowledge of SSH and remote development

## Flash Image
1. Download the latest image from [the releases page](https://github.com/ros-realtime/ros-realtime-rpi4-image/releases).
2. The image is compressed with the `zstd` compression format. You will need to decompress it via the command `zstd -d filename.img.zst`. You may need to install zstd via:
    1. On Mac: `sudo port install zstd` or `brew install zstd`
    2. On Ubuntu: `sudo apt-get install zstd`
    3. On Windows: Install the executable from [here](https://github.com/facebook/zstd/releases).
3. After decompressing the image, the easiest way to flash the image is via the [Raspberry Pi imager](https://www.raspberrypi.com/software/).
    1. Using the Raspberry Pi Image, click `CHOOSE OS`.
    2. Scroll all the way down and click `Use custom`.
    3. Browse and select the image file.
    4. Select the storage device.
    5. Click `Write` to flash the image.
    6. Wait for it to be done.
4. Unplug the SD card and plug it back in.
5. On your device, navigate to the partition on the SD card and replace the following two files with the specified content (make sure to edit it to your liking):

### `user-data`:
```yaml
#cloud-config

chpasswd:
  expire: false
  users:
  - name: ros
    password: <desired-password> # desired password
    type: text

hostname: rospi # desired hostname

ssh_pwauth: true

users:
- name: ros
  gecos: ros
  primary_group: ros
  groups: [sudo, adm, cdrom, dip, lxd]
  shell: /bin/bash
  sudo: ["ALL=(ALL) NOPASSWD:ALL"]
```

### `network-config`:
```yaml
network:
  version: 2

  ethernets:
    eth0:
      dhcp4: true
      optional: true

  wifis:
    wlan0:
      dhcp4: true
      optional: true
      access-points:
        <wifi-name>: # desired wifi name
          password: "<wifi-password>" # desired wifi password

      regulatory-domain: US
```
6. Finally, remove the SD card and plug it into the Raspberry Pi.

# Docker Container