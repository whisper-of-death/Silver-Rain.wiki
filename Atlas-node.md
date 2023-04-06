**The node is used to store the texture atlas.**

Creation:

```
const atlasNode1 = silverRain.node("atlas", {Options});
const atlasNode2 = graphNode.node("atlas", {Options});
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

* **imageSrc**

  Image path.

* **jsonSrc**

  Json file path.

* **request**

  Custom settings loading.

* **premultipliedAlpha**

  Boolean value. Multiplies the alpha channel into the other color channels. Default value is false.

**Properties**

* **id**

  Unique identificator.

* **root**

  SilverRain class instance.

* **gl**

  WebGL context.

* **graph**

  If the node created with graph node, then contains a link to this node. Otherwise undefined.

* **texture**

  WebGLTexture object.

* **width**

  Texture width.

* **height**

  Texture height.

* **data**

  Atlas data.

**Methods**

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **free()**

  Removes texture.

* **freeImage()**

  Removes image.

* **generateMipmap()**

  Generates mipmap.

* **load()**

  Loads an image into a texture and json file.

* **spriteInfo(_spriteName_)**
  
  _spriteName_ - sprite name.

  Returns information about the sprite.

  * width
  * height
  * x
  * y
  * rotated

