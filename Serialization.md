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
* A Project consists of multiple Scenes and Assets. An Asset has a weak reference to its corresponding Resource. A Scene consists of multiple Groups. A Group consists of multiple GameObjects. A GameObject consists of multiple Components. A Component has strong references to Resources and references to other Entities that are in the same Group. All Group, GameObject, Component, and Asset are derived from Entity. Note that the Group manages Entities that are not Assets and Resources. 
* A Group is a unit of destruction. Users cannot delete Entities directly. Instead, the Group gives an illusion that the Entity has been removed by marking its boolean value. When users try to delete a Group, users should guarantee that for any two Entities in different Groups, there should be no references to each other. This completely solves the dangling pointer problem. 
* An Entity is a unit of serialization. All members that are of primitive type, STL container type, glm primitive type, and raw or shared pointer to any Entity-derived type are being serialized. 

Also, the following setups are required.
* Auto-generated functions for instantiation, serialization, deserialization, and inspector panel are needed. This can be done by inserting the code generator into the CMake script. The C++ header parser library is needed to make use of all the Entity's members. This somehow mimics reflection.
* Assets are described in the Project JSON file. The Project should parse and manage the file contents in the form of the Asset in order to create the Resource object whenever needed. Note that the Resource holds the real system resources. Additionally, Resources should be managed in the form of shared pointers. This is the design decision in order to make sure that the Resource object remains unique, and gets destroyed whenever it's not being referenced by any other objects.
* An Asset should have its own unique serial number which starts with 0 and only ever increases as Assets get added and removed. The serial number is used as an identifier to the Asset and Resource instead of the memory address, which is what other Entity-derived objects use. This is because the Resource belongs to the Project, not the Scene. 

Then, the serialization works as follows. 
1. When the user presses the save button, the currently open Project and Scene should be serialized.
1. Serialize all Scenes, Assets, and Project settings to the Project JSON file.
1. For all Scenes, serialize all Groups, GameObjects, and Components to the Scene JSON file.
1. While serializing the Asset and Resource, the JSON object should be paired with the serial number. While serializing other Entity-derived objects, the JSON object should be paired with the memory address.
1. While serializing the pointer to the Asset and Resource, store its serial number. While serializing the pointer to other Entity-derived objects, store its memory address. 
1. Serializing primitives, STL containers, and glm primitives should work as expected.

Deserialization works accordingly.
1. When the user opens up the Project, the Project JSON file should be deserialized.
1. Instantiate and deserialize all Scenes, Assets, and Project settings.
1. While deserializing the Asset, the mapping from its serial number to the JSON object should be stored.
1. When the user opens up the Scene, the Scene JSON file should be deserialized.
1. Instantiate and deserialize all Groups, GameObjects, and Components.
1. While deserializing the pointer, find its corresponding object by using the appropriate map.
1. Deserializing primitives, STL containers, and glm primitives should work as expected.
