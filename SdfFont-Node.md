**The node is designed to store the sdf font.**

Creation:

```
const sdfFontNode1 = silverRain.node("sdfFont", {Options});
const sdfFontNode2 = graphNode.node("sdfFont", {Options});
```
[Font generator utility](https://github.com/soimy/msdf-bmfont-xml)

**Options**

* **name**

  Node name. Optional.

* **setup**

  Not used.

* **cleanup**

  Not used.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Not used.

* **enable**

  Not used.

* **imageSrc**

  The path to the png file.

* **jsonSrc**

  The path to the json file.

* **request**

  Custom loading settings.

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

  Texture with loaded font.

* **width**
  
  Texture width.

* **height**

  Texture height.

* **data**

  Object containing font data.

**Methods**

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **async load()**

  Loading a font. Returns a promise that resolves successfully after the font is loaded.

* **free()**

  Removes image.

