## Passes

1. Solid objects are drawn with zbuffer writes enabled
2. Transparent objects are drawn with zbuffer writes disabled
3. Orthogonal rendering last basically just text and 2d effects like lens flair

## Particles - 2d Face Me Polys

Various particle affects such as fire (explosions, pyro), smoke (ships, missiles), engine lights, trojax, pulsars, orbitals, and others are generally a texture with transparent/color-keyed pixels rendered to flat quads (two triangles) which can give the appearance of 3d object.  Things like smoke and pyro rotate and switch between different images (like a gif) to make it look random and more realistic.

## Textures

Level and Model textures simply use tu/tv as normal.

Certain other textures like fonts, weapons, 2d-face-me polys (like bullets, fire, etc) use atlases (sprites) which are cut up based information in the the offset files.

## Color Keyed Textures

Pure black pixels (rgb = 0) are considered transparent and discarded in the rendering pipeline.  This is heavily used by the game to create windows, bike wind shields, and anything else transparent.

In a shader based backend we would normally call the glsl `discard` statement to drop the fragment in the fragment shader.

Color keying was a common technique in older rendering pipelines to reduce need for extra geometry but was later deprecated.  So to support the existing models/textures that require this feature we use GL_ALPHA_TEST instead.  During texture loading we detect black pixels and set the alpha value to 0.  Then using GL_ALPHA_TEST we can tell the pipeline to discard any pixels that have a alpha value of 0.  In reality due to texture sampling/mixing and other things that happen in the pipeline we have to reject values that are below a given threshold near 0 which can at times be a rather hacky technique causing either too many or too little pixels to be discarded.  Modern approaches would be to simply use more geometry.

## Fonts

Fonts are loaded from textures and mapped to an ascii table.  They are rendered on quads (2 triangles that form a rectangle) orthogonally as a final rendering step.
