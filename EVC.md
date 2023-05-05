EVC (editing vertex color) addon is designed for more technical side of vertex color works. It allow you to edit vertex colors right from mesh edit mode and provide you with additional tools for more uncommon tasks such like color randomizator, color move/copy/swap between channels, multiply/power and invert.

For more detailed information please check [this video manual](http://www.scriptspot.com/3ds-max/scripts/3ds-max-to-ue4-fbx-scene-export).

Big thanks to [Yuriy Bozhyk](https://www.linkedin.com/in/yuriy-bozhyk-1390a6124/) for help with design decisions and testing :) Юра ти супер стар!!!

---------------------------------------------------------------------------------------------------------------------------------

# **Hotkey Addon Panel**

You can bind hotkey to operator *fgt.evc_set_color_popup* to call same addon UI as one you have on side panel. No need to do any additional moves, write script or install addon like PME for custom pannels.

![export gif](https://i.imgur.com/BS6W7BF.gif)

# **Set/Add/Subtract**

Main feature. Operator that allow you to manipulate vertex colors on your model by setting, adding and subtracting vertex color values for specvic channels and selections depending on selected mode.

If your model has no vertex color data block it will be created automatically.

Because Blender store vertex color data in 8 - bit format (256 posssible values) I decided to design it in 0 - 255 format. You have sliders right on panenl so you could always see values and have easy access to them. You also have ordinary color selector next to operator button which is handy to see actual color. To make it easy to convert 0 - 1 format to 0 - 255 I added slider which show you how 8 - bit value looks in 0 - 1 format.

![export gif](https://i.imgur.com/hXD6GFy.gif)

# **Masking**

In order to allow you manipulate vertex color more specifically I added different masking options.

First option is Freestyle Mask, not sure what this feature designed for, but it is very handy to use for this addon purposes. You can set/clear freestyle mask with buttons right from addon UI. Such masking useful for cases when you want to paint some polygons partially and prevent spreading color to loops of other polygons.

![export gif](https://i.imgur.com/bKZ0i9m.gif)

Next option is Face Mask. It worn in a way when color manipulatio will heppen only to fully selected polygons (again - prevent spreading color to loops of other polygons). It work in all selection modes.

![export gif](https://i.imgur.com/ZP29gK3.gif)

last option is Paint Hidden. Disabled by default and not work if Faece Mask enabled (you can't paint hidden faces because they can not be selected). Designed for cases when you may want to hide some part of complex mesh for easier selecting while in same time you may want color to spread on those hidden parts (or not :) ).

![export gif](https://i.imgur.com/Kv7NZ0G.gif)

# **Randomization**

Feature allow you to randomize color values for Set/Add/Subtract operator. Usefull for cases like landscape masking, when you want to blend different layers in more random way or painting different rocks (in Element mode) in model to randomize shading, etc. whatever you want to randomize. You can set value + threshold and value - threshold separately. This feature also work with masking options.

![export gif](https://i.imgur.com/nC7TXz5.gif)

Randomization could be done per Loop (face corner), Vertex, Polygon or Element (separated linked part of mesh) depending on your needs. Randoizator could work just randomly or with specific "static" seed. You have options to set randomization percentage (percentage of selected elements to randomize value) and randomization factor (more lower possible values/more higher possible values).

![export gif](https://i.imgur.com/XetDYuW.gif)

# **Get Color**

Color picker for easy getting vertex color values from mesh or inspecting such values. Unlike default Blender color picker (which is working with screen pixels) this tool is actually raycasting with checking/getting vertex color data values from loop closest to raycast hit localion. Tool designed in a way that allow it ignore non mesh objects and hidden polygons. You also have on screen bar with RGB/A samples/values preview for convenience. Digging through complex meshes data might be slow so if you move cursor/click "to fast" you possibly may get values different than preview values (left mouse clicking initiate separate raycast which will get value on exact cursor position).
 
![export gif](https://i.imgur.com/V6Hztu5.gif)

For cases when you need to get values only from model you currently editing or for local view mode you have option to limit raycast checking only to selected objects.

![export gif](https://i.imgur.com/aD5IKHk.gif)

# **Select Similar** 

I found that blende has lot of "select similar" options but not for vertex color. So here it is. You can select + and - threshold range to compare color separately (e.g. you want to selec all from R 128 and above, up to R 194). You have two modes Vertices and Faces. In Vertices mode vertex will be selected if at least one of loops this vertex belong to fits to your search parameters. In Faces mode face will be selected if all loops that belong to this face fits to search parameters.

![export gif](https://i.imgur.com/5J9AEJS.gif)

# **Move/Copy/Swap** 

Tool for "specific" cases. Possible case when you changed your mind and decided to change your material masking design but your model already has painted vertex colors. Maybe you need to adapt your model to some specific pipeline and you do not want to re paint all vertex colors from scratch when you could just move values from one channel to some other. Here you have solution.

![export gif](https://i.imgur.com/DFG50tj.gif)

# **Multiply + Power** 

You may want to do multiply/power manipulations to your vertex colors. Maybe you want to add more contrast to your landscape layers masking, or opposite - make blending more smooth. Multiply and power merged for convenience, if multiply or power value equal 1 it will not affect final result. You can also switch mode to Power + Multiple order, sometimes it might be better for achieving result you need.

![export gif](https://i.imgur.com/T0aBsZ0.gif)

# **Invert** 

Another tool for "specific" cases. You changed your mind, your circumstances was changed, whatever you need for some reasons invert values on some channel/channels - this tool for you.

![export gif](https://i.imgur.com/MBcoK9Z.gif)

# **Color Palette** 

I cant add color representation to addon UI so only numeric values, but in case you need often switch between some very specific values and you do not want to type them manually - this feature for you. Save your values set then one button click and you have it back.

![export gif](https://i.imgur.com/AHZNo1q.gif)

---------------------------------------------------------------------------------------------------------------------------------

# **Detailed Descriptions** 

![export gif](https://i.imgur.com/U2ymEA3.jpg)
