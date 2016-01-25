Overview of the rendering procedures in mayaToCommon and related plugins.

First the plugin (e.g. mayatolux.mll) is loaded by the user. Then the plugin main procedure is executed:

- render nodes e.g. luxGlobals are loaded
- shader nodes are registered including their override nodes
- some globals are initialized
- the renderer is registered with the help of a python script
