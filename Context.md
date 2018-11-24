As the first step in creating an application, the appropriate graphics-context must be created depending on which GPU-API the application is built upon. 

The OpenGL context is created with ```GLContext.create(); ``` .  
The Vulkan context is created with ```VkContext.create(); ``` .  
Both ``GLContext`` and ``VkContext`` are derived from the base context class 

```

BaseContext

```.  