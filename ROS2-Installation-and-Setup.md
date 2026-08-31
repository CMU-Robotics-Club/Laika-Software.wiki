# Background
As pretty much all software written for this project uses [ROS2 Jazzy](https://docs.ros.org/en/jazzy/index.html) you will have to install it somehow in order to use or improve this project. ROS2 primarily runs on Linux, in our case specifically *Ubuntu 24.04*. Make sure you have a functional [Linux development environment](linux-development-environment) before you continue!

# Install ROS2 Jazzy
Install ROS2 jazzy following these instructions (taken from [here](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)):

1. Set locale
```sh
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```
2. Enable required repositories
```sh
sudo apt install software-properties-common
sudo add-apt-repository universe
```
```sh
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```
3. Install development tools
```sh
sudo apt update && sudo apt install ros-dev-tools
```
4. Install ROS2
```sh
sudo apt update && sudo apt upgrade -y
```
```sh
sudo apt install ros-jazzy-ros-base
```
5. Environment setup

Source the setup script to initialize ROS2 environment variables (such as `ROS_DISTRO`). You must match the script extension to your current shell (`zsh` or `bash`).

**For Zsh users:**
```sh
source /opt/ros/jazzy/setup.zsh
```
To automatically source ROS2 in every new Zsh terminal session:
```sh
echo "source /opt/ros/jazzy/setup.zsh" >> ~/.zshrc
```

**For Bash users:**
```sh
source /opt/ros/jazzy/setup.bash
```
To automatically source ROS2 in every new Bash terminal session:
```sh
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

# Install Dependencies
To automatically install all necessary dependencies, this projects uses [rosdep](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html). 

## Setup rosdep
Install Rosdep using these commands:
```sh
sudo apt install python3-rosdep
```
```sh
sudo rosdep init
rosdep update
```

## Use rosdep
Now, clone this repository and use rosdep to install all dependencies automatically:
```sh
cd laika_ws && rosdep install --from-paths src -y --ignore-src
```
***
# Setup CAN Interface
This project interfaces with hardware (such as motor controllers) using **SocketCAN**, the standard Linux CAN subsystem. To communicate with the hardware, you must install the CAN utilities and configure the CAN network interface on your machine.


```