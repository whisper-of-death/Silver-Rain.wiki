**The main class of the library.**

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

* **update()**

  Upadating nodes.

* **clear(_list_)**

  Clearing buffers.

  _list_ - comma separated list of buffers. Case insensitive.
  * "color"
  * "depth"
  * "stencil"

* **clearColor(_color_)**

  Specifies the color values used when clearing color buffers.

  _color_ - Array(4).

* **clearDepth(_depth_)**

  Specifies the clear value for the depth buffer. 

  _depth_ - value from 0 to 1.

* **clearStencil(_stencil_)**

  Specifies the clear value for the stencil buffer.

  _stencil_ - value.

* **cullFace(_list_)**

  Specifies the culling modes.

  _list_ - comma separated list. Case insensitive.
  * "enable"
  * "disable"
  * "front"
  * "back"
  * "frontandback"

* **program(_vertexShaderSrc_, _fragmentShaderSrc_)**

  Creates and returns a program from the given shaders.

  _vertexShaderSrc_ - vertex shader source code.

  _fragmentShaderSrc_ - fragment shader source code.

* **importNodes(_list_)**

  Imports nodes.

  _list_ - comma separated list of nodes. Case insensitive.

* **node(_name_, _options_)**

  Creates and returns a node.

  _name_ - node name.

  _options_ - an object containing node properties.

* **defineNodes(_list_)**

  Describes nodes.

  _list_ - comma separated list of objects `{name: nodeName, class: className, file: fileName}`.

* **undefineNodes(_list_)**

  Undefine nodes.

  _list_ - comma separated list of node names.

* **isdefineNodes(_list_)**

  Checks for the existence of node descriptions. Returns true if all nodes in the list are described. Otherwise returns false.

  _list_ - comma separated list of node names.

**Events**
* **resize**

  Event is dispatched when canvas element is resized. The parameter is an object `{width: widthOfCanvas , height: heightOfCanvas}`.