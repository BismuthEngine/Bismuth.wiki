# C++ API
## General

***

## Cycle

***

## Reference
### Packages & Artifacts
```c++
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

// SPackage::Add(SArtifact&, ...)
package.Add(myArtifact1, myArtifact2);
```

#### Reader/Writer
##### Reader
##### Writer

#### Package Service
Package module presents Package Service, which performs package loading, saving & extracting
```js
// Get service
NPackageService* service = Service<NPackageService>();

// Loads package (Would attempt to load Data\MyGame.package)
service->LoadPackage("MyGame");

// Loads object (Would attempt to load from loaded packages first, then from Data\SomeFolder\MyAsset.artifact)
service->LoadObject("SomeFolder/MyAsset");
```