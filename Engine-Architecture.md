## Programming Language
Making decisions about the programming language turned out to be a very hard challenge. Below describes some requirements that the language should provide.
* The game and the engine itself should be fast. Since the engine's expected to simulate complex 3D graphics and physics, it is necessary to provide a stable frames-per-second count. 
* The language should provide some means to do the serialization and deserialization process. In order to create something similar to the editor inspector panel that allows us to edit some member values, it's required that such information should be read from, or written back to, files.
* Memory management, especially about handling garbages, is the issue. Especially in C++, dangling pointers are quite often accessed if they're not carefully nulled out. But since there's no standard way to explicitly null out all its references, a garbage collector, or something equivalent is required.  

Though there are many languages other than C++ or C# that are capable of making the requirements above, C++ and C# are generally considered as the best options. Below describes briefly about pros and cons of some approaches that can configure the entire engine by using such languages.
### C++ Only

### C++/C++CLI/C# Mix

### C# Only

## Assembly
### Separate User Assembly
