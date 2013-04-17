Materials
=========

A geometry node may contain a material component that defines how it should be rendered (what textures to apply, the shader program, etc)

Effects
=======
* An Effect defines a custom render pass for several geometries. 
* An Effect can take into account the material attached to each geometry or it may ignore it completely and render the primitives applying whatever effect required. 
* Effects should be able to perform operations before and after all geometries are drawn.


