###### From [DT Docs](https://docs.donutteam.com/docs/pure3d/chunk-types/chunk-3F00007):
Fence chunks are vertical, infinitely tall collision that is only collidable on one side. It is typically placed facing inwards towards the playable area to keep the player within the bounds of the map.
 - In Lucas' `Debug Text` developer hack, both sides are colored red.

<img src="https://i.imgur.com/IomlYw1.jpg" width=75% height=75%/>

 - In Blender, I decided to use extruded 2D poly curves to represent fences. The front face of a fence is colored blue, and the back face is colored red. (Activate face orientation in [Fences Tab](fences-tab))

<img src="https://i.imgur.com/KSyIck9.jpg" width=75% height=75%/>

 - In Lucas' Map Data Viewer, front faces have perpendiculars (normals) sticking out
<img src="https://i.imgur.com/kZYgZdo.jpg" width=75% height=75%/>
