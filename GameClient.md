What is the game client?
========================

The game client represents the end-point on end-users side. It is the only component required by a player and includes libraries and tools to connect to and play Eduras?. Usually it is started by the GameLauncher.

Architecture
============

> **Note**
>
> This chapter focuses on the relations between the Eduras game and the menu logic on client side. To learn more on how Eduras itself works, take a look at *High level architecture* and *Architecture of game logic* documents.

With the introduction of [Nifty](http://nifty-gui.lessvoid.com/), a library for creating a GUI in OpenGL, we restructured the client to archieve a better distinction between ingame-state and menu state. Now, all graphical things on client side are managed by [Slick2d engine](http://slick.ninjacave.com/) (basically an OpenGL bridge for Java) with Nifty included.

While the user is outside the game (e.g. login screen, server selection), we handle things with Nifty. When going ingame, we preload all required resources and start the game using the new *EdurasGameInterface* that is now all we need to get Eduras work. This enables us to replace the client GUI later on without changing any ingame experience.

The following scheme roughly illustrates the new client architecture that is described in detail below.

![Client architecture](images/clientstructure.png)

EdurasClient
------------

Responsible for native extraction, commandline-argument parsing and starting the actual client.

EdurasSlickClient
-----------------

Handles the interaction with Slick2d as a game framework and initializes the GameStates. More details in the `GameControllerBridge` description.

GUI states
----------

The GUI on client side is separated in states. Each state has a controller and a view that belongs to it and is responsible for one task in the action flow. For example, the login state consists of the classes `LoginState`, `LoginController` and a XML-file at `/res/hud/login.xml`.

![state flow](images/client-gui-screenflow.png)

GameControllerBridge
--------------------

As the name states, this interface provides a bridge between the states of the nifty-gui and the gui-internal logic. It is used to switch between states and store some important selections made by the user.

The bridge also extends the `GameManager` interface that is used by the game to notify a disconnect to the client-GUI.

EdurasGameInterface
-------------------

This interface provides all required access to the game-container. Providing a basic render surface, a gameclient would only need this interface to completely work.

Firstly, you need to specify client name and role using provided setters. Then, call `connect(addr, port)` with server address and port, and finally, call the `init()` method that triggers sending client information to server. Afterwards, the game is ready to rumble and you just have to call `update(delta)` and `render(...)` in a loop and forward user input.

Ingame graphics
===============

Rendering process
-----------------

Understanding rendering process is *not very easy* quite simple. The following scheme makes the rendering workflow even more understandable.

The `GameRenderer` renders the game periodically. This results in draw-calls on every gui element and drawing of gameobjects.

![Sequence of rendering in client gui](images/renderingprocess.png)

Gui scaling
-----------

Gui scaling is currently done in a very simple way. We might have a detailed look at this once it comes to render images. This scaling method might stretch them.

The graphic below describes the scaling process roughly. The following steps are taken:

1.  At first, the map and its objects are rendered as normal. The scaling process is done implicitly by scaling the graphics object.

2.  Secondly, all interface elements like minimap and inventory are drawn onto a separate graphics object.

3.  In the last step, the interface graphics from step two are drawn onto the scaled map at current camera position. The result is presented to user by being drawn onto the client frame.

![Gui scaling flow](images/gui-scaling.png)
