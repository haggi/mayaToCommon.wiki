Overview of a renderer implementation: [Look here](https://github.com/haggi/mayaToCommon/wiki/Renderer-Implementation).

Overview of the rendering procedures in mayaToCommon and related plugins:

First the plugin (e.g. mayatolux.mll) is loaded by the user. Then the [plugin main procedure](https://github.com/haggi/mayaToEmpty/blob/master/src/pluginMain.cpp#L28) is executed:

- render nodes e.g. [luxGlobals](https://github.com/haggi/mayaToEmpty/blob/master/src/pluginMain.cpp#L42) are loaded 
- shader nodes are registered including their override nodes
- some globals are initialized
- the [swatches renderer](https://github.com/haggi/mayaToCommon/wiki/Swatch-Renderer) is registered
- for Maya2016 and up the new [material preview renderer](https://github.com/haggi/mayaToAppleseed/blob/master/src/pluginmain.cpp#L110) is registered ([material preview page](https://github.com/haggi/mayaToCommon/wiki/Material-Preview-Renderer)).
- the renderer is registered with the help of a [python script](https://github.com/haggi/mayaToAppleseed/blob/master/src/pluginmain.cpp#L91)

Then the plugin is loaded and waits for user actions. Normally we have three default situations where the plugin starts to work if:

- a shader swatch needs to be rendered
- a Maya2016 and up material preview needs to be calculated
- a [UI/IPR/batch rendering](https://github.com/haggi/mayaToCommon/wiki/UI-and-Batch-Rendering) is triggered

Swtach and material preview are automatically called by maya itself, the UI/IPR etc process is triggered by a click on the buttons in the render windows. The procedures which will be called are defined in the renderer registration [python script](https://github.com/haggi/mayaToCommon/blob/master/python/renderer/__init__.py#L352).
