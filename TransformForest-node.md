**The node stores the transformation forest.**

Creation:

```
const transformForestNode1 = silverRain.node("transformForest", {Options});
const transformForestNode2 = graphNode.node("transformForest", {Options});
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

  Boolean value. Enable updating and instant calculating. Default value is true.

* **forest**

  Data.

```
// Data definition
{
  rotate: {
    transformMatrix: () => Mat4.rotateYLeft(easeNode1.value.rotate),
    panno: {
      transformMatrix: () => {
        const scale = easeNode1.value.scale;
        return Mat4.scale(scale, scale, scale);
      },
      trans1_1: {
        transformMatrix: Mat4.translate(-delta * deltaScale, -delta, -0.5),
        scale1_1: {
          transformMatrix: Mat4.scale(0.5, 0.5, 0.5),
          trans1_2: {
            transformMatrix: Mat4.translate(-textureNode1.width / 2,-textureNode1.height / 2, 0),
          }
        }
      },
      trans2_1: {
        transformMatrix: Mat4.translate(-delta * deltaScale, delta, 0.5),
        scale2_1: {
          transformMatrix: Mat4.scale(0.5, 0.5, 0.5),
          trans2_2: {
            transformMatrix: Mat4.translate(-textureNode2.width / 2,-textureNode2.height / 2, 0),
          }
        }
      },
    },
  }
}
```
```
// Data access
transformMatrix: () => tForestNode1.forest.rotate.panno.trans1_1.scale1_1.trans1_2.worldMatrix,
```

* **instantCalc**

  Boolean value. Calculating immediately after node creation. Default value is false.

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

* **calculate()**

  Calculation of values.


