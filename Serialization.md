## Approaches
There are many failed approaches that are worth mentioning. Some approaches require enhancing the language capability, which is far beyond the project's focus.
### Unity
### Unreal
### Dump-Newbie
### Newbie
In order to solve the dangling pointer problem and the static instantiation order problem, the below restrictions are imposed for this approach.
* Simplify any C++ class into having only three of the following: pure data members, pointer members, and methods. Divide each three and place each to entity, component, and system respectively. Note that it has nothing to do with Unity ECS.
* Entities and components are simple structs that follow [the C standard layout](https://en.cppreference.com/w/cpp/named_req/StandardLayoutType). This enables allocating memory space properly without knowing the type, thereby solving the static instantiation order problem. 
* Entities should not contain pointer types. Entities have members of types such as integral types or STL container types of the integral types. This restriction should be made strictly by users because pointer types would not be serialized and deserialized properly for entities.
* Components  
* Delete operation is never used for entities, components, and systems until the next unload of the scene. It's recommended that users eliminate any dynamic memory allocations after the initialization step. This completely solves the dangling pointer problem. 