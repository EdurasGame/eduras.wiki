What's this about?
========================

In this chapter we want to explain how the project's architecture looks like from an abstract point of view.

The architecture
======================

The architecture looks as follows:

The game logic is completely encapsulated from the GUI. The GUI can only gain information via the so called 'Information- and event provider' (IEP), which serves as a special API to the game logic, providing only the information the GUI needs. This has a few advantages:

-   The GUI can be exchanged easily, since it is not directly connected to parts of the program. A new GUI 'simply' has to implement the API provided by the IEP.
-   By reducing or enlarging the IEP-API, we have better control on what information the user is allowed to be told.

The IEP serves a second purpose: The GUI can use it to trigger events on the game logic. A triggered event is then passed to the game logic of the client and to the network, which passes it to the game logic of the server. Having received the events, client game logic or server game logic respectively calculate some new game data. The server's new game data are then passed to the client and overwrite existing game data on the client's game logic.

You might wonder why it's needed to calculate new game data twice, once on the client's game logic and once on the server's game logic. This is because we must ensure that the user experiences a fluent game, thus we cannot wait for information to be passed via network twice. This takes too much time.

You, as a GUI developer, may be notified if something interesting to you happened. For example, you are told when a game object got a new position. You can then gain its new position by using the IEP. For this to work you need to implement the GameEventListener interface and then add it via the IEP.

Network structure
=======================

We the network communication Eduras? bases upon the [EventingServer library](https://github.com/EdurasGame/eventingserver). This library simplifies communication between one server and multiple clients. It automatically parses data passed from client to server and vice-versa when defined as 'Events'. Please refer to the EventingServers's documentation to get more familiar with it. In Eduras?, the Events that are used, what data they encapsulate, when they are sent and how they are processed can be found on the [Events' documentation page](/EdurasGame/eduras/wiki/Events).