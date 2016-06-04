(fma) What's this about?
========================

In this chapter we want to explain how the project's architecture is going to look like, not in detail, but from an abstract point of view. The components you may encounter in this chapter, might not have been implemented yet,might be named elsewhise or might be split up into several smaller components.

(fma) The architecture
======================

The architecture will look as follows:

The game logic is completely encapsulated from the GUI. The GUI can only gain information via the so called 'Information- and event provider' (IEP), which serves as a special API to the game logic, providing only the information the GUI needs. This has a few advantages:

-   The GUI can be exchanged easily, since it is not directly connected to parts of the program. A new GUI 'simply' has to implement the API provided by the IEP.

    By reducing or enlarging the IEP-API, we have better control on what information the user is allowed to be told.

The IEP serves a second purpose: The GUI can use it to trigger events on the game logic. A triggered event is then passed to the game logic of the client and to the network, which passes it to the game logic of the server. Having received the events, client game logic or server game logic respectivly calculate some new game data. The server's new game data are then passed to the client and overwrite existing game data on the client's game logic.

You might wonder why it's needed to calculate new game data twice, once on the client's game logic and once on the server's game logic. This is because we must ensure that the user experiences a fluent game, thus we cannot wait for information to be passed via network twice. This takes too much time.

You, as a GUI developer, may be notified if something interesting to you happend. For example, if a game object got a new position, you are told. You then can gain its new position by using the IEP. By this you avoid unnecessary regaining of same information. You must therefore implement the GameEventListener interface and then add it via the IEP.

(jme) Network structure
=======================

The following scheme illustrates how both network parts work together. Keep in mind that there are multiple clients connected to a single server that (generally) sends information to all clients.

![Describes how communication between server and client is solved at each end.](images/server-client.png)

(fma) Organization of network structure (proposal)
==================================================

In order to be able to reuse the server-client structure, it is designed as seen in the following figure.

![](images/network.jpg)

The network is designed after the Observer Pattern, but clients are able to influence the server's state. Thus, there is one central server, to which clients can connect. From now on they will be kept up-to-date about the server's state. Server and clients communicate via so called events. Users of this server-client structure have to think of their own events and assign them appropriate (unique?) numbers and then either put the events arguments to an instance of the Event class or, as we recommend due to better clearity, inherit and extend the Event class to fit their needs. Furthermore, the user has to provide an EventHandler on the client- and server side each for the events to be processed. The user can also set a realization of the NetworkPolicy interface. This class determines for each Event whether it shall be transmitted via TCP or UDP. If such a NetworkPolicy is not set, every event is processed via TCP by default.

The internal structure is probably not interesting to the user. Note that only one Event at a time is passed to the client's resp. server's EventHandler, so there is only one thread and you can be sure there is no inconsistencies.

(fma) An example
================

We want to give an example that hopefully clarifies how data is processed in our program.

Think of a GUI where a player can move it's character by pressing the Right-Arrow-Button on his keyboard. The following diagram shows what steps are to be taken when the Right-Arrow-Button is pressed.

(jme) Connection establishing
=============================

> **Note**
>
> (jme) This illustration is rather outdated. We will update this soon.

![Rough illustration on how a first connection between client and server could go on](images/first-contact.png)
