# Installing and linking Junia
_**!!! As of now it is required to use the premade Testproject for development !!!**_<br/>
Once you execute the project generation file (generates vs2022 project) all required files will be created!

# Getting started
In order to initialize Junia you do not need a main function, but implement the `Junia::Application* CreateApplication()` function after including the `<Junia/Core/EntryPoint.hpp>` header. You can use the CreateApplication function or the constructor of your Application class as a main function in case you need to initialize something yourself. Your main file should look something like this:

```cpp
#include <Junia.hpp>
#include <Junia/Core/EntryPoint.hpp>

class Testapp : public Junia::Application
{
public:
    Testapp()
    {
        /* Initialization code */
    }

    ~Testapp() override = default;
}

Junia::Application* CreateApplication() { return new Testapp(); }
```
If you were to compile and execute the application now you would end up with an empty window.
<p>
In order to be able to hook into the game loop you have to create and attach a layer.

```cpp
class ExampleLayer : public Junia::Layer
{
public:
    ExampleLayer() : Junia::Layer("ExampleLayer") { }
}
```
Extend the constructor of your application class to call `PushLayerBack(new ExampleLayer());` in order to atach the layer.<br/>
The Layer class provides three methods you might want to override in order to take control of the scene. All your layer-specific initializeation code should be in the `void OnEnable()` method whereas cleanup code should be in the corresponding `void OnDisable()` method. It is not guaranteed that your layer will be maintained in memory after the `OnDisable()` function has been called but there is also no guarantee that it might be reenabled at some later point where it should be handled as a copletely new layer. The last and arguably most important method ist `void OnUpdate()` which is also provided as `void OnUpdate(Junia::Timestep deltaTime)`. These two methods are being called once every iteration of the gameloop and therefore should not contain any loading / blocking code if possible (it might be helpful to know that the method taking in a deltaTime is always being called _before_ the version without). In application these methods might look something like this:

```cpp
void OnEnable() override
{
    /* initialize member variables */
}

void OnDisable() override
{
    /* cleanup member variables (free heap allocations, etc.) */
}

void OnUpdate(Junia::Timestep deltaTime) override
{
    /* HandleInput for movement, etc. (everything time dependent) */
}

void OnUpdate() override
{
    /* Check for Inventory changes, etc. (can be moved to the OnUpdate(Junia::Timestep) method) */
}
```