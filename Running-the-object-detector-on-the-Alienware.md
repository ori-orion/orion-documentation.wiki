Requires:
- torch, torchvision, cv_bridge (`sudo apt install ros-melodic-cv-bridge`), cv2 (`pip install opencv-python`), (Tensorflow?), [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)
- `orion-recognition` to be on the `clarissa` branch (as of 07/06/21).
  - NOTE 03/02/2022: `noetic` is the current stable branch. Soon all repos will be on stable branches with names that indicate their targeted release of ros, eg `noetic`

# Option 1: The quick way
Run `rosrun orion_recognition start_vision.tmux`. 

This starts the vision system running, but this may take a minute or two.

You may wish to set the `$ORION_WS` environment variable to something else if not running on the Alienware.

## (Optional) Visualise bounding boxes
* Attach to the tmux session: `tmux a`.
* Go to window `2`.
* Press `Enter` to run `rqt_image_view`.

## (Optional) Get GPU Stats
* Attach to the tmux session: `tmux a`
* Go to window `3`.
* Press `Enter` to run `nvidia-smi`.

## (Optional) Run human pose detector
* Attach to the tmux session: `tmux a`
* Go to window `4`.
* Press `Enter` to run `rosrun orion_recognition pose_tf_publisher_node.py`.

# Option 2: The manual way

## Window 1 (required to publish bounding boxes)
* `hsrb_mode`
* `source orion_ws/devel/setup.bash` 
* `source activate tf2`
* `rosrun orion_recognition bbox_publisher_node.py`


## Window 2 (required to publish detections)
* `hsrb_mode`
* `source orion_ws/devel/setup.bash`
* `source activate tf2`
* `rosrun orion_recognition detection_tf_publisher_node.py`

## Window 3 (view the objects detected, use for demos/debugging)
* `hsrb_mode`
* `rqt_image_view`

## Window 4 (just needed for GPU stats, not needed for demos)
* `nvidia-msi`

## Window 5 (Pose detection, not needed currently)
* `hsrb_mode`
* `source orion_ws/devel/setup.bash`
* `source activate tf2`
* `rosrun orion_recognition pose_tf_publisher_node.py`

# Troubleshooting
## pose_tf_publisher_node is not broadcasting tfs for detected objects
### Clocks are not synchronised between HSR and Wired computer
Because the pose_tf_publisher_node synchronises ROS messages originating from the HSR and the perception wired computer (from the rgbd sensor driver and the object detection node, respectively), the synchronisation will fail if both computers' clocks aren't synchronised. Synchronise both computers' clocks to an external NTP server to resolve this.

TODO - add commands to sync clocks to ntp server