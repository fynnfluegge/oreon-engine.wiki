## Project Structure
This section gives an overview of the project structure with its modules and dependencies.
The **Oreon-Engine** project is a maven project with the parent module ``oreon-engine`` and several submodules.
The content of the submodules are explained below:


| Module              | Description                                                                  |
|:-------------------:|:----------------------------------------------------------------------------:|
|``oe-core``          | Engine core with its core-logic, render-loop, math framework and the scenegraph |
|``oe-core-opengl``   | OpenGL high-level Java API |
|``oe-core-vulkan``   | Vulkan high-level Java API |
|``oe-gl-components`` | Engine components like atmosphere, terrain or post processing effects only used by the OpenGL rendering engine |
|``oe-vk-components`` | Engine components like atmosphere, terrain or post processing effects only used by the Vulkan rendering engine |
|``oe-gl-engine``     | OpenGL deferred rendering pipeline and antialiasing |
|``oe-vk-engine``     | Vulkan deferred rendering pipeline and antialiasing |
|``oe-common-ui``     | Generic User Interface API|
|``oe-common-world``  | Generic Terrain/Planet and Water API|
|``examples-opengl``  | OpenGL examples|
|``examples-vulkan``  | Vulkan examples|

## Context
The context creation is the entry point of each application, since the appropriate graphics-context must be created depending on which GPU-API is used (OpenGL and/or Vulkan). OpenGL and Vulkan contexts are implemented by the classes ``GLContext`` and ``VkContext``, respectively. 

``GLContext`` and ``VkContext`` are derived from the class ``BaseContext``.
A context is created with the ``create()`` method which is overwritten by ``GLContext`` and ``VkContext`` and defined in ``BaseContext``.


## Config
The config file ``oe-config.properties`` must be located in the ``resources`` folder.
Settings like window width/height, resolution and other properties are configured in this file.