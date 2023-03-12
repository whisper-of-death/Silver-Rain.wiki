**The Node outputs text to canvas or framebuffer.**

Creation:

```
const drawTextNode1 = silverRain.node("drawText", {Options});
const drawTextNode2 = graphNode.node("drawText", {Options});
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

  Boolean value. Enable updating. The default value is true.

* **enable**

  Boolean value. Enable updating and instant drawing. The default value is true.

* **fontNode**

  SdfFont node.

* **transformMatrix**

  Transformation matrix. The default value is identity matrix.

* **lookatMatrix**

  Lookat matrix. The default value is identity matrix.

* **projectionMatrix**

  Projection matrix. The default value is identity matrix.

* **premultipliedAlpha**

  Boolean value. Mixing function. The default value is true.

* **instantDraw**

  Boolean value. Draw text immediately after node creation. The default value is false.

* **eventNode**

  Event node.

* **text**
  
  Text.

* **size**

  Font size.

* **color**

  Text color.

* **smoothSdf**

  Sdf font smoothing. The default value is 0.1.

* **smoothMsdf**

  Msdf font smoothing. The default value is 2.

* **objectId**

  The value to be written to event node. The node id is written by default.

* **framebufferNode**

  Framebuffer node. If this parameter is set, then drawing to framebuffer.

* **clear**

  Boolean value. Clearing buffers before writing. The default value is false.

* **clearColor**

  Array(4). If this parameter is set, the buffer cleanup color is set.

**Properties**

* **id**

  Unique identificator.

* **root**

  SilverRain class instance.

* **gl**

  WebGL context.

* **graph**

  If the node created with graph node, then contains a link to this node. Otherwise undefined.

* **width**

  Text width.

* **height**

  Text height.

**Methods**

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **draw()**
  
  Text output.

