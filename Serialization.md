## Approaches
There are many failed approaches that are worth mentioning. Some approaches require enhancing the language capability, which is far beyond the project's focus.
### Unity
### Unreal
### Dump-Newbie
### Newbie
In order to solve the dangling pointer problem and the need for reflection, the below restrictions are imposed for this approach.
* Simplify any C++ class into having only two of the following: data members, and methods. Place each to entity and component respectively. Users can define their own entities and components. Note that it has nothing to do with Unity ECS.
* Entities are structs that follow [the C++ standard layout](https://en.cppreference.com/w/cpp/named_req/StandardLayoutType). This enables layering out memory space properly without knowing the type, thereby eliminating the need for reflection. Entity type should only be used in the form of its pointer type as it's the unit of serialization. 
* Components are classes that has a pointer to a single entity. That single pointer replaces all the data members in order to make the serialization process easier.
* Delete operation is never used for entities and components until the next unload of the scene. It's recommended that users eliminate any dynamic memory allocations after the initialization step. This completely solves the dangling pointer problem.  

Following pre-processing is required.
* Manage a list containing pointers to all entities in the currently open scene. 
* Write a Python script that writes a CPP file that has a function instantiating all objects described in a scene JSON file. Create a map that maps the marked address to the newly created object. Set this Python script to run before compilation by modifying pre-compile settings. This is necessary because [the C++ static initialization order is not guaranteed](https://stackoverflow.com/questions/1005685/c-static-initialization-order).

Then, the serialization works as follows.
1. When the user presses the save button, the current state of the entire scene should be transferred to a JSON file.
1. For all entities, call the serialize function. The serialize function should create a new JSON object that describes the entity and place (offset, value) pair for each data member recursively. The JSON object should be marked with its address and placed with other JSON objects with the same entity type.
1. It's okay to store pointer-type members as is because the address is used as a key to finding the corresponding entity during the deserialization.   

Deserialization works accordingly.
1. Call the function defined at the above pre-processing step to merely instantiate empty objects.
1. Fill in the values by copying them from the JSON file. For pointers, use the map defined above to find its correspondence.
