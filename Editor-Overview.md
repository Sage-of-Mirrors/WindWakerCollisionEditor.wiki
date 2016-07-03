This page is an overview of the editor's functionality and properties.

**Table of Contents**

* [The UI](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#the-ui)
 * [Hierarchy View](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#hierarchy-view)
 * [Viewport](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#viewport)
 * [Collision Properties](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#collision-properties)
    * [Camera](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#camera)
    * [Collision](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#collision)
    * [Misc](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#misc)
    * [Path](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#path)
 * [Hierarchy Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#hierarchy-settings)
    * [Terrain Type](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#terrain-type)
    * [Room Table Index](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#room-table-index)
    * [Name](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#name)
 * [Misc. Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#misc-settings)
    * [Camera Movement Speed](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#camera-movement-speed)
    * [Selection Type](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#selection-type)

<br>
<br>
![The editor](http://i.imgur.com/E8VUpAI.png)

#The UI

The collision editor's UI is divided into several parts in order to represent the collision data and make editing easier. In the image above, these parts are labeled with numbers. These elements of the UI are described below.

* **1.** **Hierarchy View** - Native collision data includes a hierarchy for classifying collision triangles and speeding up collision detection. This window displays that hierarchy.
* **2.** **Viewport** - This window displays the actual model geometry that is being edited. Triangles in the model can be selected by clicking on them.
* **3.** **Collision Properties** - This panel shows the properties for the currently selected triangle(s). All of the fields here can be edited.
* **4.** **Hierarchy Settings** - When a part of the hierarchy in the Hierarchy View is selected, this panel shows the editable data for that part. It is possible to rename the node and change its assigned room number, but the most important aspect here is Terrain Type, which determines if this node and all of its children represent solid, water, or lava ground types.
* **5.** **Misc. Settings** - This panel shows the current speed that the camera moves at, along with the current triangle selection type.

##Hierarchy View

The DZB collision format includes a hierarchy that enables triangles to be grouped together for faster collision detection, and also for organization when editing the file. The hierarchy loaded from the file (or generated when a DAE or OBJ model is imported) is displayed in this panel.

There are two levels to the hierarchy - **category** and **group.** Categories are the upper level, while groups are their children. In addition, categories do not have any triangles assigned to them - only groups do.

Each category is represented in the Hierarchy View as a node on the root of the treeview. Each group is a node attached to a category. There are a couple of properties associated with these nodes in the hierarchy. They are covered in [Hierarchy Settings](https://github.com/Sage-of-Mirrors/WindWakerCollisionEditor/wiki/Editor-Overview#hierarchy-settings).

##Viewport

The viewport displays the currently loaded collision mesh. Since the collision data is based on triangles, the model is displayed as a collection of them. Below is a table showing what each key does when pressed while the viewport is in focus.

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

This details the properties of the currently selected triangle(s). Since multiple triangles' properties can be set at the same time, any fields that differ between the selected triangles are shown in the panel as either -1 (for numeric properties) or "multi" (for enumerated properties).

The most well-documented of the following sections is Collision. There are still some gaps in our knowledge of what the rest of the data does.

###Camera

Collision can affect the camera in several ways.

* **Cam Move BG:** This property controls how the camera will move when Link steps onto the triangle. Particularly, it seems to dictate how far the camera will pull out or zoom in.
* **Camera Behavior:** This determines if the camera can clip through the collision. 0 appears to be the default, and means that the camera will not go through the collision mesh; 1 and above seem to indicate that the camera can go through the mesh.
* **Camera ID:** The purpose of this field is unknown.
* **Camera Index:** This property specifies a CAMR element from the room or scene's object layout to put the camera at when Link steps on the Triangle. The camera will stay at that position until Link steps onto a triangle with a different camera index.

###Collision

These are the major properties, including what material the triangle acts like and how Link can interact with it.

* **Attribute Type:** This is what material the triangle is. This affects the particles that appear from it when it is struck with a weapon. **Important: Though there are a couple of attribute types called water, they do not actually change the triangle to act like water. This is controlled by Terrain Type in the Hierarchy Settings!**
* **Exit Index:** When this is anything below 63, the triangle will cause the game to switch from the current scene to another scene specified by the SCLS exit data in either the DZS or the DZR. For no exit, keep this value at 63.
* **Ground Type:** This determines how Link interacts with the triangle as ground. Many of the values are currently unknown, but the ones that are known are forcing Link to hang from a ledge rather than jump off of it, forcing Link to respawn, and some kind of identifier for slopes.
* **Sound Effects:** This is what sound effects are played when the triangle is walked on or struck by a weapon.
* **Special Type:** Like ground type above, many of the values for this property are unknown. What is known is that there are two variants of a type that forces Link to slide down the triangle, and a type that prevents Link from sidling against it.
* **Wall Type:** This is how Link interacts with the triangle as a wall. The main ones used appear to be generic climbable (Link can move in all directions on the wall), an actual wall, grabable (used for movable blocks), and ladder climbable (Link can only move up and down on the wall).

###Misc

These two properties are seemingly useless.

* **Environment Color Index:** When Link collides with triangles that has this property set to something other than 255, the scene's environmental lighting will change to that of the index that this property specifies. This seems to go unused in the final game, as there is an object (ky_tag) that can do something similar.
* **Link Number:** This doesn't seem to do anything, but the name, derived from the game's symbol map, suggests it is (or was) supposed to set the spawn point for Link to appear at when he steps on a triangle.

###Path

It appears that collision can force Link to move along a path defined in the scene.

* **Path Index:** The index of a path in the scene for link to follow.
* **Waypoint Index:** Not entirely known. It may be the waypoint within the path defined above for Link to start at or move towards.

##Hierarchy Settings

This shows data for the currently selected node in the Hierarchy View. There are three fields: Surface Type, Room Table Index, and Name.

###Terrain Type

This is the most important property in this panel. It determines if the node and all of its children act like solid ground, water, or lava. This is the only place that this is specified - **it is not specified in Collision Properties!**

Note that no matter what the terrain types of children associated with a node are set to, they will always have the surface type of their parent node.

###Room Table Index

For maps that have more than one room, the global object set-up has a section called "RTBL", which is short for "Room Table." This table tells the game what rooms adjacent to the room Link is currently in to load. This function is useful because it allows the game to load rooms that Link is likely to go into, and thus makes actually going into those rooms smoother without the risk of a drop in framerate.

This value is typically the index of the room the collision mesh belongs to, but in some cases the Room Table index might be another entry that loads rooms different from those that the table entry that shares the room's index.

###Name

This is the name of the node, which is displayed in the Hierarchy View. It can be changed by clicking in the box and typing in a new name.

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