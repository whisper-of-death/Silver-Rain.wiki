Instance creation

```
const textureNode1 = silverRain.node("texture", {Options});
const textureNode2 = graphNode.node("texture", {Options});
```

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

* **mipmap**

  Boolean value. Enable execution method generateMipmap(). Default value is true.

* **minFilter**

  Texture minification filter. Case insensitive.

  * "linear"
  * "nearest"
  * "nearestmipmapnearest"
  * "linearmipmapnearest"
  * "nearestmipmaplinear"
  * "linearmipmaplinear"
  * "nearestmipmaplinear"

  Default value is "linear".

* **magFilter**

  Texture magnification filter. Case insensitive.

  * "linear"
  * "nearest"

  Default value is "linear".

* **wrapS**

  Wrapping function for texture coordinate s. Case insensitive.

  * "clamptoedge"
  * "mirroredrepeat"
  * "repeat"

  Default value is "clamptoedge".

* **wrapT**

  Wrapping function for texture coordinate t. Case insensitive.

  * "clamptoedge"
  * "mirroredrepeat"
  * "repeat"

  Default value is "clamptoedge".

* **sourceNode**

  Sorce node. Required value.

  * Bitmap image
  * Image node
  * Video node

* **instantLoad**

  Boolean value. Loading texture immediately after node creation. Default value is false.

* **premultipliedAlpha**

  Boolean value. Multiplies the alpha channel into the other color channels. Default value is false.

**Properties**

* **texture**

  [WebGLTexture](https://developer.mozilla.org/en-US/docs/Web/API/WebGLTexture) object

* **width**

  Texture width.

* **height**

  Texture height.

**Methods**

* **addEventListener(name, func)**
* **removeEventListener(name, func)**
* **trigger(name, list)**
* **addParentNodes(list)**
* **free()**
* **generateMipmap()**
* **load()**