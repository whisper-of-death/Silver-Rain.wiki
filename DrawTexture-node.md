<p>Instance creation</p>

`const drawTextureNode = sr.node("drawTexture", {Options});`

**Options**

* **name**

  Node name. Optional.

* **setup**

  Function to be executed before method load() on update. Optional.

* **cleanup**

  Function to be executed after method load() on update. Optional.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Boolean value. Enable updating. Default value is true.

* **enable**

  Boolean value. Enable updating and instant loading. Default value is true.

* **textureNode**

  Texture node.

* **transformMatrix**

  Transformation matrix.

* **lookatMatrix**

  Lookat matrix.

* **projectionMatrix**

  Projection matrix.

* **premultipliedAlpha**

  Sets the blending function.

* **instantDraw**


* **eventNode**
* **objectId**
* **clear**
* **clearColor**
* **framebufferNode**

**Methods**

* **addEventListener(name, func)**
* **removeEventListener(name, func)**
* **trigger(name, list)**
* **addParentNodes(list)**
* **draw()**

