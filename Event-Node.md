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
  * "none"

* **coordSystem**

  Coordinate system. Default value is "left".
  * "left"
  * "right"

* **deltaX**

  Minimum x-axis movement that will not be interpreted as a movement.

* **deltaY**

  Minimum y-axis movement that will not be interpreted as a movement.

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

* **addEventListener(_object_)**

  Register an event listener.

  _object_ - parameters.

    * event
      * "click"
      * "touchmove"
      * "over"
      * "out"
      * "up"
      * "down"
      * "move"
      * "wheel"
    * phase
      * "up"
      * "down"
    * id
    * object
    * func

* **removeEventListener(_object_)**

  Removes an event listener.

  _object_ - parameters.

    * event
      * "click"
      * "touchmove"
      * "over"
      * "out"
      * "up"
      * "down"
      * "move"
      * "wheel"
    * phase
      * "up"
      * "down"
    * id
    * object
    * func

* **addParentNodes(_list_)**

  _list_ - comma separated list of parent nodes.

* **setCursorStyle(_object_)**

  Sets the cursor style.

  _object_ - parameters.

    * id (can be an array)
    * object (can be an array)
    * cursor

* **removeCursorStyle(_object_)**

  Removes the cursor style.

  _object_ - parameters.

    * id (can be an array)
    * object (can be an array)

* **link(_object_)**

  Creates a link and navigates to it.

  _object_ - parameters.

  * url
  * target
    * "_blank"
    * "_parent"
    * "_self"
    * "_top"
