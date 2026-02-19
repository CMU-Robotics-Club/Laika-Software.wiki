# Background
This controller trys to emulate the same nested pid structure that the odrive itself uses:

![odrive pid structure](assets/odrive_pid_structure.png)

Essentially, there are two pid controllers, and the input of the position pid output is passed as a goal to the velocity pid output.

All c++ code and configuration files can be found in the `laika_pid_controller` package.

# Prerequisites
1. [Setting up a Linux Development Environment](linux-development-environment)
2. [Installing ROS2 and all Dependencies](ROS2-Installation-and-Setup)
3. [Building all Packages](Build)

# Start the controller
To start the pid controller, it has to be launched together with the hardware interface of the real robot or a simulation. For both cases there is documentation on how to do this:
- [Run on Hardware](Run-on-Hardware)
- [Run on Simulation](Run-on-Simulation)

# Configuration
To configure the pid controller, you pass it the location of the yaml configuration file inside the launch file. There are currently two configurations in this repository, one used for simulation and one for the actual robot. All configuration files can be found in `laika_pid_controller/config`.

## *`real_leg_pid_controller_config.yaml`*: Configuration for actual hardware
```yaml
controller_manager:
  ros__parameters:
    update_rate: 1000  # Update rate in Hz

    # Joint State Broadcaster (no configuration needed)
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    # Laika PID Controller 
    laika_pid_controller:
      type: laika_pid_controller/LaikaPidController

laika_pid_controller:
  ros__parameters:
    # Joints: specify names of joints to be controlled
    joints:
      - hip_joint
      - knee_joint

    # Gains for position and velocity pid controllers
    gains:
      hip_joint: {
        "position_p": 40.0, "position_i": 0.0, "position_d": 0.0, "position_output_min:": -.inf, "position_output_max:": .inf,
        "velocity_p": 0.4, "velocity_i": 0.0, "velocity_d": 0.0, "velocity_output_min:": -.inf, "velocity_output_max:": .inf,
      }
      knee_joint: {
        "position_p": 40.0, "position_i": 0.0, "position_d": 0.0, "position_output_min:": -.inf, "position_output_max:": .inf,
        "velocity_p": 0.4, "velocity_i": 0.0, "velocity_d": 0.0, "velocity_output_min:": -.inf, "velocity_output_max:": .inf,
      }
```

## *`sim_leg_pid_controller_config.yaml`*: Configuration for actual hardware
```yaml
controller_manager:
  ros__parameters:
    update_rate: 1000  # Update rate in Hz

    # Joint State Broadcaster (no configuration needed)
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    # Laika PID Controller 
    laika_pid_controller:
      type: laika_pid_controller/LaikaPidController

laika_pid_controller:
  ros__parameters:
    # Joints: specify names of joints to be controlled
    joints:
      - hip_joint
      - knee_joint

    # Gains for position and velocity pid controllers
    gains:
      hip_joint: {
        "position_p": 40.0, "position_i": 0.0, "position_d": 0.0, "position_output_min:": -.inf, "position_output_max:": .inf,
        "velocity_p": 0.4, "velocity_i": 0.0, "velocity_d": 0.0, "velocity_output_min:": -.inf, "velocity_output_max:": .inf,
      }
      knee_joint: {
        "position_p": 40.0, "position_i": 0.0, "position_d": 0.0, "position_output_min:": -.inf, "position_output_max:": .inf,
        "velocity_p": 0.4, "velocity_i": 0.0, "velocity_d": 0.0, "velocity_output_min:": -.inf, "velocity_output_max:": .inf,
      }

gz_ros_control:
  ros__parameters:
    hold_joints: false
```

# Send commands to the controller
TODO

