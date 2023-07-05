# This gives a high level description of all components within the system and the interfaces between them.

## Main list of packages for inputs and outputs:
 - `orion_recognition`
 - `orion_semantic_mapping`
 - `orion_speech_recognition`
 - `orion_task_level_planning`
 - `orion_manipulation`
 - `[orion_topological_navigation]`
 - `orion_apps`

Information thus flows as one might expect.
 - `orion_recognition` passes information to `orion_semantic_mapping` (essentially the memory system for the robot). 
 - `orion_task_level_planning` then uses the information from `orion_semantic_mapping` to make decisions, manipulate the world around it using `orion_manipulation` explore further using the functionality within `orion_apps`, speak and listen using `orion_speech_recognition` and navigate. This is given in greater detail in the flow diagram for the entire system. The real question is then as to the exact nature of the interfaces between each component. 

## Interface given by `orion_recognition`:

`orion_recognition` publishes a topic of type `orion_actions/DetectionArray.msg` to `/vision/bbox_detections`.
This fills in the fields as one would expect.

## Interface given by `orion_semantic_mapping`

`orion_semantic_mapping` acts as the memory system for the robot. It performs object tracking, publishes tfs at all the objects, and stores the objects for long term storage and querying. 

### Publishing tfs
Object tracking allows us to give a tf per object that then remains constant throughout a given run (bar object tracking issues). The tfs are then published in the global frame for all subsystems (such as manipulation) to read from.

### Querying entries in som.
som operates on a system of services. Overall, these services are in the format
```
som/<database collection name>/<action>
```
So for instance `som/objects/basic_query` performs the basic query functions into the objects collection on the robot. 

 - Queries are essentially of the type of the object stored within them. 
 - Any entries within this type that match their default values are then not matched against.
 - Entries that differ from their default values will be queried against (in order to match the value given).
 - Thus, taking the `som/objects/basic_query`, if `query.query.class_ == "bottle"` then we will get everything in the database where `class_ == "bottle"`.
 - Time fields and num_observation fields are not matched exactly, but instead return all entities that were observed after that time (or after that particular number of observations). 

The other query types of interest will be `region_query` and `relational_query`. 

The `region_query` relies on the setting up of regions which can both be useful and annoying. However, it will then (theoretically) return objects only from the region specified. These entries also last from run to run unless the `som/<>/delete_entries` service is used.

The relational query matches against relations. The query will look for combinations matching [obj1] is [relation] [obj2]. So if you let relation be above, then it will return every object pair such that obj1 is above obj2. `obj1.class_=="bottle"` and `relation.above==True` will return all pairs of bottles and entities that are below obj2. Useful, but not used in the code anywhere.

The final thing to note here is that the names of the tfs are stored within each entry, under the field `tf_name`. Again, this is useful, as this is the input that manipulation often uses.

## Interface provided by `orion_speech_recognition`
 
`orion_speech_recognition` offers two intefaces:
 - `speak_and_listen_action` an action for getting the robot to talk and then listening to the response.
 - `hotword`, a topic that returns if a hotword is said. Not sure of the interface here, but implemented as `WaitForHotwordState` within `orion_task_level_planning`.

## Interface provided by `orion_manipulation`

A lot of interfaces are given by this, and a lot of actions. 


