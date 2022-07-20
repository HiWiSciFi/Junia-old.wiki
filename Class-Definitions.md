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

# 1. Core
## 1.1. Application
### **Member Functions**
| Function | Description |
| --- | --- |
| `void Run()` | _For internal use only_ |
| `Layer* PushLayerFront(Layer* layer)` | See [LayerSystem](#member-functions-3) |
| `Layer* PushLayerBack(Layer* layer)` | See [LayerSystem](#member-functions-3) |
| `Layer* PopLayerFront()` | See [LayerSystem](#member-functions-3) |
| `Layer* PopLayerBack()` | See [LayerSystem](#member-functions-3) |
| `Window& GetWindow() const` | Get a reference to the application [window](#18-window) |
| `static Application& Get()` | Get the main [application](#11-application) |

### **Remarks**
- All layer related functions will be replaced in the future

## 1.2. Input
### **Member Functions**
| Function | Description |
| --- | --- |
| `static bool IsKeyDown(const int keycode)` | Get if a JE_KEY is currently being pressed |
| `static bool IsKeyUp(const int keycode)` | Inversion of `IsKeyDown` |
| `static bool IsMouseButtonDown(const int button)` | Get if a JE_MOUSEBUTTON is currently being pressed |
| `static bool IsMouseButtonUp(const int button)` | Inversion of `IsMouseButtonDown` |
| `static int GetMouseX()` | Gets the x position of the cursor in screen coordinates |
| `static int GetMouseY()` | Gets the y position of the cursor in screen coordinates |
| `static std::pair<int, int> GetMousePosition()` | Gets the x and y position of the cursor in screen coordinates |

### **Remarks**
- Some keys might not work correctly as of right now. If you find any please report as a bug in the Issues tab

## 1.3. Layer
### **Protected Members**
| Member | Description |
| --- | --- |
| `std::string name` | The layer name (defaults to "Layer" if the base class constructor is not explicitly called) |

### **Virtual Functions**
| Function | Description |
| --- | --- |
| `~Layer()` | destructor |
| `void OnEnable()` | Called when the layer is pushed into a [LayerSystem](#14-layersystem) |
| `void OnDisable()` | Called when the layer is popped from a [LayerSystem](#14-layersystem) |
| `void OnUpdate()` | Called once every gameloop iteration |
| `void OnUpdate(Timestep deltaTime)` | Called once every gameloop iteration right before `OnUpdate()` - takes in a [timestep](#16-timestep) containing the amount of time the last gameloop iteration took |

### **Member Functions**
| Function | Description |
| --- | --- |
| `const std::string& GetName() const` | Gets the layer name |

## 1.4. LayerSystem
### **Member Functions**
| Function | Description |
| --- | --- |
| `LayerSystem()` | constructor |
| `~LayerSystem()` | destructor |
| `Layer* PushLayerFront(Layer* layer)` | Pushes a layer to the front of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PushLayerBack(Layer* layer)` | Pushes a layer to the back of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerFront()` | Pops the front layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerBack()` |  Pops the back layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |

### **Remarks**
- The primary use for this class is to manage the internal LayerStack but you may choose to use it to organize any stack you want

## 1.5. Logger
## 1.6. Timestep
## 1.7. Version
## 1.8. Window

# 2. Events