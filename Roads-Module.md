## About Road networks
In SHAR, road networks define:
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

If you're familiar with [Graph Theory](https://en.wikipedia.org/wiki/Graph_theory) then you could describe a road network as a graph where intersections are the vertices and roads are the edges. It's important to note that a level **cannot** contain more than 2 disconnected graphs. All intersections **must** be connected one way or another
# Roads
###### Road collection properties
![Road collection properties](https://i.imgur.com/nniE0kX.png)

Roads are essentially a collection of road shapes. In Blender, I use object collections (2.8+ exclusive) to represent them, calling them "Road Collections". Each Road has a set of parameters that can be edited in [Roads Tab]():
 * Start/End Intersection - Each road is **required** to have a start and an end. AFAIK these 2 intersections can't be the same objects
 * Lanes - How much lanes is actually in this road. One lane in SHAR is usually 6 units long
 * Maximum Cars - Maximum amount of traffic cars to be spawned on the road
 * Speed - Doesn't seem to have any effect at the moment. Maybe Lucas will find a way to make this property work in the future
 * Intelligence - Value used in conjunction with **`SetVehicleAIParams`** script command. Shortcut roads would usually have a higher value
 * Unknown - Radical always uses 0 for this value. No idea what it does. (if anything) 🤷‍♂️ 
# Road Shapes
###### Singular road shape
![Singular road shape](https://i.imgur.com/elZ2TyB.png)

Road Shapes are physical objects that define a road. I use specific mesh objects to represent these road shapes so it's best to use [__road shape operators__]() to create roads. Technically only the corner vertices matter. In-between (support) vertices 
 (that help form an arrow) are decorative/informative. There is [a special operator]() That pushes those support verts to proper positions. You are free to edit these meshes but for them to work in SHAR there are some rules you should abide(but you're free to experiment and see if it doesn't crash):
1. There should be 2 road shapes in each road. One of those road shapes should have parts of it inside road's *start intersection*, and another one - road's *end intersection*
2. Each inside shape (the ones not touching the intersections) should be connected to another road shape by having vertices snap at exact same locations. So if you have 2 road shapes (A & B) front left/right vert of A should be snapped to a back left/right bert of B. This is easily done by enabling [Blender's vertex snapping](https://docs.blender.org/manual/en/2.83/editors/3dview/controls/snapping.html#transform-snap)
## Intersections
###### Three disconnected intersections
![](https://i.imgur.com/WugIMLW.png)

Intersections are the entities that have to be connected via roads and their road shapes. Despite it's name, they are not always placed at an intersection of 2 roads. They are required at dead ends to mark the end/start points of roads. I use empty objects with "Sphere" display type to represent SHAR's intersections. I made special constraints on these objects so their scale along X,Y and Z coordinates always match. You can change their radius via [Intersections tab]() or by simply scaling them. The only interesting property they have is:
 - Road behaviour - This parameter indicates how traffic cars move inside the intersection:
   - 3 - traffic car doesn't stop
   - 1 - traffic car stops before going through (emulates traffic lights)
   - 0 - used primarily in bonus game tracks
   - 2,4 - unknown
## File Management Tab
![](https://i.imgur.com/Mhuo22z.png)

This tab allows you to import/export entire road network.

### To import a road network from SHAR level:
 - **make sure you're using [Pure3D Editor 4.4+](https://donutteam.com/downloads/Pure3DEditor4)**
 - Open any level's X_TERRA.p3d file
 - `Tools` > `Export All Roads...`
 - In blender: `WMDE Roads` > `File Management Tab` > `Import All Roads...`

`Try to Sort` - Create a sub collection for every region based on road's name

### To export a road network from blender file:
 - `WMDE Roads` > `File Management Tab` > `Export All Roads...`
 - **make sure you're using [Pure3D Editor 4.4+](https://donutteam.com/downloads/Pure3DEditor4)**
 - Open any level's X_TERRA.p3d file
 - in Pure3D Editor: `Tools` > `Import All Roads...`

![](https://i.imgur.com/wYJNtmp.png)

`Selected Only` - only export roads that have some road shapes selected and only selected intersection objects

`Check Validity` - Check if the road network is valid before exporting. (Graph connectivity and proper attachment of road shapes to each other/intersections)

`Validity Margin` - Value used if for checking proper attachment to intersections.

## Roads Tab
![](https://i.imgur.com/KFYZ4WL.png)

This tab (and [Road Shapes Tab](Roads-Module#road-shapes-tab)) automatically detects if you have selected an object lying inside a road collection.


## Road Shapes tab
## Intersections Tab