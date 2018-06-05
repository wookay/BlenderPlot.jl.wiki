```
using PyCall, ColorTypes, Colors

@pyimport osc
serv = osc.Server("bpy")
serv.start(5005)

o = bpy.context.active_object
o.rotation_euler[1] += deg2rad(10)
```