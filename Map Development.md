What's this about?
==================

In this chapter you will learn a lot about map creation and how you can make your map work.

Note that this document does *not* provide information regarding concept and design. At this point, we assume that you have a ready-to-implement weapon or item design or at least some facts to start off.

Structure of a map
==================

> **Note**
>
> In this article, the terms "Spawnpoint" and "Spawnarea" are often mixed up. They both mean the same thing, but as they are actually areas they are often named "Spawnareas".

A map consists of three types of data as illustrated in the graphics below.

![The content of a map illustrated](images/map-illustration.png)

A valid map has to match several criteria to be accepted:

-   Contain valid metadata. This means a positive width and height as well as at least one supported game mode.

-   Contain at least one spawnpoint.

-   If created from file, the file needs to have a valid syntax (described later)

Create a map
============

Currently, we do not have an automated map loader yet. This means you have to implement a few lines of code to load your map. But do not hesitate - we will show you where and what.

Implementing the content
------------------------

You have two ways to implement your map. Either put the initialization code into the map class or load the data from a custom file.

Regardless of which way you choose, you have to create a class that extends from `Map`. You will see that you have to override the `buildMap()` method and provide a custom constructor.

Your code structure should look similar to the following:

    public class SimpleMap extends Map {

        public SimpleMap() {
            super("simple", "Eduras Team", 500, 500);
            setCreated("2012-11-10");
        }

        @Override
        protected void buildMap() {
            
        }
    }

This would create a map named "simple" that was created by "Eduras Team" on November 10th, 2012 and has a size of 500x500.

Have a look at autocomplete or JavaDoc to see which super-constructor you need to call. You can use the `setCreated` method to easily specify a creation date. It either takes a String in the format `YYYY-MM-DD` or a Date object.

Now, the `buildMap()` method needs your attention. This method is called once your map is being loaded, so you have to put your initialization code here.

> **Warning**
>
> Do not put map data code into the constructor. This will make your map loading process inefficient and maybe cause your map to contain objects multiple times.

You now have the choice of direct implementation or file loading. We will describe both methods here.

### Loading from file

To load your map from file, simply put the following code into your build-method. The mapfile must be located in the subpackage "eduras.maps.data". To learn about the structure of the file take a look further down into the section "Map files".

    try {
        loadFromFile("mapname.erm");
    } catch (InvalidDataException e) {
        EduLog.passException(e);
    } catch (IOException e) {
        EduLog.passException(e);
    }

### Direct implementation

To directly put your map data in the class file, the `Map` class provides several helping methods:

-   *addSpawnArea*

    Adds a spawnarea to the map. You need to specify a rectangular area and a type. If you are supporting team-deathmatch you have to provide at least one spawnarea for TEAM\_A and one for TEAM\_B. In deathmatch mode, all spawnareas will be used.

-   *addObject*

    Adds an object of the given type at given position.

-   *addSupportedGameMode(GameMode)*

    adds given game mode to the list of gamemodes that are supported by this map.

-   *addNode(NodeData)*

    adds a node to the map.

Implement map loading
---------------------

As already mentioned, automated loading by name is not yet supported. We are planning to support this feature soon. Until then, you have to code some lines to make your map loadable.

Go into `ConsoleEventTriggerer` and add a switch case for your map in the `changeMap` method. You will just need to call your constructor there.

Map files
=========

Map files provide an easy way to exchange and load maps dynamically. They also offer an interface to create maps with third-party tools. The structure is rather simple. As you have seen in the structure description it contains three parts: a metadata section, spawnpoint declaration and gameobject data. They are explained in detail below.

If you want to see a full example, take a look at the `maps.data` package.

General info
------------

To make your file clearly arranged, you can use some tricks the parser allows you to do. This makes you able to provide a visually nice map file using tabs or spaces to align values.

-   Empty lines are ignored

-   lines starting with a "\#" are considered as comments and ignored.

-   Any trailing whitespaces or whitespaces between the key symbols are ignored, too

    For example, the following lines are equal:

        @author = Name des Autors
        @author   =     Name des Authors 

        @gamemodes = Deathmatch, Team_Deathmatch
        @gamemodes =  Deathmatch  ,  Team_Deathmatch

