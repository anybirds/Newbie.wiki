## Programming Language
Making decisions about the programming language turned out to be a very hard challenge. Below describes some requirements that the language should provide.
* The game and the engine itself should be fast. Since the engine's expected to simulate complex 3D graphics and physics, it is necessary to provide a stable frames-per-second count. 
* The language should provide some means to do the serialization and deserialization process. In order to create something similar to the editor inspector panel that allows us to edit some member values, it's required that such information should be read from, or written back to, files.
* Memory management, especially about dangling pointers, is the issue. Especially in C++, dangling pointers are quite often accessed if they're not carefully nulled out. But since there's no standard way to explicitly null out all its references, a garbage collector, or something equivalent is required.

Though there are many languages other than C++ or C# that are capable of making the requirements above, C++ and C# are generally considered as the best options. Below describes briefly about pros and cons of some approaches that can configure the entire engine by using such languages.

### C++ Only
* The only reason why C++ is used is because of its astounding execution speed. C++ lacks almost everything compared to what other languages do with their VM. In order to use C++, enhancements should be provided for the requirements mentioned above.
* Currently, build systems and package managers for C++ are a total mess. CMake, which is considered the best option, doesn't even provide clean documentations to get the job done. Fortunately, there is a kindly-documented automation tool called SCons that allows users to write Python scripts instead of macro-like instructions to control the build for multiple platforms.
* There are some options for GUI editor implementations. In order to do this using IMGUI, DearIMGUI is considered the best option, though it would be better to create our own unique-style IMGUI library. On the other side, the Qt framework is widely used for cross-platform C++ GUI applications.

### C++/C# Mix
* C++CLI provides interoperability between C++ and C#. While it has the benefit of running both managed and unmanaged codes in the same process, it's really hard to actually write both sides and establish a clear line between them.  
* Trial of this approach is described in [Dump-Newbie](https://github.com/anybirds/Dump-1-Newbie/tree/CLI).

### C# Only

## Assembly
### Separate User Assembly
### Editor and Game Assembly

