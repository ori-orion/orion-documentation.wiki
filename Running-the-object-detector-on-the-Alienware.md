Requires:
- torch, torchvision, cv_bridge (sudo apt install ros-melodic-cv-bridge), cv2 (pip install opencv-python), (Tensorflow?)
- `conda install pytorch==1.2.0 torchvision==0.4.0 cudatoolkit=10.0 -c pytorch`
- `orion-recognition` to be on the `clarissa` branch (as of 07/06/21).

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