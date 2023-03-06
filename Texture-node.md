<p>Instance creation</p>

`const textureNode = sr.node("texture", {Options});`

**Options**

* **name**
* **setup**
* **cleanup**
* **parentNodes**
* **update**
* **enable**
* **mipmap**
* **minFilter**
* **magFilter**
* **wrapS**
* **wrapT**
* **sourceNode**
* **instantLoad**
* **premultipliedAlpha**

**Methods**

* **addEventListener(name, func)**
* **removeEventListener(name, func)**
* **trigger(name, list)**
* **addParentNodes(list)**
* **free()**
* **generateMipmap()**
* **load()**