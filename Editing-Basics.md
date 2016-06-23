This page documents how the editor's UI works.

**Table of Contents**

* [The UI](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#the-ui)
 * [Hierarchy View](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#hierarchy-view)
 * [Viewport](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#viewport)
 * [Collision Properties](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#collision-properties)
 * [Hierarchy Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#hierarchy-settings)
 * [Misc. Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#misc-settings)
    * [Camera Movement Speed](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#camera-movement-speed)
    * [Selection Type](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editing-Basics#selection-type)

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
Press and hold SHIFT while moving | Boost current movement speed
    R | Change triangle selection type (Triangle -> Group -> Category)
    F | Focus camera on selected triangles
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

The Misc. Settings panel displays two fields: Camera Movement Speed and Selection Type.

### Camera Movement Speed
Camera movement speed is the rate at which the camera will move when the W/A/S/D/Q/E keys are pressed. A higher number will move faster, while a lower number will move slower. This property can be changed by pressing the + and - keys in the viewport, but it can also be set manually by clicking the up/down arrows on the box or clicking on the number and typing in a new one.

### Selection Type
Selection type determines how triangles will be selected when they are clicked on. There are 3 selection types:

* **Triangle**: Selects individual triangles.
* **Group**: Selects multiple triangles at the group hierarchy level.
* **Category**: Selects multiple triangles at the category hierarchy level.

Selection type can be changed by pressing the R key in the viewport, but it can also be set manually by clicking on the dropdown box and selecting a type from the list.