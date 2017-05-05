### A new Sverchok Node

This page documents the essentials to make your own node for sverchok. We make several assumptions about your Python knowledge. This is no substitute for reading through the existing nodes for hints.

#### The Node Class

This is the basis of all Sverchok nodes

```python
# ##### BEGIN GPL LICENSE BLOCK #####
# ---snipped for brevity ------------
# ##### END GPL LICENSE BLOCK #######

import bpy
# import mathutils
# from mathutils import Vector
# from bpy.props import FloatProperty, BoolProperty
from sverchok.node_tree import SverchCustomTreeNode
from sverchok.data_structure import updateNode

class option1(bpy.types.Node, SverchCustomTreeNode):
    ''' short doc name '''
    bl_idname = 'option1'
    bl_label = 'name shown in menu'
    bl_icon = 'GREASEPENCIL'

    def sv_init(self, context):
        ...

    def draw_buttons(self, context, layout):
        ...

    def process(self):
        ...


def register():
    bpy.utils.register_class(option1)


def unregister():
    bpy.utils.unregister_class(option1)
```

### let's discuss these one by one

#### License

You can use whatever you want here, but if you ever expect the node to be included in Sverchok as a standard node - then you must be on board with GPL3

#### Imports

```python
import bpy
# import mathutils
# from mathutils import Vector
# from bpy.props import FloatProperty, BoolProperty
from sverchok.node_tree import SverchCustomTreeNode
from sverchok.data_structure import updateNode
```

- You need to import `bpy` because we use always use _bpy.types.Node_ and often use _bpy.props_
- The Sverchok imports are needed for the availability of common Sverchok functions. 
   - The `updateNode` function in particular is needed to trigger updates on the node when you adjust the value of a slider. 
   - `SverchCustomTreeNode`'s definition can be found in [node_tree.py](https://github.com/nortikin/sverchok/blob/master/node_tree.py) adds a `poll` and several utility functions to the node class.
- You are free to import any other useful module in that section.


