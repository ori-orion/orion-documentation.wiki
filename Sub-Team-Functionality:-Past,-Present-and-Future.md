This page contains a snapshot of existing functionality for each sub-team, as well as work that is currently under development and future development functionality/tasks.

For the most up-to-date operational status of each sub-team, please see the sub-team Kanban project boards [here](https://github.com/orgs/ori-orion/projects).

### Contents
1) [Manipulation](#manipulation-sub-team)
1) [Task Level Planning](#task-level-planning-sub-team)
1) [Semantic Mapping](#semantic-mapping-sub-team)
1) [Perception](#perception-sub-team)
1) [Human-Robot Interaction](#human-robot-interaction-sub-team)

### Manipulation Sub-Team
#### Existing Functionality
* Neural-network based grasp pose optimisation using GPD (https://github.com/atenpas/gpd).
* Manipulation (pick, place, orientation) of carryable objects with collision avoidance.
* Handle detection to enable the robot to open and close doors and drawers.

#### Under Development
* Surface detection and object size management to effectively place objects on surfaces.
* Testing of all actions on real robot with competition-like tasks, identifying which tasks fail with the current system and why.

#### Future Functionality/Tasks
* Current system:
  * Enabling the robot to pick items up and put items down on the floor rather than on higher surfaces.
  * Perception / manipulation of door and drawer type manipulable objects.
* Moving all movement / collision avoidance functionality from Toyota components to the MoveIt framework
  * [Better integration with GPD](https://ros-planning.github.io/moveit_tutorials/doc/moveit_deep_grasps/moveit_deep_grasps_tutorial.html), [other learning-based grasp pose generation](https://moveit.ros.org/deep%20learning/grasping/moveit/3d%20perception/2020/09/28/grasp-deep-learning.html#:~:text=GPD%20is%20capable%20of%20generating,novel%20objects%20from%20cluttered%20scenes.), [adding collision objects to GPD so it generates non-colliding grasps](https://bytemeta.vip/repo/atenpas/gpd/issues/126), etc.
  * 

* Review of current state-of-the-art methods and how we could make use of these.
  * E.g. starting from review papers such as https://arxiv.org/pdf/1905.06658.pdf.
  * Talking to ORI researchers with publications in this field and whether any of their work could be integrated.
  * This could enable e.g. dynamic/in-motion pick-and-place and other things the current system cannot do.
* Additional system design+integration with vision and semantic mapping components so that objects to be manipulated can be internally kept track of throughout the perception-planning-manipulation-perception pipeline.

### Task-Level Planning Sub-Team
#### Existing Functionality
* A definition of complex and robust task-level robot behaviours through the use of [SMACH state machines](http://wiki.ros.org/smach)
  * Hierarchical and re-usable action sequences to compose intelligent behaviours
  * Contingency behaviours to allow the robot to recover from action failures and unexpected outcomes
* A definition of the robot's action set, used to undertake its tasks
* Utilising capabilities provided by other sub-teams (e.g., human speech recognition, grasp actions, perception) via ROS action server interfaces

#### Under Development
* Improving documentation for ROS action server interfaces and state machine launch process

#### Future Functionality/Tasks
* Create sub-state machines for common tasks to reduce code duplication and permit re-use in state machines for different competitions and demonstrations
* Implement unit tests to validate state transitions and data-passing
* Increase interaction with other sub-system components to make state-machine behaviour more dynamic (e.g., compute the waypoint for a navigation task instead of using a hard-coded value)
* Develop the capability for online planning for particular tasks (e.g., search the house for a specific object and bring it back), to generate dynamic action sequences to complete a task given the current state/belief of the environment
* Tidy up existing state machine code and separate code into logical groupings (e.g., common functionality, speech, manipulation, perception)
* Develop functionality to convert parsed general purpose service robot (GPSR) operator commands (e.g., "bring me a drink from the shelf") into SMACH state machines to complete the GPSR competition task at the next RoboCup@Home event - GPSR commands are pseudo-randomly selected by the referees and issued directly to the HSR.

### Semantic Mapping Sub-Team
#### Existing Functionality
* Maintains a basic semantic map of the environment (e.g., entrance foyer, kitchen, living room)
  * Interfaces with an RVIZ plug-in to visualise the semantic map on top of the geometric map, and provide a GUI for creating and editing the semantic map regions
* Maintains a semantic object map (SOM) of observations of object classes (e.g., water bottle)
  * Defines a prior probability distribution of possible object class room locations
  * Not currently implemented but intended to be used by the robot before it first observes an instance of the object class
  * Defined in an external file (priors.csv) so it is relatively easy to edit
* Implements an interface to the MongoDB back-end database to store observation records and submit queries for records matching user-defined semantic and location-based constraints. (Note that this is mongodb_store)
* Evaluates relative position relationships between objects (e.g., is object A above object B?, are there any objects to the left of object C?, are there any objects in the living room?)
* Computes semantic object class similarity (e.g., how semantically similar is an apple to a banana?, how about to a book?) using the OWL ontology format.
  * Only basic functionality is implemented here, as well as only a basic similarity tree
* Implements an interface to other sub-systems via ROS services
* Unit tests to validate software

#### Under Development
* Integration with Ethical Black Box Human-Robot Dialogue project
* Port to Python 3 and verify in simulation

#### Future Functionality/Tasks
* Integrate the prior probability distribution of possible object class room locations with the location-based SOM DB query ROS service call
* Integrate the semantic object map and relative positioning relations with the speech sub-team to allow operators to ask the HSR what it knows about objects in the environment (e.g., where is the water bottle?, are there any books in the living room?) and the HSR to ask operators questions to clarify partially-defined or ambiguous commands (e.g., there are three books on the table - which one do you want me to pick up: left, middle, or right?)
* Integrate the probabilistic object class location functionality with task-level-planning, to permit the HSR to perform an automated search, to complete a "fetch-me" task for a previously unobserved object
* Tidy up the interface to the back-end MongoDB, make classes/data structures more concise and consistent, and review MongoDB-Python data-type conversions
* Currently the representations of observations and objects are one and the same in the database. Setting it up so that each observation is a separate entry in the database would allow for the computation of trajectories and the use of Bayesian probabilities to tell whether two observations are from the same object instance.
  * This is a major structural change and so probably a long-term one

### Perception Sub-Team

#### Existing functionality
* There is an object detection functionality, which uses a pytorch pre-trained model to detect objects from the cameras
* We then process the results from the model, so we don’t have overlapping bounding boxes for the same thing, and only objects with a degree of confidence get published
* There is a rudimentary depth perception function in it too

#### Under development
* Human recognition detection functionality, using a similar approach to the object detector
* A more evolved approach to the depth perception

#### Future Development
* We would like to be able to tune the object detector model, so we can give it photos of a specific object before a competition, and then be able to identify that object precisely
* Eventually, we can move onto tracking and history, so know where an object is over time

#### Skills Required
* Python
* Pytorch
* Github
* Work with sensors, so knowledge of how to get the data output from a sensor into a python environment and be able to play around with it

### Human-Robot Interaction Sub-Team 
(Formerly Speech)
#### Existing functionality
* Audio capture
  * The robot has a microphone and it has an incoming audio stream. When the speech server is called, we start listening to it. Because some speech to text APIs only work with audio files, we apply a heuristic to identify long sliences in the speech and save the audio as an audio file accordingly.  
* Speech to text
  * We use both a cloud API (Google Speech to Text) as well as some offline methods as backup when there isn’t a working WiFi. When we perform speech to text, the code first tries the Google Speech to Text, and if it doesn’t work, call either PocketSphinx or Wavenet, which are both backup methods. However these methods tend to work poorly compared to the cloud API, sometimes with nonsensical words. This is why we also use Levenstein distance with candidate texts to identify which option was closest. (So it becomes a classification problem)
  * There is also the method of using Julius (an in-built speech recogniser), which has been used in WRS 2018. This has to be configured manually with a phonetics dictionary.
  * We also added some semantic robustness to the speech classification by using WordNet (identifying synonymous words during the classification step) so that phrases with similar meanings can be picked up.
* Hotword detection
  * We used to have Snowboy as a hotword detector (When the robot’s name is called, or someone says “Ready”, the robot can react to it). This is more robust and quicker than speech to text. However, Snowboy was discontinued so we’ll have to look for something new.

#### Under development
* Nothing major on-going

#### Future Development
* Speech recognition
  * Need to find a substitute for Snowboy for hotword detection
  * Identifying multiple speakers (there are APIs that are available, as well as some off-line methods https://paperswithcode.com/task/speaker-recognition)
  * Identifying direction of audio signals (there are multiple microphones on the robot)
  * Noise reduction in loud venues
  * Natural sound recognition (e.g. door knocking)
  * Make speech classification more robust (both performance-wise and in terms of variation of word choices) and more user-friendly
* Human Robot Interaction
  * Add more functionality to have a human-friendly interaction / dialogue.
  * Allow empirical debugging of the robot (maybe by asking “what are you thinking now?”, “why did you do this?”)

#### Skills required:
* Python
* Github
* Google Cloud API / Microsoft Azure API
* PyTorch