About
=====

This document gives you a short introduction on how to use the map editor.

You will not learn how to design a fair map in this document.

Creating a map
==============

> **Warning**
>
> Validation is a very important part of map creation.
>
> You should ALWAYS validate your map *before* saving as you may not be able to load an invalid map back into the editor.
>
> Take a look at the Validation-section to learn how to validate your map.

Map properties
--------------

Each map has the following base attributes that can be set via `Map > Properties`

-   Map name

-   Map author

-   Map size

-   Supported game modes

Placing objects
---------------

You can place objects by selecting one from the list on the left and clicking into the world. You can place more objects of the same type until you select another type of perform a Rightclick. In the top bar you can place some special objects.

Edit objects
------------

On the map you can select objects either by clicking on them or by dragging a rectangle around multiple objects to select all at once. To move selected objects, start dragging on one of the selected objects. You can even remove or add objects to current selection by SHIFT-clicking them.

To edit an objects properties, right click on the object. In the following dialog you can specify a *ReferenceName*. You can use this name to refer to that object when connecting nodes or portals. A name has to be unique. You may change other attributes in more tabs.

You can copy selected objects by pressing `C`.

You can mirror selected objects by pressing `M` (X-axis) or `N` (Y-axis). Mirroring will mirror all locations of selected objects at selected axis that is centered among all selected objects. This will mirror selected shapes, too.

### Map mirror example

You can easily create a mirrored map in five easy steps that are illustrated below:

1.  Create the first half of a map

2.  Select all elements to be mirrored

3.  Create a copy of them by pressing `C` and drag them to the other half of the map

4.  Press `M` to mirror at X-Axis

5.  Press `N` to mirror at Y-Axis

![illustration of described steps](images/mapeditor-mirror.png)

Shape editing
-------------

You can edit shapes like in the ShapeEditor. However, scaling is only available in the shapeeditor. To start/stop editing a shape, select it and press `V`.

You can also start the shapecreator tool directly via `Tools >
                Shapecreator`

Connect portals
---------------

To connect a portal, open its properties and go to Portal-tab. You can then select a portal target from the dropdown. Portal connections do not have to be bidirectional.

You can visualize current portal connections via `View > Show portal links`

Connect nodes
-------------

To connect nodes, go to `Edit > Node connections...`.

You can visualize current node connections via `View > Show node connections`

Validation
----------

When validating, the map is tested against several criteria. If an error occurs, validation will fail and show you all errors found.

Go to `Map > Validate` to validate your map.

### Criteria for a valid map

-   Map must support at least one gamemode

-   Map size must be at least 200x200

-   All objects must be inside the map

-   Reference names must be unique

-   Each portal must have one target

-   Map must either have one spawnpoint with mode "any" or at least two with "Team A" and "Team B"

Save & load
-----------

Save maps to the `maps/data` folder to be able to load them ingame.

Keybindings overview
====================

General
-------

these bindings work in all modes

-   `Mousewheel` - zoom

-   `CTRL + Mousewheel` - rotate selected shape

-   `CTRL + SHIFT + Mousewheel` - rotate selected shape faster

-   `drag right mouse / WASD` - scroll

-   `M` - mirror selected elements at X-axis

-   `N` - mirror selected elements at Y-axis

Normal mode
-----------

-   `Right click` - cancel placing or selection or show properties dialog of object

-   `left click` - select elements / place elements

-   `drag left mouse` - select multiple elements

-   `SHIFT + left click` - add/remove elements from selection

-   `drag left mouse` - drag selected elements

-   `C` - duplicate selected elements

-   `X` - delete selected elements

-   `V` - switch to shape-edit mode for selected shape

Shape edit mode
---------------

-   `V` - switch back to normal mode

-   `Left click` - Add a vertice

-   `drag left mouse` - Drag vertice at mouse

-   `right click` - Delete vertice at mouse

Troubleshooting
===============

-   *I cannot open my map because it says "Could not load mapfile: Reference xyz does not exist"*

    Map identifiers must be unique. It is recommended to validate your map each time before saving. To solve this issue, open your mapfile with a text editor and delete all lines starting with "&".


