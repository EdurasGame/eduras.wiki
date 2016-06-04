What's this about?
==================

In this chapter, we try to discuss and elaborate the new so-called "build mode" that should be introduced in alpha2. This mode is somehow designed to expand during development and thus this document may not cover all design aspects yet.

Nomenclature
============

-   *player* - describes the (human) enduser as a person.

-   *mainfigure* - descibes the unit that each player controls primarily.

What is the build mode?
=======================

The build mode should provide a brand new stunning feature for Eduras? To compensate the ego-mode, this mode brings a strategy element into the game: It allows the player to control units of his team and command them to move to a specific location or perform a specific action.

Distinction from ego-mode
-------------------------

In contrary to the ego-mode, the build mode does not allow the player to control his mainfigure. Instead, it allows the player to freely scroll the map and to command units of his team that are not under control of any other player. Additionaly, he may be able to create buildings or other small tools like traps.

The following table tries to describe all differences from ego mode in detail.

| ego-mode                  | build mode                                       |
|---------------------------|--------------------------------------------------|
| player-centered scrolling | free scrolling                                   |
| control only mainfigure   | control AI units in same team                    |
| items and inventory       | skillbar and team resources                      |
| user uses mouse to shoot  | user uses mouse to select units and command them |

Design aspects
--------------

To make the mode decision more important to the player, (fma) in some game modes or depending on the settings (/fma) the mode cannot be changed immediately (fma) nor at any place (/fma). There is a cooldown after changing mode that prevents the player from switching back instantly. In addition to that, each mode can have an individual minimum time.

![An example mode switch flow](images/modes_modeswitch.png)

(fma) Depending on game settings (/fma) the mainfigures of players that switched to build mode (fma) might (/fma) stay at its position and thus is still vulnerable. The player should care for his mainfigure himself (fma)(or good communication between teammembers is necessary :)) (/fma). Due to the switching cooldown, this may be a tricky task that leads players to switch to this mode only if they are in a safe position.

Artificial intelligence
-----------------------

### Option 1

Units need to have to think for themselves in some way, therefore they need some kind of AI. The AI should be capable of some essential actions like moving, shooting and so on.

The following scheme shows the general structure of artificial intelligence. Individual parts are described below.

![structure of artificial intelligence](images/ai.png)

The key part is represented by the *UnitAI*. It provides general asynchronous methods that command the associated unit. The AI is able to react on unit's death, too.

The final *UnitMover* class is responsible for handling asynchronous unit actions. It holds a Runnable object that repeatedly updates unit's moving direction. It handles the creation of new runnable instances and cares for thread concurrency. To receive the path information it uses a *PathFinder*.

The *PathFinder* interface provides automatic pathfinding. The PathFinder interface is described detailled further below.

### (fma)Option 2

Another option is to omit AI completely. That definitively sounds weird, but is also a new game experience as well. Omitting AI means, there is no process in the background that autonomously triggers units to move, shoot, use items or do anything else. Every action has to be triggered by the user explicitly. That would have the following consequences:

-   Less work: Since the required code of option 2 is a subset of the required code of option 1, there is less to worry about. All we need then are the events described later.

-   Less non-determinism: If we realized option 1, we would have to integrate some kind of chance because units that always hit when they shoot are not very much fun (in a shooter). By omitting that success would be caused by the players' skills rather than fortune.

-   More challenging gameplay: The gameplay would be more challenging for players using interactive mode. That can be used as one factor for balancing between interactive and ego mode.

### (fma)Summary

As the AI can be seen as an additional feature set on top of option 2, we should implement both options and make available to the user via different gamemodes/settings. What ever turns out to be more satisfactory to the user can be focused on later.

Implementation: ideas and problems
==================================

This chapter provides a more detailed look on design ideas and implementation of some aspects regarding mode changes and build mode.

Let's take another look at table one and think about what these points mean for implementation steps:

