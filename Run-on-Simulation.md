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

**Command:**
```sh
ros2 launch laika_bringup simulation.launch.py config:=flying_leg log_level:=info
```

# Sending commands to the PID controller
To use the `laika_pid_controller`, you have to send commands to a specific topic. For specific examples and scripts to get started look into:
[Laika PID Controller](Laika-PID-Controller)