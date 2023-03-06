<p>Instance creation</p>

`const sr = new SilverRain({Options});`

**Options**
* **webglVersion**
  <p>1 or 2</p>
  <p>If the parameter is not set, the maximum possible version will be selected.</p>
* **canvas**
  <p>Element canvas</p>
  <p>If the element canvas is not set, it will be created automatically.</p>
* **preserveDrawingBuffer**
  <p>If the value is true the buffers will not be cleared and will preserve their values until cleared or overwritten by the author.</p>
  <p>The default value is false.</p>
* **precision**
  <p>Precission settings for shaders. Possible values: 'low', 'medium', high'.</p>
  <p>The default value is 'medium'.</p>
* **resize**
  <p>The parameter determines whether or not the size of the element canvas will correspond to the size of the browser window. When set to true, the size of the element canvas will automatically resize when the browser window is resized to exactly fit the size of the browser window.</p>
  <p>The default value is false.</p>
**Properties**
* gl
* definedNodes
* importedNodes
* rootNode

**Мethods**
* update()
* clear(list)
* clearColor(color)
* clearDepth(depth)
* clearStencil(stencil)
* cullFace(list)
* program(vertexShaderSrc, fragmentShaderSrc)
* importNodes(list)
* node(name, options)
* defineNodes(list)
* undefineNodes(list)
* isdefineNodes(list)