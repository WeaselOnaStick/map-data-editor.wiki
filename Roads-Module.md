## About Road networks
In SHAR, road networks are systems of special entities that define:
1. How traffic cars move
2. How AI cars drive
3. How to lay out directional green/red arrows
4. How your position in a race is calculated
5. Where should player/player's car be spawned upon death (entering death trigger/pressing reset button)
6. And etc.

There are 3 types of those special entities that make up a road network:
1. [Roads]()
2. [Road Shapes]()
3. [Intersections]()
![road entities](https://i.imgur.com/PaMCzW4.jpg)
# Roads
![Road collection properties](https://i.imgur.com/nniE0kX.png)

Roads are essentially a collection of road shapes. In Blender, I use object collections (2.8+ exclusive) to represent them, calling them "Road Collections". Each Road has a set of parameters that can be edited in [Roads Tab]():
 * Start/End Intersection - Each road is **required** to have a start and an end. AFAIK these 2 intersections can't be the same objects
 * Lanes - How much lanes is actually in this road. One lane in SHAR is usually 6 units long
 * Maximum Cars - Maximum amount of traffic cars to be spawned on the road
 * Speed - Doesn't seem to have any effect at the moment. Maybe Lucas will find a way to make this property work in the future
 * Intelligence - Value used in conjunction with SetVehicleAIParams script command. Shortcut roads would usually have a higher value
# Road Shapes
![Singular road shape](https://i.imgur.com/98oB5vj.png)

Road Shapes are physical objects that define a road. I use specific mesh objects to represent these road shapes so it's best to use [__road shape operators__]() to create roads. Technically only the corner vertices matter. In-between (support) vertices 
 (that help form an arrow) are decorative/informative. There is [a special operator]() That pushes those support verts to proper positions. You are free to edit these meshes but for them to work in SHAR there are some rules you should abide(but you're free to experiment and see if it doesn't crash):
1. There should be 2 road shapes in each road. One of those road shapes should have parts of it inside road's *start intersection*, and another one - road's *end intersection*
2. Each inside shape (the ones not touching the intersections) should be connected to another road shape by having vertices snap at exact same locations. So if you have 2 road shapes (A & B) front left/right vert of A should be snapped to a back left/right bert of B. This is easily done by enabling [Blender's vertex snapping](https://docs.blender.org/manual/en/2.83/editors/3dview/controls/snapping.html#transform-snap)
## Intersections
![](https://i.imgur.com/WugIMLW.png)


## File Management Tab
## Roads Tab
## Road Shapes tab
## Intersections Tab