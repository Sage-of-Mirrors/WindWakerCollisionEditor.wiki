This page documents how the editor's UI works.

**Table of Contents**

* [The UI](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#the-ui)
 * [Hierarchy View](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#hierarchy-view)
 * [Viewport](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#viewport)
 * [Collision Properties](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#collision-properties)
 * [Hierarchy Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#hierarchy-settings)
 * [Misc. Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#misc-settings)

<br>
<br>
![The editor](http://i.imgur.com/Yaz7QUS.png)

#The UI

The collision editor's UI is divided into several parts in order to represent the collision data and make editing easier. In the image above, these parts are labeled with numbers. These elements of the UI are described below.

* **1.** **Hierarchy View** - Native collision data includes a hierarchy for classifying collision triangles and speeding up collision detection. This window displays that hierarchy.
* **2.** **Viewport** - This window displays the actual model geometry that is being edited. Triangles in the model can be selected by clicking on them.
* **3.** **Collision Properties** - This panel shows the properties for the currently selected triangle(s). All of the fields here can be edited.
* **4.** **Hierarchy Settings** - When a part of the hierarchy in the Hierarchy View is selected, this panel shows the editable data for that part. It is possible to rename the node and change its assigned room number, but the most important aspect here is Terrain Type, which determines if this node and all of its children represent solid, water, or lava ground types.
* **5.** **Misc. Settings** - This panel shows the current speed that the camera moves at, along with the current triangle selection type.

##Hierarchy View

##Viewport

The viewport displays the currently loaded collision mesh. 

Input | Action
  --- | ---
    W | Move forward
    A | Move left
    S | Move backward
    D | Move right
    Q | Move down
    E | Move up
    R | Change triangle selection type (Triangle -> Group -> Category)
    F | Focus camera on selected triangles
Press and hold SPACEBAR while moving | Boost current movement speed
    + | Increase base movement speed
    - | Decrease base movement speed
Right Click | Select/deselect triangle
Press and hold Left Mouse Button and drag | Rotate view
Mouse Wheel Forward | Zoom in
Mouse Wheel Backward | Zoom out
CTRL+Right Click | Select multiple triangles
CTRL+G | Regroup selected triangles into new group
CTRL+Q | Recategorize selected triangles into new category

##Collision Properties

##Hierarchy Settings

##Misc. Settings