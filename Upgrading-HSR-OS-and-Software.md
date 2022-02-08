# Purpose
The purpose of this page is to explain the steps needed to upgrade the HSR's operating system and Toyota-supplied software. 

> :warning: This is different to updating between Toyota's HSR software releases -- this process will completely wipe the HSR's harddrive, and if not done correctly has the potential to corrupt the harddrive.
> 
> **Please read the instructions and tread carefully.**

Note that the ORI engineering team and Tom Dobra may be of assistance during this process.

# Back Up The Current Image :floppy_disk: 
It's best practice to back up the current state of the HSR's HDD to an image, before attempting the upgrade. This way, you have something to roll back to if the upgrade goes awry. 

Simply follow the instructions on the ORI Wiki for using Clonezilla to back up platform harddrives, located [here](https://wiki.oxfordrobots.com/display/howto/How+To+Backup+a+Platform). Clonezilla allows you to upload the image directly to the ORI (computer) Image Network share drive (required network connection from HSR to ORI network), or you can save the image to an external hard drive and then manually upload it to the image share drive. Either way, you should upload the image to the ORI image share drive. See the [ORI Wiki page on the ORI Image Repo](https://wiki.oxfordrobots.com/pages/viewpage.action?spaceKey=howto&title=Image+Repo).

# Write the new Image :pencil2:
After you have backed up the HSR CPU image, you can now write the new HSR image. To do this, simply follow the [Toyota Clean Install Guide](https://docs.hsr.io/hsrb_user_manual_en/howto/clean_install.html). There are a few preparation steps, including creating an install media USB disk. **It's highly recommended that you familiarise yourself with the entire process before starting.**

Also, you need to know the HSR's model specs in order to download the correct HSR image. There are general instructions for how to do this in the guide linked above. For our HSR (unit #72), the specs have been recorded and can be found [here](https://github.com/ori-orion/orion-documentation/wiki/HSRB-%2372-Hardware-and-Software-Version-History).

Be sure to run the HSR diagnostics via the web-based diagnostics tool (this is explained in the Toyota install guide)

After completing this step, the HSR will now have a completely fresh install of the OS (eg Ubuntu 20.04) along with the base HSR software (including ROS), and thus the HSR is now able to complete its start-up procedure.

From a systems integration perspective, it is important to note that the base HSR ROS functionality (incl. run-time components such as roscore) is contained and executed within a Docker container (which was included in the HSR image). This means that, immediately after installing the HSR image, there is no ROS installation accessible from any of the HSR users (i.e., the HSR user profile environments are different to the Docker container environment). To allow us to install ORIon packages, and other helpful ROS tools (e.g., command-line tools such as `rostopic`), we now need to set up the HSR's development environment as described in the next section.

# Set Up Development Environment on HSR (Install ROS Noetic, Toyota Packages, ORIon Packages) :wrench:
In this step, we will set up the HSR's development environment so that we can install/build and use ROS Noetic, the Toyota packages, and the ORIon packages in the environment of the HSR's `administrator` user.

Sub-steps:
* [Installing HSR Packages and Simulator Locally](https://github.com/ori-orion/orion-documentation/wiki/Installing-HSR-Packages-and-Simulator-Locally) (includes ROS installation)
* [Installing ORIon Packages Locally](https://github.com/ori-orion/orion-documentation/wiki/Installing-ORIon-Packages-Locally)
* Configure PS3 DualShock3 Controller button mappings (see below)

## Configure PS3 DualShock3 Controller button mappings

Between Ubuntu versions, the default button mappings on the PS3 DualShock3 controller may change. If the controller doesn't control the HSR in the expected manner, copy the following YAML entries to `params.yaml`.
This is located at `/etc/opt/tmc/robot/params.yaml` on the HSR, or at `${HOME}/.ros/params.yaml` on other PCs. If `params.yaml` does not exist, create it.

```
# Dualshock3 button map
# for pattern1
/hsrb/interactive_teleop_joy:
  hsrb_base_fast_enable_joystick_control/button_index: 6
  hsrb_base_joystick_control/axis/yaw: 3
  hsrb_base_fast_joystick_control/axis/yaw: 3
  hsrb_endeffector_joystick_control/axis/z: 4
  hsrb_endeffector_with_base_enable_joystick_control/button_index: 7
  hsrb_endeffector_with_base_joystick_control/axis/z: 4
  hsrb_hand_select_joystick_control/button_index: 12
  hsrb_init_pose_select_joystick_control/button_index: 9
  hsrb_poses_enable_joystick_control/button_index: 8
  hsrb_pickup1_pose_select_joystick_control/button_index: 2
  hsrb_pickup2_pose_select_joystick_control/button_index: 0
  hsrb_suction_pose_select_joystick_control/button_index: 1
  hsrb_suction_select_joystick_control/button_index: 11
  hsrb_L1_enable_joystick_control/button_index: 4
  hsrb_R1_enable_joystick_control/button_index: 5
  hsrb_L1_button_joint_joystick_control:
    - {button: 1, joint: head_pan_joint, ratio: -0.5}
    - {button: 3, joint: head_pan_joint, ratio: 0.5}
    - {button: 2, joint: head_tilt_joint, ratio: 0.5}
    - {button: 0, joint: head_tilt_joint, ratio: -0.5}
    - {button: 13, joint: arm_lift_joint, ratio: 0.5}
    - {button: 14, joint: arm_lift_joint, ratio: -0.5}
    - {button: 16, joint: wrist_roll_joint, ratio: 0.8}
    - {button: 15, joint: wrist_roll_joint, ratio: -0.8}
  hsrb_R1_button_joint_joystick_control:
    - {button: 1, joint: arm_roll_joint, ratio: -0.5}
    - {button: 3, joint: arm_roll_joint, ratio: 0.5}
    - {button: 2, joint: arm_flex_joint, ratio: 0.5}
    - {button: 0, joint: arm_flex_joint, ratio: -0.5}
    - {button: 13, joint: wrist_flex_joint, ratio: 0.5}
    - {button: 14, joint: wrist_flex_joint, ratio: -0.5}
    - {button: 16, joint: hand_motor_joint, ratio: 0.8}
    - {button: 15, joint: hand_motor_joint, ratio: -0.8}

# for pattern2
/hsrb/joystick_control/controls/:
  arm_control:
    button: 0
  arm_control_fast:
    button: [0, 6]
  autocharge_control:
    button: 7
    enable_button: 8
  base_control:
    axis/yaw: 3
    button: 4
  base_control_fast:
    axis/yaw: 3
    button: [4, 6]
  dynamic_storage_pose:
    button: 5
    enable_button: 8
    pose_save_button: 9
  endeffector_control:
    axis/z: 4
    button: 5
    hand_with_base_button: 7TOD
  endeffector_control_fast:
    axis/z: 4
    button: [5, 6]
    hand_with_base_button: 7
  grasp_pose:
    button: 3
    enable_button: 8
  gripper_control:
    button: 7
    hand_motor_joint/axis: 3
  gripper_control_fast:
    button: [7, 6]
    hand_motor_joint/axis: 3
  hand_control:
    button: 12
    force_enable_button: 7
  head_control:
    button: 2
  head_control_fast:
    button: [2, 6]
  init_pose:
    button: 9
  lift_control:
    button: 3
  lift_control_fast:
    button: [3, 6]
  pickup1_pose:
    button: 2
    enable_button: 8
  pickup2_pose:
    button: 0
    enable_button: 8
  suction_control:
    button: 11
  suction_pose:
    button: 1
    enable_button: 8
  wrist_control:
    button: 1
  wrist_control_fast:
    button: [1, 6]
```

See https://qa.hsr.io/en/question/2156/the-dualshock3-button-layout-on-the-development-pc-ubuntu-1804-differs-from-ubuntu-1604/.

## Set/Update the time on the HSR
Because ROS messages and TFs are time-sensitive, the times on all connected computers need to agree. Thus, we need to set the time on the HSR after installing the new OS - it will likely have defaulted to the wrong time.

`$ sudo ntpdate uk.pool.ntp.org`

## Conclusion
After completing these steps, the environment should be installed and configured and ready to use.

# Test, Test, Test :hammer:
Again, it is highly recommended that you verify correct functionality of all system components and robot behaviours after completing the install.

List of components to test:
- [Perception] - TODO - start_vision.tmux
- [Manipulation](https://github.com/ori-orion/orion_manipulation/)
  - pick_up_object Action Server (requires Perception running, or TMC AR marker recogniser).
  - give_object_to_operator Action Server (requires Speech WaitForConfirmation action server running).
  - [Instructions for both](https://github.com/ori-orion/orion_manipulation/blob/noetic/README.md).
- [Speech](https://github.com/ori-orion/orion_speech_recognition/tree/master/orion_asr)
  - talk_request_action Action Server
  - speak_and_listen Action Server
- [Open Day Demo] - TODO