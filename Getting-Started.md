## Run an Example Demo
There are some OpenGL and Vulkan Demos available in [examples-opengl](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-opengl) and [examples-vulkan](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-vulkan). In order to run the demos just execute [GLOreonworlds](https://github.com/fynnfluegge/oreon-engine/blob/master/oreonengine/examples-opengl/src/main/java/org/oreon/examples/gl/oreonworlds/GLOreonworlds.java) or [VkOreonworlds](https://github.com/fynnfluegge/oreon-engine/blob/master/oreonengine/examples-vulkan/src/main/java/org/oreon/examples/vk/oreonworlds/VkOreonworlds.java) as a Java application.
Feel free to play around with the config files in the resources folders [example-opengl-resources](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-opengl/src/main/resources) and 
[examples-vulkan-resources](https://github.com/fynnfluegge/oreon-engine/tree/master/oreonengine/examples-vulkan/src/main/resources) and see how it affects the 3D world.

## Create your first App
The first step in order to build an app is to create the appropriate [Context](https://github.com/fynnfluegge/oreon-engine/wiki/Developer-Guide#context) (OpenGL/Vulkan).  
Hence, initially call the method
```
GLContext.create();
```
and/or
```
VkContext.create();
```

Next, the ``RenderEngine`` which should be used must be created and initialized.
```
GLRenderEngine renderEngine = new GLRenderEngine();
renderEngine.init();
```

Optional GUIs must be created and added to the ``RenderEngine`` object **before** ``init()`` call
```
renderEngine.setGui(...);
renderEngine.init();
```
Once a ``RenderingEngine`` is created and initialized, objects can be added to the scene graph:
```
renderEngine.getScenegraph().addObject(new SkySphere());	
renderEngine.getScenegraph().setWater(new Ocean());
renderEngine.getScenegraph().setTerrain(new Terrain());
renderEngine.getScenegraph().addObject(...)
...
```