-   You can use identifiers for nodes to reference them later in the map file. Identifiers must only contain letters and numbers and start with a letter. In detail, their name has to match against `^[a-zA-Z]+[A-Za-z0-9]*$`. Put them on a single line directly before the referenced object and begin the identifier with a "&".

    Currently, identifiers are only used for nodes. To refer to the reference, use the same name but with "\*" instead of "&".

        &mainNodeA
        W/2, 7 * H/8, 40, 40, TEAM_A

Metadata
--------

Metadata are provided in simple key-value pairs. Each pair has to be on a single line. You have to provide all metadata in your file. Take a look at how it looks like:

    @mapname    = funmap
    @author     = Jan Reese
    @gamemodes  = Deathmatch, Team_Deathmatch
    @created    = 2013-03-14
    @width      = 600
    @height     = 600

The available gamemodes can be seen in the `GameMode` interface. Take a look at the `GameModeNumber` enum and take these values. Make sure you spell them correctly though they are parsed case-insensitive.

Spawnpoints
-----------

The spawnpoint section is introduced with a `:spawnpoints` in a single line. Each line in that section represents one spawnpoint that has five comma-separated parameters: x, y, width, height and type.

The type parameter requires one value of TEAM\_A, TEAM\_B or ANY.

The following example shows a spawnpoint section containing four spawnpoints.

    :spawnpoints
    # X-Pos Y-Pos   Width   Height  Type
    1,  1,  75, 100,    TEAM_A
    1,  H - 75, 200,    70, TEAM_A
    W - 39, 1,  35, 100,    TEAM_B
    W - 205,H - 75, 200,    70, TEAM_B

As you can see, the section was introduced by a comment to keep the overview about the nicely arranged columns.

You may notice the special letters "W" and "H". They can be used in coordinates and size parameters to refer to the map width and height. You can use any simple arithmetic function within a parameter to make some calculations. The parser uses a javascript engine to parse those expressions.

The following block shows some example calculations that can be used:

    6+3
    124/3
    W-H
    W/2
    W/2+3
    3e5
    (W+5)/2

Gameobject data
---------------

Similar to the spawnpoint section, the gameobject section is introduced with a `:objects` in a single line. Each line in that section represents one object that has three comma-separated parameters: type, x and y.

The type must be exactly spelled as in the `ObjectType` you can find in `ObjectFactory`. The position parameters can also contain calculations using W and H.

The following example shows the creation of four blocks:

    :objects
    BIGGERBLOCK,    W/2+45, 25
    BIGGERBLOCK,    W/2-45, 25
    BIGGERBLOCK,    W/2+45, H-25
    BIGGERBLOCK,    W/2-45, H-25

Node data
---------

*(fma) If and only if you have specified 'edura' as a supported game mode you must define nodes.* You can specify nodes for your map. Some gamemodes require nodes to work.

Nodes can be connected using their identifiers. Each node consist of a position (x,y) and a size (width, height) like in the following example:

    :nodes
    # x, y, width, height, team
    &top
    W/2 + 50, H/2-50, 40, 40, TEAM_A
    &left
    W/2 - 50, H/2-50, 20, 40, NEUTRAL
    &right
    W/2 + 50, H/2+50, 80, 20, TEAM_B
    &bottom
    W/2 - 50, H/2+50, 40, 40, NEUTRAL, 2.5

    :nodeconnections
    *top, *left
    *top, *right
    *left, *bottom
    *bottom, *right

In each line a new node is defined. Above each node, there is a line with a reference-id that can be used to connect bases in the second part. The last argument specifies if the node is main node for a specific team. You must define exactly two main nodes.

The last node also has a custom resource multiplicator of `2.5`. Nodes that do not specify this last argument, have default multiplicator `1`.

In the `:nodeconnections` part you connect nodes to each other. The ordering of nodes is irrelevant, so `*top, *left` means the same as `*left, *top`.

The above code snipped would produce this node scheme:

![Connected nodes from code example](images/map-nodeexample.png)
