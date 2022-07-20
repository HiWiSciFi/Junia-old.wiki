# Content
1. [Core](#1-core)
   - [Application](#11-application)
   - [Input](#12-input)
   - [Layer](#13-layer)
   - [LayerSystem](#14-layersystem)
   - [Logger](#15-logger)
   - [Timestep](#16-timestep)
   - [Version](#17-version)
   - [Window](#18-window)
2. [Events](#2-events)
   - [EventCategory](#21-eventcategory)
   - [EventType](#22-eventtype)
   - [Event](#23-event)
   - [EventSystem](#24-eventsystem)
   - [WindowEvents](#25-windowevents)
     - [WindowCloseEvent](#251-windowcloseevent)
     - [WindowMoveEvent](#252-windowmoveevent)
     - [WindowResizeEvent](#253-windowresizeevent)
     - [WindowMaximizeEvent](#254-windowmaximizeevent)
     - [WindowFocusEvent](#255-windowfocusevent)
   - [MouseEvents](#26-mouseevents)
     - [MouseMoveEvent](#261-mousemoveevent)
     - [MouseButtonDownEvent](#262-mousebuttondownevent)
     - [MouseButtonUpEvent](#263-mousebuttonupevent)
     - [MouseScrollEvent](#264-mousescrollevent)
   - [KeyboardEvents](#27-keyboardevents)
     - [KeyboardKeyDownEvent](#271-keyboardkeyDownevent)
     - [KeyboardKeyUpEvent](#272-keyboardkeyupevent)
     - [KeyboardKeyCharEvent](#273-keyboardkeycharevent)

# 1. Core
## 1.1. Application
### Member Functions
| Function | Description |
| --- | --- |
| `void Run()` | _For internal use only_ |
| `Layer* PushLayerFront(Layer* layer)` | See [LayerSystem](#member-functions-3) |
| `Layer* PushLayerBack(Layer* layer)` | See [LayerSystem](#member-functions-3) |
| `Layer* PopLayerFront()` | See [LayerSystem](#member-functions-3) |
| `Layer* PopLayerBack()` | See [LayerSystem](#member-functions-3) |
| `Window& GetWindow() const` | Get a reference to the application [window](#18-window) |
| `static Application& Get()` | Get the main [application](#11-application) |

### Remarks
- All layer related functions will be replaced in the future

## 1.2. Input
### Member Functions
| Function | Description |
| --- | --- |
| `static bool IsKeyDown(const int keycode)` | Get if a JE_KEY is currently being pressed |
| `static bool IsKeyUp(const int keycode)` | Inversion of `IsKeyDown` |
| `static bool IsMouseButtonDown(const int button)` | Get if a JE_MOUSEBUTTON is currently being pressed |
| `static bool IsMouseButtonUp(const int button)` | Inversion of `IsMouseButtonDown` |
| `static int GetMouseX()` | Gets the x position of the cursor in screen coordinates |
| `static int GetMouseY()` | Gets the y position of the cursor in screen coordinates |
| `static std::pair<int, int> GetMousePosition()` | Gets the x and y position of the cursor in screen coordinates |

### Remarks
- Some keys might not work correctly as of right now. If you find any please report as a bug in the Issues tab

## 1.3. Layer
### Protected Members
| Member | Description |
| --- | --- |
| `std::string name` | The layer name (defaults to "Layer" if the base class constructor is not explicitly called) |

### Virtual Functions
| Function | Description |
| --- | --- |
| `~Layer()` | destructor |
| `void OnEnable()` | Called when the layer is pushed into a [LayerSystem](#14-layersystem) |
| `void OnDisable()` | Called when the layer is popped from a [LayerSystem](#14-layersystem) |
| `void OnUpdate()` | Called once every gameloop iteration |
| `void OnUpdate(Timestep deltaTime)` | Called once every gameloop iteration right before `OnUpdate()` - takes in a [timestep](#16-timestep) containing the amount of time the last gameloop iteration took |

### Member Functions
| Function | Description |
| --- | --- |
| `const std::string& GetName() const` | Gets the layer name |

## 1.4. LayerSystem
### Member Functions
| Function | Description |
| --- | --- |
| `LayerSystem()` | constructor |
| `~LayerSystem()` | destructor |
| `Layer* PushLayerFront(Layer* layer)` | Pushes a layer to the front of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PushLayerBack(Layer* layer)` | Pushes a layer to the back of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerFront()` | Pops the front layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerBack()` |  Pops the back layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |
| `void IterateForward(const std::function<void(Layer* const layer)>& callback) const` | Iterates through the LayerStack and calls `callback` once for every [Layer](#13-layer). See [Examples](#examples) for more information on the callback |
| `void IterateBackward(const std::function<void(Layer* const layer)>&) const` | Same as `IterateForward` but traverses the stack in reverse order |

### Examples
Iterate forwards over a LayerSystem
```cpp
JELOG_INFO("LayerStack:");
layerSystem.IterateForward([](Layer* layer) {
    JELOG_INFO("  - " JELOG_CSTR, layer->GetName().c_str());
});
```

### Remarks
- The primary use for this class is to manage the internal LayerStack but you may choose to use it to organize any stack you want
- This class can be used without Junia being initialized

## 1.5. Logger
### Member Functions
| Function | Description |
| --- | --- |
| `Logger(const std::string& name)` | constructor (For internal use only: use `Create` instead) |
| `~Logger()` | destructor |
| `static Ref<Logger> Create([const std::string& name])` | Creates a logger with the specified name (defaults to "Logger") |
| `void Trace(const std::string fmt, ...) const` | logs a trace level message |
| `void Info(const std::string fmt, ...) const` | logs a info level message |
| `void Warn(const std::string fmt, ...) const` | logs a warning level message |
| `void Error(const std::string fmt, ...) const` | logs a error level message |
| `void Critical(const std::string fmt, ...) const` | logs a critical level message |

### Remarks
- Class will be extended for file logging in the future but currently existing funcions will not be removed

## 1.6. Timestep
### Member Functions
| Function | Description |
| --- | --- |
| `Timestep([float time])` | creates a timestep with `time` seconds (defaults to 0) |
| `float GetSeconds() const` | gets the value of the timestep in seconds |
| `float GetMilliseconds() const` | gets the value of the timestep in milliseconds |

### Operators
| Operator | Description |
| --- | --- |
| `float()` | equivalent to [`GetSeconds()`](#member-functions-5) |

### Remarks
- For readability it is recommended to use [`GetSeconds()`](#member-functions-5) instead of the [`float()`](#operators) operator
- This class can be used without Junia being initialized

## 1.7. Version
### Member Functions
| Function | Description |
| --- | --- |
| `static unsigned int GetMajor()` | Gets the major version number of the compiled library |
| `static unsigned int GetMinor()` | Gets the minor version number of the compiled library |
| `static unsigned int GetPatch()` | Gets the patch version number of the compiled library |
| `static const char* GetCompilationDate()` | Get the date of compilation of the compiled library |
| `static const char* GetCompilationTime();` | Get the timestamp of compilation of the compiled library |

### Functions
__These functions are not in the class definition__
| Function | Description |
| --- | --- |
| `std::string GetCompileVersion()` | Gets the Version of the compiled library as a string |
| `std::string GetHeaderVersion()` | Gets the Version of the header library as a string (For individual version numbers check `JE_VERSION_MAJOR`, `JE_VERSION_MINOR` and `JE_VERSION_PATCH`) |
| `bool HeaderCompileVersionMatch()` | Gets if the headers match the currently linked library |

### Remarks
- [`HeaderCompileVersionMatch()`](#functions) is being called during Junia initialization and in case of a version mismatch a warning will be logged. If your build does not print warnings (`JELOG_MAX_ERROR` or `JELOG_MAX_CRITICAL` defined) this message too will not be logged.
- This class and the additional functions can be used without Junia being initialized

## 1.8. Window
### Remarks
- Since as of now it is not intended for the library user to interfere with this class, member functions and similar are not listed for now. If you want to control the Window you can take a look at the `Window.hpp` file.

# 2. Events

## 2.1 EventCategory
### Enum Class Values
| Value | Description |
| --- | --- |
| `Input` | Events bound to user input (Keyboard, Mouse, etc.) |
| `Window` | Events bound to window interaction (Scaling, moving, focus, etc.) |

## 2.2 EventType
### Remarks
- There is one value for each Event class (See below) each named like the class without the `Event` at the end

## 2.3 Event
### Pure Virtual Member Functions
| Function | Description |
| --- | --- |
| `EventType GetType() const` | Gets the type of the event |
| `EventCategory GetCategory() const` | Gets the category the event belongs to |
| `std::string ToString() const` | Returns a string that can be logged which contains the EventType and parameters |

### Protected Member Functions
| Function | Description |
| --- | --- |
| `Event()` | default constructor |

## 2.4 EventSystem
### Member Functions
| Function | Description |
| --- | --- |
| `void Subscribe(const std::function<bool(const Event&)>& callback)` | Subscribe to all Events (for examples see page about EventHandling) |
| `void Trigger(Event* e)` | Triggers an event by queueing it in the event queue |
| `void TriggerImmediate(const Event* e, [bool deletePtr])` | Triggers an event immediately by bypassing the event queue. `deletePtr` can be set to true in order for the EventSystem to handle freeing the associated memory (defaults to false) |
| `void DispatchQueue()` | Dispatches the event queue and notifies all subscribers |

### Remarks
- Subscribers who have subscribed to the EventSystem instead of any particular event will always be notified __first__ when dispatching
- When triggering an event using the `Trigger` function, may invalidate the event pointer passed into it.
- When triggering an event using the `Trigger` function, Junia will take care of freeing event associated memory

## 2.5 WindowEvents

### 2.5.1 WindowCloseEvent

### 2.5.2 WindowMoveEvent

### 2.5.3 WindowResizeEvent

### 2.5.4 WindowMaximizeEvent

### 2.5.5 WindowFocusEvent

## 2.6 MouseEvents

### 2.6.1 MouseMoveEvent

### 2.6.2 MouseButtonDownEvent

### 2.6.3 MouseButtonUpEvent

### 2.6.4 MouseScrollEvent

## 2.7 KeyboardEvents

### 2.7.1 KeyboardKeyDownEvent

### 2.7.2 KeyboardKeyUpEvent

### 2.7.3 KeyboardKeyCharEvent
