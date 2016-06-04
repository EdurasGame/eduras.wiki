What's this about?
==================

In this chapter you will learn to use our powerful shapecreator tool. It allows easy creation and editing of shapes. Therefore, it supports you in any possible way: It provides a visual live preview, exact coordinate positioning, collision testing and a huge list of templates.

The shapecreator is located in the main repository in the `shapecreator` package. Run the `ShapeCreator` class to start the editor.

Handling the viewport
=====================

The drawing panel in the middle is the central point of editing. You can edit the shape here by interacting with your mouse.

In addition to that, the small panel on the right will show you the final shape at ingame scale.

The drawing panel allows you several ways to change your view on the shape:

-   Hold the right mouse button and drag the mouse to move the panel.

    ![Dragging the viewport](images/shapecreator_drag.png)

-   Scroll the mouse wheel up to zoom in and down to zoom out.

    You can also press `CTRL-1, CTRL-2,..., CTRL-5` to directly zoom to 1x, 2x, ... 5x zoom. Use `CTRL-+` to increase zoom by 0.5 and `CTRL--` to decrease by 0.5. To enter a custom zoom value, press `Z` and enter any custom value greater `0.1`.

    ![Zooming the shape](images/shapecreator_zoom.png)

You can go to `View -> Reset view` at anytime to reset the zoom and center the shape.

Importing a background image
----------------------------

To adjust a shape to an existing image you can load an image that will be displayed on background. This image will not be exported to the final shape and is only to make the shape creation process easier.

Select `View -> Load background image` to import a background image.

Editing the shape
=================

Editing shapes with the shapecreator is a very simple task. Make sure that your shapes match the shape criteria described later on so your shape will not blow up the game.

Edit modes
----------

Dragging vertices is possible in every mode. You can select a vertice by clicking on the table row or click on the shape edge (this is not available in delete mode).

> **Note**
>
> Vertice table and viewport are synchronized.
>
> This means selecting a table row results in the correspondent vertice to be highlighted in the viewport. Coordinates are updated immediately, too!

There are provided two (actually three) editing modes to modify the shape.

1.  *Add vertices* (Hotkey `A`)

    In this mode, you can click into the viewport to add a new vertice at the end of the list.

2.  *Select and drag* (Hotkey `S`)

    This is kind of a no-mode that allows you to drag vertices and change the viewport without adding or deleting vertices.

3.  *Drag shape*

    This allows you to drag the whole shape at once.

4.  *Scale shape*

    This allows you to scale the shape using the origin as scaling center. Drag your mouse away from the origin to increase scale or towards the origin to decrease scale.

5.  *Delete vertices* (Hotkey `D`)

    In this mode, you can click on existing vertices to remove them. This will result that the former and next vertice will be connected.

Criteria for a valid shape
--------------------------

*coming soon...*

Shape files
===========

Shape files are rather simple. They just contain lines of vertices. Each line contains a single vertice, represented by x and y coordinates.

An example shape file for a rectangle can be seen in the following example:

    30,30
    30,-30.53
    -30,-30.53
    -30,30

Using shapefiles for gameobjects
--------------------------------

Shape files can be loaded easily to reduce your coding work. Similar to a programmed shape, you need to create a class that extends `Polygon` class first.

Instead of creating a vertice array and calling `setVertices(Vector2D[])` in the constructor of your shape, you can just call `loadFromFile(String)` with the name of the shape file as argument. The shape file must be located in the `shapes.data` package.

Shape templates
===============

The shapecreator provides a template system that allows you to start creating a shape using a template. Simple templates are nothing else than a shape saved in a special format. There are parametrized templates, too. These allow the user to customize them before usage, for example using the circle template, users can specify radius and vertice count.

Creating a template
-------------------

*coming soon...*
