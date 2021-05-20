implementing the current prototype/version of the node timer / time graph has introduced a new drawing library, which will let the user compile _shader geometry_ into a `canvas` . It takes care of some of the tedious stuff behind the scene. Essentially it has a a few shapes that can be drawn at given coordinates with given colours.

```python
from sverchok.utils.modules.shader_utils import ShaderLib2D


canvas = ShaderLib2D()

# add a rectangle of W * H  at X, Y, with a solid rgb (3-tuple) of 
canvas.add_rect(x, y, w, h, rgb_color)

# for more specific drawing need you can generate your own verts, colors and face indices
# and add them to the total geom this way
canvas.add_data(verts, colors, indices)

geom = canvas.compile()
verts = geom.verts
tris = geom.tris
indices = geom.indices

# then you can pass all shapes in one go to the batch draw.
batch = batch_for_shader(shader, 'TRIS', {"pos": geom.vectors, "color": geom.vertex_colors}, indices=geom.indices)
batch.draw(shader)
```