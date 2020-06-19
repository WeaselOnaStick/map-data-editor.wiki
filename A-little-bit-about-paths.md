# About pedestrian paths

In SHAR, Pedestrian paths (or simply paths) define where pedestrians are spawned and where do they walk on their own.
In essence, every path is just an array of points in 3D space. Pedestrians spawn on those paths and slowly move from one point to another until interrupted by player/other pedestrians
##### (apparently paths don't have to be snapped to ground collision)
![](https://i.imgur.com/7gQyFvz.jpg)

I decided to use "Poly" curves to represent the paths. Usually path curves have start and end points meet at 1 point in 3D space which is not the same as blender's "cyclic" curve option. You can actually use any blender tools to create those curves, just transform them into poly curves before exporting.