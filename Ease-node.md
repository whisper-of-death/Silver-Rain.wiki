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
// Example
[
  {
    count: 1,
    onStart: () => {console.log("start");},
    onEnd: () => {console.log("end");},
    children: [
      {
	duration: 5000,
	count:1,
	startValue: 0,
	endValue: 1000,
	easeFunction: "easeinoutquad",
        onStartIteration: () => {console.log("startIteration");},
        onEndIteration: () => {console.log("endIteration");},
      },
      {
	duration: 5000,
	count:1,
	startValue: 1000,
	endValue: 0,
	easeFunction: "easeinoutquad",
      },
    ],
  }
],
```

* **autoStart**

  Boolean value. Starting calculations immediately after node creation. Default value is false.

* **onAbort**

  The function to be executed when the event abort occurs.

* **onPause**

  The function to be executed when the event pause occurs.

* **onResume**

  The function to be executed when the event resume occurs.

