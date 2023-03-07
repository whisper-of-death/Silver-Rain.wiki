**Draws the content of the texture to canvas or framebuffer.**

Сreation:

```
const drawTextureNode1 = silverRain.node("drawTexture", {Options});
const drawTextureNode2 = graphNode.node("drawTexture", {Options});

```

**Options**

* **name**

  Node name. Optional.

* **setup**

  Function to be executed before method draw() on update. Optional.

* **cleanup**

  Function to be executed after method draw() on update. Optional.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Boolean value. Enable updating. Default value is true.

* **enable**

  Boolean value. Enable updating and instant loading. Default value is true.

* **textureNode**

  Texture node. Required value.

* **transformMatrix**

  Transformation matrix. Default value is identity matrix.

* **lookatMatrix**

  Lookat matrix. Default value is identity matrix.

* **projectionMatrix**

  Projection matrix. Default value is identity matrix.

* **premultipliedAlpha**

  Boolean value. Mixing function. Default value is false.

* **instantDraw**

  Boolean value. Draw texture immediately after node creation. Default value is false.

* **eventNode**

  Event node.

* **objectId**

  The value to be written to event node. The node id is written by default.

* **clear**

  Boolean value. Clearing buffers before writing. Default value is false.

* **clearColor**

  Array(4). If this parameter is set, the buffer cleanup color is set.

* **framebufferNode**

  Framebuffer node. If this parameter is set, then drawing to framebuffer.

**Properties**

* **id**

  Unique identificator.

* **root**

  SilverRain class instance.

* **gl**

  WebGL context.

* **graph**

  If the node created with graph node, then contains a link to this node. Otherwise undefined.

**Methods**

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

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **draw()**
  
  Drawing the content of the texture.


