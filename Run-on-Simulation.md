# Prerequisites
Make sure to follow these guides before trying to build & run the project:
1. [Setting up a Linux Development Environment](linux-development-environment)
2. [Installing ROS2 and all Dependencies](ROS2-Installation-and-Setup)
3. [Building all Packages](Build)

# Start Gazebo Simulation
We are using gazebo to simulate our robot. Currently, we only have a valid config to simulate a single leg. The description (urdf) for that leg can be found in the `laika_description` package. The `laika_sim` package includes all configuration files for the simulation, specifically the `world.sdf` file, that defines properties like physics.

To start the simulation together with the `laika_pid_controller` (which is the same controller we are using for the actual hardware right now), use the `simulation.launch.py` launch file in the `laika_bringup` package.

**Parameters:**
- config [leg (default), flying_leg, sliding_leg]
- log_level [error (default), info, debug]


# Sending commands to the PID controller
To use the `laika_pid_controller`, you have to send commands to a specific topic. For specific examples and scripts to get started look into:
[Laika PID Controller](Laika-PID-Controller)

# Visualizing Remote ROS 2 Gazebo with Foxglove over SSH

This guide covers the process for visualizing a remote ROS 2 Gazebo simulation locally using Foxglove Studio over an SSH connection.

## 1. Remote Machine Setup

### Headless Gazebo Launch
When running Gazebo on a remote server via SSH, you must ensure the GUI is disabled to prevent crashes related to display drivers. In your ROS 2 launch file, ensure `gz_args` includes the `-s` (server-only) and `-r` (run on start) flags.

### Run the Foxglove Bridge
run in a separate terminal on the remote machine:
```bash
ros2 run foxglove_bridge foxglove_bridge
```
*Note: The bridge listens on port **8765** by default.*

---

## 2. Local Machine Setup

### Create the SSH Tunnel
open a terminal on your local machine and establish a tunnel. Replace 

```bash
ssh -L 8765:localhost:8765 quads@neutron.lan.cmu.edu
```
*Keep this terminal open to maintain the connection.*

### Connect via Foxglove Studio
1. Open **Foxglove Studio** (Desktop or Web).
2. Click **Open connection** and select **Foxglove WebSocket**.
3. Set the URL to `ws://localhost:8765`.
