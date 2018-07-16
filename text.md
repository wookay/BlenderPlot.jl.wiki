```
# Base.include(@__MODULE__, normpath(pwd(), "a.jl"))

bpy.ops.object.text_add(location=(0,0,0))
text_obj = bpy.context.object
text_obj.data.body = "ㅗㅜㅑ"
text_obj.data.font = bpy.data.fonts[2]
```