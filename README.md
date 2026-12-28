# Restaurant Service Robot: ROS 2 Nav2 Waypoint Navigation

Personal ROS 2 practice project (2025). Autonomous navigation of a TurtleBot3 (Burger) through a custom restaurant environment, built with **ROS 2 Humble**, **Gazebo** and **Nav2**. The robot drives a home → kitchen → table route through predefined waypoints, with obstacle avoidance and recovery handled by the Nav2 stack.

<!-- Add a short GIF or screenshot of the robot running in Gazebo here, e.g. docs/demo.gif -->

## Highlights

- Custom Gazebo restaurant world (`restaurant.world`) with tables, kitchen and service area
- Pre-built occupancy map (`maps/restaurant_map.yaml`) for Nav2 localization
- `multi_point_nav.py`: sends the robot through a sequence of waypoints (home, kitchen, table)
- Uses the standard TurtleBot3 Navigation2 bringup with simulated time

## Tech stack

ROS 2 Humble · Nav2 · Gazebo · TurtleBot3 · Python (rclpy) · Ubuntu 22.04

## Package layout

```text
restaurant_world/
├── launch/          # world launch file
├── maps/            # restaurant_map.yaml (+ image)
├── resource/
├── scripts/         # multi_point_nav.py
├── restaurant.world # Gazebo world
├── package.xml
├── setup.py
└── CMakeLists.txt
```

## How to run

### 1. Build

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/turtlebot3_ws/src && cd ~/turtlebot3_ws/src
git clone https://github.com/suryaprakash-V520S-08IKL/restaurant_server_robot.git
cd ~/turtlebot3_ws
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

### 2. Environment (in every new terminal)

```bash
source ~/turtlebot3_ws/install/setup.bash
export TURTLEBOT3_MODEL=burger
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/opt/ros/humble/share/turtlebot3_gazebo/models
```

### 3. Launch the restaurant world in Gazebo

```bash
gazebo --verbose -s libgazebo_ros_init.so -s libgazebo_ros_factory.so ~/turtlebot3_ws/src/restaurant_server_robot/restaurant_world/restaurant.world
```

### 4. Start Nav2 with the restaurant map

```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py \
  map:=$HOME/turtlebot3_ws/src/restaurant_server_robot/restaurant_world/maps/restaurant_map.yaml \
  use_sim_time:=True
```

Set the robot's starting pose with **2D Pose Estimate** in RViz before the next step.

### 5. Run the waypoint route

```bash
python3 ~/turtlebot3_ws/src/restaurant_server_robot/restaurant_world/scripts/multi_point_nav.py
```

## Author

**Surya Prakash S** · Robotics Software Engineer (ROS 2, Nav2, AMR)<br>
[LinkedIn](https://www.linkedin.com/in/suryaprakash-s-12b61220a) · suriyaprakashsp1999@gmail.com
