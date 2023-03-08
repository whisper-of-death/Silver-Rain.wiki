**The node handles events.**

Creation:

```
const eventNode1 = silverRain.node("event", {Options});
const eventNode2 = graphNode.node("event", {Options});
```

**Options**

* **name**

  Node name. Optional.

* **setup**

  Function to be executed before update. Optional.

* **cleanup**

  Function to be executed after update. Optional.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Not used.

* **enable**

  Boolean value. Enable updating. Default value is true.

* **cullFace**

  Polygon culling. Default value is "none".
  * "front"
  * "back"
  " "none"

* **coordSystem**

  Coordinate system. Default value is "left".
  * "left"
  * "right"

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


