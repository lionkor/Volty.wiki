Components are the most important functional block in Volty. They give Entities abilities, visuals, and so on.

## Basic Layout

A Component-derived class should look something like this:

```cpp
class MyComponent : public V::Component {
    // this is a macro which implements the class_name and class_name_static methods.
    // you need to have this.
    OBJNAME(MyComponent);

public:
    // All components need V::Entity& as their first parameter. You may add more, depending on
    // what your component will do.
    // When adding components to an entity via V::Entity::add_component<>(), the V::Entity& is passed
    // automatically, and any further constructor-arguments are passed in the () parentheses.
    explicit MyComponent(V::Entity& e)
        : V::Component(e) { }

    // Called every frame before on_draw. delta_time is the time it took for the last frame to
    // complete processing + rendering. You can use this to handle framerate-independent physics.
    void on_update(float delta_time) override { }

    // Called every frame after on_update. You can use the surface to render things on the screen.
    // This DrawSurface is the surface of the current GameWindow.
    void on_draw(V::DrawSurface& surface) override { }
};
```