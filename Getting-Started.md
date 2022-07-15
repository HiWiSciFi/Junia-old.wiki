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
