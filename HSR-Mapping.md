# Occupancy map

This is the "bitmap" occupancy map that the robot uses to localise.

## Creating a new occupancy map

SSH into the HSR and run the following commands (tmux recommended):
1. `source /opt/ros/noetic/setup.bash`
2. `rosnode kill /pose_integrator`
3. Run one of the following (gmapping is recommended over hector_mapping):
    * `rosrun hector_mapping hector_mapping _map_size:=2048 _map_resolution:=0.05 _pub_map_odom_transform:=true _scan_topic:=/hsrb/base_scan _use_tf_scan_transformation:=false _map_update_angle_thresh:=2.0 _map_update_distance_thresh:=0.10 _scan_subscriber_queue_size:=1 _update_factor_free:=0.39 _update_factor_occupied:=0.85 _base_frame:=base_range_sensor_link`
    * Alternatively (and recommended): `rosrun  gmapping slam_gmapping scan:=/hsrb/base_scan`
4. `On your laptop, do the following:
	* `hsrb_mode`
	* `rviz -d <config_file>`
5. Start moving the robot around, either using the joystick as described in the previous document or by running the following commands in another sshed terminal:
	* `hsrb_mode`, then `rqt`.
	* When rqt starts running, go to plugin > robot tools > robot steering. Make sure the topic at the top of the window is /hsrb/command_velocity instead of /cmd_vel
6. When moving the robot around you can now see the map being built up in Rviz.
7. When done, run `rosrun map_server map_saver`. DO NOT terminate `hector_mapping`/`gmapping` until after this is done! Afterwards you can terminate.
8. Create a directory in `/etc/opt/tmc/robot/conf.d` to store your two map files. You will likely need sudo for operations in `/etc`.
9. Crop the map using either `rosrun topological_utils crop_map.py map.yaml` or `rosrun map_server crop_map map.yaml`. This creates `cropped.yaml` and `cropped.pgm`.
10. In `cropped.yaml`, change the reference to `cropped.pgm` to `map.pgm`.
11. Move `cropped.pgm` and `cropped.yaml` to the directory we created in `/etc`, renaming them `map.pgm` and `map.yaml` in the process. Important: They MUST be called `map.pgm` and `map.yaml`.

## Switching map

1. Go to `/etc/opt/tmc/robot/docker.hsrb.user` and set `MAP_PATH` to: `MAP_PATH=/etc/opt/tmc/robot/conf.d/<directory_of_map>`.
2. Run `sudo systemctl restart docker.hsrb.robot.service`
3. Restart the robot's computer and the map should appear when you run rviz.



# Topological Mapping

For our use case, a 2D topological map is composed of _nodes_ (2D locations with an _influence zone_ around them) and bidirectional _edges_ connecting the nodes.
By default, the HSR uses the default movebase action to traverse edges. It is possible to override this for specific edges - for example, telling it to use a specific traversal mode that opens a door in the way of the edge.

* If you previously updated the occupancy map, ensure the correct occupancy map is appearing in RViz (see previous section).
* In-depth instructions are given at:
    * https://github.com/ori-orion/orion_global_2d_topological_navigation
    * https://github.com/ori-orion/orion_ori_topological_navigation


## Creating/editing a topological map (quick-start)

* [In-depth map creation instructions](https://github.com/ori-orion/orion_global_2d_topological_navigation)
* Other than saving the map, run these nodes on your machine not the robot.

### 1. Create or open an existing topological map:

  * Option a) Create new map with name `<name_of_map>`: `roslaunch global_2d_topological_navigation create_map.launch map_name:=<name_of_map>`

  * Option b) Open existing map at path `/path/to/topo_map.yaml`: `roslaunch global_2d_topological_navigation create_map_3d.launch map:=/path/to/topo_map.yaml`

### 2. Adding nodes/edges to map:

  * To **add a node with RViz**, use the "Topmap Node" tool button at the top.
    * Nodes can be rotated by clicking and moving on the blue circle around the node.
    * Nodes can be moved by clicking and dragging the centre

  * To **add a node at the robot's current pose**:
    * Note that if you hit tab after the service path, it will autocomplete the empty argument string.

```
rosservice call /global_2d_overlay_node/add_node_at_robot_position "node:
  node_id: ''
  edge_ids:
  - ''
  tags:
  - ''"
```  

  * To **add an edge with RViz**, use the "Topmap Edge" tool button at the top.
    * Click on one node, then another node to connect them with an edge.

### 3. Save map to disk:
* Carry this out on a terminal on the robot, or manually copy over the .yaml map file after saving it locally.
* Save map to path </path/to/topo_map.yaml>: `rosservice call /topological_map/save_map_and_overlays /path/to/topo_map.yaml`
* Once finished creating/editing map, stop the topological map nodes started by the launchfile.


## Running topological navigation on the robot

* Run these nodes on the robot, tmux recommended.
  * Topological map nodes: `roslaunch global_2d_topological_navigation map.launch map:=/path/to/topo_map.yaml`
  * Topological navigation: `roslaunch global_2d_topological_navigation navigation.launch`
  * Default edge traversal: `rosrun global_2d_topological_navigation move_base_topological_edge_traversal_node.py`

* To view topological nodes in RViz, add the topological interactive markers visualisation by topic.

* Verify that the robot is localised to a topological node:
  * `rostopic echo -n 1  /topological_location`
  * If the HSR is in the influence zone of a topological node, the node should change colour in RViz.

* Command the robot to go to a node, e.g. Node5:
  * Command line: `rosrun ori_topological_navigation traverse_to_node_client.py Node5`
  * RViz: click on the node's interactive marker and select "go to node".


## Integrating topological navigation:

The interfaces to topological navigation are detailed in the READMEs linked above.

### Labels for topological nodes:

This would be necessary if you wanted to label nodes with rooms for example (e.g. kitchen).
Note that currently these are merely printed in the standard output of the 2D overlay node, not returned as the service response.

#### To add tag Kitchen to Node2:

```
rosservice call /topological_map/add_tag "graph_ids:
- Node2
tags:
- Kitchen"
```

#### List all tags:
```
rosservice call /topological_map/list_tag "graph_ids:
- ''
tags:
- ''"
```

#### Only list nodes with the tag "Kitchen":
```
rosservice call /topological_map/[add,list,delete]_tag "graph_ids:
- ''
tags:
- Kitchen"
```
