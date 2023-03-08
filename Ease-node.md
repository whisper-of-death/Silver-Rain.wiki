**The node is designed to issue time-varying values.**

Creation:

```
const easeNode1 = silverRain.node("ease", {Options});
const easeNode2 = graphNode.node("ease", {Options});
```

**Options**

* **name**

  Node name. Optional.

* **setup**

  Function to be executed before method calculate() on update. Optional.

* **cleanup**

  Function to be executed after method calculate() on update. Optional.

* **parentNodes**

  Set() containing a list of parent nodes. Optional.

* **update**

  Boolean value. Enable updating. Default value is true.

* **enable**

  Boolean value. Enable updating and auto starting. Default value is true.

* **data**

  Data.
```
// Example 1
[
  {
    count: 1,
    onStart: () => {console.log("start");},
    onEnd: () => {console.log("end");},
    children: [
      {
	duration: 5000,
	count: 1,
	startValue: 0,
	endValue: 1000,
	easeFunction: "easeinoutquad",
        onStartIteration: () => {console.log("startIteration");},
        onEndIteration: () => {console.log("endIteration");},
      },
      {
	duration: 5000,
	count: 1,
	startValue: 1000,
	endValue: 0,
	easeFunction: "easeinoutquad",
      },
    ],
  }
],
```
```
// Example 2
[
  {
    count: Infinity,
    children: [
      {
        duration: 2000,
        count:1,
        name: "1",
        channels: {
          x: {
            startValue: -500,
            endValue: 500,
            easeFunction: "easeinoutsine",
          },
          y: {
            startValue: 0,
            endValue: 500,
            easeFunction: "easeinoutsine",
          },
        }
      },
      {
        duration: 2000,
        count:1,
        name: "2",
        channels: {
          x: {
            startValue: 500,
            endValue: -500,
            easeFunction: "easeinoutsine",
          },
          y: {
            startValue: 500,
            endValue: 0,
            easeFunction: "easeinoutsine",
          },
        }
      },
    ],
  }
],
```
  * "linear"
  * "easeinsine"
  * "easeoutsine"
  * "easeinoutsine"
  * "easeincubic"
  * "easeoutcubic"
  * "easeinoutcubic"
  * "easeinquint"
  * "easeoutquint"
  * "easeinoutquint"
  * "easeincirc"
  * "easeoutcirc"
  * "easeinoutcirc"
  * "easeinelastic"
  * "easeoutelastic"
  * "easeinoutelastic"
  * "easeinquad"
  * "easeoutquad"
  * "easeinoutquad"
  * "easeinquart"
  * "easeoutquart"
  * "easeinoutquart"
  * "easeinexpo"
  * "easeoutexpo"
  * "easeinoutexpo"
  * "easeinback"
  * "easeoutback"
  * "easeinoutback"
  * "easeinbounce"
  * "easeoutbounce"
  * "easeinoutbounce"
  

* **autoStart**

  Boolean value. Starting calculations immediately after node creation. Default value is false.

* **onAbort**

  The function to be executed when the event abort occurs.

* **onPause**

  The function to be executed when the event pause occurs.

* **onResume**

  The function to be executed when the event resume occurs.

**Properties**

* **id**

  Unique identificator.

* **root**

  SilverRain class instance.

* **gl**

  WebGL context.

* **graph**

  If the node created with graph node, then contains a link to this node. Otherwise undefined.

* **status**

  Calculation status.
  * "stop"
  * "run"
  * "pause"

* **value**

  If the current time interval contains channels then an object is returned. Otherwise, the number.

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

* **start()**

  Start of calculations.

* **restart()**

  Restart of calculations.

* **abort()**

  Abort of calculations.

* **pause()**

  Pause in calculations.

* **resume()**

  Resuming calculations.

* **break()**

  Interruption of processing of the current time interval.

* **calculate()**

  Calculating values.


