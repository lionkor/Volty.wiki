There are examples in the `examples` folder of the repository.

# Basic Concepts

Volty consists of classes which each have their resposibilities. Here's a quick run-down of the important ones:

* **`Application`** is the main object the engine uses. Anything using Volty needs one of these. Creating an Application will initialize the Window, the World and the Resource Manager.
* **`GameWindow`** handles the visual representation of anything going on in the engine. Anything displayed on the screen will pass through this at some point. It also handles input and owns Gui components.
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

    // further code goes right here, between creating and running the Application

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

# Adding a "hello world" Text

What follows is a painfully detailed explanation. This makes sense as the process of adding text needs a lot of small steps that repeat for other things in the engine. We assume that your project works as described above. Adding text is not as simple as it is with a console project, but a lot of the steps repeat for adding different things like sprites to the game. Here are the steps for adding text onto the screen: 

1. Find/download a font and put it in the `Data` folder. An example `mono.ttf` can be found in the Volty/Data folder.
2. Add the name of the font's file to the `Data/res.list` file. Make sure to add an empty line at the end of the file.
3. Load the font:
```c#
auto font = app.resource_manager().load_font("mono.ttf");
if (!font) {
    return 1;
}
```
Here `auto` is an `OwnPtr` with the font - this means that you have to keep the `font` object around as long as you use the font, so usually until the Application closes. 

We access the Application's ResourceManager instance, and ask it to load the font for us. It has to be present in both `Data/` as a file, and in `Data/res.list` as a line that says `mono.ttf` (or whatever the filename is). Make sure `res.list` has an empty line at the end.
This may return an OwnPtr with `nullptr` inside, and for now we will just exit with status 1 if this happens. This usually means that the font could not be loaded, check the console output of the game for more information. 

4. Add a GuiLayer by adding this code between the Application's definition and the `app.run()`:

<!-- for some reason github doesnt do nice highlighting for c++ here if we use it, so we use C# -->
```c#
WeakPtr<GuiLayer> layer = app.window().add_gui_layer<GuiLayer>();
```
You can swap `WeakPtr<GuiLayer>` for `auto` if you feel like it's easier to read. 

`app.window()` gives you access to the `GameWindow&`. Since it manages the Gui, it makes sense that we ask it to make a new Gui Layer of type `GuiLayer`. You can subclass `GuiLayer` and use it here instead as well. The default `GuiLayer` constructor only takes a `GameWindow` as an argument, which is passed automagically (by `add_gui_layer`), so we don't add any parameters in `()`. 

A WeakPtr is a smart pointer that does not own the pointer. This means that it could be pointing to an expired object (one that does not exist anymore). You will see this all over the engine. It encourages that you don't hold on to objects yourself. Either way, you know it didn't expire since you just created it, so you can safely use it in the next piece of code. 

5. Add the text Widget:
```c#
auto hello_world = layer.lock()->add_widget<Widget>(vecd { 10.0, 10.0 }, vecd { 200.0, 100.0 }, "Hello, World!", *font);
hello_world.lock()->set_foreground_color(Color::Green());
hello_world.lock()->set_background_color(Color::Transparent());
```

Here we use the GuiLayer `layer` that we created before. We `.lock()` it, which creates a `RefPtr` from it. You should never hold on to this for long, so for now we will just call it every time. Usually you should create a scope for it and only call `.lock()` once. 
Now that we have a `RefPtr<GuiLayer>`, we can use it by adding a widget of type `Widget`. Again, you can subclass `Widget` and add that instead. The default `Widget` constructor takes a position, size, text and font, so we pass just that. Be aware that the position and size are in screen-space coordinates. The size does not have anything to do with the font-size, instead it's the size of the background rectangle. 

Subsequently, we set the text's color to green and make the background of the widget transparent.


Now, run the game.