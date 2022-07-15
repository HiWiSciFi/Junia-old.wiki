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
| `Layer* PushLayerFront(Layer* layer)` | Pushes a layer to the front of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PushLayerBack(Layer* layer)` | Pushes a layer to the back of the layer stack (calls [`OnEnable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerFront()` | Pops the front layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |
| `Layer* PopLayerBack()` | Pops the back layer from the layer stack (calls [`OnDisable()`](#13-layer) on the pushed layer) |
| `Window& GetWindow() const` | Get a reference to the application [window](#18-window) |
| `static Application& Get()` | Get the main [application](#11-application) |

### **Remarks**
- All layer related functions will be replaced in the future

## 1.2. Input
### **Member Functions**
| Function | Description |
| `static bool IsKeyDown(const int keycode)` |  |
| `static bool IsKeyUp(const int keycode)` |  |
| `static bool IsMouseButtonDown(const int button)` |  |
| `static bool IsMouseButtonUp(const int button)` |  |
| `static int GetMouseX()` |  |

### **Remarks**

## 1.3. Layer
## 1.4. LayerSystem
## 1.5. Logger
## 1.6. Timestep
## 1.7. Version
## 1.8. Window

# 2. Events