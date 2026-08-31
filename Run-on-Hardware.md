# Prerequisites
Make sure to follow these guides before trying to build & run the project:
1. [Setting up a Linux Development Environment](linux-development-environment)
2. [Installing ROS2 and all Dependencies](ROS2-Installation-and-Setup)
3. [Building all Packages](Build)

# Setup CAN Interface
This project interfaces with hardware (such as motor controllers) using **SocketCAN**, the standard Linux CAN subsystem. To communicate with the hardware, you must install the CAN utilities and configure the CAN network interface on your machine.
## Install CAN Utilities
Install the `can-utils` package, which provides essential command-line tools (like `candump` and `cansend`) for debugging and interacting with the CAN bus:

```sh
sudo apt update && sudo apt install can-utils -y
```

## Verify the Connection
You can verify that your CAN interface is active and listening for messages by dumping the network traffic to your terminal:

```sh
candump can0
# Or if using virtual CAN: candump vcan0

```

# Hardware Setup
For now, the only *actual hardware* we have is a leg with hip and knee joint. To connect to the hardware, you will have to hook up the usb-can adapter to your device. Then run this command on linux:
```sh
sudo ip link set up can0 type can bitrate 1000000
```
You will also have to connect the motors to power.

# Control 2 Leg Joints with the PID Controller
To run the hardware, you will have to start multiple components. A launch file will take care of that, in this specific example, the file will start the hardware-interface, robot-state-publisher, joint-state-publisher and laika-pid-controller.
To use it, run (log_level argument is optional):
```sh
ros2 launch laika_bringup leg.launch.py log_level:=info
```

# Sending commands to the PID controller
To use the `laika_pid_controller`, you have to send commands to a specific topic. For specific examples and scripts to get started look into:
[Laika PID Controller](Laika-PID-Controller)

# Create your own launch config and configuration
If you need to use the hardware-interface with a different controller, or otherwise have a different scenario, simply use the `leg.launch.py` file as a template and/or adapt the `laika_pid_controller` package to your needs.