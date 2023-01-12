# General
Sodium is an API/Platform Agnostic Rendering Interface, which allows same rendering result, without code modifications across all platforms and APIs.
Sodium's design is pretty much identical to Vulkan.

## Rendering requirements
To render you need just ISodiumDevice & ISodiumCmdBuffer.
Use ISodiumDevice to create new Sodium objects and ISodiumCmdBuffer to write render commands into buffer.
As user, you don't need to care about most of Sodium's Implementation, except Pipelines, Shaders, Assemblies, Buffers & Parameters.

***

# C++ Reference
## Shader
```js
SodiumShaderModuleCreateInfo info;

// Populate create info structure

ISodiumShaderModule* shader = device->CreateShader(info);
```