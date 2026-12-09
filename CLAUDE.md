# CLAUDE.md

## What this is

`human_robot_collaboration` (Yale Social Robotics Lab) is the ROS Indigo software used for the
Baxter experiments of Roncone, Mangin, Scassellati, *Transparent Role Assignment and Task
Allocation in Human Robot Collaboration*, ICRA 2017 (also listed for IROS 2018). The paper's
planner (hierarchical task model -> POMDP -> policy) lives in a separate repository,
[ScazLab/task-models](https://github.com/ScazLab/task-models); this repository holds the robot
side: arm controllers, high-level actions as ROS services, the Python experiment controllers,
and the web interface.

## Layout

- `human_robot_collaboration_msgs/`: `DoAction.srv` (action + `int16[] objects`), `GoToPose.msg`, ...
- `human_robot_collaboration_lib/` (C++14): `robot_utils` (TRAC-IK wrapper for Baxter, particle
  thread, utils), `robot_perception` (ArUco/HSV cartesian estimators), `robot_interface`
  (`RobotInterface`, `Gripper`, `ArmCtrl` = state machine that serves `/action_provider/service_<limb>`).
  `test/`: gtest + rostests (load the Baxter URDF from `baxter_description`; no robot needed).
- `human_robot_collaboration/`: experiment packages (`src/flatpack_furniture` = ICRA 2017 stool,
  `modular_furniture`, `chair_task`, `tower_building`, `baxter_controller`), launch files, the
  Python package (`controller.py` BaseController, `graph_policy_controller.py` runs a POMDP policy
  graph, `subscribers.py`, `service_request.py`, `timer.py`), and `scripts/`
  (`generate_pomdp` solves the stool POMDP, `icra_experiment` runs it on the robot).
- `Dockerfile` (upstream, on `scazlab/hrc-docker:baxter`), `dependencies.rosinstall`, `.travis.yml`.

## Build (native, as documented)

Ubuntu 14.04 + ROS Indigo + gcc-4.9 (C++14), `libnlopt-dev`, `catkin_tools`; source deps from
`dependencies.rosinstall` (baxter_common, scazlab/aruco_ros, trac_ik, svox_tts, ros_speech2text,
rosbridge). `catkin build human_robot_collaboration`; tests:
`catkin build human_robot_collaboration_lib --catkin-make-args run_tests && catkin_test_results build/human_robot_collaboration_lib`.

## Run

On the robot: `roslaunch human_robot_collaboration flatpack_furniture.launch`, then
`rosrun human_robot_collaboration icra_experiment <dir with pomdp.json/policy.json> <user>`.
Robot-less: `use_robot:=false` makes every action succeed after 2 s.

## Docker (replication)

The upstream `Dockerfile` no longer builds (bitbucket `alecive/trac_ik` deactivated; rosbridge
`indigo` branch gone; packages.ros.org dropped trusty). The replication image
`docker/Dockerfile.demo` layers on the same upstream base image:

```
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/scazlab__human_robot_collaboration:demo .
docker run --rm --cpus=3 -e ROS_DOMAIN_ID=432 osrr/scazlab__human_robot_collaboration:demo
```

`docker/run_demo.bash [all|tests|policy|experiment]` runs (1) the library's 31 gtests/rostests,
(2) the stool HTM -> POMDP -> pomdp-solve policy (`docker/generate_policy.py`; the shipped
`generate_pomdp` passes `no_answer=True`, which task-models never accepted), (3) the patched
`icra_experiment` (`docker/patches/icra_experiment_fixes.patch`: scalar object ids -> lists,
listen timeout) against the robot-less flatpack action provider (`docker/launch/flatpack_norobot.launch`),
the real svox_tts node and `docker/simulated_human.py` (answers 'yes' on the speech-to-text topic).
`docker/pystubs/` stubs the Google Cloud Speech imports of ros_speech2text. Ends with
`[demo] RESULT: PASS|FAIL`. ROS master port = 11300 + ROS_DOMAIN_ID.
