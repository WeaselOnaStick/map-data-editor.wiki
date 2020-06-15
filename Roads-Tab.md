## Roads Tab
![](https://i.imgur.com/KFYZ4WL.png)

This tab (and [Road Shapes Tab](Roads-Module#road-shapes-tab)) automatically detects if you have selected an object lying inside a road collection or if you have selected a road collection in the outliner.

 - `Create New Road Collection` - Create a new road collection with default parameters at "Roads" collection
 - `Delete This Road Collection` - Delete selected road collection and all it's road shapes
 - `Duplicate This Road Collection` - Duplicate selected road collection, all it's parameters and road shapes
 - `Create Adjacent Road` - This operator duplicates the road, flips all it's road shapes and slides them to be adjacent to current one. Ultimately creating an oncoming lane
   - `To Right` - create an oncoming lane to the right side
 - `Separate by selection` - If a road has at least one road shape selected, this operator will duplicate the road and only move selected road shapes into the new road collection
### All road properties are explained in ["about roads" chapter](about-road-networks#roads)