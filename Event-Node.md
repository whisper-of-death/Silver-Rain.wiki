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

  Boolean value. Enable updating. Default value is true.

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

