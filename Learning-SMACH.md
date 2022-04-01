# SMACH
We use the [SMACH ROS Package](http://wiki.ros.org/smach/UseCase) to create state-machines to implement automated behaviours for the HSR. This functionality is implemented in the [orion_task_level_planning](https://github.com/ori-orion/orion_task_level_planning) repo.

> SMACH is a task-level architecture for rapidly creating complex robot behavior. At its core, SMACH is a ROS-independent Python library to build hierarchical state machines. SMACH is a new library that takes advantage of very old concepts in order to quickly create robust robot behavior with maintainable and modular code.

# SMACH Documentation
Located [here](http://wiki.ros.org/smach/Documentation).

## SMACH Viewer
SMACH offers a visualisation tool for you to visualise the current status of your entire state machine and the user data associated with individual states.

The official ROS Noetic release available via apt package does not work but you can clone directly from the upstream github repo, which does work, and build it in your workspace. See the `noetic-devel` branch of (https://github.com/InigoMoreno/executive_smach_visualization](https://github.com/InigoMoreno/executive_smach_visualization).

Launch it by running
```
rosrun smach_viewer smach_viewer.py 
```


# Tutorials
If you want to understand the different functionalities provided by SMACH and learn how to use them, there are a number of good explanations and code examples in the [tutorials](http://wiki.ros.org/smach/Tutorials)

# Exercise
A good practical test of your knowledge is described [here](http://wiki.ros.org/smach/UseCase). In the exercise you will create a state machine to implement behaviours for two turtlesims to draw some shapes while reacting to each other.

<img src="http://wiki.ros.org/smach/UseCase?action=AttachFile&do=get&target=uc05_ts.png" alt="" width="400"/>
<br>
<img src="http://wiki.ros.org/smach/UseCase?action=AttachFile&do=get&target=uc06.png" alt="" width="600"/>


### Solutions (Up to Step 8):
```
#!/usr/bin/env python3

# Ricardo's solutions

import roslib

import rospy
import smach
import smach_ros
from turtlesim.srv import Spawn, SpawnRequest, TeleportAbsolute, TeleportAbsoluteRequest
from turtle_actionlib.msg import ShapeAction, ShapeGoal
from turtlesim.msg import Pose
#import std_srvs
from std_srvs.srv import Empty, EmptyRequest
import math


# gets called when ANY child state terminates
def child_term_cb(outcome_map):
    # terminate all running states if SMALL and BIG finished with outcome 'succeeded'
    if outcome_map['SMALL'] == 'succeeded' and outcome_map['BIG'] == 'succeeded':
        return True
    else:
        # in all other cases, just keep running, don't terminate anything
        return False

child_termination_cb = lambda state_outcomes: True

# returns False to terminate turtle2 if turtle1 gets too close
def monitor_cb(ud, msg):
    distance = math.dist([msg.x, msg.y], [9.0, 5.0])
    if distance < 1:
        print("turtles are too close - distance: {}".format(distance))
        return False
    else:
        return True

# returns True while turtle2 and turtle1 are close
def monitor_wait_for_clear_cb(ud, msg):
    distance = math.dist([msg.x, msg.y], [9.0, 5.0])
    if distance < 2:
        return True
    else:
        print("turtles are clear - distance: {}".format(distance))
        return False

# gets called when ALL child states are terminated
def out_cb(outcome_map):
    return 'succeeded'

# gets called when ALL child states are terminated
def out_draw_with_monitor_cb(outcome_map):
    if outcome_map['DRAW'] == 'succeeded':
        return 'succeeded'
    elif outcome_map['MONITOR'] == 'invalid':
        return 'interrupted'
    else:
        return 'interrupted'



def main():
    rospy.init_node('smach_usecase_executive')

    sm_root = smach.StateMachine(outcomes=['preempted', 'aborted', 'succeeded'])

    with sm_root:
        smach.StateMachine.add('RESET',
                                smach_ros.ServiceState('/reset',
                                Empty,
                                request = EmptyRequest()),
                                transitions={'succeeded':'SPAWN'})

        req = SpawnRequest()
        req.x = 0
        req.y = 0
        req.theta = 0
        req.name = "turtle2"

        smach.StateMachine.add('SPAWN',
                                smach_ros.ServiceState('/spawn',
                                Spawn,
                                request = req),
                                transitions={'succeeded':'TELEPORT1'})

        # requests to teleport turtles
        tp_req_1 = TeleportAbsoluteRequest()
        tp_req_1.x = 5.0
        tp_req_1.y = 1.0
        tp_req_1.theta = 0.0

        tp_req_2 = TeleportAbsoluteRequest()
        tp_req_2.x = 9.0
        tp_req_2.y = 5.0
        tp_req_2.theta = 0.0

        smach.StateMachine.add('TELEPORT1',
                                smach_ros.ServiceState('/turtle1/teleport_absolute',
                                TeleportAbsolute,
                                request = tp_req_1),
                                transitions={'succeeded':'DRAW_SHAPES'})


        # creating the concurrence state machine
        sm_draw_shapes = smach.Concurrence(outcomes=['preempted', 'aborted', 'succeeded'],
                         default_outcome='succeeded',
                         # input_keys=['sm_input'],
                         # output_keys=['sm_output'],
                         child_termination_cb = child_term_cb,
                         outcome_cb = out_cb,
                         outcome_map={'succeeded':
                                        { 'SMALL':'succeeded', 'BIG':'succeeded'}})
        # action servers
        # smach.StateMachine.add('BIG',
        #                         smach_ros.SimpleActionState('/turtle_shape1', ShapeAction, goal = ShapeGoal(edges=11,radius=4.0)),
        #                         {'succeeded':'SMALL'})

        # smach.StateMachine.add('SMALL',
        #                         smach_ros.SimpleActionState('/turtle_shape2', ShapeAction, goal = ShapeGoal(edges=6,radius=0.5)),
        #                         {'succeeded':'succeeded', 'preempted':'preempted', 'aborted':'aborted'})

        # Turtle 2 concurrent state
        sm_small = smach.StateMachine(outcomes=['preempted', 'aborted', 'succeeded'])

        with sm_small:
            # teleport 2 state
            smach.StateMachine.add('TELEPORT2',
                                smach_ros.ServiceState('/turtle2/teleport_absolute',
                                TeleportAbsolute,
                                request = tp_req_2),
                                transitions={'succeeded':'DRAW_WITH_MONITOR'})

            # Turtle 2 concurrent state for monitor and draw
            sm_small_with_monitor = smach.Concurrence(outcomes=['preempted', 'aborted', 'succeeded', 'interrupted'],
                             default_outcome='succeeded',
                             # input_keys=['sm_input'],
                             # output_keys=['sm_output'],
                             child_termination_cb = child_termination_cb,
                             outcome_cb = out_draw_with_monitor_cb,
                             outcome_map={'succeeded':
                                            { 'DRAW':'succeeded'},
                                          'preempted':
                                            { 'MONITOR':'preempted', 'DRAW':'preempted'},
                                          'interrupted':
                                            { 'MONITOR':'invalid'}})

            with sm_small_with_monitor:
                # add monitor state
                smach.Concurrence.add('MONITOR', smach_ros.MonitorState("/turtle1/pose", Pose, monitor_cb), remapping={'invalid':'aborted', 'preempted':'preempted'})
                # add turtle2 draw state
                smach.Concurrence.add('DRAW', smach_ros.SimpleActionState('/turtle_shape2', ShapeAction, goal = ShapeGoal(edges=6,radius=0.5)),
                                    remapping={'succeeded':'succeeded'})

            # add sm_small_with_monitor
            smach.StateMachine.add('DRAW_WITH_MONITOR', sm_small_with_monitor, transitions={'interrupted':'WAIT_FOR_CLEAR'})
            smach.StateMachine.add('WAIT_FOR_CLEAR', smach_ros.MonitorState("/turtle1/pose", Pose, monitor_wait_for_clear_cb), 
                                    transitions={'valid':'WAIT_FOR_CLEAR', 
                                                 'invalid':'TELEPORT2'})

        # end sm_small

        with sm_draw_shapes:
            # add turtle 2 monitor and draw state
            smach.Concurrence.add('SMALL', sm_small, remapping={'succeeded':'succeeded'})
            # action servers in concurrency container
            smach.Concurrence.add('BIG', smach_ros.SimpleActionState('/turtle_shape1', ShapeAction, goal = ShapeGoal(edges=11,radius=4.0)),
                                remapping={'succeeded':'succeeded'})
            

        # finally, add the concurrent state machine to the top level state machine
        smach.StateMachine.add('DRAW_SHAPES', sm_draw_shapes, transitions={'succeeded':'succeeded', 'aborted':'aborted', 'preempted': 'preempted'})
        # smach.StateMachine.add('DRAW_SHAPES', sm_draw_shapes)


    # Create and start the introspection server
    sis = smach_ros.IntrospectionServer('server_name', sm_root, '/USE_CASE')
    sis.start()

    # Execute the state machine
    outcome = sm_root.execute()

    rospy.spin()
    sis.stop()

if __name__ == '__main__':
    main()
```