## Problems
Implementing the inspector panel using serialization and deserialization is a challenging thing to do with C++. Below describes the very difficulty of it.
### Reflection
The term [Reflection](https://en.wikipedia.org/wiki/Reflective_programming) in programming camps, refers to the capability of inspecting and modifying its own behavior. This becomes really handy when reading and writing objects. The problem is that there's no ordinary way to do this in C++. While it's possible to let users write serialize and deserialize functions on their own, it would be better to automate the process and the only solution for that is reflection. As described below, the Unreal header tool or equivalent is necessary to do this.
### Dangling pointer
Dangling pointers become really dangerous when it has to be dereferenced. This happens when the user deletes a game object in the scene and tries to turn on the inspector panel of the object that has a pointer to it. The editor should know that this is a dangling pointer in order to avoid the runtime error. But this is not possible unless all the objects track their own use, which is similar to how the garbage collector works. Since C++ doesn't have a garbage collector and it's just too heavy to implement, some clever tricks can be used to avoid this as described below.

## Approaches
There are many approaches that are worth mentioning. Some approaches even require enhancing the language capability.
### Unity
* [Unity's solution to the dangling pointer problem](https://jacx.net/2015/11/20/dont-use-equals-null-on-unity-objects.html) is awesome. But it's C#.
### Unreal
* In my opinion, [Unreal header tool](https://www.unrealengine.com/en-US/blog/unreal-property-system-reflection) is the best solution. I know it's ugly because it's C++. 
### Dump-Newbie
* [These blog posts](https://blog.naver.com/river0105/221781969892) tell you a very long story of how to get the ugliest solution.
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
