```
@pyimport web
serv = web.Server()
serv.start(1234)

using PyCall, ColorTypes, Colors

@pyimport osc
serv = osc.Server("bpy")
serv.start(5005)

o = bpy.context.object
o.rotation_euler[1] += deg2rad(90)
```