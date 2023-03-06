Creation:

`const silverRain = new SilverRain({Options});`

**Options**
* **webglVersion**

  1 or 2. If the parameter is not set, the maximum possible version will be selected.

* **canvas**

  Element canvas. If the element canvas is not set, it will be created automatically.

* **preserveDrawingBuffer**

  If the value is true the buffers will not be cleared and will preserve their values until cleared or overwritten by the author. The default value is false.

* **precision**

  Precission settings for shaders. Possible values: 'low', 'medium', high'. The default value is 'medium'.

* **resize**
  The parameter determines whether or not the size of the element canvas will correspond to the size of the browser window. When set to true, the size of the element canvas will automatically resize when the browser window is resized to exactly fit the size of the browser window. The default value is false.

**Properties**
* gl
* rootNode

**Мethods**
* **addEventListener(_name_, _func_)**

  Register an event listener.

  _name_ - event name.

  _func_ - function.


* **removeEventListener(_name_, _func_)**

  Removes an event listener.

  _name_ - event name.

  _func_ - function.

* **trigger(_name_, _list_)**

  Sends an event.

  _name_ - event name.

  _list_ - comma separated list of parameters.

* update()
* clear(list)
* clearColor(color)
* clearDepth(depth)
* clearStencil(stencil)
* cullFace(list)
* program(vertexShaderSrc, fragmentShaderSrc)
* importNodes(list)
* node(name, options)
* defineNodes(list)
* undefineNodes(list)
* isdefineNodes(list)

**Events**
* **resize**