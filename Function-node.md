**The node stores a function that will be executed on each iteration cycle.**

Creation:

```
const functionNode1 = silverRain.node("function", {Options});
const functionNode2 = graphNode.node("function", {Options});
```

**Options**

* **name**

  Node name. Optional.

* **setup**

  Function to be executed before method call() on update. Optional.

* **cleanup**

  Function to be executed after method call() on update. Optional.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Boolean value. Enable updating. Default value is true.

* **enable**

  Boolean value. Enable updating and instant calling. Default value is true.

* **code**

  Function code.

* **thisValue**

  Keyword this value which will be used when calling the function. Default value is undefined.

* **instantCall**

  Boolean value. Calling function immediately after node creation. Default value is false.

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

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **call()**

  Function call.


