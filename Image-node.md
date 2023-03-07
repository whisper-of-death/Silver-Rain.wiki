**The node is used to store the image.**

Creation:

```
const textureNode1 = silverRain.node("image", {Options});
const textureNode2 = graphNode.node("image", {Options});
```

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

* **src**

  Image path.

* **request**

  Custom settings image loading.

**Properties**

* **id**

  Unique identificator.

* **root**

  SilverRain class instance.

* **gl**

  WebGL context.

* **graph**

  If the node created with graph node, then contains a link to this node. Otherwise undefined.

* **image**

  Image element.

* **width**

  Image width.

* **height**

  Image height.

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

* **async load()**

  Loading an image. Returns a promise that resolves successfully after the image is loaded.

* **free()**

  Removes image.



