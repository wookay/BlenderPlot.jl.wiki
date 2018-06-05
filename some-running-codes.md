```
using PyCall, ColorTypes, Colors

@pyimport osc
serv = osc.Server("bpy")
serv.start(5005)

o = bpy.context.scene.objects.active
o.rotation_euler[1] += deg2rad(10)
```