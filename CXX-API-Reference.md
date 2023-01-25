# C++ API
## General

### Predefined Macros
Bismuth Build Tools defined PLATFORM_{plarform_name} for each compiled platform
```js
AnyPC -> PLATFORM_PC

OS: WINDOWS -> PLATFORM_WINDOWS
    UNIX/LINUX -> PLATFORM_LINUX
    MACOS -> PLATFORM_MAC
```

### Class Declaration
Class creation doesn't have any strict guidelines. 
You can make class accessible in editor, or C++-Only.

#### Concepts
Bismuth Objects present some constrants for templates.
```js
// This object type must have static variables(className, prototype) & be derived from NObject
template <BismuthObject ObjectType>
// This object type must be Bismuth Object and derived from other NObject-derived class
template <BismuthObjectDerived<NOtherObject> ObjectType>
```

#### Registration
Bismuth engine includes mechanism, called Static Object Prototype, which allows engine & editor always have access to class, it's metadata and fields/methods.
You can create Static Object Prototype manually or let Build Tools to create them for you(Automatic registration is always recommended)
##### Manual
```js
export module MyGame:MyObject;

import Object;

export
class NMyObject : public NObject 
{
protected:
    static inline SString className = "Object";
    static const ObjectBase* prototype;
public:
    // Whatever
};

// Register NMyObject to ObjectFactory
const ObjectBase* NMyObject::prototype = DefferedBismuthStaticObjectRegister<NMyObject>();
```
##### Automatic
```js
export module MyGame:MyObject;

import Object;

// This pragma guarantees to modify module file with boilerplate showed higher
#pragma BismuthClass()
export
class NMyObject : public NObject 
{
    // Whatever
};
```

***

## Cycle

### World Context
Naturally, World Contexts are registered by Mixture Viewports, that render worlds & display framebuffer.
World Contexts are accessible via `GlobalEngine->WorldContexts[index]`.
Bismuth Engine guarantees, that GlobalEngine->WorldContexts[0] is first ever registered context and belongs to main game world, doesn't matter if you are in editor, or not.

```js
struct WorldContext {
    NWorld* world;
    SSodiumImage* framebuffer;
    MCanvas* rootWidget;
};
```

***

## Reference
### Logging
```js
import Log;
```
To print messages to the system and editor's console, Bismuth provides Log Service.

```js
import Services;

SLogService* logger = Service<SLogService>();

// [LOG] Main: Hello, world!
logger->Log("Main", "Hello, world!");

// You may use variadic variables to add variables
// [LOG] SomeModule: Delay is 10s
logger->Log("SomeModule", "Delay is: %ds", time);

// [WARN] Init: Couldn't initialize something
logger->Warning("Init", "Couldn't initialize something");

// [ERROR] Cook: Couldn't cook asset
logger->Error("Cook", "Couldn't cook asset");
```

***

### Modules
```js
import Module;
```
Module entries would always be instantiated and added into application life-cycle before entry point.

```js
import Module;

class CustomModuleEntry : public ModuleEntry {
public:
  static const bool bRegistered;
};

const bool CustomModuleEntry::bRegistered = DefferedBismuthModuleRegister<CustomModuleEntry>();

```
Methods:
```js
virtual void Initialize();
virtual void Deinitialize();
```

***


### Containers
Bismuth exposes few containers that you can use instead of C++ STL.

#### TArray
```js
// Initialize array
TArray<int> array = {5, 10, 20};

// Add element
array.Add(40);

// Remove element at index 1
array.Remove(1);

// Get array's length, expected to be 3
array.Length();

// Get array's capacity before reallocation, expected to be 4
array.Capacity();
```
#### TMap
```js
// Create map instance
TMap<int, bool> map;

// Set elements
map.Set(0, true);
map.Set(1, false);

// Remove element at key '0'
map.Remove(0);

// Get array's length, expected to be 1
map.Length();

// Get array's capacity before reallocation, expected to be 2
map.Capacity();
```

***

### Objects
```js
import Object;
```

Objects are main part of engine's functionality. They represent assets, actors, data types, game saves, components.
Objects may be attached to a parent. Objects with same parent are siblings.

