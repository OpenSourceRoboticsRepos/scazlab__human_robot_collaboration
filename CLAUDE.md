# CLAUDE.md

## What this is

`human_robot_collaboration` (Yale Social Robotics Lab) is the ROS Indigo software for Baxter
human-robot collaboration experiments. It is the accompanying software (Sec. VI) of
Zeylikman, Widder, Roncone, Mangin, Scassellati, *The HRC Model Set for Human-Robot Collaboration
Research*, IROS 2018 (arXiv:1710.11211). The paper's footnote 2 points here; the CAD/STL files of
the furniture model set live in a separate repository, ScazLab/HRC-model-set. The README itself
cites the ICRA 2017 paper (Roncone et al.), which uses the same code.

Paper Sec. VI lists three parts, all in this repo:
1. perception: ArUco markers on the flat parts (via the scazlab fork of `aruco_ros`) and an
   HSV colour segmentation that gives 6D poses of unmarked objects (`CartesianEstimatorHSV`,
   node `hsv_detector`);
2. control: two state-less arm controllers plus a library of high-level actions (`get`, `pass`,
   `hold`, `hand_over`, ...) exposed as ROS services `/action_provider/service_{left,right}`;
3. interaction: Baxter display, text-to-speech (svox_tts), speech-to-text (Google API), web UI.

## Layout

- `human_robot_collaboration_msgs/`: `DoAction.srv` (action + `int16[] objects`), `GoToPose.msg`, ...
- `human_robot_collaboration_lib/` (C++14, `-Werror`): `robot_utils` (TRAC-IK wrapper for Baxter,
  particle thread, ROS image thread), `robot_perception` (`CartesianEstimator`, `CartesianEstimatorHSV`,
  `hsv_detection`), `robot_interface` (`RobotInterface`, `Gripper`, `ArmCtrl`, `ArmPerceptionCtrl`).
  `test/`: gtests and rostests that load the Baxter URDF from `baxter_description` (no robot needed).
- `human_robot_collaboration/`: per-experiment action providers (`src/flatpack_furniture`,
  `modular_furniture`, `chair_task`, `tower_building`, `baxter_controller`), `hsv_detector.cpp`,
  `baxter_display.cpp`, launch files, Python controllers and scripts, web interface.
- `Dockerfile` (upstream, on `scazlab/hrc-docker:baxter`), `dependencies.rosinstall`, `.travis.yml`.

## Build (native, as documented)

Ubuntu 14.04 + ROS Indigo + gcc-4.9 (C++14), `libnlopt-dev`, `catkin_tools`; source deps from
`dependencies.rosinstall` (baxter_common, scazlab/aruco_ros, trac_ik, svox_tts, ros_speech2text,
rosbridge). `catkin build human_robot_collaboration`; tests:
`catkin build human_robot_collaboration_lib --catkin-make-args run_tests && catkin_test_results build/human_robot_collaboration_lib`.

## Run

On the robot: `roslaunch human_robot_collaboration flatpack_furniture.launch` (or
`modular_furniture.launch`), then call `/action_provider/service_{left,right}`. Robot-less:
`use_robot:=false` makes every accepted action succeed after 2 s.

## Docker (replication)

The upstream `Dockerfile` no longer builds (bitbucket `alecive/trac_ik` unreachable; rosbridge
`indigo` branch gone; packages.ros.org dropped trusty). `docker/Dockerfile.demo` layers on the same
upstream base image (apt from snapshots.ros.org, trac_ik_lib from apt, source deps pinned):

```
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/scazlab__human_robot_collaboration:demo .
docker run --rm --cpus=3 -e ROS_DOMAIN_ID=85 osrr/scazlab__human_robot_collaboration:demo
```

`docker/run_demo.bash [all|tests|perception|actions]` runs (1) the library's 31 gtests/rostests,
(2) `aruco_ros` marker_publisher and `hsv_detector` (`docker/launch/perception.launch`) on synthetic
hand-camera images with known ground truth (`docker/synthetic_camera.py`, also a range sweep for a
5 cm marker), (3) the flatpack action provider in robot-less mode
(`docker/launch/flatpack_norobot.launch`) driven by `docker/call_actions.py`.
Ends with `[demo] RESULT: PASS|FAIL`. ROS master port = 11300 + ROS_DOMAIN_ID. CPU only.
Outputs (logs, json, rendered PPM images) go to `$OUT` (default: a mktemp directory).
