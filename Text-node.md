**The node creates text with Canvas API and stores it in a texture.**

Creation:

```
const textNode1 = silverRain.node("text", {Options});
const textNode2 = graphNode.node("text", {Options});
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

* **mipmap**

  Boolean value. Enable execution method generateMipmap(). The default value is true.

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

* **paddingTop**

  Height of the padding area on the top of an element. The default value is 0.

* **paddingBottom**

  Height of the padding area on the bottom of an element. The default value is 0.

* **paddingLeft**

  Width of the padding area to the left of an element. The default value is 0.

* **paddingRight**

  Width of the padding area to the right of an element. The default value is 0.

* **fontFamily**

  Font family. The default value is "sans-serif".

* **fontSize**

  Font size. The default value is 10.

* **fontWeight**

  Font weight. The default value is "normal".

* **fontStyle**

  Font style. The default value is "normal".

* **textBaseline**

  Baseline alignment setting.

  * "top"
  * "hanging"
  * "middle"
  * "alphabetic"
  * "ideographic"
  * "bottom"

  The default value is "alphabetic".

* **textAlign**

  * "start"
  * "end"
  * "left"
  * "right"
  * "center"

  The default value is "left".

* **text**

  Text.

* **fineText**

  The boolean value. Text formatting. The default value is false.

* **desiredWidth**

  Desired text width. The default value is 500.

* **shrink**

  Allows the text width to be less than the desired width. The default value is true.

* **grow**

  Allows the text width to be greater than the desired width. The default value is true.

* **alpha**
  
  Alpha channel value. The default value is 1.

* **сolor**

  Foreground color. The default value is "#000000".

* **backgroundColor**

  Background color.  The default value is undefined.

* **shadowColor**

  Shadow color. The default value is "#888888".

* **shadowOffsetX**

  The distance that shadows will be offset horizontally. The default value is 0.

* **shadowOffsetY**

  The distance that shadows will be offset vertically. The default value is 0.
 
* **shadowBlur**

  The amount of blur applied to shadows. The default value is 0.

* **lineHeight**

  Line height. The default value is 1.1.

* **instantDraw**

  Boolean value. Draw texture immediately after node creation. The default value is false.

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

  Texture width.

* **height**

  Texture height.

**Methods**

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **free()**

  Removes texture.

* **generateMipmap()**

  Generates mipmap.

* **draw()**

  Draw.