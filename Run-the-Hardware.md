# Prerequisites
Make sure to follow these guides before trying to build & run the project:
1. [Setting up a Linux Development Environment](linux-development-environment)
2. [Installing ROS2 and all Dependencies](ROS2-Installation-and-Setup)
3. [Building all Packages](Build-&-Run#Build)

# Hardware Setup
For now, the only *actual hardware* we have is a leg with hip and knee joint. To connect to the hardware, you will have to hook up the usb-can adapter to your device. Then run this command on linux:
```sh
sudo ip link set up can0 type can bitrate 1000000
```
You will also have to connect the motors to power.

# Run Software
To run the hardware, you will have to start multiple components. A launch file will take care of that, to use it, run (log_level argument is optional):
```sh
ros2 launch laika_bringup leg.launch.py log_level:=info
```