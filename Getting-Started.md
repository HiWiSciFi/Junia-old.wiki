# WARNING -- THIS WIKI IS OUTDATED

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
Extend the constructor of your application class to call `PushLayerBack(new ExampleLayer());` in order to attach the layer.<br/>
The Layer class provides four member functions you might want to override in order to take control of the scene.<br/>
| Function | Description |
| --- | --- |
| [`void OnEnable()`](./Class-Definitions#virtual-functions) | This function should include all your layer-specific initialization code. |
| [`void OnDisable()`](./Class-Definitions#virtual-functions) | This function should include all your layer-specific deinitialization code. |
| [`void OnUpdate()`](./Class-Definitions#virtual-functions) | This function is called once every gameloop iteration. |
| [`void OnUpdate(Junia::Timestep deltaTime)`](./Class-Definitions#virtual-functions) | Same as `OnUpdate()` but also takes in the deltaTime for time-dependent calculations. |

In application these member functions might look something like this:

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
