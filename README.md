# PlayStation-JoyInterface-ROS2
PlayStation Joy Controller Interface Package for ROS2.


## Supported controllers

| Status             | Hardware Name |
| ------------------ | ------------- |
| :heavy_check_mark: | `DualShock3`  |
| :heavy_check_mark: | `DualShock4`  |
| :heavy_check_mark: | `DualSense`   |

## Repository Status

| ROS2 Distro | Branch | Build status |
| --- | --- | --- |
| **galactic** | [`galactic`](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/tree/galactic) | [![Galactic CI](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/actions/workflows/ci_galactic.yml/badge.svg?branch=main)](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/actions/workflows/ci_galactic.yml?branch=main)
| **humble** | [`humble`](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/tree/humble) | [![Humble CI](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/actions/workflows/ci_humble.yml/badge.svg?branch=main)](https://github.com/HarvestX/PlayStation-JoyInterface-ROS2/actions/workflows/ci_humble.yml?branch=main)


## Dependencies

The packages in this repository depend on the following ROS 2 packages,
as declared in each package's `package.xml`:

| Package | Used by |
| --- | --- |
| `rclcpp` | `p9n_interface`, `p9n_test` |
| `rclcpp_components` | `p9n_node`, `p9n_example`, `p9n_test` |
| `sensor_msgs` | `p9n_interface` |
| `geometry_msgs` | `p9n_node` |
| `joy` | `p9n_node`, `p9n_bringup`, `p9n_example`, `p9n_test` (runtime) |
| `turtlesim` | `p9n_bringup` (runtime, only for `teleop_turtlesim.launch.py`) |

## Build

The `humble` branch targets ROS 2 Humble on Ubuntu 22.04.

```sh
# Create a ROS 2 workspace (skip if you already have one)
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# Clone this repository
git clone -b humble https://github.com/1222-takeshi/PlayStation-JoyInterface-ROS2.git

# Install dependencies
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -r -y

# Build
colcon build --symlink-install

# Source the workspace
source install/setup.bash
```

## How to use the interface library
1. Initialize controller interface with the specific hardware type.
```cpp
// Initialize Interface
const std::string hw_name = "DualSense";
const auto hw_type = p9n_interface::getHwType(hw_name);
ps_interface =
  std::make_unique<p9n_interface::PlayStationInterface>(hw_type);
```

2. Set `sensor_msgs::msg::Joy` to interface. Then you can access any button state via the interface.
```cpp
void Example::onJoyCallback(sensor_msgs::msg::Joy::ConstSharedPtr joy_msg) {
  ps_interface->setJoyMsg(joy_msg);  // set joy message to interface

  // When Circle Button Pressed..
  if(ps_interface->pressedCircle()) {
    // You can hook action here
...
```

## Buttons and Interface functions.

| Target          | Type    | Function Name         | Description                                                       |
| --------------- | ------- | --------------------- | ----------------------------------------------------------------- |
| Any             | `bool`  | `pressedAny();`       | Return `true` when pressed                                        |
| □               | `bool`  | `pressedSquare();`    |                                                                   |
| ○               | `bool`  | `pressedCircle();`    |                                                                   |
| □               | `bool`  | `pressedTriangle();`  |                                                                   |
| ☓               | `bool`  | `pressedCross();`     |                                                                   |
| L1              | `bool`  | `pressedL1();`        |                                                                   |
| R1              | `bool`  | `pressedR1();`        |                                                                   |
| R2              | `bool`  | `pressedR2();`        | `pressedR2Analog()`  also returns the button status with  `float` |
| L2              | `bool`  | `pressedL2();`        | `pressedL2Analog()` also returns the button status with `float`   |
| Select          | `bool`  | `pressedSelect();`    |                                                                   |
| Start           | `bool`  | `pressedStart();`     |                                                                   |
| PS              | `bool`  | `pressedPS();`        |                                                                   |
| DPad ↑          | `bool`  | `pressedDPadUp();`    | `pressedDPadY()`  also returns the button status with  `float`    |
| DPad ↓          | `bool`  | `pressedDPadDown();`  | `pressedDPadY()`  also returns the button status with  `float`    |
| DPad ←          | `bool`  | `pressedDPadLeft();`  | `pressedDPadX()`  also returns the button status with  `float`    |
| DPad →          | `bool`  | `pressedDPadRight();` | `pressedDPadX()`  also returns the button status with  `float`    |
| DPad ← →        | `float` | `pressedDPadX();`     | `-1.0` : Right, `1.0` : Left                                      |
| DPad ↑ ↓        | `float` | `pressedDPadY();`     | `-1.0`  : Down,  `1.0`  : Up                                      |
| Left Stick ← →  | `float` | `tiltedStickLX();`    | `-1.0`  : Right,  `1.0`  : Left                                   |
| Left Stick ↑ ↓  | `float` | `tiltedStickLY();`    | `-1.0`  : Down,  `1.0`  : Up                                      |
| Left Stick      | `bool`  | `isTiltedL();`        | Return `true` when L stick is tilted                              |
| Right Stick ← → | `float` | `tiltedStickRX();`    | `-1.0`  : Right,  `1.0`  : Left                                   |
| Right Stick ↑ ↓ | `float` | `tiltedStickRY();`    | `-1.0`  : Down,  `1.0`  : Up                                      |
| Right Stick     | `bool`  | `tiltedStickRY();`    | Return `true` when R stick is tiled                               |
| R2              | `float` | `pressedR2Analog();`  | `-1.0` : Pressed, `1.0` : Not pressed                             |
| L2              | `float` | `pressedL2Analog();`  | `-1.0`  : Pressed,  `1.0`  : Not pressed                          |


## Convert from Left Joy Stick to cmd_vel
`teleop_twist_joy_node` has cmd_vel publisher.
Velocity is decided as below.
![Image](./media/joy2vel.png)


## Launch the teleop node

```sh
ros2 launch p9n_bringup teleop.launch.py
```

`teleop.launch.py` takes the following arguments.

| Argument | Default | Description |
| --- | --- | --- |
| `hw_type` | `DualSense` | Controller type (`DualShock3`, `DualShock4` or `DualSense`) |
| `topic_name` | `cmd_vel` | Topic name of the published velocity commands |
| `linear_speed` | `0.2` | Maximum linear speed |
| `angular_speed` | `0.6` | Maximum angular speed |

`teleop_turtlesim.launch.py` also starts turtlesim and takes `hw_type`
(default `DualSense`) and `topic_name` (default `/turtle1/cmd_vel`).

## Topics of `teleop_twist_joy_node`

| Direction | Topic | Type |
| --- | --- | --- |
| Subscribe | `joy` | `sensor_msgs/msg/Joy` |
| Publish | `cmd_vel` | `geometry_msgs/msg/Twist` |

The publish topic name can be changed with the `topic_name` launch argument.

## Acknowledgements
We acknowledge attribute and gratitude to the following resources in creating this package.

- [ps_ros2_common](https://github.com/Ar-Ray-code/ps_ros2_common) by @Ar-Ray-code
