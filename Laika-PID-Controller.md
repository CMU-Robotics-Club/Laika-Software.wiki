# Background
This controller tries to emulate the same nested pid structure that the odrive itself uses:

![odrive pid structure](assets/odrive_pid_structure.png)

Essentially, there are two pid controllers, and the output of the position pid is passed as a the input to the velocity pid.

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

## *`real_leg_pid_controller_config.yaml`*: Configuration for actual hardware (used by leg.launch.py)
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

## *`sim_leg_pid_controller_config.yaml`*: Configuration for simulation (used by simulation.launch.py)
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
To send position goals to the pid controller, you publish a `DynamicJointState.msg` to the `/laika_pid_controller/command` topic.

The message is from the `controll_msgs` package and defined as:
```yaml
std_msgs/Header header
# List of resource names, e.g. ["arm_joint_1", "arm_joint_2", "gripper_joint"]
string[] joint_names
# Key-value pairs representing interfaces and their corresponding values for each joint listed in `joint_names`
InterfaceValue[] interface_values
```
With `InterfaceValue` being defined as:
```yaml
# List of resource interface names
string[] interface_names
# Values corresponding to the list of interfaces in `interface_names`, [1.0, 0.0] for example
float64[] values
```
## Example scripts
There are two python example scripts in the `laika_control` package that send the correct messages to the controller and are highly configurable.

### Joint Value Publisher
Send a single joint command once or at a specified frequency.

**Single Shot:**
```sh
ros2 run laika_control joint_value_publisher --ros-args -p joint:=hip_joint -p value:=1.0
```

**Continous:**
```sh
ros2 run laika_control joint_value_publisher --ros-args -p joint:=hip_joint -p value:=1.0 -p frequency:=10.0
```

### Joint Sin Publisher
Send a sine wave to the specified joint.

```sh
ros2 run laika_control joint_sin_publisher --ros-args -p joint:=hip_joint -p amplitude:=1.0 -p period:=3.0
```