#### Creation
New object must have unique name within it's siblings, and can be initiated anywhere in code.
```js
NCustomObject* object = CreateObject<NCustomObject>("Unique_Name");
```
#### Destruction
Naturally you should not destroy object, but free all references to it, so it would be Garbage Collected.
If you want to force Garbage Collection, you may invoke destruction method, that would set flag for it.
It won't work, if object was never registered withing garbage collector.
```js
object->MarkPendingDestroy();
```

***

### Actors
```js
import Actor;
```
Actors are key objects for gameplay, as they are what can be placed into the world
Each actor comes through these stages:
> **Constructor()**
>
> **Start()**
>
> **Tick()**

Actors registration works the same, as objects'.

```js
#pragma BismuthClass()
class NMyActor : public NActor {
protected:
    NSomeComponent* SomeComponent;
public:
    NMyActor() 
    {
        SomeComponent = CreateComponent<NSomeComponent>("Unique Name");
    }

    virtual void Tick(float deltaTime) override 
    {
        // Some tick code
    }
};
```

***

### Worlds
```js
import World;
```
World is a container object for Actors.
Naturally World is created in editor and loaded by GlobalEngine into WorldContext containing data for worlds.

#### Changing world
To travel from one world to other, you may use Engine::OpenLevel(NWorld*) method. Remember, that this method only loads level for WorldContexts[0], if exists. If you have multiple viewports with multiple worlds, you may use Engine::RequestWorldChangeForContext(const SWorldContext&, NWorld*).
```js
// Open game world (Synchronous Loading, if not loaded already)
GlobalEngine->OpenWorld("Path/To/World");

// Change world for specified world context (Manual level loading)
const SWorldContext& context = GlobalEngine->WorldContexts[2];
NWorld* newWorld = Service<SAssetManager>()->LoadObject("Path/To/World");
GlobalEngine->RequestWorldChangeForContext(context, );
```

#### World 

***


### Services
```js
import Services;
```

Services allow you to store global states, accessible from any part of the engine.

#### Service
Individual service is a structure, which contains basic registration details, and logic for service itself.
##### Registration
You register service from anywhere, but it's recommended to do it from main module entry point (**SModuleEntry**), upon Initialization
```js
SServiceManager::Get().Register<SCustomService>();
```
##### Access
You may access service from any point of your project.
```js
SCustomService* myService = Service<SCustomService>();
```

***

### Packages & Artifacts
```js
import Package;
```

Data storage in Bismuth is presented by **Packages**, that contain **Artifacts**.
This format is used for everything, related to game assets, used by engine and it's projects

#### Artifact
**Artifact** is a data sequence, stored as file, or inside a Package, that represents single serialized object (Asset).
You may create Artifact anywhere in the code and write object into it by using NObject::Serialize(const SArtifact&) method.
```js
// This would be our object for serialization, it may be any NObject at all if not specified otherwise
NObject* myObject = CreateObject<NObject>("MyObject");

SArtifact myArtifact;

// After this method, our artifact object should be populated with data
myObject->Serialize(myArtifact);
```

#### Package
**Package** is a bulk container, that contains artifacts associated with their paths
Packages naturally should not be assembled by developers.
Bismuth C++ API exposes Package creation/fetching/modification API for packages.
```js
SArtifact myArtifact1;
SArtifact myArtifact2;

SPackage package;

// SPackage::Add(unsigned int count, ...)
package.Add(2, myArtifact1, myArtifact2);
```

#### Reader/Writer
##### Reader
##### Writer

#### Package Service
Package module presents Package Service, which performs package loading, saving & extracting
```js
// Get service
SPackageService* service = Service<SPackageService>();

// Loads package (Would attempt to load Data\MyGame.package)
service->LoadPackage("MyGame");

// Loads object (Would attempt to load from loaded packages first, then from Data\SomeFolder\MyAsset.artifact)
service->LoadObject("SomeFolder/MyAsset");
```

***

### Assets
```js
import AssetManager;
```
Assets are presented by instances of NObjects and are accessable from Asset Manager

To address an asset, a Virtual File System path is used.
Asset Manager is being populated when asset is loaded.
Asset loading is performed from Package Service's mounted points.

#### Get asset & state
```js
// Get asset manager
SAssetManager* assetManager = Service<SAssetManager>();

// Get asset by path
assetManager->Get("Sprites/CloudAtlas");

// Sync & Async load (Would return object if already loaded)
assetManager->LoadAsync("Sprites/CloudAtlas");
assetManager->Load("Sprites/CloudAtlas");
```