| ego-mode                                         | build mode                                                                                        |
|--------------------------------------------------|---------------------------------------------------------------------------------------------------|
| camera is updated regularily to keep it centered | the mouse listener has to react when user moves mouse near frame borders                          |
| GUI clicks result in item use triggers           | GUI clicks triggers logic to find units at these points. Right clicks trigger sent\_units events. |
| Display for player stats and inventory           | Display for stats of selected units and team resources                                            |

Pathfinding
-----------

To fulfill the requirements of the AI, we need to implement a general pathfinding API.

![The PathFinder interface](images/modes_pathfinder.png)

The method `setTarget` should throw an exception if the target point is not reachable (because it's in a block or there is no way to reach the point). (fma) In non-AI interactive mode the unit could simply stop whenever it collides with something. (/fma)

A very important aspect of pathfinding is that the generated path must keep distance to other objects. Otherwise, the moving object might stuck.

However, every implementation must calculate the complete path first before it can provide sufficient waypoints. As an example, take a look at the [A\* algorithm](http://en.wikipedia.org/wiki/A*_search_algorithm).

![Distance problem when calculating paths](images/modes_pathfinding_distance.png)

The plan is to provide several simple pathfinding implementations that cover different kinds of moving (flying, walking, hovering, crawling etc).

![A basic pathfinder mechanism](images/modes_pathfinding_illustration.png)

The implementation of the run method in UnitMover could look like the following (pseudocode):

    active = true;
    while(!pathFinder.hasReachedTarget()) {
        unit.setSpeedVector(pathFinder.getMovingDirection());
        pathFinder.setLocation(unit.currentLoc);
        Thread.sleep(200);
    }
    active = false;

Unit selection and commanding
-----------------------------

To reduce server load, the client should keep track of selected units. The server will check whether a player is allowed to control that units or not anyway.

![Overview on the flow of selection and commanding units](images/modes_selectcommandflow.png)

(fma) Well done! (/fma)

Programming requirements
========================

This is a very concise list of all things required to do. The list is not sorted by a special order and there might be some things missing.

Though some tasks may be simple (e.g. creating an event), keep an eye on the implementation section to get more details on how to implement special things.

Small/simple tasks
------------------

1.  `enum InteractMode { MODE_EGO, MODE_STRATEGY }` in playermainfigure

2.  The logic needs to track each players mode, so a new attribute `interactMode` is required. It contains the respective enum value of players current mode.

    In addition, the time of the most recent mode switch of each player is required: `long lastModeSwitch`

3.  New client event: SWITCH\_INTERACTMODE

    | Event                | Id=arg0 | Description                                             | arg1    | arg2    |
    |----------------------|---------|---------------------------------------------------------|---------|---------|
    | SWITCH\_INTERACTMODE | 40      | Indicates that player wants to change interaction mode. | ownerId | newMode |

4.  New server event: SET\_INTERACTMODE

    | Event             | Id=arg0 | Description                     | arg1    | arg2    |
    |-------------------|---------|---------------------------------|---------|---------|
    | SET\_INTERACTMODE | 141     | Sets interact mode of a player. | ownerId | newMode |

5.  Add a gui button and/or shortcut for switching modes and display the current mode and cooldown

6.  New client event: SEND\_UNITS

    | Event       | Id=arg0 | Description                                     | arg1                | arg2    | arg3    | arg4   | arg5, arg6...      |
    |-------------|---------|-------------------------------------------------|---------------------|---------|---------|--------|--------------------|
    | SEND\_UNITS | 41      | Sends one or multiple units to a given location | ownerId (commander) | targetX | targetY | unitId | (more unit ids...) |

7.  Implementation of *UnitMover* class.

Bigger tasks
------------

Some of these tasks may have to be splitted into multiple subtasks.

1.  Allow selection of units on clientside (in build mode only). The player selects units by clicking them directly (single selection) or drags a rectangle around them (group selection).

2.  Create a gui that shows selected units and action buttons


