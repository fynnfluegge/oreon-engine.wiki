## Technology Stack
* Java 8 
* Maven
* LWJGL 3.1
* OpenGL 4.3
* Vulkan 1.1
* Lombok 1.18

## Project Structure
This section gives an overview of the project structure with its modules and dependencies.
The **Oreon-Engine** project is a maven project with the parent module ``oreon-engine`` and several submodules.
The content of the submodules are explained below:


| Module              | Description                                                                  |
|:-------------------:|:----------------------------------------------------------------------------:|
|[oe-core](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-core)          | Engine core with its core-logic, render-loop, math framework and the scenegraph |
|[oe-gl-api](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-gl-api)   | OpenGL high-level Java API |
|[oe-vk-api](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-vk-api)   | Vulkan high-level Java API |
|[oe-gl-components](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-gl-components) | Engine components like atmosphere, terrain or post processing effects only used by the OpenGL rendering engine |
|[oe-vk-components](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-vk-components) | Engine components like atmosphere, terrain or post processing effects only used by the Vulkan rendering engine |
|[oe-gl-deferred](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-gl-deferred)     | OpenGL deferred rendering pipeline and antialiasing |
|[oe-vk-deferred](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-vk-deferred)     | Vulkan deferred rendering pipeline and antialiasing |
|[oe-common-ui](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-common-ui)     | Generic User Interface API|
|[oe-common-world](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/oe-common-world)  | Generic Terrain/Planet and Water API|
|[examples-opengl](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-opengl)  | OpenGL examples|
|[examples-vulkan](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-vulkan)  | Vulkan examples|
