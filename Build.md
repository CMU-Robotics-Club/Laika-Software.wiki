# Prerequisites
Make sure to follow these guides before trying to build & run the project:
1. [Setting up a Linux Development Environment](linux-development-environment)
2. [Installing ROS2 and all Dependencies](ROS2-Installation-and-Setup)

# Build
In order to use them, all packages provided have to be build.

**IMPORTANT:** This is also necessary after updating the repository or making any changes to the code.

The build command has to be run in the `<path to repository>/laika_ws` folder:
```sh
cd Laika-Software/laika_ws
```
Build Command:
```sh
colcon build
```
Don't forget to source to workspace (has to be run only after new nodes or packages have been added):
```sh
source ./install/local_setup.sh
```

## Additional Commands
If you want to build only one specific package:
```sh
colcon build --packages-select <package-name>
```
If you are building a package of type *ament_python* and don't want to constantly rebuild:
```sh
colcon build --packages-select <package-name> --symlink-install
```