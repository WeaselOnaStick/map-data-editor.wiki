![](https://i.imgur.com/PbJ61QZ.jpg)

This tab allows you to import/export entire road networks or just specific ones.

### To import a road network from SHAR level:
 - **make sure you're using [Pure3D Editor 4.4+](https://donutteam.com/downloads/Pure3DEditor4)**
 - Open any level's X_TERRA.p3d file
 - `Tools` > `Export All Roads...`
 - In blender: `WMDE Roads` > `File Management Tab` > `Import Roads...`

`Try to Sort` - Create a subcollection for every region based on road's name

### To export a road network from blender file:
 - `WMDE Roads` > `File Management Tab` > `Export Roads...`
 - **make sure you're using [Pure3D Editor 4.4+](https://donutteam.com/downloads/Pure3DEditor4)**
 - Open any level's X_TERRA.p3d file
 - in Pure3D Editor: `Tools` > `Import All Roads...`

![](https://i.imgur.com/wYJNtmp.png)

`Selected Only` - only export roads that have some road shapes selected and only selected intersection objects
(import these .p3dxml files manually inside TERRA file not to override existing roads)

`Check Validity` - Check if the road network is valid before exporting. (Graph connectivity and proper attachment of road shapes to each other/intersections)

`Validity Margin` - Value used if for checking proper attachment to intersections.