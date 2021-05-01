# Basic Concepts

Volty consists of classes which each have their resposibilities. Here's a quick run-down of the important ones:

* **`Application`** is the main object the engine uses. Anything using Volty needs one of these. Creating an Application will initialize the Window, the World and the Resource Manager.
* **`Window`** handles the visual representation of anything going on in the engine. Anything displayed on the screen will pass through this at some point. It also handles input and owns Gui components.
* **`World`** handles the logical side of the engine. It runs the entity-component-system (ECS), owns the scene graph, and handles physics. It's also the one calling Entity-Lua scripts.
* **`ResourceManager`**, as the name suggests, handles sprites, sound files, fonts, scripts, and all other resources. It loads these on-demand.
* **`Entity`** is any object in the game. In other game engines this is often called an `Actor` or a `GameObject`. An Entity itself is not supposed to be inherited, instead *composition* is used to add functionality; an Entity has `Component`s which dictate what the Entity can do, what it looks like, etc. Further, an Entity can have children, which are also Entities. Children of an Entity treat their position as relative to the parent. This means that moving an Entity by 2 units to the right also moves its children by 2 units to the right. 
* **`Component`** is supposed to be inherited from. To add functionality to the game, you extend a Component class, and then add it to an Entity. Some components, such as a `TransformComponent` (position, rotation, etc.) are already present on all Entities. Volty comes with many components out-of-the-box, such as `ScriptableComponent` which lets the Entity be controlled through a runtime-loaded Lua script.
* **`Widget`** is the base-class for all Gui elements. This is explained further later, but a Widget usually has a foreground and background color, and some text. You can extend this however you like.
