<p>Instance creation</p>

`const textureNode = sr.node("texture", {Options});`

**Options**

* **name**
  <p>Node name. Optional.</p>
* **setup**
  <p>Function to be executed before method load() on update. Optional.</p>
* **cleanup**
  <p>Function to be executed after method load() on update. Optional.</p>
* **parentNodes**
  <p>Set() containing a list of parent nodes. Optional.</p>
* **update**
  <p>Boolean value. Enable updating. Default value is true.</p>
* **enable**
  <p>Boolean value. Enable updating and instant loading. Default value is true.</p>
* **mipmap**
  <p>Boolean value. Enable execution method generateMipmap(). Default value is true.</p>
* **minFilter**
  <p>Texture minification filter. Case insensitive.</p>

  * "linear"
  * "nearest"
  * "nearestmipmapnearest"
  * "linearmipmapnearest"
  * "nearestmipmaplinear"
  * "linearmipmaplinear"
  * "nearestmipmaplinear"

  <p>Default value is "linear".</p>

* **magFilter**
* **wrapS**
* **wrapT**
* **sourceNode**
* **instantLoad**
* **premultipliedAlpha**

**Properties**

* **texture**
* **width**
* **height**

**Methods**

* **addEventListener(name, func)**
* **removeEventListener(name, func)**
* **trigger(name, list)**
* **addParentNodes(list)**
* **free()**
* **generateMipmap()**
* **load()**