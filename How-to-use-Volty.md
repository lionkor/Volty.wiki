There are examples in the `examples` folder of the repository.

# Basic Concepts

Volty consists of classes which each have their resposibilities. Here's a quick run-down of the important ones:

* **`Application`** is the main object the engine uses. Anything using Volty needs one of these. Creating an Application will initialize the Window, the World and the Resource Manager.
* **`Window`** handles the visual representation of anything going on in the engine. Anything displayed on the screen will pass through this at some point. It also handles input and owns Gui components.
* **`World`** handles the logical side of the engine. It runs the entity-component-system (ECS), owns the scene graph, and handles physics. It's also the one calling Entity-Lua scripts.
* **`ResourceManager`**, as the name suggests, handles sprites, sound files, fonts, scripts, and all other resources. It loads these on-demand.
* **`Entity`** is any object in the game. In other game engines this is often called an `Actor` or a `GameObject`. An Entity itself is not supposed to be inherited, instead *composition* is used to add functionality; an Entity has `Component`s which dictate what the Entity can do, what it looks like, etc. Further, an Entity can have children, which are also Entities. Children of an Entity treat their position as relative to the parent. This means that moving an Entity by 2 units to the right also moves its children by 2 units to the right. 
* **`Component`** is supposed to be inherited from. To add functionality to the game, you extend a Component class, and then add it to an Entity. Some components, such as a `TransformComponent` (position, rotation, etc.) are already present on all Entities. Volty comes with many components out-of-the-box, such as `ScriptableComponent` which lets the Entity be controlled through a runtime-loaded Lua script.
* **`Widget`** is the base-class for all Gui elements. This is explained further later, but a Widget usually has a foreground and background color, and some text. You can extend this however you like. Widgets live in a GuiLayer.
* **`Object`** is the base class of anything in the engine, and provides some basics like class-name getters, UUIDs, etc.
* **`Drawable`** is the base class of anything that can be rendering in the world. It's given to the Window's DrawSurface.

# Example Setup

To use Volty, it's recommended to add it as a git submodule and build it from source via CMake. In this guide we will assume you use CMake for your own project, too.

Example project structure: 
```cpp
ExampleProject
├── CMakeLists.txt       // your game's CMakeLists
├── src                  // your game's source directory
│   └── GameMain.cpp
├── Data                 // folder for resources later
│   └── res.list         // empty file
└── Volty                // git clone'd
    ├── CMakeLists.txt
    ├── ...
    ...
```

It's important to have a Data/res.list file. You should then run the executable in the folder in which the Data folder is.
With this project structure, your CMakeLists could look something like this:

```cmake
# example cmake version
cmake_minimum_required(VERSION 3.18)

project(ExampleProject)

# this tells cmake to process Volty's CMakeLists
add_subdirectory(Volty)

add_executable(Game src/GameMain.cpp)

# add include directories for Volty so you can use the headers
target_include_directories(Game PRIVATE Volty/include)
# link against Volty - CMake knows where to find this and that it should build this before your Game
# because we added it as a subdirectory above.
target_link_libraries(Game Volty)
```

And your GameMain.cpp could look something like this (to get a window up):

```cpp
#include <Volty.h>

int main() {
    // Create an application, window size 800x600
    Application app("Example Project", { 800, 600 });
    // should always be the last statement in main, will block until the game closes
    return app.run();
}
```

Now, in the ExampleProject directory, run (example commands for linux):

```sh
cmake .
make -j
```

Now you wait for it to finish building. Depending on your system's default C++ compiler, you might have to specify a newer one by adding `-DCMAKE_CXX_COMPILER=my_compiler` to the end of the first command. For example, on Ubuntu, g++-10 is usually needed to be able to compile C++20 code, so you'd add `-DCMAKE_CXX_COMPILER=g++-10` to the `cmake .` command.

Once it finished building, you will have a `Volty.dll` or `libVolty.so` and a `Game.exe` or `Game` executable. Run it by opening a terminal or cmd window and running it as `./Game` or `Game.exe` respectively. Make sure you're in the ExampleProject directory so that the game can find `Data/res.list`.