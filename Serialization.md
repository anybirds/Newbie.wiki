## Problems
### Reflection
### Dangling pointer

## Approaches
There are many approaches that are worth mentioning. Some approaches require enhancing the language capability, which is far beyond the project's focus.
### Unity
### Unreal
### Dump-Newbie
### Newbie
In order to solve the problems mentioned above, the below restrictions are imposed for this approach.
* A Scene consists of multiple Groups. A Group consists of multiple Entities. 
* A Group is a unit of destruction. Users can't delete Entities directly. When users try to delete a Group, users should guarantee that for any two Entities in different Groups, there should be no references to each other. This completely solves the dangling pointer problem.
* An Entity is a unit of serialization. All members that are of integral type, STL container type, and a pointer to any Entity-derived type are being serialized. 

Also, the following setups are required.
* A currently open Scene should manage a list of Group pointers. Each Group should manage a list of Entity pointers.
* Auto-generated functions for instantiation, serialization, deserialization, and inspector panel are needed. This can be done by inserting the code generator into the CMake script. The C++ header parser library is needed to make use of all the Entity's members. This somehow mimics reflection.

Then, the serialization works as follows.
1. When the user presses the save button, the entire scene should be transferred to a JSON file.
1. For all entities, call the serialize function mentioned above. The serialize function should create a new JSON object that describes the Entity. The JSON object should be paired with the Entity's address and placed with other Entities within the same Group.
1. It's okay to store pointer-type members as is because the address is used as a key to finding the corresponding entity during the deserialization.   

Deserialization works accordingly.
1. Call the instantiate function mentioned above to merely create empty objects.
1. Fill in the values by copying them from the JSON file. For pointers, use the map to find its correspondence.
