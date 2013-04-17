Materials
=========

A geometry node may contain a material component that defines how it should be rendered (what textures to apply, the shader program, etc)

Effects
=======
* An Effect defines a custom render pass for several geometries. 
* An Effect can take into account the material attached to each geometry or it may ignore it completely and render the primitives applying whatever effect required. 
* Effects should be able to perform operations before and after all geometries are drawn. Complex custom passes must be possible this way. For example:

0. First pass renders all geometries according to their corresponding materials to a render target named Color
0. Second pass draws only the highlights (geometries containing an emissive material) to a render target named Highlights
0. Third pass blurs the Highlights results in a new buffer
0. Fourth pass renders a quad in the screen combining the Color and the Blurred Highlights in the final image


