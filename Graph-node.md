**The node contains graph.**

Creation:

```
const graphNode1 = silverRain.node("graph", {Options});
const graphNode2 = graphNode.node("graph", {Options});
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

  Boolean value. Enable updating. Default value is true.

* **clear**

  Boolean value. Clearing buffers before updating. Default value is false.

* **clearColor**

  Array(4). If this parameter is set, the buffer cleanup color is set.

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

* **sort()**

  Topological sorting of a graph.

* **draw()**

  Traversing a sorted graph and updating nodes.

* **node(_name_, _options_)**

  Creates and returns a node.

  _name_ - node name.

  _options_ - an object containing node properties.

* **deleteNode(_node_)**

  Deleting a node.

  _node_ - узел.

* **showGraph()**

  Output graph to console. For debugging only.

* **showSortedGraph()**

  Output sorted graph to console. For debugging only.




