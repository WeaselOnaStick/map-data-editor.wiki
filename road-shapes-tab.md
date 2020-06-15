## Road Shapes Tab
![](https://i.imgur.com/AKzVUta.png)

While using this tab, make sure the proper road collection is selected in [roads tab](roads-tab)

### Editing
 - `De-/Select Linked Road Shapes` - select all objects inside the active road collection
 - `Update Road Shapes` - push support vertices between the corner ones
 - `Adjust width` - adjust width of selected road shapes
   - `Adjust width by` - how much width to add/subtract (**do not go less than the negative width of the road**)
   - `Pivot side` - select the side to be fixed and grow the road into the opposite direction
 - `Flip direction` - Flip direction of the road shape along with it's origin
 - `Shift` - Shift/Slide road shape along it's front and rear edges.
   - `Distance` - How much to shift the road shape by
 - `Shift Adjacent` - Same as `Shift` but it uses road shape's width as the `Distance` parameter, ultimately creating a parallel lane
### Creating
 - `Create a row of road pieces` - create a row of road shapes with parameters 
![](https://media3.giphy.com/media/KZHCkm6C4c9b30ajgv/giphy.gif)
 - `Create elliptic road` - create a set of road shapes in a form of ellipse
![](https://media0.giphy.com/media/U3sOWteInd2HTUDkDs/giphy.gif)
 - `Create bezier` - these 2 operators work well in conjunction with each other to create road shapes using curves

![](https://media1.giphy.com/media/YMH4MOvqYSyMT27Afb/giphy.gif)
   - `Prepare bezier road` - create a base curve ready for editing and finalizing
   - `Finalize bezier road` - turn a valid curve object into a set of road shapes