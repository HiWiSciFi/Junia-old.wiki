# Naming
## General
Names are to be self-explanitory as much as possible. Names have to be at least 3 characters in length, where `x`, `y`, `z`, and `w` (`w` being used as the fourth component for 4-Dimensional structures) are exceptions if they are used as elements in mathematical structures where it is obvious what they each refer to (Vectors or Quaternions). The same goes for `r`, `g`, `b` and `a` when used in context of colors referring to the `red`, `green`, `blue` and `alpha` color channels. When using other color formats like `hsv` please use full value names (here: `hue`, `saturation` / `sat` and `value`) to avoid confusion.

## Case Sensitivity
Function and Class names are named according to PascalCase, therefore they start with an uppercase letter and every distinct word starts with an uppercase letter too. Variables and parameters are named in camelCase, therefore they start with a lowercase letter and every distinct word starts with an uppercase letter.<br>
Example:
```cpp
int id;
std::string windowTitle;
void CreateEntity(const EntityTraits& traits);
```

# Magic Numbers
Try not to use "Magic numbers" e.g. numbers without context that are not `0` or `1`. If you need to have a value like that, try declaring a `constexpr` at the start of your file, class or namespace within that file using a descriptive name and adding a comment or in-line documentation so that it can be easily found.

# `Using` Directives
Only use `using` the way you would use `typedef` in C e.g. to declare types. <b>*DO NOT*</b> use `using` directives for omitting namespaces.<br>
Example:
```cpp
// bad
using namespace std;
using Junia::Renderer::RenderDevice;
vector<RenderDevice> renderDevices{ };

// good
std::vector<Junia::Renderer::RenderDevice> renderDevices{ };
```

# Raw Pointers
Do not use raw pointers, use the C++ "smart-pointers" instead. Take a look at how your pointer is used and try to select the most fitting out of `shared_ptr`, `unique_ptr` and `weak_ptr`. If you need to take a raw pointer (for example because another API gives you one via a callback) use `gsl::owner<Type*>` from the `Util/gsl.hpp` header instead.

<!-- Includes (Order, etc.) -->
