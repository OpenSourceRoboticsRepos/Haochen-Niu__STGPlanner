# CLAUDE.md

## What this is

STGPlanner: the code of "A Skeleton-Based Topological Planner for Exploration in Complex Unknown
Environments" (Niu et al., ICRA 2025). A Clearpath Jackal UGV with a VLP-16 lidar explores an unknown
Gazebo world. The planner builds a UFOMap 3D occupancy map, a 2D traversability grid map, extracts a
skeleton-based topological graph (global topology manager + hierarchical graph), samples viewpoints
around frontiers and computes a coverage tour (rapid / hierarchical graph cover planner, 2-opt TSP).
The tour is followed by the CMU local planner / path follower.

ROS 1 Noetic, catkin workspace, C++17. Tested upstream on Ubuntu 20.04.

## Layout

- `stgp_planner/planner` - the method: `topo_planner_node` (library `topo_planner`):
  `perception/` (UFOMap wrapper, 2D grid map, global topo manager / skeleton),
  `preprocess/` (viewpoint manager, topological roadmap), `rapid_cover_planner/`,
  `heri_graph_cover_planner/`, `tsp_solver/`. Parameters in `resource/topo_planner_<world>.yaml`.
- `stgp_planner/exploration_manager` - `explorer_node` (iterates: call planner action, execute path),
  launch files `sim_env.launch`, `explorer.launch`, `robot_move.launch`, world `worlds/Scene4.world`.
- `stgp_planner/control_planner_interface` - actions between explorer, planner and vehicle.
- `stgp_planner/robot_move` - `path_execution`, `traversability_analysis`, CMU `local_planner`,
  `terrain_analysis`.
- `stgp_planner/sensor_conversion` - sim odometry/cloud to world frame.
- `stgp_planner/visualization_tools` - `exploration_data` node: logs explored area, travelled distance,
  iteration times into `files/exploration_data/*.txt`; stops exploration at 95 % of `map_area` or at
  `max_time` (wall-clock seconds).
- `3rdparty/` - vendored jackal (with gpu_ray VLP-16), ufomap, rotors (odometry plugin), rosserial, nmea_msgs.

## Build

```
mkdir -p ws/src && cd ws/src && git clone https://github.com/Haochen-Niu/STGPlanner.git && cd ..
rosdep install --from-paths src --ignore-src -r -y
catkin init && catkin build
```

## Run (upstream)

```
roslaunch exploration_manager sim_env.launch world:=Scene4
roslaunch exploration_manager explorer.launch world:=Scene4   # opens RViz
roslaunch exploration_manager robot_move.launch
```

## Docker (replication)

- `Dockerfile` (root): `osrf/ros:noetic-desktop-full`, rosdep deps, velodyne gazebo plugins, Xvfb +
  Mesa, `grey_wall`/`gazebo` models from osrf/gazebo_models, `catkin build -j3`. Non-root user `explorer`.
- `docker/demo.launch`: the three upstream launch files in one, headless (no RViz, no matplotlib
  plotter), with `max_time` passed to `exploration_data`.
- `docker/run_demo.sh`: starts Xvfb (software GL when no NVIDIA device, needed by the gpu_ray lidar),
  runs the launch for `DEMO_SECONDS` of wall time, copies the logs to `DEMO_OUT`, prints
  `[demo] RESULT: PASS|FAIL` (explored area >= `DEMO_MIN_AREA`, distance >= `DEMO_MIN_DIST`).
- `docker/demo_monitor.py`: progress / summary of `time_distance_volume.txt` and `iteration_time.txt`.

```
docker build --progress=plain -t osrr/haochen-niu__stgplanner:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/haochen-niu__stgplanner:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/haochen-niu__stgplanner:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/haochen-niu__stgplanner:demo osrr/haochen-niu__stgplanner:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
