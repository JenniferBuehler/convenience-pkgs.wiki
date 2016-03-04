The class [ArmComponentsNameManager][ArmComponentsNameManager] 
manages information about the for a robotic "arm" as defined in the URDF file.
The "robotic arm" is the kinematic chain
which is used to reach to objects and grasp or manipulate them.
It usually includes a gripper or hand to grasp the objects along with an "arm"
which can be used to position the gripper.
The names manager can be used to help manage all sorts of properties which are specified
per-joint or per-link. It is therefore useful in a broad range of applications related
to the robotic arm. 

This "helper" class reads joint information of the robot from ROS parameters.
The ROS parameters can be loaded by a .yaml file with a format as documented in this template:

``rosed arm_components_name_manager JointsTemplate.yaml``

You may use a launch file like [arm_components_name_manager/launch/init_params.launch][init_params.launch] to load the parameters.

The top-level launch file for robots should include this launch file with an appropriate
.yaml file for the robot in order to allow several components to use this helper class.

[GraspControl.action]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_msgs/action/GraspControl.action
[grasp_execution]: https://github.com/JenniferBuehler/grasp-execution-pkgs/tree/master/grasp_execution
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[ArmComponentsNameManager]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/include/arm_components_name_manager/ArmComponentsNameManager.h
[arm_components_name_manager]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/arm_components_name_manager
[init_params.launch]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/launch/init_params.launch
[JointsTemplate.yaml]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/config/JointsTemplate.yaml
